<!--
SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
SPDX-License-Identifier: Apache-2.0
-->

# Run record for the Inkling-2-Mini loop measurements

This page records what the
[benchmark guidelines](../../../docs/perf-model/collector/README.md#benchmark-guidelines)
ask to be kept with a measurement. The results are in the [README](README.md). Each value is marked **measured**,
**declared** (a requested setting) or **derived**.

| Topic | Value | Kind |
| --- | --- | --- |
| Model | `thinkingmachines/Inkling-2-Mini` at `5703cc202c340ac1bfcaa761345d5fd4cfc1d21c`. Experts of layers 0 to 19 are NVFP4 and of layers 20 to 23 MXFP8, by its `hf_quant_config.json`. | declared |
| Engine | vLLM 0.36.0 (`770a0d5eab903ce8c34f7fd24334cb190dabae94`), torch 2.14.0+cu132, image `docker.io/vllm/vllm-openai:v0.36.0` | measured; the image is declared |
| Command | `vllm serve <model> --max-model-len 262144 --enable-logging-iteration-details --enable-prompt-tokens-details --kv-cache-metrics --kv-cache-metrics-sample 0.05`. Everything else is the default. With the drafter: `--speculative-config '{"method":"dspark","num_speculative_tokens":7,"draft_sample_method":"probabilistic"}'`. | declared |
| Resolved settings | bfloat16 KV cache in the LBNHC layout, 64-token KV blocks, 16-token convolution blocks, 8,192 batched tokens, 1,024 sequences, CUDA graphs up to 512 tokens, prefix caching on, one GPU without any parallelism | measured |
| Hardware | Two rented virtual machines, each with one H100 SXM 80 GB, driver 620.70.10, 8 CPUs and 64 GiB of memory. Machine 1 (`vm1`) has an AMD CPU (family 25, model 1), machine 2 (`vm2`) an Intel CPU (family 6, model 143). Every load point ran on machine 1. Machine 2 ran the independent repeat, five noise repeats and a check of single requests. | measured |
| Cache pool | 26,384 blocks in 51.53 GiB; 19,320 in 42.45 GiB with the drafter; 53,656 in 52.4 GiB at one pass; 35,344 in 51.77 GiB at two; 52,000 in 50.78 GiB when three passes share one cache | measured |
| Workload | Synthetic lengths: 34 load points, 1,000 to 250,000 prompt tokens, exact output lengths (`ignore_eos`). Prompts are consecutive slices of English Wikipedia text (`Salesforce/wikitext` at `b08601e04326c79dfdd32d625aee71d232d685c3`). No two prompts of a run overlap. | declared |
| Arrival | Closed loop: C clients, each sending its next request when the last one has finished. Bursts send everything at once. | declared |
| Seed | The 12 held-out points were drawn with seed 20261231 before any server started. The trainer's seed is 42. | declared |
| Cache at the start | The prefix cache is reset before every run. No other request runs. | measured (the reset reports success) |
| Warmup | The engine's own warm-up and graph capture finish before the first request. No request or step was discarded after that. One step of 1,192 ms in the first repeat of the 8K x 16 point is kept. | measured |
| Timed region | A step is vLLM's `elapsed_ms` for one scheduler iteration, from its own iteration record. Request times are the client's: send to first streamed token and to last token. | measured |
| Not timed | Model load, engine warm-up, tokenization (prompts are token ids) | declared |
| Errors | 0 failed requests of 5,938 on machine 1 and 0 of 1,177 on machine 2 | measured |
| Step records | Converted from vLLM's iteration records to FPM version 1 fields. They are not native Dynamo captures. Counts, tokens and time are copied; nothing is estimated. | derived |
| Learned model | `python -m aisim_core.sdk.fpm_learned train --worker-type aggregated --features fpm5 --join-ranks none --holdout-frac 0 --seed 42`, on every step of the 25 runs whose point is not held out (22,890 steps) | derived |
| Replay | `aisim predict --stack engine`, offline, prefix caching off, with the profile in `engine/`. The pool size is the one the server reported. | declared |
| Pass counts | The same weights with `loop_config.is_varloop: true` and `loop_num_passes` 1, 2 or 3. Output text is meaningless below three passes; only time and cache are used. | declared |
| GPU time | Machine 1 ran for 1.79 hours: 4 minutes of setup, 12 minutes of server starts, 86 minutes of load, and the rest between runs. 120 runs with 5,938 requests. No attempt failed or was repeated because of a failure. Machine 2 ran for 0.84 hours: 65 runs with 1,177 requests. One server start of the independent repeat failed because the previous server was still running. It was repeated, and its log is kept | measured |
| Raw data | Step records, request records and server logs are not in this folder. `receipts/runs.sha256` lists the hash of every raw file. | measured |
