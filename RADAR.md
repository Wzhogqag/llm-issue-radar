# LLM Serving Issue Radar

_Last run: 2026-12-11T13:26+00:00_

**15 issues** — sgl-project/sglang: 1, vllm-project/vllm: 14 — 🆕 **15 new** since last run

## Contents

- [Scheduler / Batching](#scheduler--batching) — 2
- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 2
- [Attention Backend](#attention-backend) — 1
- [Quantization](#quantization) — 3
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 2
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 2
- [Build / Install / Platform](#build--install--platform) — 2
- [Uncategorized](#uncategorized) — 1

## Scheduler / Batching

### vllm-project/vllm

- [Bug] 🆕 [#73614](https://github.com/vllm-project/vllm/issues/73614) [Bug]: Startup profiling skips the multimodal embedding merge and may underestimate peak memory
- [RFC] 🆕 [#73655](https://github.com/vllm-project/vllm/issues/73655) [RFC]: Attention-Only Selective Vision KV Eviction for Hybrid (GDN/Mamba + FA) Multimodal Agents

## KV Cache / Connector / PD Disagg

### sgl-project/sglang

- [Bug] 🆕 [#57300](https://github.com/sgl-project/sglang/issues/57300) [Bug] DSV4 fused Triton sparse MLA decode kernels crash on topk_length=None, total_tokens >= 65536, empty batches, >2GB KV cache on CUDA, and perform OOB global reads on invalid indices

### vllm-project/vllm

- [Performance] 🆕 [#73583](https://github.com/vllm-project/vllm/issues/73583) [Performance]: Async scheduling on a saturated prefill instance delays the P→D handoff by 100–175 ms per request (NIXL pull/push, Mooncake)

## Attention Backend

### vllm-project/vllm

- [Bug] 🆕 [#73603](https://github.com/vllm-project/vllm/issues/73603) [Bug]: FA3 caps num_splits for eager (PIECEWISE) batches up to max_cudagraph_capture_size, wasting GiBs of KV cache

## Quantization

### vllm-project/vllm

- [Feature] 🆕 [#73633](https://github.com/vllm-project/vllm/issues/73633) [Feature]: Add batch invariant execution to Qwen4Exp’s Triton NVFP4 attention.
- [other] 🆕 [#73586](https://github.com/vllm-project/vllm/issues/73586) [Serve][Bug]: Monotonic GPU memory growth (leak-like) under sustained traffic
- [RFC] 🆕 [#73635](https://github.com/vllm-project/vllm/issues/73635) [RFC]: Extend vLLM Preload Peer Seeding to Heterogeneous Parallel Layouts

## Distributed / TP / PP / EP

### vllm-project/vllm

- [Bug] 🆕 [#73578](https://github.com/vllm-project/vllm/issues/73578) [Bug]: StepPool.forward uploads step-tag indices non-blocking from a host tensor it frees on return
- [no-prefix] 🆕 ⚠no-prefix [#73643](https://github.com/vllm-project/vllm/issues/73643) Transformers fused DeepSeek-V3 expert weights fail to load (KeyError on experts.gate_up_proj)

## Serving / OpenAI API / Streaming

### vllm-project/vllm

- [Bug] 🆕 [#73577](https://github.com/vllm-project/vllm/issues/73577) [Bug]: [InferHunt] KimiK3ReasoningParser.strip_content_streaming duplicates response content in SSE when output ends with <
- [Bug] 🆕 [#73576](https://github.com/vllm-project/vllm/issues/73576) [Bug]: [InferHunt] HYV4ToolParser splits every streaming delta on <tool_calls>, silently dropping <tool_calls> from tool arguments

## Build / Install / Platform

### vllm-project/vllm

- [Bug] 🆕 [#73617](https://github.com/vllm-project/vllm/issues/73617) [Bug]: gpt-oss-20b gives wrong or garbage output with use_inductor_graph_partition on sm86 (RTX 3090 / A6000), per launch, main and 0.32.0
- [Bug] 🆕 [#73556](https://github.com/vllm-project/vllm/issues/73556) [Bug]: ROCm vllm/vllm-openai-rocm:amazon-fmr-ergo image can't be pulled by enroot/pyxis (zstd layers labeled as gzip)

## Uncategorized

### vllm-project/vllm

- [Feature] 🆕 [#73627](https://github.com/vllm-project/vllm/issues/73627) [Feature]: WeMM-Video adapt
