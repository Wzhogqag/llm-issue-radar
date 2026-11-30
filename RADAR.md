# LLM Serving Issue Radar

_Last run: 2026-11-30T13:25+00:00_

**18 issues** — sgl-project/sglang: 5, vllm-project/vllm: 13 — 🆕 **18 new** since last run

## Contents

- [Scheduler / Batching](#scheduler--batching) — 2
- [Attention Backend](#attention-backend) — 5
- [Quantization](#quantization) — 1
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 1
- [New Model Integration](#new-model-integration) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 3
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 2
- [Build / Install / Platform](#build--install--platform) — 3

## Scheduler / Batching

### vllm-project/vllm

- [Bug] 🆕 [#70755](https://github.com/vllm-project/vllm/issues/70755) [Bug]: EngineCore dies with RuntimeError("unexpected error") in step_with_batch_queue under PP=4 + DP=2 (DeepSeek-V2-Lite, nightly)
- [Bug] 🆕 [#70726](https://github.com/vllm-project/vllm/issues/70726) [Bug]: Kimi Linear APC on/off produced different greedy tokens with zero cache hits on v0.32.0 — scheduler split behavior linked to the KDA internal-checkpoint capability introduced by #68157

## Attention Backend

### sgl-project/sglang

- [Bug] 🆕 [#54057](https://github.com/sgl-project/sglang/issues/54057) [Bug] gelu_and_mul / gelu_tanh_and_mul / silu_and_mul in sgl_kernel crash the process with SIGFPE on zero-size last dim
- [Bug] 🆕 [#54052](https://github.com/sgl-project/sglang/issues/54052) [Bug] Vendored flash_attn copies are behind upstream fixes: pre-#3169 32-bit LSE/oaccum offsets (infllm_v2) and missing _clamp_local_window (#3173) in flash_attn/cute

### vllm-project/vllm

- [Bug] 🆕 [#70803](https://github.com/vllm-project/vllm/issues/70803) [Bug]: v0.34.0 regression: Qwen3.5 + `--kv-cache-dtype fp8` hangs at startup in breakable CUDA graph capture (FlashInfer, SM89/L4)
- [Bug] 🆕 [#70718](https://github.com/vllm-project/vllm/issues/70718) [Bug][SM120] Xid 31 (FAULT_PDE ACCESS_TYPE_VIRT_READ) during long prefill on DeepSeek-V4.1-Flash sparse MLA — wild bulk gather, memcheck-silent
- [Bug] 🆕 [#70717](https://github.com/vllm-project/vllm/issues/70717) [Bug]: VLLM_BATCH_INVARIANT=1 is not batch invariant for gpt-oss-120b on H100 with FLASH_ATTN (FA3); TRITON_ATTN is

## Quantization

### vllm-project/vllm

- [RFC] 🆕 [#70766](https://github.com/vllm-project/vllm/issues/70766) [RFC]: A fast Hopper path for 4-bit KV caches (UltraQuant falls back to Triton on NVIDIA): NVFP4 decode kernel in FlashInfer, thin backend wiring in vLLM

## Distributed / TP / PP / EP

### vllm-project/vllm

- [Bug] 🆕 [#70740](https://github.com/vllm-project/vllm/issues/70740) [Bug]: Pipeline parallelism changes greedy tokens under torch.compile (gpt-oss-20b, Qwen3-30B-A3B); bitwise equal with TORCHINDUCTOR_EMULATE_PRECISION_CASTS=1

## New Model Integration

### sgl-project/sglang

- [other] 🆕 [#54117](https://github.com/sgl-project/sglang/issues/54117) [HiCache] page_first vs page_first_direct, and a kernel backend for page_first_direct

## Sampling / Speculative Decoding

### sgl-project/sglang

- [Bug] 🆕 [#54114](https://github.com/sgl-project/sglang/issues/54114) [Bug] Kimi-K3: images in tool results are bound to the wrong tool call when results arrive out of call order

### vllm-project/vllm

- [Bug] 🆕 [#70730](https://github.com/vllm-project/vllm/issues/70730) [Bug]: Qwen3.8-Flash-Next-FP4-Local: EngineCore segfaults in cudaGraphLaunch with MTP and 2 requests in flight (0.34.0, sm120)
- [RFC] 🆕 [#70780](https://github.com/vllm-project/vllm/issues/70780) [RFC] [SpecDecode]: Support Draft Temperature Calibration for Lossless Speculative Sampling

## Serving / OpenAI API / Streaming

### sgl-project/sglang

- [RFC] 🆕 [#54037](https://github.com/sgl-project/sglang/issues/54037) [RFC] api.v1: Resume an existing Decode generation after gRPC disconnect

### vllm-project/vllm

- [Bug] 🆕 [#70817](https://github.com/vllm-project/vllm/issues/70817) [Bug]: Kimi-K3 Python renderer binds tool-result images to the wrong tool call when results arrive out of order

## Build / Install / Platform

### vllm-project/vllm

- [Bug] 🆕 [#70767](https://github.com/vllm-project/vllm/issues/70767) [Bug]: Deepseek-v4.1-flash model experiences single-step distribution collapse under specific request conditions.
- [Bug] 🆕 [#70762](https://github.com/vllm-project/vllm/issues/70762) [Bug]: flash_attn_varlen_func does not check block_table width against seqused_k — kernel reads past the metadata tensor (illegal-address crash or silent garbage pages)
- [Bug] 🆕 [#70758](https://github.com/vllm-project/vllm/issues/70758) [Bug]: vllm.kernels.triton.fused_pre_fc_norms silently computes wrong results on non-contiguous inputs
