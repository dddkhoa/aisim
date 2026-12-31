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
with an 8 GiB cache pool. The [full model](#the-full-model) ran afterwards on eight B300 GPUs.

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

## The full model

The released `zai-org/GLM-5.4` on 8 x B300 with an FP8 cache of 43,910 blocks (125.13 GiB a GPU). Intake asks for
explicit groups with an FP8 cache, so they are supplied: [`engine/full-model.yaml`](engine/full-model.yaml).

| Load | Stored layers only | One cache per cycle | Server |
| --- | --- | --- | --- |
| 110 requests of 32,000 tokens | 87 running, 0 evictions | 85 running, 0 evictions | 86 running, 1 eviction |
| 2,600 requests of 1,000 tokens | 2,517 running, 204 evictions | 2,164 running, 183 evictions | 2,163 running, 182 evictions |

- A 64-token block is 64 x (78 x 576 + 21 x 132) = 3,052,800 bytes, which this attention path rounds up to whole rows
  of 32 tokens: 3,059,712. The server's log confirms the second number. I had predicted the first.
- **Replay times were not accurate.** Total time was 14.2, 0.7 and 16.3 % off on the three loads held out of the
  step-time model: 10.4 % on average, against 10.0 % with stored layers. The model fits the step shapes it was trained
  on to 1 to 3 %. It had not seen eight short requests at once, and aisim has no setting for the server's 8,192-token
  limit per prompt and step.
- With the window off, the server printed the predicted capacity and then crashed in its first load. There are no
  request counts for it.

## Limits

- Read the counts, not the times. The step-time model was trained on runs of the same server, these loads included.
- The groups were written after the measurement, so this is a check and not a blind prediction. The predictions made
  before it came from vLLM's own code.
- One engine commit and one machine of each kind. Intake does not derive FP8 groups. Prefix caching in replay and
  speculative decoding are not covered.
- `engine/*.yaml` hold the replay configs of the 1,000-token load. The learned step-time model they name is not in this
  folder.

Settings are in the [run record](provenance.md) and the values in `receipts/summary.json` and
`receipts/full_model.json`.
