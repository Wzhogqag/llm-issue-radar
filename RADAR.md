# LLM Serving Issue Radar

_Last run: 2026-12-06T13:22+00:00_

**13 issues** — sgl-project/sglang: 5, vllm-project/vllm: 8 — 🆕 **13 new** since last run

## Contents

- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 1
- [Quantization](#quantization) — 4
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 3
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 2
- [Build / Install / Platform](#build--install--platform) — 3

## KV Cache / Connector / PD Disagg

### vllm-project/vllm

- [RFC] 🆕 [#72123](https://github.com/vllm-project/vllm/issues/72123) [RFC]: A spill guard on `BlockPool`, and a value-ranked host KV tier for hybrid models

## Quantization

### sgl-project/sglang

- [Bug] 🆕 [#55739](https://github.com/sgl-project/sglang/issues/55739) [Bug] Qwen4 (`qwen4` branch): `--kv-cache-dtype nvfp4` crashes at startup with `KeyError: 'float4_e2m1fn_x2'` instead of an argument error
- [Bug] 🆕 [#55722](https://github.com/sgl-project/sglang/issues/55722) [Bug] H20: no BF16 fused-MoE Triton config at E=128,N=768 in triton_3_8_0 (H20 ships FP8 only)
- [other] 🆕 [#55744](https://github.com/sgl-project/sglang/issues/55744) [Playground] Verified cell: rtxpro6000 / 35b-a3b / fp8 / dflash2 / single
- [RFC] 🆕 [#55729](https://github.com/sgl-project/sglang/issues/55729) [RFC] Landing QuACK kernels in SGLang

## Sampling / Speculative Decoding

### vllm-project/vllm

- [Bug] 🆕 [#72166](https://github.com/vllm-project/vllm/issues/72166) [Bug]: Passing boolean `false` for integer `logprobs` / `prompt_logprobs` returns HTTP 200 and silently **enables** logprobs (`0`) instead of rejecting with HTTP 400
- [Bug] 🆕 [#72149](https://github.com/vllm-project/vllm/issues/72149) [Bug]: Qwen4-35B-A3B-FP8 drops reasoning_tokens to 0 and enters infinite tool-call loop in multi-turn agentic workflows when reasoning_effort is low/high (works cleanly with reasoning_effort=none)
- [Feature] 🆕 [#72138](https://github.com/vllm-project/vllm/issues/72138) [Feature]: Separate cap for prompt logprobs, so the KV cache sizing warmup doesn't reserve them for deployments that never request them

## Serving / OpenAI API / Streaming

### sgl-project/sglang

- [Bug] 🆕 [#55761](https://github.com/sgl-project/sglang/issues/55761) [Bug] Audio parts sent to a multimodal model without audio input are silently dropped (HTTP 200, no audio features)

### vllm-project/vllm

- [Bug] 🆕 [#72137](https://github.com/vllm-project/vllm/issues/72137) [Bug]: Rust frontend tokenizes oversized prompts before length check, delaying concurrent requests

## Build / Install / Platform

### vllm-project/vllm

- [Bug] 🆕 [#72133](https://github.com/vllm-project/vllm/issues/72133) [Bug]: LFM2-8B-A1B fails to start with a CUDA scatter/gather assertion during graph capture
- [Bug] 🆕 [#72122](https://github.com/vllm-project/vllm/issues/72122) [Bug]: Rust frontend: concurrent multimodal requests that carry the same images stall for minutes (Python frontend: ~1 s)
- [Feature] 🆕 ⚠maintainer-authored [#72156](https://github.com/vllm-project/vllm/issues/72156) [Feature][ROCm]: EP fault-tolerance support (bounded all2all waits + rank masking) in a ROCm all2all backend (MoRI or ROCm DeepEP LL)
