# LLM Serving Issue Radar

_Last run: 2026-12-04T13:23+00:00_

**9 issues** — sgl-project/sglang: 5, vllm-project/vllm: 4 — 🆕 **9 new** since last run

## Contents

- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 1
- [Attention Backend](#attention-backend) — 2
- [Quantization](#quantization) — 2
- [New Model Integration](#new-model-integration) — 1
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 1
- [Build / Install / Platform](#build--install--platform) — 2

## KV Cache / Connector / PD Disagg

### sgl-project/sglang

- [other] 🆕 ⚠maintainer-authored [#55312](https://github.com/sgl-project/sglang/issues/55312) [Roadmap] HiCache: Mooncake placement affinity keeps L3 prefixes readable after losing a segment

## Attention Backend

### vllm-project/vllm

- [Bug] 🆕 [#71782](https://github.com/vllm-project/vllm/issues/71782) [Bug]: FLEX_ATTENTION multiplies the unwritten tail of each request's last KV block by 0, so NaN there reaches the output
- [Bug] 🆕 [#71781](https://github.com/vllm-project/vllm/issues/71781) [Bug]: TRITON_ATTN with per-token-head KV quant and a sliding window multiplies the null block's V scale into the output

## Quantization

### sgl-project/sglang

- [other] 🆕 [#55298](https://github.com/sgl-project/sglang/issues/55298) [NPU] [Roadmap] Qwen4-35B-A3B Day-0 Support & Optimization on Ascend 950 (arch35)

### vllm-project/vllm

- [RFC] 🆕 [#71829](https://github.com/vllm-project/vllm/issues/71829) [RFC]: Miss-only KV refill and two-layer prefetch for dense decode

## New Model Integration

### sgl-project/sglang

- [Feature] 🆕 [#55253](https://github.com/sgl-project/sglang/issues/55253) [Feature] Add native MLX support for /update_weights_from_disk

## Serving / OpenAI API / Streaming

### sgl-project/sglang

- [Bug] 🆕 [#55291](https://github.com/sgl-project/sglang/issues/55291) [Bug] Anthropic Messages streaming omits `delta.stop_sequence` when generation reaches `max_tokens`

## Build / Install / Platform

### sgl-project/sglang

- [other] 🆕 ⚠maintainer-authored [#55337](https://github.com/sgl-project/sglang/issues/55337) [Roadmap] Live code update: swap edits into a running engine

### vllm-project/vllm

- [Bug] 🆕 [#71863](https://github.com/vllm-project/vllm/issues/71863) [Bug]: DP+EP decode instance hangs while every DP rank runs dummy batches (ROCm, MI355X, P/D disaggregation)
