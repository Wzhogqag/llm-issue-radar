# LLM Serving Issue Radar

_Last run: 2027-01-02T13:22+00:00_

**27 issues** — sgl-project/sglang: 24, vllm-project/vllm: 3 — 🆕 **27 new** since last run

## Contents

- [Scheduler / Batching](#scheduler--batching) — 3
- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 1
- [Attention Backend](#attention-backend) — 3
- [Quantization](#quantization) — 5
- [New Model Integration](#new-model-integration) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 3
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 2
- [Build / Install / Platform](#build--install--platform) — 5
- [Uncategorized](#uncategorized) — 4

## Scheduler / Batching

### sgl-project/sglang

- [Bug] 🆕 [#64111](https://github.com/sgl-project/sglang/issues/64111) [Bug] HiCacheL3Cleaner.start() never clears _stop event, so restarting the cleaner immediately exits and silently disables L3 eviction
- [Bug] 🆕 [#64109](https://github.com/sgl-project/sglang/issues/64109) [Bug] SchedulerLogprobResultProcessor._process_input_token_logprobs clips the highest valid token ID to 0 due to off-by-one bound
- [Bug] 🆕 [#64108](https://github.com/sgl-project/sglang/issues/64108) [Bug] SchedulerCheckpointManager.run_pp_step unconditionally reports success=True even when PP restore fails

## KV Cache / Connector / PD Disagg

### sgl-project/sglang

- [Feature] 🆕 [#64071](https://github.com/sgl-project/sglang/issues/64071) [Feature] Avoid duplicating vision weights on pipeline stages that only receive hidden states

## Attention Backend

### sgl-project/sglang

- [Bug] 🆕 [#64160](https://github.com/sgl-project/sglang/issues/64160) [Bug] sgl_kernel.dsv4_fused_k_norm_rope_flashmla does not bound-check out_loc: out-of-bounds write past the KV cache pool
- [Bug] 🆕 [#64143](https://github.com/sgl-project/sglang/issues/64143) [Bug] silu_and_mul_masked_post_quant truncates active rows at num_tokens * topk and crashes on empty slabs
- [Bug] 🆕 [#64135](https://github.com/sgl-project/sglang/issues/64135) [Bug] CLI: sglang serve suggests a short name that sglang list cannot find

## Quantization

### sgl-project/sglang

- [Bug] 🆕 [#64159](https://github.com/sgl-project/sglang/issues/64159) [Bug] sgl_kernel.ggml_moe_a8 crashes with "CUDA error: misaligned address" on out-of-range expert_ids (no bound check)
- [Bug] 🆕 [#64156](https://github.com/sgl-project/sglang/issues/64156) [Bug] sgl_kernel.ggml_dequantize: invalid quant_type segfaults the host, and declared M/N sizes are unchecked (out-of-bounds reads, shape taken from declaration)
- [Bug] 🆕 [#64144](https://github.com/sgl-project/sglang/issues/64144) [Bug] flashinfer_gemm_w8a8_block_fp8_linear_with_fallback crashes on unaligned N (e.g. N=2112/576) and misroutes non-[128, 128] blocks, fp32, and M=0
- [other] 🆕 ⚠maintainer-authored [#64082](https://github.com/sgl-project/sglang/issues/64082) [Tracking] GLM-5.4 performance and bugs on NVIDIA Blackwell

### vllm-project/vllm

- [Bug] 🆕 [#79697](https://github.com/vllm-project/vllm/issues/79697) [Bug]: MiMo-V2.5 rejects every audio request when images and videos are turned off

## New Model Integration

### sgl-project/sglang

- [Bug] 🆕 [#64171](https://github.com/sgl-project/sglang/issues/64171) [Bug] Development Roadmap (2026 Q4) on current main

## Sampling / Speculative Decoding

### sgl-project/sglang

- [Bug] 🆕 [#64130](https://github.com/sgl-project/sglang/issues/64130) [Bug] sgl-router cache_aware: engines added later get no requests if all requests share a prompt start of 1024 tokens or more
- [Bug] 🆕 [#64121](https://github.com/sgl-project/sglang/issues/64121) [Bug] `--grammar-backend llguidance`: after one request hits a lexer limit, later requests with the same schema or regex return empty text with HTTP 200 and `finish_reason: "stop"`
- [Bug] 🆕 [#64078](https://github.com/sgl-project/sglang/issues/64078) [Bug] With the overlap scheduler off, a prefill batch evicts the LoRA adapter of running requests, and the next decode loads it again

## Serving / OpenAI API / Streaming

### sgl-project/sglang

- [Perf] 🆕 ⚠maintainer-authored [#64165](https://github.com/sgl-project/sglang/issues/64165) [Perf][Diffusion] Per-reference ViT feature cache and CFG preprocessing reuse for Qwen-Image-Edit

### vllm-project/vllm

- [Bug] 🆕 [#79627](https://github.com/vllm-project/vllm/issues/79627) [Bug]: `/v1/audio/transcriptions` returns HTTP 500 instead of 503 for requests that a server shutdown ends

## Build / Install / Platform

### sgl-project/sglang

- [Bug] 🆕 [#64154](https://github.com/sgl-project/sglang/issues/64154) [Bug] sgl_kernel.silu_and_mul(out=strided view) writes past the view: kernel assumes contiguous out (write displacement into adjacent memory)
- [Bug] 🆕 [#64153](https://github.com/sgl-project/sglang/issues/64153) [Bug] sgl_kernel.dsv4_fused_q_norm_rope output is bitwise-identical for any positions value (position ignored — wrong RoPE angles on DeepSeek-V4 Q path)
- [Bug] 🆕 [#64152](https://github.com/sgl-project/sglang/issues/64152) [Bug] sgl_kernel.shuffle_rows silently writes zero rows for out-of-range dst2src_map entries (no bound check)
- [Bug] 🆕 [#64149](https://github.com/sgl-project/sglang/issues/64149) [Bug] sgl_kernel.ggml_mul_mat_a8 / ggml_mul_mat_vec_a8 silently return zeros / read out of bounds on invalid K, row, or quant_type

### vllm-project/vllm

- [no-prefix] 🆕 ⚠no-prefix [#79721](https://github.com/vllm-project/vllm/issues/79721) refactor(bench): redact sensitive CLI args in all PyTorch benchmark exports

## Uncategorized

### sgl-project/sglang

- [Bug] 🆕 [#64158](https://github.com/sgl-project/sglang/issues/64158) [Bug] sgl_kernel.apply_token_bitmask_inplace_cuda: negative batch indices trigger a raw CUDA illegal-memory-access; positive out-of-range indices are silently accepted
- [Bug] 🆕 [#64157](https://github.com/sgl-project/sglang/issues/64157) [Bug] sgl_kernel.causal_conv1d_fwd does not validate pad_slot_id: invalid id writes into a live conv-state row
- [Bug] 🆕 [#64151](https://github.com/sgl-project/sglang/issues/64151) [Bug] sgl_kernel.fused_qk_norm_rope crashes the host with SIGFPE on the CUDA build (only reached on HIP via sglang, but the exported op is callable by anyone)
- [Bug] 🆕 [#64110](https://github.com/sgl-project/sglang/issues/64110) [Bug] mini_3fs_metadata_server raises HTTP 500 KeyError when all pages are in-flight and leaks pages on concurrent confirm_write
