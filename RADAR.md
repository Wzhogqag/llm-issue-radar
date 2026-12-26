# LLM Serving Issue Radar

_Last run: 2026-12-26T13:22+00:00_

**15 issues** — sgl-project/sglang: 3, vllm-project/vllm: 12 — 🆕 **15 new** since last run

## Contents

- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 2
- [Attention Backend](#attention-backend) — 2
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 7
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 2
- [Build / Install / Platform](#build--install--platform) — 1

## KV Cache / Connector / PD Disagg

### vllm-project/vllm

- [Bug] 🆕 [#78006](https://github.com/vllm-project/vllm/issues/78006) [Bug]: Mooncake Store lookup can miss or overcount hybrid KV when a PP stage has an empty cache group
- [RFC] 🆕 [#78019](https://github.com/vllm-project/vllm/issues/78019) [RFC]: Fault-Tolerant Scale-Up and Whole-Node Replacement for External Elastic EP

## Attention Backend

### vllm-project/vllm

- [Bug] 🆕 [#77994](https://github.com/vllm-project/vllm/issues/77994) [Bug]: Triton `unified_attention` zeroes valid future `V` rows in non-causal and `per_seq_causal` sliding-window attention
- [Bug] 🆕 [#77987](https://github.com/vllm-project/vllm/issues/77987) [Bug]: Transformers backend sets off-by-one bidirectional sliding window for `EncoderOnlyAttention` models (e.g. `UltraBERT`)

## Distributed / TP / PP / EP

### vllm-project/vllm

- [Bug] 🆕 [#78049](https://github.com/vllm-project/vllm/issues/78049) [Bug]: SharedExperts, Flint, and Qwen4Exp can free shared-expert outputs too early with cudaMallocAsync

## Sampling / Speculative Decoding

### vllm-project/vllm

- [Bug] 🆕 [#78078](https://github.com/vllm-project/vllm/issues/78078) [Bug]: PLaMo3 skips the tool argument mask when a tool call ends reasoning
- [Bug] 🆕 [#78051](https://github.com/vllm-project/vllm/issues/78051) [Bug]: deepseek_v3 and deepseek_v31 (Python frontend): arguments are cut when a string argument contains one of the tool-call markers
- [Bug] 🆕 [#78016](https://github.com/vllm-project/vllm/issues/78016) [Bug]: GLM-5.3-Flash TP8+MTP fails to start on H20 (SM90) with v0.36.0: CUDA_ERROR_INVALID_CLUSTER_SIZE during CUDA graph capture
- [Bug] 🆕 [#78002](https://github.com/vllm-project/vllm/issues/78002) [Bug][V2] draft_tensor_parallel_size is silently ignored for DFlash/DFlash2 and DSpark drafts
- [Bug] 🆕 [#77989](https://github.com/vllm-project/vllm/issues/77989) [Bug]: Zamba2 with a Zamba2 draft model does not start (`ValueError: Duplicate layer name: 2.mixer`)
- [Bug] 🆕 [#77982](https://github.com/vllm-project/vllm/issues/77982) [Bug]: hunyuan_a13b loses the tool call without streaming when a string argument contains `</tool_calls>`
- [Feature] 🆕 [#77977](https://github.com/vllm-project/vllm/issues/77977) [Feature]: Add an opt-in UTF-8 validity logits processor example for ByteLevel BPE with speculative decoding

## Serving / OpenAI API / Streaming

### sgl-project/sglang

- [Bug] 🆕 [#61822](https://github.com/sgl-project/sglang/issues/61822) [Bug] DeepSeek-V4 hoisted Engram KV can be freed before the gate finishes with cudaMallocAsync
- [Bug] 🆕 [#61781](https://github.com/sgl-project/sglang/issues/61781) [Bug] gigachat4 / gigachat35: closing tags inside a string argument drop the argument or the whole tool call

## Build / Install / Platform

### sgl-project/sglang

- [Bug] 🆕 [#61826](https://github.com/sgl-project/sglang/issues/61826) [Bug] TRITON_PTXAS_PATH in the v1.0.1 image makes Triton prefill up to 4.9x slower on A100
