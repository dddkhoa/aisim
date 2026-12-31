<!--
SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
SPDX-License-Identifier: Apache-2.0
-->

# Inkling-2-Mini on vLLM: a looped layer's cache counts once per pass

Inkling-2-Mini stores 24 layers and runs layers 6 to 17 three times per token. This folder compares two ways to count
its cache with a real server:

- **Stored layers:** one KV cache and one convolution state for each of the 24 stored layers.
- **Per pass:** one of each every time a layer runs, so 48.

Predictions, load points and the held-out draw were fixed before the first server started.

- **Cache size.** Per pass gives the engine's own figures exactly: 2 MiB per 64-token block and 595,369 tokens in a
  51.53 GiB pool. Stored layers give 1 MiB and 1,190,738 tokens.
- **Requests that fit.** 31 requests of 32,000 tokens run at once, at every load from 32 to 96 clients. Per pass
  predicts 31, stored layers 76. The rest wait; nothing is evicted.
- **Prefix reuse.** With saved conversations at 0.75 and 1.5 times the cache size, a second turn finds 0% of its
  prompt in the cache. Per pass predicts 0%, stored layers 98%. Three runs each gave the same result.
- **Replay.** On nine held-out loads, aisim's mean absolute error in total time is 0.6% per pass and 5.5% with stored
  layers. The step-time model is the same in both. For time per output token it is 1.1% and 22.4%.
- **Time of a pass.** At three passes a full prefill step takes 2.10 to 2.24 times as long as at one pass. Counting
  layer runs gives 2.0, stored layers 1.0. Decode steps take 1.76 to 2.28 times as long. When the three passes share one
  cache, the block shrinks to 1 MiB and step times stay within 3%.
- **Noise.** Ten repeats on one machine keep step medians within 0.6%. Total time stays within 0.35% on a load that fills
  the cache, and within 6.9% on a short load, because of one 1.2-second pause that was kept. Machine-to-machine noise has
  not been measured yet.

All numbers are in [tables.md](tables.md), and the settings are in the [run record](provenance.md).

## How to read the replay result

The step-time model was trained on 3-pass steps, so it already contains the cost of the loop. The two replays
differ only in the cache groups of `engine/per-pass.yaml` and `engine/stored-layers.yaml`. aisim at `0cb4ba84`
refused to replay this architecture, so the stored-layer replay shows what its cache count would have cost, not
what it printed. The result measures the cost of the cache mistake alone.

The held-out loads with more than 31 clients at 32,000 tokens run the same steps as two loads in the training set,
so their step times are easy to predict. They test the count of running requests, not the step-time model.

## Limits

- One model, one engine version, one GPU type.
- aisim has no rule for grouped prefix caching in vLLM 0.36.0, so replay ran with prefix caching off. Prefix reuse was
  compared with vLLM's own scheduler code run on a CPU instead. It is in the tables.
- The profile uses the engine's 16-token convolution blocks. Without a runtime probe, intake assumes 4-token blocks.
  Replayed that way, 32 requests of 32,000 tokens fit instead of 31.
- Speculative decoding was measured but not replayed.
