# LLM Serving Issue Radar

_Last run: 2026-12-23T13:23+00:00_

**10 issues** — sgl-project/sglang: 4, vllm-project/vllm: 6 — 🆕 **10 new** since last run

## Contents

- [Scheduler / Batching](#scheduler--batching) — 1
- [Attention Backend](#attention-backend) — 2
- [Quantization](#quantization) — 4
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 1
- [Build / Install / Platform](#build--install--platform) — 1
- [Uncategorized](#uncategorized) — 1

## Scheduler / Batching

### vllm-project/vllm

- [RFC] 🆕 [#77119](https://github.com/vllm-project/vllm/issues/77119) [RFC]: CUDA graph lifecycle in Model Runner V2

## Attention Backend

### vllm-project/vllm

- [Bug] 🆕 [#77132](https://github.com/vllm-project/vllm/issues/77132) [Bug]: GLM-5.3 (deepseek_v32 module) with PCP=2: first (cold) launch with FlashInfer autotune produces garbage output
- [Feature] 🆕 [#77170](https://github.com/vllm-project/vllm/issues/77170) [Feature]: GDN-2 (Gated DeltaNet-2) linear-attention layer

## Quantization

### sgl-project/sglang

- [RFC] 🆕 [#60835](https://github.com/sgl-project/sglang/issues/60835) [RFC] [Simulator] Preserve native SGLang CLI execution intent for CPU simulation and predictor consumption
- [no-prefix] 🆕 ⚠no-prefix [#60934](https://github.com/sgl-project/sglang/issues/60934) Qwen4 BF16 TP8 + DFlash2 hangs in GDN/FLA extend on Hygon BW (DTK 26.04.1, sglang 0.5.23+hcu.dtk26041)

### vllm-project/vllm

- [Bug] 🆕 [#77140](https://github.com/vllm-project/vllm/issues/77140) [Bug]: DeepSeek-V4.1-Flash on 8x RTX 6000D (SM120): silent engine hang — all GPUs spinning at 100% util / ~97W, no Xid; persists across v0.34 -> v0.35 and FlashInfer 0.7.3 -> 0.7.6
- [other] 🆕 [#77141](https://github.com/vllm-project/vllm/issues/77141) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM)

## Serving / OpenAI API / Streaming

### vllm-project/vllm

- [Feature] 🆕 [#77135](https://github.com/vllm-project/vllm/issues/77135) [Feature][Parser]: Opt-in strict token-ID mode for Qwen3Parser (removing bare <function= fallback in CONTENT, matching Qwen4Parser)

## Build / Install / Platform

### sgl-project/sglang

- [Bug] 🆕 [#60935](https://github.com/sgl-project/sglang/issues/60935) [Bug] HiCache HF3FS: a read can return another key's page as a hit if the page is evicted and reused before the read

## Uncategorized

### sgl-project/sglang

- [no-prefix] 🆕 ⚠no-prefix [#60941](https://github.com/sgl-project/sglang/issues/60941) Cannot join SGL slack Channel
