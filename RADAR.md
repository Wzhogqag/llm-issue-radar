# LLM Serving Issue Radar

_Last run: 2026-12-10T13:27+00:00_

**10 issues** — sgl-project/sglang: 4, vllm-project/vllm: 6 — 🆕 **10 new** since last run

## Contents

- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 2
- [Attention Backend](#attention-backend) — 1
- [Quantization](#quantization) — 2
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 3
- [Build / Install / Platform](#build--install--platform) — 2

## KV Cache / Connector / PD Disagg

### sgl-project/sglang

- [Performance] 🆕 [#56938](https://github.com/sgl-project/sglang/issues/56938) [Performance] v1.0.0: Humming indexed decode loses 33% throughput per GPU from EP4 to EP8 at fixed local batch on H20
- [Feature] 🆕 [#56946](https://github.com/sgl-project/sglang/issues/56946) [Feature] simulator: Model decode-side radix cache reuse in PD disaggregation

## Attention Backend

### sgl-project/sglang

- [Bug] 🆕 [#56968](https://github.com/sgl-project/sglang/issues/56968) [Bug] Qwen4-35B-A3B on A100 (SM80): QSA sparse attention falls into FlashAttention CuTe and fails with MLIR crd2idx error

## Quantization

### vllm-project/vllm

- [Bug] 🆕 [#73347](https://github.com/vllm-project/vllm/issues/73347) [Bug]: DeepSeek-V4.1-Flash deterministic full-vocab Logit NaNs (129280/129280) on DP rank 1 with TP4xDP2 + EP8 on SM120 (V2 ModelRunner + Sequence Parallel)
- [Bug] 🆕 [#73337](https://github.com/vllm-project/vllm/issues/73337) [Bug]: vllm 0.35.0 not support tools call qwen4

## Serving / OpenAI API / Streaming

### vllm-project/vllm

- [Bug] 🆕 [#73328](https://github.com/vllm-project/vllm/issues/73328) [Bug]:  `BaseThinkingReasoningParser` and `HYV4ReasoningExtractor` leak raw `<think>` start token into `delta.reasoning` in streaming mode on multi-token deltas
- [Bug] 🆕 [#73326](https://github.com/vllm-project/vllm/issues/73326) [Bug]: `DeepseekV32Tokenizer.apply_chat_template()` prepends a duplicate empty `system` message when `tools` are passed alongside an existing `system` message, inverting system prompt and tool definitions
- [RFC] 🆕 [#73344](https://github.com/vllm-project/vllm/issues/73344) [RFC][Design Sharing]: Adapting MoonEP Load Balancing for Inference on vLLM Ascend

## Build / Install / Platform

### sgl-project/sglang

- [no-prefix] 🆕 ⚠no-prefix ⚠maintainer-authored [#56924](https://github.com/sgl-project/sglang/issues/56924) dgx spark CI in sglang

### vllm-project/vllm

- [Bug] 🆕 [#73317](https://github.com/vllm-project/vllm/issues/73317) [Bug]: [CPU Backend] OOM during Prompt Logprobs Triton JIT warmup due to excessive memory consumption
