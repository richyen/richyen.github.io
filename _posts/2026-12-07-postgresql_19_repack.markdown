---
layout: post
title:  "Postgres 19: RIP VACUUM FULL, Long Live REPACK (CONCURRENTLY)"
date:   2026-12-07 00:00:00 -0600
tags: PostgreSQL postgres repack bloat maintenance locking benchmarking
comments: true
categories: postgres
---

_Also posted in [Microsoft Blog for PostgreSQL](https://techcommunity.microsoft.com/blog/ADforPostgreSQL/postgres-19-rip-vacuum-full-long-live-repack-concurrently/4575274)_

![VACUUM FULL has frustrated many for too long. REPACK (CONCURRENTLY) fixes this problem](https://raw.githubusercontent.com/richyen/richyen.github.io/refs/heads/gh-pages/img/rip-vacuum-full-banner-final.png)

## The Highly-Anticipated Feature

One of the most exciting additions to PostgreSQL 19 is [REPACK](https://www.postgresql.org/docs/19/sql-repack.html).  It's a way to reclaim space from a bloated table, with a concurrent option that keeps ordinary reads and writes running during most of the operation -- much less diruptive than `VACUUM FULL`!  One question that lingered was whether the performance was going to be similar to the old `pg_repack` extension, and how the `CONCURRENTLY` option affected performance.  I had a hunch, but I figured I should try it out to be sure.

## First, What Are We Repacking?

Postgres uses multiversion concurrency control (MVCC), which means updates and deletes don't immediately remove old row versions from a table.  Once those versions are no longer needed, regular `VACUUM` makes their space available for reuse.  It generally doesn't shrink the table's files, except when it can truncate empty pages at the end.

That reuse is normally exactly what we want.  After a large delete or a period of heavy updates, though, a table can occupy much more space than its remaining rows need.  This excess space, often called bloat, can slow down table scans.  Repacking rewrites the table to compact the surviving rows and rebuilds its indexes, returning unused space to the operating system.

`VACUUM FULL` also rewrites the table and rebuilds its indexes.  The catch is that it holds an `ACCESS EXCLUSIVE` lock throughout the operation, blocking reads and writes to the table.

PostgreSQL 19's `REPACK` offers both a plain mode, which also blocks reads and writes during the rewrite, and a concurrent mode, which allows ordinary reads and writes during most of that work.  Concurrent REPACK still needs exclusive locking to finish the operation; we'll look at that below.

The commands are straightforward:

```sql
REPACK pgbench.accounts;
REPACK (CONCURRENTLY) pgbench.accounts;
```

The `pg_repack` extension has provided an online table-reorganization option for years.  PostgreSQL 19 brings repacking into core through its own implementation, without requiring the extension.

This comparison focuses on four permutations: the `pg_repack` extension and `VACUUM FULL` on PG18, and plain and concurrent `REPACK` on PG19.  Note that [PG 19's VACUUM documentation](https://www.postgresql.org/docs/19/sql-vacuum.html) explicitly describes `VACUUM FULL` as deprecated and equivalent to `REPACK` without index ordering.

## Setting Up the Experiment

My setup involved an Azure Flexible Server for Postgres instance on **Standard_D4ds_v5** compute: four vCPUs and 16 GiB RAM and 512 GB Premium SSD v1 storage.  I also generated a basic workload with a D4ds_v5 Ubuntu 22.04 VM runner for each database cluster.

Each case started with a fresh table containing 77M rows generated with a 512-byte ASCII payload.  I created bloat with three modulo-based updates and a modulo-based delete, leaving behind around 69M rows (I also disabled autovacuum for the test tables).

In terms of tracking how these maintenance activites affected client applications, I had one `pgbench` workload running the whole time on each runner VM, targeting 250 TPS, with eight clients on four threads, and a one-second latency limit.

## Outcomes

All four permutations reclaimed about 58% of space.  PG19's plain `REPACK` and PG18's `VACUUM FULL` took roughly the same time, while PG19's concurrent `REPACK` took about 24% less time than PG18's `pg_repack` extension.  I haven't isolated what accounts for that difference, but it's an encouraging result for the built-in option.

| Permutation | Repetitions | Command seconds, mean [min, max] | Start GB | End GB | Reclaimed |
|---|---:|---:|---:|---:|---:|
| PG18 pg_repack extension | 5 | 1448.6 [1443.3, 1450.9] | 95.42 | 39.82 | 58.27% |
| PG19 concurrent REPACK | 5 | 1106.3 [1104.2, 1108.4] | 95.42 | 39.80 | 58.29% |
| PG18 VACUUM FULL | 5 | 864.2 [861.2, 866.0] | 95.42 | 39.70 | 58.39% |
| PG19 plain REPACK | 5 | 874.6 [874.2, 875.1] | 95.42 | 39.71 | 58.39% |

The durations were also fairly consistent across the five repetitions for each configuration.

### Did the Application Keep Up?

Corollary to the maintenance durations is the effect that it has on client/user experience.  Below are the TPS and latencies I collected during the experiment:

| Permutation | Avg TPS during maint | Avg TPS full-duration | Avg p99, ms |
|---|---:|---:|---:|
| PG18 pg_repack extension | 148.29 | 156.14 | 1253.7 |
| PG19 concurrent REPACK| 152.24 | 161.87 | 1126.0 |
| PG18 VACUUM FULL | 0.01 | 30.90 | 248.1 |
| PG19 plain REPACK | 0.54 | 31.03 | 196.4 |

Concurrent `REPACK` kept about 152 TPS moving, compared with almost none for plain `REPACK`, while reclaiming essentially the same space.

Compared with PG18's extension, PG19's concurrent command finished in about 18.4 minutes rather than 24.1, with similar application throughput during maintenance: about 152 versus 148 TPS.  For an upgrade evaluation, that shorter maintenance window and simpler setup looks pretty darn preferable.

For the curious, I also collected 5-sec wait samples to see what might be worth investigating further:

| Mode | DataFileRead | AioIoCompletion | DataFileFlush | LWLock:WALWrite | No reported wait | Other |
|---|---:|---:|---:|---:|---:|---:|
| PG18 pg_repack | 3.2% | 53.4% | 16.4% | 1.6% | 18.5% | 7.0% |
| PG19 concurrent REPACK | 3.7% | 65.7% | 1.9% | 0.2% | 14.5% | 14.0% |
| PG18 VACUUM FULL | — | 70.7% | — | 0.2% | 24.3% | 4.7% |
| PG19 plain REPACK | 0.1% | 71.8% | — | 0.2% | 22.3% | 5.5% |

`AioIoCompletion` is the largest category in all four configurations.  That makes I/O behavior something I'd investigate further, but these sample percentages alone don't explain why the commands took different amounts of time.

## Focusing on PG19: CONCURRENTLY Doesn't Mean No Locks

The big difference is when the table is blocked.  Plain `REPACK` holds an `ACCESS EXCLUSIVE` lock throughout the rewrite.  `CONCURRENTLY` lets reads and writes continue for most of it, but still needs that lock to finish applying changes and swap in the rebuilt table and indexes.  In other words, `CONCURRENTLY` avoids one long freeze, not all blocking.  PostgreSQL's [concurrent REPACK notes](https://www.postgresql.org/docs/19/sql-repack.html#SQL-REPACK-NOTES-ON-CONCURRENTLY) cover the eligibility and snapshot caveats.

## What Would I Take Away From This?

For me, PG19's appeal is bringing online repacking into core.  In these tests, its concurrent mode reclaimed essentially the same space and finished sooner than PG18's extension, with similar application throughput.  That's a useful reason to try it with your own workload as part of an upgrade.

Lest anyone get clever, I think I need to mention that users shouldn't replace routine vacuuming with routine repacking.  Reusing free space is often preferable to rewriting a large table just to return that space temporarily -- that's precisely what autovacuum will help users achieve.

## Conclusion

If you've been having the urge to `VACUUM FULL`, PG19's concurrent `REPACK` looks like a great alternative and scratches the itch (but really, space reclamation ought to be done very judiciously, only when autovacuum isn't cutting it).  In this experiment, `REPACK CONCURRENTLY` reclaimed essentially the same space while keeping application work moving.  It took longer, and there's still a final locking pause to plan for, but that feels like a worthwhile tradeoff when availability matters.  RIP `VACUUM FULL`.
