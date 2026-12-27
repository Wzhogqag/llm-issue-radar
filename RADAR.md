# LLM Serving Issue Radar

_Last run: 2026-12-27T13:22+00:00_

**6 issues** — sgl-project/sglang: 1, vllm-project/vllm: 5 — 🆕 **6 new** since last run

## Contents

- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 3
- [Attention Backend](#attention-backend) — 1
- [Quantization](#quantization) — 1
- [Build / Install / Platform](#build--install--platform) — 1

## KV Cache / Connector / PD Disagg

### vllm-project/vllm

- [Bugfix] 🆕 [#78235](https://github.com/vllm-project/vllm/issues/78235) [Bugfix][KV Cache][Prefix Caching] Unify prefix-cache non-reusable state boundary across KV load / reset / transfer paths
- [Feature] 🆕 [#78186](https://github.com/vllm-project/vllm/issues/78186) [Feature]: Per-Request Checkpoint, Restore, and Live Migration Support for vLLM
- [other] 🆕 [#78237](https://github.com/vllm-project/vllm/issues/78237) [Benchmark][KV Events] Add benchmark for KV cache events runtime overhead

## Attention Backend

### sgl-project/sglang

- [Bug] 🆕 [#62106](https://github.com/sgl-project/sglang/issues/62106) [Bug] Non-causal sliding-window attention is ignored in TorchNativeAttnBackend

## Quantization

### vllm-project/vllm

- [Bug] 🆕 [#78168](https://github.com/vllm-project/vllm/issues/78168) [Bug]: bitsandbytes pre-quantized MoE with FP4 quant_state is silently dequantized with NF4 (fused QuantState hardcodes quant_type="nf4")

## Build / Install / Platform

### vllm-project/vllm

- [Bug] 🆕 [#78266](https://github.com/vllm-project/vllm/issues/78266) [Bug]: GLM-5.3-Flash on gfx942: the KDA prefill output depends on a Triton autotune pick (num_warps 8 vs 1/2/4), so two engines of one process are not always bit-identical in vLLM's own layers
