# LLM Serving Issue Radar

_Last run: 2026-12-07T13:24+00:00_

**15 issues** — sgl-project/sglang: 6, vllm-project/vllm: 9 — 🆕 **15 new** since last run

## Contents

- [Scheduler / Batching](#scheduler--batching) — 1
- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 2
- [Attention Backend](#attention-backend) — 2
- [Quantization](#quantization) — 3
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 3
- [New Model Integration](#new-model-integration) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 2
- [Uncategorized](#uncategorized) — 1

## Scheduler / Batching

### sgl-project/sglang

- [RFC] 🆕 [#55997](https://github.com/sgl-project/sglang/issues/55997) [RFC] Expert-Aware Decode Batching for Paged Experts

## KV Cache / Connector / PD Disagg

### sgl-project/sglang

- [Feature] 🆕 [#55922](https://github.com/sgl-project/sglang/issues/55922) [Feature] [RFC] Add an optional MFlashKV backend to the SGLang Unified Cache Linker

### vllm-project/vllm

- [RFC] 🆕 [#72414](https://github.com/vllm-project/vllm/issues/72414) [RFC]: NixlConnector — bound prefiller KV pinning so one backed-up decoder cannot stall a shared prefiller

## Attention Backend

### sgl-project/sglang

- [RFC] 🆕 [#55951](https://github.com/sgl-project/sglang/issues/55951) [RFC] Resident Block-Sparse Split-KV Attention for Hopper dLLM Block Extend

### vllm-project/vllm

- [RFC] 🆕 [#72415](https://github.com/vllm-project/vllm/issues/72415) [RFC] Resident Paged Block-Sparse FA4 Dispatch for DiffusionGemma on Hopper

## Quantization

### sgl-project/sglang

- [no-prefix] 🆕 ⚠no-prefix [#55996](https://github.com/sgl-project/sglang/issues/55996) NPU Model Coverage & Automated Validation

### vllm-project/vllm

- [Bug] 🆕 [#72477](https://github.com/vllm-project/vllm/issues/72477) [Bug]: _quantize_pad_fp8_kernel overflows int32 token-stride offsets (s * stride_xs and s * stride_ys)
- [Bug] 🆕 [#72398](https://github.com/vllm-project/vllm/issues/72398) [Bug][Batch Invariance] Muse Spark Open is not batch-invariant under VLLM_BATCH_INVARIANT=1

## Distributed / TP / PP / EP

### vllm-project/vllm

- [RFC] 🆕 [#72416](https://github.com/vllm-project/vllm/issues/72416) [RFC]: Inference re-transmit for sharded weight transfer: a worker pulls from a worker
- [RFC] 🆕 [#72471](https://github.com/vllm-project/vllm/issues/72471) [RFC]: Direct GPU-to-GPU writes for Radeon RDNA4
- [other] 🆕 ⚠maintainer-authored [#72417](https://github.com/vllm-project/vllm/issues/72417) [Chore]: Burn down the ty baseline

## New Model Integration

### sgl-project/sglang

- [Feature] 🆕 [#55925](https://github.com/sgl-project/sglang/issues/55925) [Feature] Evaluate MFlashKV integration for SSD-backed KV caching

## Sampling / Speculative Decoding

### vllm-project/vllm

- [Bug] 🆕 [#72390](https://github.com/vllm-project/vllm/issues/72390) [Bug]: Startup hangs in FlashInfer attention warmup with TP>1 + PP>1 + speculative decoding
- [RFC] 🆕 [#72387](https://github.com/vllm-project/vllm/issues/72387) [RFC]: Support `thinking_temperature` for separate thinking and answer sampling

## Uncategorized

### sgl-project/sglang

- [Feature] 🆕 [#55958](https://github.com/sgl-project/sglang/issues/55958) [Feature] Keenable as an opt-in SGLANG_WEB_SEARCH_PROVIDER for built-in web search
