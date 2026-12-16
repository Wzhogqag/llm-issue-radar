# LLM Serving Issue Radar

_Last run: 2026-12-16T13:22+00:00_

**12 issues** — sgl-project/sglang: 3, vllm-project/vllm: 9 — 🆕 **12 new** since last run

## Contents

- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 3
- [Quantization](#quantization) — 1
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 3
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 2
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 2
- [Build / Install / Platform](#build--install--platform) — 1

## KV Cache / Connector / PD Disagg

### vllm-project/vllm

- [Bug] 🆕 [#74928](https://github.com/vllm-project/vllm/issues/74928) [Bug]: Hybrid and token-only ALL-pooling models enable prefix caching by default for 0 hits and waste KV/Mamba cache
- [Feature] 🆕 [#74947](https://github.com/vllm-project/vllm/issues/74947) [Feature]: Process-checkpoint lifecycle endpoints for pooling engines
- [Feature] 🆕 [#74930](https://github.com/vllm-project/vllm/issues/74930) [Feature]: Support per-GPU RDMA device_name mapping (JSON/dict/file) in MooncakeConnector and MooncakeStore

## Quantization

### vllm-project/vllm

- [other] 🆕 [#74945](https://github.com/vllm-project/vllm/issues/74945) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM)

## Distributed / TP / PP / EP

### sgl-project/sglang

- [other] 🆕 [#58727](https://github.com/sgl-project/sglang/issues/58727) [Feature / Bug] Opt-in Rank-0 MoE Top-K Broadcast for TP Ranks (`SGLANG_TP_BROADCAST_TOPK`) to Prevent Mixed-Expert Shard Summation on Heterogeneous GPUs

### vllm-project/vllm

- [Feature] 🆕 [#74917](https://github.com/vllm-project/vllm/issues/74917) [Feature]: Stream array-typed tool arguments element by element in the parser engine
- [RFC] 🆕 [#74918](https://github.com/vllm-project/vllm/issues/74918) [RFC]: Opt-in SM90 MegaMoE across two NVLink domains over InfiniBand (EP16)

## Sampling / Speculative Decoding

### sgl-project/sglang

- [Bug] 🆕 [#58726](https://github.com/sgl-project/sglang/issues/58726) [Bug] GDN packed decode vs. Triton target-verify diverge under FP32 state due to BF16 `sigmoid(beta)` round-trip (conflicts between #38977 and #57285)

### vllm-project/vllm

- [Bug] 🆕 [#74906](https://github.com/vllm-project/vllm/issues/74906) [Bug]: compile_sizes breaks batch invariance (VLLM_BATCH_INVARIANT=1) — static-shape graph vs dynamic-shape graph give different results

## Serving / OpenAI API / Streaming

### sgl-project/sglang

- [Bug] 🆕 [#58765](https://github.com/sgl-project/sglang/issues/58765) [Bug] [InferHunt] `FanOutCommunicator.queueing_call` lets late replies from a cancelled call complete the next queued control-plane RPC with stale results

### vllm-project/vllm

- [Bug] 🆕 [#74958](https://github.com/vllm-project/vllm/issues/74958) [Bug]: [InferHunt] `GigaChat3ToolParser.extract_tool_calls_streaming` leaks split `<|function_call|>` delimiter and tool JSON into `content` and silently drops `tool_calls`

## Build / Install / Platform

### vllm-project/vllm

- [Bug] 🆕 [#74938](https://github.com/vllm-project/vllm/issues/74938) [Bug]: kv cache assertion for Kimi-K3.1-Pro in v0.35.0
