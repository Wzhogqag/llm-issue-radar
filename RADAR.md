# LLM Serving Issue Radar

_Last run: 2026-12-31T13:23+00:00_

**6 issues** — sgl-project/sglang: 2, vllm-project/vllm: 4 — 🆕 **6 new** since last run

## Contents

- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 1
- [Quantization](#quantization) — 2
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 1
- [New Model Integration](#new-model-integration) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 1

## KV Cache / Connector / PD Disagg

### vllm-project/vllm

- [Feature] 🆕 [#79331](https://github.com/vllm-project/vllm/issues/79331) [Feature]: Support circular buffer state at the Mooncake Store + P/D range-load endpoint

## Quantization

### sgl-project/sglang

- [other] 🆕 [#63550](https://github.com/sgl-project/sglang/issues/63550) [NPU] [Roadmap] MiniMax-M3 Support & Optimization on Ascend A5 (arch35)

### vllm-project/vllm

- [Bug] 🆕 [#79367](https://github.com/vllm-project/vllm/issues/79367) [Bug]: GLM-5.4 MTP drops the MXFP8 quantization_config from --hf-overrides and fails draft validation

## Distributed / TP / PP / EP

### vllm-project/vllm

- [Feature] 🆕 [#79287](https://github.com/vllm-project/vllm/issues/79287) [Feature]: Enforce reload completeness in layerwise mode and add abort/boundary lifecycle hooks for weight updates

## New Model Integration

### vllm-project/vllm

- [Perf] 🆕 [#79385](https://github.com/vllm-project/vllm/issues/79385) [Perf][Core] Support late non-output-rank reply fan-in in MultiprocExecutor.collective_rpc

## Sampling / Speculative Decoding

### sgl-project/sglang

- [RFC] 🆕 [#63569](https://github.com/sgl-project/sglang/issues/63569) [RFC] Coordinated Multi-GPU DP-Attention Prefill and Speculative Decoding for DFLASH
