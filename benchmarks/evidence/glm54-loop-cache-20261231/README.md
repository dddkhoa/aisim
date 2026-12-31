<!--
SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
SPDX-License-Identifier: Apache-2.0
-->

# GLM-5.4 on vLLM: a looped layer's cache counts once per cycle, with the window that cycle keeps

GLM-5.4 stores 78 layers and runs 28 of them twice per token, so a step has 106 layer runs. vLLM gives the second cycle
its own cache. By default that cache keeps only the last 128 tokens (`loop_swa_window`). With
`loop_kv_cache_swa: false` it keeps the whole context.

This folder checks aisim's cache groups for that loop against a real server. The server ran a **cut-down GLM-5.4**: the
real layer sizes, but 11 stored layers (3, a loop of 4 run twice, then 4), 64 experts and random weights, on one H100
with an 8 GiB cache pool. The full model was not run.

## Requests that fit

"Running" is the largest number of requests running at once.

| Server | Load | Stored layers only | aisim's groups | Server |
| --- | --- | --- | --- | --- |
| window on (default) | 40 requests of 32,000 tokens | 20 running, 2 evictions | 19 running, 0 evictions | 19 running, 0 evictions |
| window on (default) | 700 requests of 1,000 tokens | 602 running, 90 evictions | 510 running, 68 evictions | 510 running, 68 evictions |
| window off | 40 requests of 32,000 tokens | 20 running, 2 evictions | 14 running, 0 evictions | 14 running, 0 evictions |
| window off | 700 requests of 1,000 tokens | 602 running, 90 evictions | 451 running, 75 evictions | 451 running, 73 evictions |

- With the window on, aisim derives the groups from `config.json`. With it off, the groups are supplied.
- The server reported 605,670 tokens of capacity with the window on and 478,784 with it off. vLLM's own planner and
  scheduler, run on a CPU before the GPU was rented, predicted 605,970 and 478,784. The 300 missing tokens are block
  rounding: vLLM rounds a 64-token block up to a multiple of 1,152 bytes, 853,632 instead of 853,248. aisim's groups
  include that rounding.

## Limits

- Read the counts, not the times. The step-time model was trained on runs of the same server, these loads included.
- The groups were written after the measurement, so this is a check and not a blind prediction. The predictions made
  before it came from vLLM's own code.
- One cut-down model, one engine commit and one GPU. The FP8 latent cache, prefix caching in replay and speculative
  decoding are not covered.
- `engine/*.yaml` hold the replay configs of the 1,000-token load. The learned step-time model they name is not in this
  folder.

Settings are in the [run record](provenance.md) and the values in `receipts/summary.json`.
