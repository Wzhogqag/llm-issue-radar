# LLM Serving Issue Radar

_Last run: 2026-12-03T13:29+00:00_

**11 issues** — sgl-project/sglang: 1, vllm-project/vllm: 10 — 🆕 **11 new** since last run

## Contents

- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 2
- [Quantization](#quantization) — 2
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 2
- [New Model Integration](#new-model-integration) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 2
- [Build / Install / Platform](#build--install--platform) — 1
- [Uncategorized](#uncategorized) — 1

## KV Cache / Connector / PD Disagg

### vllm-project/vllm

- [Feature] 🆕 [#71590](https://github.com/vllm-project/vllm/issues/71590) [Feature]: Option to release the model weights in checkpoint prepare
- [RFC] 🆕 [#71516](https://github.com/vllm-project/vllm/issues/71516) [RFC]: Should hybrid KV cache groups share capacity at different physical page sizes?

## Quantization

### vllm-project/vllm

- [RFC] 🆕 [#71537](https://github.com/vllm-project/vllm/issues/71537) [RFC]: Align vision MLP dimensions for faster BF16 inference
- [RFC] 🆕 [#71531](https://github.com/vllm-project/vllm/issues/71531) [RFC]: GQA-aware per-channel int4 KV-cache decode kernel to close the int4-vs-bf16 decode gap (measured 3.3-3.7x on MI300X)

## Distributed / TP / PP / EP

### vllm-project/vllm

- [Feature] 🆕 [#71509](https://github.com/vllm-project/vllm/issues/71509) [Feature]: [RFC]: UMBP framework observability roadmap
- [other] 🆕 [#71600](https://github.com/vllm-project/vllm/issues/71600) [Security] Request remediation and release timeline for 26 Snyk findings in vLLM 0.34.0

## New Model Integration

### vllm-project/vllm

- [Feature] 🆕 [#71500](https://github.com/vllm-project/vllm/issues/71500) [Feature]: Add support for Tencent OmniEVIE-4B multimodal multi-vector embedding model

## Sampling / Speculative Decoding

### vllm-project/vllm

- [Bug] 🆕 [#71499](https://github.com/vllm-project/vllm/issues/71499) [Bug]:  Greedy output diverges when a batch mixes `repetition_penalty` and `n>1` and a later request joins
- [Feature] 🆕 [#71515](https://github.com/vllm-project/vllm/issues/71515) [Feature]: Warn when an EAGLE-3 draft vocabulary cannot draft the served language

## Build / Install / Platform

### vllm-project/vllm

- [Performance] 🆕 [#71503](https://github.com/vllm-project/vllm/issues/71503) [Performance][ROCm] CDNA ranks ROCM_ATTN first for models with sliding-window layers, where it runs the Triton paged-attention fallback (~10x slower than ROCM_AITER_UNIFIED_ATTN on MI355X at 100k context)

## Uncategorized

### sgl-project/sglang

- [RFC] 🆕 [#55055](https://github.com/sgl-project/sglang/issues/55055) [RFC] Share the API server and make routing policies optional
