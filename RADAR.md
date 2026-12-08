# LLM Serving Issue Radar

_Last run: 2026-12-08T13:23+00:00_

**7 issues** — sgl-project/sglang: 4, vllm-project/vllm: 3 — 🆕 **7 new** since last run

## Contents

- [Attention Backend](#attention-backend) — 1
- [Quantization](#quantization) — 1
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 1
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 2
- [Build / Install / Platform](#build--install--platform) — 1

## Attention Backend

### sgl-project/sglang

- [Bug] 🆕 [#56266](https://github.com/sgl-project/sglang/issues/56266) [Bug] `--enable-deterministic-inference` with fa3: on sliding-window layers a request's result changes when another request of the prefill batch is longer than the window

## Quantization

### sgl-project/sglang

- [Feature] 🆕 [#56291](https://github.com/sgl-project/sglang/issues/56291) [Feature] Add opt-in online FP8 for selected BF16 projections in AutoRound GPTQ checkpoints

## Distributed / TP / PP / EP

### vllm-project/vllm

- [Bug] 🆕 [#72714](https://github.com/vllm-project/vllm/issues/72714) [Bug]: NCCL error: unhandled cuda error when serving Qwen4-35B-A3B-FP8 with TP=4 on A100 (vllm/vllm-openai:qwen4)

## Sampling / Speculative Decoding

### vllm-project/vllm

- [Bug] 🆕 [#72719](https://github.com/vllm-project/vllm/issues/72719) [Bug]: Qwen3.6-35B-A3B with decode context parallel (DCP=2) + MTP speculative decoding: NaN logits, structured-output requests fail with "grammar rejected tokens [0]" (HTTP 500)

## Serving / OpenAI API / Streaming

### sgl-project/sglang

- [Bug] 🆕 [#56363](https://github.com/sgl-project/sglang/issues/56363) [Bug] _fix_v5_tokenizer_components overwrites explicit normalizer kwargs (e.g. do_lower_case=True)
- [Bug] 🆕 [#56330](https://github.com/sgl-project/sglang/issues/56330) [Bug] qwen4: Qwen4ReasoningDetector ends reasoning at a spelled </think>; Qwen4 spells it with ordinary tokens, so token-id matching fixes it

## Build / Install / Platform

### vllm-project/vllm

- [Bug] 🆕 [#72805](https://github.com/vllm-project/vllm/issues/72805) [Bug]: [Qwen4] Day-0 image: continue_final_message unsupported; Rust frontend ignores --enable-auto-tool-choice and fails to start with --chat-template
