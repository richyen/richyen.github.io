---
layout: post
title:  "When Python Sets the Pace in a Postgres Benchmark"
date:   2026-12-14 00:00:00 -0600
tags: PostgreSQL postgres python benchmarking performance
comments: true
categories: postgres
---

## Introduction

By most metrics, Python is perhaps the most widely-used programming language on the planet these days.  It's versatile, it's got lots of libraries for compatibility, and as far as I know it's the first language most schools teach students these days.  When it comes to simple scripting or building an app quickly, it's hard to beat Python as a candidate (though I like Bash scripting, coding efficiently becomes tricky at scale).  With all it's wonderful features and capabilities, using Python without knowledge can lead to unintended consequences.  This is especially true when it comes to Postgres benchmarking.

## When Postgres Waits

Consider a simple Python harness: one thread per connection, each sending `BEGIN`, executing a statement, consuming the result, and sending `COMMIT` before starting the next transaction. In a one-hour run against a 30 GB dataset, the harness drove 128 connections to the database. Together those connections completed **1,309 transactions/sec**, counting both reads and writes.

We sampled `pg_stat_activity` roughly once a minute: 59 snapshots during the measured hour, with a median interval of about 62 seconds. On average, **106 sessions were both `idle in transaction` and waiting on `ClientRead`**. On those connections Postgres had finished a command and was waiting for the client to send the next one.

To see how much those pauses added up to, we compared the first and last [`pg_stat_database`](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-DATABASE-VIEW) readings inside the measurement window. We divided the increase in `idle_in_transaction_time` (milliseconds) by the increase in `xact_commit` for the benchmark database. That came to **81.6 ms idle inside an open transaction per commit**. This doesn't seem too bad, but knowing the hardware we were using (16 vCPU, 64GB RAM, Premium SSD storage on Azure), something didn't seem right.

We put together a Golang harness on the same runner VM and database cluster (same schema, queries, connection counts, etc.), and observed 21,405 transactions/sec, **16.35 times the Python rate**! The `idle_in_transaction_time` v. `xact_commit` calculation yielded **2.5 ms idle in transaction per commit**, compared to 81.6 ms in Python.  Knowing that the database was the same for both harnesses, a deeper look into the Python implementation was warranted.

## Divide and Conquer?

One thing to test was whether multiple Python processes with the same overall user counts would make a difference.  One test with one process and 128 threads, then another test with 8 processes of 16 threads each:

```python
### bench.py (simplified worker layout)

import multiprocessing as mp
import os
import sys
from concurrent.futures import ThreadPoolExecutor

import psycopg

def run_worker(worker_id):
    with psycopg.connect(os.environ["BENCH_DSN"], autocommit=True,
                         application_name=f"bench-{worker_id}") as conn:
        replay_trace(conn, worker_id)  # same SQL and parameters for this ID on every run


def run_group(worker_ids):
    with ThreadPoolExecutor(max_workers=len(worker_ids)) as threads:
        list(threads.map(run_worker, worker_ids))


if __name__ == "__main__":
    processes = int(sys.argv[1])  # try 1, then 8
    group_size = 128 // processes
    groups = [range(start, start + group_size) for start in range(0, 128, group_size)]
    if processes == 1:
        run_group(groups[0])
    else:
        with mp.get_context("fork").Pool(processes) as pool:
            pool.map(run_group, groups)
```

For the 30 GB test, each writer warmed up for 40 transactions and then ran 320 measured transactions. Using CPython 3.12.3 and Psycopg 3.3.9's binary implementation, we saw the following results:

| Writer process layout | TPS | Idle-in-transaction ms/commit |
|---|---:|---:|
| 1 process, 128 connections | 1,249 | 76.8 |
| 8 processes, 16 connections each | 6,655 | 4.7 |

Same Postgres settings, same transactions, **5.3 times the throughput** -- seems like something about running all those threads in one process was limiting the throughput.

## Investigating the Global Interpreter Lock

In a regular CPython build, threads can overlap network I/O, but only one thread in an interpreter can execute Python bytecode at a time. That's the Global Interpreter Lock (GIL). For a long query, a worker might spend seconds waiting for the server. With short transactions, workers keep waking up to consume results and send another command. They can queue up for the interpreter even when the VM has idle cores. In the original Python run, the process's busiest CPU sample was just under 12% of a 16-vCPU VM.

Moving to eight processes gives each group of workers its own GIL, but it also gives each group its own statistics counters and locks. To isolate the GIL, use one [free-threaded CPython build](https://docs.python.org/3/howto/free-threading-python.html) and toggle the setting. If `bench.py 1` runs the one-process case above, the comparison looks like this:

```bash
for gil in 1 0 0 1; do
    PSYCOPG_IMPL=python PYTHON_GIL="$gil" python3.14t bench.py 1
done
```

Check the setting inside the worker **after importing the driver**. An extension can turn the GIL back on when it loads.

```python
import sys
import psycopg

print("Psycopg implementation:", psycopg.pq.__impl__)
print("GIL enabled:", sys._is_gil_enabled())
```

Using free-threaded CPython 3.14.10 and Psycopg 3.3.9's **Python** implementation, we get:

| One writer process, 128 connections | Transactions/sec on primary | Idle-in-transaction ms/commit |
|---|---:|---:|
| GIL on | 338 | 301.7 |
| GIL off | 5,666 | 4.1 |

Switching the GIL off gave this one-process Python harness **16.7 times the throughput** -- I believe we have found the smoking gun for this test. How much of the original Go/Python gap that accounts for is still an open question.

## Conclusion

As the saying goes, "When you have a hammer, everything looks like a nail."  This could be true when it comes to working with Python.  Given all its versatility and ubiquity, users of this great language need to be careful how they use it.  In order to properly characterize the performance of a database, it's important to ensure that the tool does not become the limitation.