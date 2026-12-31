<!--
SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
SPDX-License-Identifier: Apache-2.0
-->

# Tables for the Inkling-2-Mini loop measurements

The [README](README.md) explains the two ways of counting. All values are generated from `receipts/summary.json`.

## Cache

Predictions use the pool size the engine reported. The drafter rows use its smaller pool.

| Quantity | Stored layers | Per pass | Engine |
| --- | --- | --- | --- |
| Cache growth per token, long context | 16,384 bytes | 32,768 bytes | see block size |
| Cache block | 1 MiB | 2 MiB | 2.00 MiB |
| Blocks in the 51.53 GiB pool | 52,768 | 26,384 | 26,384 |
| Token capacity the engine reports | 1,190,738 | 595,369 | 595,369 |
| With the drafter: cache block | 1.25 MiB | 2.25 MiB | 2.25 MiB |
| With the drafter: token capacity (42.45 GiB) | 860,760 | 435,966 | 433,949 |
| Weights run with 1 pass: cache block | 1 MiB | 1 MiB | 1.00 MiB |
| Weights run with 2 passes: cache block | 1 MiB | 1.5 MiB | 1.50 MiB |
| 3 passes sharing one cache: cache block | 1 MiB | 1 MiB | 1.00 MiB |

## Requests that fit

The largest number running at once. Predictions come from vLLM's own planner and scheduler code run on a CPU at the reported pool size.

| 32K-token requests sent | Point | Stored layers | Per pass | Engine | Evictions |
| --- | --- | --- | --- | --- | --- |
| 28 | evict-01 | 28 | 28 | 28 | 0 |
| 32 | step-10 | 32 | 31 | 31 | 0 |
| 34 | evict-02 (held out) | 34 | 31 | 31 | 0 |
| 40 | evict-03 (held out) | 40 | 31 | 31 | 0 |
| 48 | evict-04 (held out) | 48 | 31 | 31 | 0 |
| 72 | evict-05 | 72 | 31 | 31 | 0 |
| 96 | evict-06 (held out) | 76 | 31 | 31 | 0 |

## Second-turn prefix reuse

Cached prompt tokens over prompt tokens in the second turn. The 3.0x predictions are from the version made before the first server started.

| Saved conversations / cache | Point | Stored layers | Per pass | Engine, every run |
| --- | --- | --- | --- | --- |
| 0.4x | prefix-01 | 98.2% | 98.2% | 98.2%, 98.2%, 98.2% |
| 0.75x | prefix-02 (held out) | 98.2% | 0.0% | 0.0%, 0.0%, 0.0% |
| 1.5x | prefix-03 | 98.2% | 0.0% | 0.0%, 0.0%, 0.0% |
| 3.0x | prefix-04 (held out) | 0.0% | 0.0% | 0.0% |

## Every load point

First repeat of each point. A decode step is one without prompt tokens and with exactly the offered number of requests running; it is empty where that number never ran together. Second-turn hits are cached prompt tokens over prompt tokens.

| Point | Load | Output tokens | Running at once | Evictions | Peak cache use | Second-turn hits | Decode step, ms | Prefill step, ms |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| step-01 | 1K x 1 | 256 | 1 | 0 | 2% |  | 5.84 | 85.84 |
| step-02 | 1K x 16 | 256 | 16 | 0 | 27% |  | 11.81 | 220.62 |
| step-03 (held out) | 1K x 64 | 256 | 64 | 0 | 46% |  | 20.39 | 257.79 |
| step-04 | 1K x 256 | 256 | 242 | 12 | 100% |  |  | 218.66 |
| step-05 | 8K x 1 | 256 | 1 | 0 | 14% |  | 5.95 | 277.11 |
| step-06 | 8K x 16 | 256 | 16 | 0 | 40% |  | 13.27 | 285.58 |
| step-07 | 8K x 64 | 256 | 64 | 0 | 80% |  | 26.00 | 296.63 |
| step-08 | 32K x 1 | 256 | 1 | 0 | 30% |  | 6.24 | 319.13 |
| step-09 | 32K x 8 | 256 | 8 | 0 | 46% |  | 12.65 | 346.09 |
| step-10 | 32K x 32 | 256 | 31 | 0 | 98% |  |  | 335.91 |
| step-11 | 128K x 1 | 256 | 1 | 0 | 36% |  | 7.49 | 552.00 |
| step-12 (held out) | 128K x 4 | 256 | 4 | 0 | 60% |  | 13.52 | 565.87 |
| step-13 | 128K x 10 | 256 | 9 | 0 | 99% |  |  | 566.21 |
| evict-01 | 32K x 28 | 1024 | 28 | 0 | 91% |  | 23.86 | 339.30 |
| evict-02 (held out) | 32K x 34 | 1024 | 31 | 0 | 99% |  |  | 340.17 |
| evict-03 (held out) | 32K x 40 | 1024 | 31 | 0 | 99% |  |  | 340.38 |
| evict-04 (held out) | 32K x 48 | 1024 | 31 | 0 | 99% |  |  | 339.54 |
| evict-05 | 32K x 72 | 1024 | 31 | 0 | 99% |  |  | 339.89 |
| evict-06 (held out) | 32K x 96 | 1024 | 31 | 0 | 99% |  |  | 340.65 |
| long-01 (held out) | 250K x 1 | 256 | 1 | 0 | 43% |  | 8.92 | 868.93 |
| long-02 | 250K x 4 | 256 | 4 | 0 | 88% |  | 19.25 | 888.40 |
| burst-01 | 8K x 202 burst | 256 | 104 | 0 | 100% |  |  | 299.66 |
| burst-02 (held out) | 8K x 404 burst | 256 | 104 | 4 | 100% |  |  | 300.73 |
| burst-03 (held out) | 32K x 62 burst | 256 | 31 | 0 | 98% |  |  | 339.29 |
| prefix-01 | 32K x 4, working set 0.4x | 64 | 4 | 0 | 37% | 98.2% |  |  |
| prefix-02 (held out) | 32K x 4, working set 0.75x | 64 | 4 | 0 | 37% | 0.0% |  |  |
| prefix-03 | 32K x 4, working set 1.5x | 64 | 4 | 0 | 37% | 0.0% |  |  |
| prefix-04 (held out) | 32K x 4, working set 3.0x | 64 | 4 | 0 | 37% | 0.0% |  |  |
| spec-01 | 1K x 1, drafter on | 256 | 1 | 0 | 3% |  | 9.13 | 88.77 |
| spec-02 | 1K x 16, drafter on | 256 | 16 | 0 | 39% |  | 21.21 | 85.93 |
| spec-03 (held out) | 1K x 64, drafter on | 256 | 64 | 0 | 72% |  | 40.40 | 99.07 |
| spec-04 | 32K x 8, drafter on | 256 | 8 | 0 | 64% |  | 20.14 | 333.50 |
| spec-05 | 32K x 32, drafter on | 256 | 19 | 0 | 99% |  |  | 334.99 |
| spec-06 | 32K x 40, drafter on | 256 | 19 | 0 | 99% |  |  | 336.48 |

## Time per pass

Medians over three repeats. The same weights with only the pass count changed.

| Load | Step | 1 pass, ms | 2 passes, ms | 3 passes, ms | 3 passes, shared cache, ms | 2 / 1 | 3 / 1 | Shared / 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1K x 1 | decode | 3.30 | 4.26 | 5.82 | 5.83 | 1.29x | 1.76x | 1.77x |
| 1K x 1 | prefill | 37.93 | 61.50 | 85.12 | 84.79 | 1.62x | 2.24x | 2.24x |
| 1K x 64 | decode | 9.54 | 14.56 | 20.35 | 20.12 | 1.53x | 2.13x | 2.11x |
| 1K x 64 | prefill | 116.35 | 187.86 | 258.52 | 258.11 | 1.61x | 2.22x | 2.22x |
| 8K x 16 | decode | 5.84 | 8.96 | 13.31 | 12.93 | 1.53x | 2.28x | 2.21x |
| 8K x 16 | prefill | 128.68 | 206.31 | 283.84 | 283.62 | 1.60x | 2.21x | 2.20x |
| 32K x 1 | decode | 3.26 | 4.56 | 6.23 | 6.25 | 1.40x | 1.91x | 1.92x |
| 32K x 1 | prefill | 145.87 | 231.64 | 319.43 | 319.74 | 1.59x | 2.19x | 2.19x |
| 32K x 8 | decode | 5.63 | 8.38 | 12.64 | 12.49 | 1.49x | 2.25x | 2.22x |
| 32K x 8 | prefill | 157.51 | 248.82 | 342.42 | 343.27 | 1.58x | 2.17x | 2.18x |
| 128K x 1 | decode | 3.50 | 5.50 | 7.50 | 7.52 | 1.57x | 2.14x | 2.15x |
| 128K x 1 | prefill | 263.24 | 406.97 | 552.78 | 552.19 | 1.55x | 2.10x | 2.10x |

## Step times estimated from the config alone, ms

Written down before any server started, from the config, peak GPU figures and an assumed 50% efficiency. They are poor under both counts.

| Load | Decode, stored | Decode, per pass | Decode, measured | Prefill, stored | Prefill, per pass | Prefill, measured |
| --- | --- | --- | --- | --- | --- | --- |
| 1K x 1 | 3.75 | 7.49 | 5.84 | 11.49 | 22.98 | 85.84 |
| 1K x 16 | 9.44 | 18.88 | 11.81 | 11.49 | 22.98 | 220.62 |
| 1K x 64 | 15.16 | 30.33 | 20.39 | 11.49 | 22.98 | 257.79 |
| 1K x 256 | 27.03 | 54.06 |  | 11.49 | 22.98 | 218.66 |
| 8K x 1 | 3.81 | 7.63 | 5.95 | 80.00 | 160.00 | 277.11 |
| 8K x 16 | 10.53 | 21.07 | 13.27 | 80.00 | 160.00 | 285.58 |
| 8K x 64 | 19.55 | 39.09 | 26.00 | 80.00 | 160.00 | 296.63 |
| 32K x 1 | 4.05 | 8.10 | 6.24 | 91.64 | 183.27 | 319.13 |
| 32K x 8 | 9.40 | 18.80 | 12.65 | 91.64 | 183.27 | 346.09 |
| 32K x 32 | 22.00 | 44.01 |  | 91.64 | 183.27 | 335.91 |
| 128K x 1 | 4.99 | 9.97 | 7.49 | 130.72 | 261.44 | 552.00 |
| 128K x 4 | 10.25 | 20.51 | 13.52 | 130.72 | 261.44 | 565.87 |
| 128K x 10 | 20.11 | 40.22 |  | 130.72 | 261.44 | 566.21 |
| 32K x 28 | 20.34 | 40.69 | 23.86 | 91.64 | 183.27 | 339.30 |
| 32K x 34 | 22.99 | 45.97 |  | 91.64 | 183.27 | 340.17 |
| 32K x 40 | 25.49 | 50.98 |  | 91.64 | 183.27 | 340.38 |
| 32K x 48 | 28.68 | 57.37 |  | 91.64 | 183.27 | 339.54 |
| 32K x 72 | 37.81 | 75.62 |  | 91.64 | 183.27 | 339.89 |
| 32K x 96 | 46.71 | 93.41 |  | 91.64 | 183.27 | 340.65 |
| 250K x 1 | 6.18 | 12.36 | 8.92 | 180.39 | 360.78 | 868.93 |
| 250K x 4 | 15.03 | 30.05 | 19.25 | 180.39 | 360.78 | 888.40 |

## Held-out replay

Signed error of the replay against the server. Both replays use the same learned step times.

| Load | Counting | Running at once, replay / server | Evictions, replay / server | Total time | TTFT mean | TTFT P90 | End to end | TPOT |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 8K x 404 burst | Stored layers | 223 / 104 | 0 / 4 | -7.1% | -9.2% | -8.9% | +15.9% | +74.6% |
| 8K x 404 burst | Per pass | 104 / 104 | 1 / 4 | -1.1% | -1.8% | -1.1% | -1.4% | -0.5% |
| 32K x 62 burst | Stored layers | 62 / 31 | 0 / 0 | -5.2% | -5.1% | -5.7% | +12.2% | +35.7% |
| 32K x 62 burst | Per pass | 31 / 31 | 0 / 0 | -0.4% | -0.5% | -0.3% | -0.4% | -0.3% |
| 32K x 34 | Stored layers | 34 / 31 | 0 / 0 | -2.6% | -11.7% | -0.4% | -1.6% | +3.2% |
| 32K x 34 | Per pass | 31 / 31 | 0 / 0 | -0.1% | -0.3% | -0.1% | -0.1% | -0.0% |
| 32K x 40 | Stored layers | 40 / 31 | 0 / 0 | -5.4% | -23.4% | -32.3% | -3.3% | +9.0% |
| 32K x 40 | Per pass | 31 / 31 | 0 / 0 | -0.2% | -0.3% | -0.2% | -0.2% | -0.2% |
| 32K x 48 | Stored layers | 48 / 31 | 0 / 0 | -8.4% | -30.1% | -28.6% | -4.5% | +14.6% |
| 32K x 48 | Per pass | 31 / 31 | 0 / 0 | -0.1% | -0.2% | -0.1% | -0.1% | -0.1% |
| 32K x 96 | Stored layers | 76 / 31 | 0 / 0 | -18.0% | -37.3% | -15.9% | -3.3% | +56.0% |
| 32K x 96 | Per pass | 31 / 31 | 0 / 0 | -0.3% | -0.4% | -0.3% | -0.3% | -0.2% |
| 250K x 1 | Stored layers | 1 / 1 | 0 / 0 | +1.0% | +1.1% | +1.1% | +1.0% | -0.1% |
| 250K x 1 | Per pass | 1 / 1 | 0 / 0 | +1.0% | +1.1% | +1.1% | +1.0% | -0.1% |
| 1K x 64 | Stored layers | 64 / 64 | 0 / 0 | +1.4% | -8.8% | -12.1% | +1.5% | +3.2% |
| 1K x 64 | Per pass | 64 / 64 | 0 / 0 | +1.4% | -8.8% | -12.1% | +1.5% | +3.2% |
| 128K x 4 | Stored layers | 4 / 4 | 0 / 0 | +0.3% | -5.8% | +0.1% | +0.3% | +5.2% |
| 128K x 4 | Per pass | 4 / 4 | 0 / 0 | +0.3% | -5.8% | +0.1% | +0.3% | +5.2% |

## Repeated points

Decode steps are read at the running count that occurred most.

| Load | Run | Running at once | Decode step, ms | Prefill step, ms | Total time, s | TTFT mean, s | TPOT mean, ms |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 8K x 16 | vm1/main/step-06.r0 | 16 | 13.27 (at 16 running) | 285.58 | 16.71 | 1.91 | 25.2 |
| 8K x 16 | vm1/main/step-06.r1 | 16 | 13.32 (at 16 running) | 284.78 | 15.63 | 1.65 | 24.0 |
| 8K x 16 | vm1/main/step-06.r2 | 16 | 13.31 (at 16 running) | 284.83 | 15.64 | 1.66 | 24.0 |
| 8K x 16 | vm1/noise/step-06.r3 | 16 | 13.26 (at 16 running) | 283.81 | 15.63 | 1.67 | 23.9 |
| 8K x 16 | vm1/noise/step-06.r4 | 16 | 13.29 (at 16 running) | 284.57 | 15.62 | 1.66 | 24.0 |
| 8K x 16 | vm2/noise5/step-06.r0 | 16 | 13.19 (at 16 running) | 281.61 | 15.52 | 1.66 | 23.8 |
| 8K x 16 | vm2/noise5/step-06.r1 | 16 | 13.17 (at 16 running) | 283.45 | 15.48 | 1.65 | 23.8 |
| 8K x 16 | vm2/noise5/step-06.r2 | 16 | 13.17 (at 16 running) | 282.90 | 15.49 | 1.65 | 23.8 |
| 8K x 16 | vm2/noise5/step-06.r3 | 16 | 13.18 (at 16 running) | 283.26 | 15.50 | 1.65 | 23.8 |
| 8K x 16 | vm2/noise5/step-06.r4 | 16 | 13.17 (at 16 running) | 283.20 | 15.51 | 1.65 | 23.8 |
| 32K x 32 | vm1/main/step-10.r0 | 31 | 25.06 (at 31 running) | 335.91 | 97.73 | 14.73 | 130.1 |
| 32K x 32 | vm1/main/step-10.r1 | 31 | 25.09 (at 31 running) | 338.92 | 98.13 | 14.80 | 130.6 |
| 32K x 32 | vm1/main/step-10.r2 | 31 | 25.13 (at 31 running) | 338.86 | 98.25 | 14.82 | 130.8 |
| 32K x 32 | vm1/noise/step-10.r3 | 31 | 25.05 (at 31 running) | 337.07 | 97.84 | 14.75 | 130.2 |
| 32K x 32 | vm1/noise/step-10.r4 | 31 | 25.08 (at 31 running) | 337.93 | 98.07 | 14.79 | 130.5 |
| 32K x 32 | vm2/noise5/step-10.r0 | 31 | 24.63 (at 31 running) | 334.44 | 97.14 | 14.67 | 129.2 |
| 32K x 32 | vm2/noise5/step-10.r1 | 31 | 24.66 (at 31 running) | 333.11 | 97.00 | 14.66 | 129.0 |
| 32K x 32 | vm2/noise5/step-10.r2 | 31 | 24.66 (at 31 running) | 333.89 | 97.11 | 14.68 | 129.1 |
| 32K x 32 | vm2/noise5/step-10.r3 | 31 | 24.66 (at 31 running) | 334.82 | 97.25 | 14.68 | 129.3 |
| 32K x 32 | vm2/noise5/step-10.r4 | 31 | 24.67 (at 31 running) | 333.53 | 97.00 | 14.65 | 129.0 |

## Independent repeat on a second machine

Medians of three repeats on each machine. A separate agent wrote its own client from a written recipe and did not see these results. Its cache pools, requests that fit and prefix reuse are identical and are in `receipts/summary.json` under `repeat`.

| Load | Step | Passes | Machine 1, ms | Machine 2, ms | Difference | Against one pass, machine 1 | Against one pass, machine 2 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1K x 1 | Decode | 1 | 3.30 | 2.67 | -19.1% | 1.00x | 1.00x |
| 1K x 1 | Decode | 2 | 4.26 | 4.24 | -0.5% | 1.29x | 1.59x |
| 1K x 1 | Decode | 3 | 5.82 | 5.80 | -0.3% | 1.76x | 2.17x |
| 1K x 1 | Prefill | 1 | 37.93 | 30.52 | -19.5% | 1.00x | 1.00x |
| 1K x 1 | Prefill | 2 | 61.50 | 49.34 | -19.8% | 1.62x | 1.62x |
| 1K x 1 | Prefill | 3 | 85.12 | 69.36 | -18.5% | 2.24x | 2.27x |
| 8K x 16 | Decode | 1 | 5.84 | 5.81 | -0.5% | 1.00x | 1.00x |
| 8K x 16 | Decode | 2 | 8.96 | 8.97 | +0.1% | 1.53x | 1.54x |
| 8K x 16 | Decode | 3 | 13.31 | 13.18 | -1.0% | 2.28x | 2.27x |
| 8K x 16 | Prefill | 1 | 128.68 | 128.44 | -0.2% | 1.00x | 1.00x |
| 8K x 16 | Prefill | 2 | 206.31 | 205.49 | -0.4% | 1.60x | 1.60x |
| 8K x 16 | Prefill | 3 | 283.84 | 282.66 | -0.4% | 2.21x | 2.20x |
| 32K x 8 | Decode | 1 | 5.63 | 5.63 | +0.0% | 1.00x | 1.00x |
| 32K x 8 | Decode | 2 | 8.38 | 8.32 | -0.7% | 1.49x | 1.48x |
| 32K x 8 | Decode | 3 | 12.64 | 12.51 | -1.0% | 2.25x | 2.22x |
| 32K x 8 | Prefill | 1 | 157.51 | 156.24 | -0.8% | 1.00x | 1.00x |
| 32K x 8 | Prefill | 2 | 248.82 | 247.94 | -0.4% | 1.58x | 1.59x |
| 32K x 8 | Prefill | 3 | 342.42 | 339.69 | -0.8% | 2.17x | 2.17x |

## Single requests on the second machine

One 1,000-token request at a time, three runs each. Both server settings and both clients give the same times, so the gap to machine 1 comes from the machine.

| Passes | Server settings | Client | Prefill step, ms | Decode step, ms |
| --- | --- | --- | --- | --- |
| 1 | Machine 1 runs | Machine 1 runs | 30.19 / 30.23 / 31.09 | 2.67 / 2.66 / 2.66 |
| 1 | Machine 1 runs | Repeat | 29.97 / 29.99 / 29.75 | 2.66 / 2.66 / 2.66 |
| 3 | Machine 1 runs | Machine 1 runs | 67.36 / 67.95 / 67.82 | 5.79 / 5.79 / 5.79 |
| 3 | Machine 1 runs | Repeat | 67.72 / 67.94 / 67.81 | 5.79 / 5.79 / 5.79 |
| 1 | Repeat | Machine 1 runs | 30.46 / 29.73 / 30.14 | 2.66 / 2.66 / 2.66 |
| 1 | Repeat | Repeat | 30.13 / 30.83 / 30.42 | 2.66 / 2.66 / 2.66 |
| 3 | Repeat | Machine 1 runs | 68.79 / 68.18 / 68.45 | 5.80 / 5.81 / 5.80 |
| 3 | Repeat | Repeat | 68.95 / 66.67 / 67.80 | 5.81 / 5.81 / 5.81 |
