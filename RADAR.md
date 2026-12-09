# LLM Serving Issue Radar

_Last run: 2026-12-09T13:27+00:00_

**16 issues** — sgl-project/sglang: 5, vllm-project/vllm: 11 — 🆕 **16 new** since last run

## Contents

- [Scheduler / Batching](#scheduler--batching) — 1
- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 1
- [Attention Backend](#attention-backend) — 1
- [Quantization](#quantization) — 7
- [New Model Integration](#new-model-integration) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 1
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 1
- [Build / Install / Platform](#build--install--platform) — 3

## Scheduler / Batching

### vllm-project/vllm

- [Performance] 🆕 [#73049](https://github.com/vllm-project/vllm/issues/73049) [Performance]:  Disaggregated P/D KV handoff stalls for an extra prefill step under PP >= 2 or --async-scheduling

## KV Cache / Connector / PD Disagg

### vllm-project/vllm

- [Bug] 🆕 [#73014](https://github.com/vllm-project/vllm/issues/73014) [Bug][KV Offload][P2P] Reused primary-tier chunks are credited as loaded from a peer's self-reported success, without being scrubbed

## Attention Backend

### vllm-project/vllm

- [Bug] 🆕 [#73007](https://github.com/vllm-project/vllm/issues/73007) [Bug]: DeepSeek-V4 P/D: decoder re-pulls the full prompt KV over NIXL on every turn

## Quantization

### sgl-project/sglang

- [other] 🆕 [#56702](https://github.com/sgl-project/sglang/issues/56702) [Discussion] marlin (dense GEMM): same unsynchronized stage refill as the MoE kernel

### vllm-project/vllm

- [Bug] 🆕 [#73093](https://github.com/vllm-project/vllm/issues/73093) [Bug]: Inkling 2 fails on Rubin (SM107) since FlashInfer 0.7.6: SM107 NVFP4/MXFP8 expert GEMMs missing from flashinfer-cubin
- [Bug] 🆕 [#73091](https://github.com/vllm-project/vllm/issues/73091) [Bug]: enable_weights_track exempts every linear-layer parameter on unquantized models
- [Bug] 🆕 [#73074](https://github.com/vllm-project/vllm/issues/73074) [Bug]: Triton MXFP4 quantizer wipes normal BF16 [2^-126, 2^-125] to zero via .ftz and drops NaN without emitting E8M0 0xFF
- [Performance] 🆕 [#73020](https://github.com/vllm-project/vllm/issues/73020) [Performance]: Asymmetric FP8 MoE block-scale refinement ([w13_block_n, 128] / [128, w2_block_k]) for non-128-aligned TP shards
- [Bug] 🆕 [#72984](https://github.com/vllm-project/vllm/issues/72984) [Bug]: `_get_lora_b_ptr` omits `offset_start` from `_LORA_B_PTR_DICT` cache key, and `_lora_expand_fp8` hardcodes `CAST_TYPE = False` on FP32 shrink inputs
- [no-prefix] 🆕 ⚠no-prefix [#73088](https://github.com/vllm-project/vllm/issues/73088) RFC: quantized paged KV backend (INT4/INT2, prefix-sharing) — measured 4× KV capacity + 1.78× decode speedup on T4 (HL-HexCore)

## New Model Integration

### sgl-project/sglang

- [Feature] 🆕 [#56708](https://github.com/sgl-project/sglang/issues/56708) [Feature] Support black-forest-labs/flung-8b (language flow model)

## Sampling / Speculative Decoding

### vllm-project/vllm

- [Bug] 🆕 [#72991](https://github.com/vllm-project/vllm/issues/72991) [Bug]: `enable_adaptive_verification` corrupts output tokens (duplicated/dropped/stray tokens) with MTP and DFlash on v0.34.0; ~2 pt accuracy loss on GLM-5.3

## Serving / OpenAI API / Streaming

### sgl-project/sglang

- [Bug] 🆕 [#56703](https://github.com/sgl-project/sglang/issues/56703) [Bug][NPU] DSV4 on Ascend A2: deterministic 507018 (0x2a, EL0004) during steady-state decode — config variables ruled out

## Build / Install / Platform

### sgl-project/sglang

- [Bug] 🆕 [#56700](https://github.com/sgl-project/sglang/issues/56700) [Bug] nightly-cu134 does not get published for 6 days, as ARM build job fails
- [Bug] 🆕 [#56697](https://github.com/sgl-project/sglang/issues/56697) [Bug]: dllm_kv_pack.pack_prefix_current crashes with CUDA invalid argument when gridY >= 65536 (64K+ context)

### vllm-project/vllm

- [Bug] 🆕 [#72983](https://github.com/vllm-project/vllm/issues/72983) [Bug]: `BaseLinearLayerWithLoRA._apply_async_impl` allocates `(S, output_size)` instead of `(B * S, output_size)` for 3D inputs, causing out-of-bounds GPU writes in `_lora_expand_kernel`
