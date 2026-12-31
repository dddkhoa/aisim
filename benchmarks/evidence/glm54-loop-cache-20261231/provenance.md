<!--
SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
SPDX-License-Identifier: Apache-2.0
-->

# Run record for the GLM-5.4 loop measurements

This page records what the
[benchmark guidelines](../../../docs/perf-model/collector/README.md#benchmark-guidelines)
ask to be kept with a measurement. The results are in the [README](README.md). Each value is marked **measured**,
**declared** (a requested setting) or **derived**.

| Topic | Value | Kind |
| --- | --- | --- |
| Model | A cut-down `zai-org/GLM-5.4` text decoder: `receipts/small_model_config.json`. Hidden size, attention and cache sizes are the real ones. Layers are 11 instead of 78, experts 64 instead of 256. Weights are random (`--load-format dummy`), so the output text is meaningless. | declared |
| Engine | vLLM nightly `c314ea5e6cf09bdc389a86412c08f918126a1fa3` (reports 0.36.0rc1.dev1215), torch 2.14.0+cu132, transformers 5.27.1, image `vllm/vllm-openai:nightly-c314ea5e6cf09bdc389a86412c08f918126a1fa3` | measured; the image is declared |
| Command | `vllm serve <model> --max-model-len 262144 --enable-logging-iteration-details --enable-prompt-tokens-details --kv-cache-metrics --kv-cache-metrics-sample 0.05 --load-format dummy --kv-cache-memory-bytes 8589934592 --max-num-batched-tokens 8192 --max-num-seqs 1024`. Window off adds `--additional-config '{"loop_kv_cache_swa": false}'`. | declared |
| Hardware | One rented virtual machine with one H100 80 GB, driver 620.70.10, 8 AMD CPUs (family 25, model 1) and 64 GiB of memory | measured |
| Capacity reported | 605,670 tokens with the window on, 478,784 with it off | measured |
| Workload | `burst-32k`: 40 requests of 32,000 tokens at once. `burst-1k`: 700 of 1,000 tokens at once. 256 output tokens each. Prompts are random token ids. The other loads of `receipts/load_points.json` trained the step-time model. | declared |
| Seed | 20261231 for the prompt tokens | declared |
| Requests running and evictions | From vLLM's own record of every scheduler step | measured |
| Errors | 0 failed requests of 4,068 in 84 runs, all server settings together | measured |
| Learned model | aisim's FPM trainer on 27 runs of the server with the window on (18,254 steps), including the two bursts | derived |
| Replay | `aisim predict --stack engine`, offline, prefix caching off, with the profiles in `engine/`. The version label is `0.36.0`. The pool size is the one the server was given. | declared |
| Raw data | Step records, request records and server logs are not in this folder. `receipts/runs.sha256` lists the hash of every raw file. | measured |

## The full model

| Topic | Value | Kind |
| --- | --- | --- |
| Model | `zai-org/GLM-5.4` at `cd20088dd857fdd2f08cf7a040e7d82a1133e32c`, 284 files checked by hash. Servers with three cycles or no layers after the loop change only the config; with the released weights, the third cycle uses a copy of the second one's gate. | measured |
| Engine | The same vLLM commit from its CI image, `public.ecr.aws/q9t5s3a7/vllm-ci-postmerge-repo@sha256:0799121852cf30cc07b17df6bcb0b0811b933df2ffb5e95934f86e9260853706` | declared |
| Command | InferenceX's settings for this hardware without speculative decoding: `--tensor-parallel-size 8 --language-model-only --attention-backend FLASHINFER_MLA_SPARSE --kv-cache-dtype fp8 --attention-config '{"indexer_kv_dtype":"fp8"}' --kernel-config '{"sparse_indexer_topk_backend":"flashinfer_gvr2"}' --gpu-memory-utilization 0.92 --enable-prefix-caching --max-num-batched-tokens 16384 --long-prefill-token-threshold 8192 --max-num-seqs 3000 --max-model-len 262144`, with ten recorded graph sizes from 1 to 512 | declared |
| Hardware | One rented machine with 8 x B300 | measured |
| Errors | 0 failed or cut-off requests of 4,736 in 99 runs on seven servers. All 110 requests of the window-off server were cut off by its crash (`Triton Error [CUDA]: unspecified launch failure`). | measured |
| Learned model | aisim's FPM trainer on 24,818 steps from 17 runs of the two-cycle server, without the held-out loads | derived |
| Replay | As above, with `engine/full-model.yaml`. Its weight labels say `bfloat16`; the released weights are FP8. | declared |
