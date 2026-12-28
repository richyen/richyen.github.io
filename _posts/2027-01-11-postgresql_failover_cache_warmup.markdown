---
layout: post
title:  "How Long Does It Take Postgres to Warm Up After a Failover?"
date:   2027-01-11 00:00:00 -0500
tags: PostgreSQL postgres high-availability failover cache shared_buffers performance
comments: true
categories: postgres
---

## Three Ways to Time a Failover

When people ask how long a Postgres failover takes, they usually mean "how long until my application can connect again?"  That's an important number, and there's another one that gets less attention.

A newly promoted primary starts with an empty cache for your read workload.  Every page your queries need has to be read in before it lands in `shared_buffers`.  Until that happens, queries run slower than they did before the failover.

I wanted to measure how long that takes.  So I ran a planned failover on a Postgres server with a hot standby, under a steady read workload, and timed three things:

1. how long the platform reported the failover operation as running,
2. how long clients couldn't connect, and
3. how long it took for query latency to get back to where it was before the failover.

Here's what I found: clients were back in **22-31 seconds**, and latency took **19-20 minutes** to return to normal.  The shape of that recovery also followed some simple math, which means you can estimate it for your own workload.

## The Setup

- **Server:** PostgreSQL 17 with a hot standby, 8 vCPUs, 32 GiB of RAM and `shared_buffers` set to 8 GiB.
- **Data:** one table with 436 million rows of about 1 KB each, 8 rows per page.  That's a 416 GiB table, much bigger than memory.
- **Workload:** a client on a nearby machine sent `SELECT payload FROM fact WHERE id = $1` at a steady **300 lookups per second**.  It kept sending at that rate no matter how quickly the server answered, so slow responses showed up as higher latency.  Each `id` was picked at random from a 2 GiB section of the table: 2,097,152 rows on 262,144 pages.  Each test used its own section, so no test could benefit from a cache warmed up by an earlier one.
- **What I recorded:**
  - the start and finish time of every single lookup,
  - a fresh connection attempt once per second,
  - `pg_statio_user_tables` and `pg_statio_user_indexes` every 10 seconds, to count cache misses,
  - wait events from `pg_stat_activity` every second,
  - the platform's own record of when the failover started and finished.

Before running any failovers, I measured a **baseline**: I warmed up a 2 GiB section with the same workload, waited for latency to hold steady, and recorded its 95th-percentile (p95) latency for 15 minutes.  The baseline was 1.61 ms for Run A and 1.58 ms for Run B.

For each failover run, I let the workload run until its 2 GiB section was fully cached and latency had been steady for 10 minutes, recorded 15 more minutes of steady latency, and then triggered the failover.

I counted the server as "recovered" at the start of the first **five minutes in a row** where p95 latency was within 10% of the baseline, with at least 98% of lookups succeeding.

I ran this test twice.  The results are labeled Run A and Run B.

## Clocks 1 and 2: The Failover Itself

![Successful lookups per second around the failover: both runs drop to zero for roughly 22-31 seconds, starting about 18-23 seconds after the failover was requested.](https://raw.githubusercontent.com/richyen/richyen.github.io/refs/heads/gh-pages/img/pg-failover-cutover-throughput.png)

Lookups kept succeeding on the old primary for about 18-23 seconds after I requested the failover.  Then they stopped until the new primary took over:

| | Run A | Run B |
|---|---:|---:|
| Time with no successful connections | 31 s | 22 s |
| Clients connected again, counted from the failover request | 53 s | 40 s |
| Lookups that didn't get served (out of 300 per second) | ~9,000 | ~6,500 |
| Failover operation time reported by the platform | 552 s | 546 s |

Clients were back within the first minute.  The platform kept reporting the failover as running for about **9 minutes**, and the application didn't have to wait for that to finish.  If you time failovers from your provider's operation log, keep in mind that it may measure something different from what your application sees.

I checked connections once per second, so the 22-31 second gaps are accurate to about a second.

## Clock 3: The Cache

![p95 latency per minute: about 1.5 ms before the failover, 2.6-2.7 ms in the first minute on the new primary, around 2.2 ms for the next ten minutes, then sliding back under the pass line at 19-20 minutes.](https://raw.githubusercontent.com/richyen/richyen.github.io/refs/heads/gh-pages/img/pg-failover-latency-recovery.png)

This is where most of the recovery time went.  Before the failover, p95 latency was about 1.5 ms.  On the new primary:

- **First minute:** p95 jumped to 2.6-2.7 ms.
- **Minutes 1-10:** p95 stayed around 2.1-2.2 ms.
- **After that:** it dropped a little more each minute.
- **Recovered:** Run A got back within 10% of its baseline at **19 minutes**, and Run B at **20 minutes**.

The two runs took place more than a day apart, and their curves are nearly identical.

While latency was high, the most common wait event was `IO:DataFileRead`.  The new primary was reading the 2 GiB section into memory, one page at a time, as random lookups asked for each page.

## The Math Behind the Curve

Each lookup reads one table page, picked at random from 262,144 pages.  If the cache starts out empty, the chance that a given page still hasn't been read after `t` seconds is:

```
P(miss) = e^(-r·t / N)
```

`N` is the number of pages in the hot section, and `r` is the number of lookups per second.  The time it takes for the misses to drop to about a third (37%) of where they started is:

```
τ = N / r = 262,144 pages ÷ 300 lookups/s ≈ 874 s ≈ 14.6 minutes
```

`pg_statio_user_tables` counts how many table pages had to be read into `shared_buffers` each minute.  Divide that by the number of lookups, and you get the share of lookups that missed the cache:

![Measured table pages read per lookup for both runs, sitting directly on the predicted curve from 0.96 in the first minute down to 0.13 at minute 29.](https://raw.githubusercontent.com/richyen/richyen.github.io/refs/heads/gh-pages/img/pg-failover-cache-refill.png)

I didn't adjust the curve to fit the data.  It comes straight from two numbers I picked before the test started: the size of the hot section and the lookup rate.  Both runs land right on it:

- **First minute:** 0.96 reads per lookup measured, 0.97 predicted.
- **Minute 19:** 0.267 measured, 0.262 predicted.

The index warmed up much faster.  Index pages read per lookup went from 0.25 in the first minute to almost zero by the third minute, because the index pages for the hot section only add up to about 45 MB.

Two things stand out:

1. **The cache was still filling when latency recovered.**  At minute 19-20, about **a quarter of lookups were still missing the cache**.  The storage answered those misses quickly enough for p95 to get back within 10%.  The cache would reach 95% full at about 3τ, or around 44 minutes.  With slower storage, a stricter latency target, or queries that touch many pages each, the visible recovery would get closer to that 44-minute mark.
2. **You can estimate this for your own workload.**  The warm-up time is roughly *hot pages ÷ page reads per second*.  A 20 GiB hot set at the same lookup rate would take about ten times as long.  Doubling the lookup rate would cut it in half.  Most real workloads favor some rows over others, so their busiest pages warm up faster than in this test, and the rarely used pages still follow the same math.

Here are all three clocks side by side:

![One failover, three clocks: the platform reported the operation as running for 9.1 minutes, clients couldn't connect for 22 seconds, and latency stayed above the baseline for 20 minutes.](https://raw.githubusercontent.com/richyen/richyen.github.io/refs/heads/gh-pages/img/pg-failover-three-clocks.png)

## What About Prewarming?

The `pg_prewarm` extension can load pages into `shared_buffers` ahead of time, which could shorten this curve a lot after a failover.  A few things to keep in mind:

- You need to know which pages are hot.  Loading all 416 GiB of this table into 8 GiB of `shared_buffers` wouldn't work.
- `pg_prewarm`'s autoprewarm feature reloads the list of pages that the same server saved earlier.  The standby wasn't running this read workload, so its saved list wouldn't include these pages.
- Prewarming uses the same disk bandwidth as your live queries.

I didn't test prewarming here, so I don't have numbers for it.  The math above can help you decide whether it's worth trying.

## A Surprise: The Same Server Ran at Two Different Speeds

I originally planned a bigger test: 18 runs comparing a planned failover, a resize from 4 to 8 vCPUs and a control run with no event, each with a small (256 MiB) and a large (2 GiB) hot section.

For each server size and hot-section size, I first measured a baseline the same way as above: warm up the cache, then record p95 latency for 15 minutes with nothing else going on.  Each test run then had to pass a check before I triggered its event: once its cache was warm, its p95 latency had to be within 10% of the matching baseline.  Recovery is measured as "back within 10% of the baseline," so a run that starts out far from the baseline can't give a meaningful recovery time.

Many runs failed that check, and most of them failed because they were *faster* than their baseline.

![Steady p95 for every warmed-up run across the project: points gather around 1.42-1.49 ms or around 1.56-1.62 ms, on both server sizes.](https://raw.githubusercontent.com/richyen/richyen.github.io/refs/heads/gh-pages/img/pg-placement-latency-bands.png)

Each point on this chart is the steady p95 latency of one warmed-up run.  The workload, the data and the lookup rate were the same every time.  Even so, the points fall into two groups: a faster group around **1.42-1.49 ms** and a slower group around **1.56-1.62 ms**, with a couple of points in between.  This happened at both 4 and 8 vCPUs.

The server stayed in the same group until a resize or failover, and then it sometimes switched.  In a managed service, a resize or failover usually moves your database onto a different machine.  I couldn't see which machine my database was running on, so I can't confirm that's the cause.  The timing does line up with it.

Here's an example of how this threw off a run.  In one round, all four baselines came out in the slower group, around 1.58-1.61 ms.  A failover then moved the server into the faster group.  The next control run warmed up to 1.42 ms, about 12% faster than its 1.61 ms baseline, so it failed the check.  Of the 11 test runs that started, 6 were thrown out this way.

I kept the 10% limit as it was.  Loosening it after seeing the results could have let a machine-to-machine difference look like a warm-up effect.

The practical lesson goes beyond this test:

> **When you compare latency before and after a resize or failover, a difference of up to 10% may come from the move itself.**

If you need a before-and-after comparison, measure your baseline after the move, or repeat the move a few times to see how much latency varies.

Between this effect and some problems with my test tooling, I ended up with two good runs, both of the same kind.  That's enough to show what one planned failover looks like under one workload.  I can't say anything yet about resizes, smaller hot sets, or how often recovery would take 15 or 30 minutes.  These results also don't predict what happens in an unplanned failover.

## Final Thoughts

In this test, the same failover had three different finish times:

- **The platform said 9 minutes.**  That's how long the failover operation was reported as running.
- **Clients said 30 seconds.**  That's how long they couldn't connect.
- **The workload said 20 minutes.**  That's how long it took for latency to get back to normal, and a quarter of lookups were still missing the cache at that point.

If your application has a latency target, the third number is the one to watch.

### Keep the Size of This Test in Mind

This was a small test.  The hot section was only 2 GiB, on a server with 32 GiB of RAM, at 300 lookups per second.  Many production databases keep far more data in active use, on servers with far more memory, and their caches will take longer to warm up.

The math from this test gives a rough way to scale it up.  The warm-up time grows with the number of hot pages, and it shrinks as the number of page reads per second goes up:

```
warm-up time constant (τ) ≈ hot pages ÷ page reads per second
cache about 95% warm   ≈ 3 × τ
```

Here's how that works out for a few hot-set sizes, using 8 KB pages, one page read per lookup, randomly chosen rows, and enough memory to hold all of the hot data:

| Hot data | Pages | 300 lookups/s: τ | 300 lookups/s: 95% warm | 3,000 lookups/s: τ | 3,000 lookups/s: 95% warm |
|---|---:|---:|---:|---:|---:|
| 2 GiB (this test) | 262,144 | 15 min | 44 min | 1.5 min | 4.4 min |
| 16 GiB | 2.1 million | 1.9 h | 5.8 h | 12 min | 35 min |
| 64 GiB | 8.4 million | 7.8 h | 23 h | 47 min | 2.3 h |
| 256 GiB | 33.6 million | 31 h | 4 days | 3.1 h | 9.3 h |

So will more RAM mean a longer warm-up?  RAM by itself doesn't slow anything down.  The warm-up time depends on how much data your workload actually keeps hot.  In practice, though, bigger servers usually run bigger workloads with bigger hot sets, and the warm-up time grows in step with the hot set: **twice the hot data at the same traffic takes about twice as long**.  A server with 8 times the memory, kept full of data in active use at the same traffic level, would take about 8 times as long to warm up.

More traffic helps, since every lookup brings another page into the cache.  A busy server warms up faster than a quiet one with the same hot set.  The rarely used pages take the longest, because they get asked for the least.

A few more things can change these numbers:

- **Queries that read many pages.**  A query that reads 20 pages brings in 20 pages at a time, which speeds up warm-up.  It also pays for 20 possible misses, so each slow query hurts more while the cache fills.
- **Slower storage.**  Each miss costs more, so latency stays high for longer, even with the same miss rate.
- **Hot data bigger than memory.**  If the hot set doesn't fit, the cache fills up and some lookups keep missing for as long as the workload runs.

Use these numbers as a starting point.  Measure your own hot-set size and page read rate (`pg_statio_user_tables` and `pg_stat_database` can help), and you can estimate your warm-up time before you ever fail over.  Then decide whether you can live with that number, or whether to look at prewarming or sending traffic to the new primary gradually.
