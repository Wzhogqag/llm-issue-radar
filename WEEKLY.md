# Weekly Trends — 2026-12-06

Window: 2026-11-30 → 2026-12-06 (7 snapshots)

**Totals:** 18 → 13  (13 appeared, 18 vanished)

## Movement by category

| Category | Start | End | Δ | Appeared | Vanished |
|---|---:|---:|---:|---:|---:|
| Attention Backend | 5 | 0 | -5 | 0 | 5 |
| Build / Install / Platform | 3 | 3 | 0 | 3 | 3 |
| Distributed / TP / PP / EP | 1 | 0 | -1 | 0 | 1 |
| KV Cache / Connector / PD Disagg | 0 | 1 | +1 | 1 | 0 |
| New Model Integration | 1 | 0 | -1 | 0 | 1 |
| Quantization | 1 | 4 | +3 | 4 | 1 |
| Sampling / Speculative Decoding | 3 | 3 | 0 | 3 | 3 |
| Scheduler / Batching | 2 | 0 | -2 | 0 | 2 |
| Serving / OpenAI API / Streaming | 2 | 2 | 0 | 2 | 2 |

## Appeared this week

### Build / Install / Platform

- [Bug] [vllm-project/vllm#72122](https://github.com/vllm-project/vllm/issues/72122) [Bug]: Rust frontend: concurrent multimodal requests that carry the same images stall for minutes (Python frontend: ~1 s)
- [Bug] [vllm-project/vllm#72133](https://github.com/vllm-project/vllm/issues/72133) [Bug]: LFM2-8B-A1B fails to start with a CUDA scatter/gather assertion during graph capture
- [Feature] [vllm-project/vllm#72156](https://github.com/vllm-project/vllm/issues/72156) [Feature][ROCm]: EP fault-tolerance support (bounded all2all waits + rank masking) in a ROCm all2all backend (MoRI or ROCm DeepEP LL)

### KV Cache / Connector / PD Disagg

- [RFC] [vllm-project/vllm#72123](https://github.com/vllm-project/vllm/issues/72123) [RFC]: A spill guard on `BlockPool`, and a value-ranked host KV tier for hybrid models

### Quantization

- [Bug] [sgl-project/sglang#55722](https://github.com/sgl-project/sglang/issues/55722) [Bug] H20: no BF16 fused-MoE Triton config at E=128,N=768 in triton_3_8_0 (H20 ships FP8 only)
- [RFC] [sgl-project/sglang#55729](https://github.com/sgl-project/sglang/issues/55729) [RFC] Landing QuACK kernels in SGLang
- [Bug] [sgl-project/sglang#55739](https://github.com/sgl-project/sglang/issues/55739) [Bug] Qwen4 (`qwen4` branch): `--kv-cache-dtype nvfp4` crashes at startup with `KeyError: 'float4_e2m1fn_x2'` instead of an argument error
- [other] [sgl-project/sglang#55744](https://github.com/sgl-project/sglang/issues/55744) [Playground] Verified cell: rtxpro6000 / 35b-a3b / fp8 / dflash2 / single

### Sampling / Speculative Decoding

- [Feature] [vllm-project/vllm#72138](https://github.com/vllm-project/vllm/issues/72138) [Feature]: Separate cap for prompt logprobs, so the KV cache sizing warmup doesn't reserve them for deployments that never request them
- [Bug] [vllm-project/vllm#72149](https://github.com/vllm-project/vllm/issues/72149) [Bug]: Qwen4-35B-A3B-FP8 drops reasoning_tokens to 0 and enters infinite tool-call loop in multi-turn agentic workflows when reasoning_effort is low/high (works cleanly with reasoning_effort=none)
- [Bug] [vllm-project/vllm#72166](https://github.com/vllm-project/vllm/issues/72166) [Bug]: Passing boolean `false` for integer `logprobs` / `prompt_logprobs` returns HTTP 200 and silently **enables** logprobs (`0`) instead of rejecting with HTTP 400

### Serving / OpenAI API / Streaming

- [Bug] [sgl-project/sglang#55761](https://github.com/sgl-project/sglang/issues/55761) [Bug] Audio parts sent to a multimodal model without audio input are silently dropped (HTTP 200, no audio features)
- [Bug] [vllm-project/vllm#72137](https://github.com/vllm-project/vllm/issues/72137) [Bug]: Rust frontend tokenizes oversized prompts before length check, delaying concurrent requests

## Vanished this week

_Likely closed, PR merged, or dropped from top 100 by activity — worth spot-checking._

### Attention Backend

- [Bug] [sgl-project/sglang#54052](https://github.com/sgl-project/sglang/issues/54052) [Bug] Vendored flash_attn copies are behind upstream fixes: pre-#3169 32-bit LSE/oaccum offsets (infllm_v2) and missing _clamp_local_window (#3173) in flash_attn/cute
- [Bug] [sgl-project/sglang#54057](https://github.com/sgl-project/sglang/issues/54057) [Bug] gelu_and_mul / gelu_tanh_and_mul / silu_and_mul in sgl_kernel crash the process with SIGFPE on zero-size last dim
- [Bug] [vllm-project/vllm#70717](https://github.com/vllm-project/vllm/issues/70717) [Bug]: VLLM_BATCH_INVARIANT=1 is not batch invariant for gpt-oss-120b on H100 with FLASH_ATTN (FA3); TRITON_ATTN is
- [Bug] [vllm-project/vllm#70718](https://github.com/vllm-project/vllm/issues/70718) [Bug][SM120] Xid 31 (FAULT_PDE ACCESS_TYPE_VIRT_READ) during long prefill on DeepSeek-V4.1-Flash sparse MLA — wild bulk gather, memcheck-silent
- [Bug] [vllm-project/vllm#70803](https://github.com/vllm-project/vllm/issues/70803) [Bug]: v0.34.0 regression: Qwen3.5 + `--kv-cache-dtype fp8` hangs at startup in breakable CUDA graph capture (FlashInfer, SM89/L4)

### Build / Install / Platform

- [Bug] [vllm-project/vllm#70758](https://github.com/vllm-project/vllm/issues/70758) [Bug]: vllm.kernels.triton.fused_pre_fc_norms silently computes wrong results on non-contiguous inputs
- [Bug] [vllm-project/vllm#70762](https://github.com/vllm-project/vllm/issues/70762) [Bug]: flash_attn_varlen_func does not check block_table width against seqused_k — kernel reads past the metadata tensor (illegal-address crash or silent garbage pages)
- [Bug] [vllm-project/vllm#70767](https://github.com/vllm-project/vllm/issues/70767) [Bug]: Deepseek-v4.1-flash model experiences single-step distribution collapse under specific request conditions.

### Distributed / TP / PP / EP

- [Bug] [vllm-project/vllm#70740](https://github.com/vllm-project/vllm/issues/70740) [Bug]: Pipeline parallelism changes greedy tokens under torch.compile (gpt-oss-20b, Qwen3-30B-A3B); bitwise equal with TORCHINDUCTOR_EMULATE_PRECISION_CASTS=1

### New Model Integration

- [other] [sgl-project/sglang#54117](https://github.com/sgl-project/sglang/issues/54117) [HiCache] page_first vs page_first_direct, and a kernel backend for page_first_direct

### Quantization

- [RFC] [vllm-project/vllm#70766](https://github.com/vllm-project/vllm/issues/70766) [RFC]: A fast Hopper path for 4-bit KV caches (UltraQuant falls back to Triton on NVIDIA): NVFP4 decode kernel in FlashInfer, thin backend wiring in vLLM

### Sampling / Speculative Decoding

- [Bug] [sgl-project/sglang#54114](https://github.com/sgl-project/sglang/issues/54114) [Bug] Kimi-K3: images in tool results are bound to the wrong tool call when results arrive out of call order
- [Bug] [vllm-project/vllm#70730](https://github.com/vllm-project/vllm/issues/70730) [Bug]: Qwen3.8-Flash-Next-FP4-Local: EngineCore segfaults in cudaGraphLaunch with MTP and 2 requests in flight (0.34.0, sm120)
- [RFC] [vllm-project/vllm#70780](https://github.com/vllm-project/vllm/issues/70780) [RFC] [SpecDecode]: Support Draft Temperature Calibration for Lossless Speculative Sampling

### Scheduler / Batching

- [Bug] [vllm-project/vllm#70726](https://github.com/vllm-project/vllm/issues/70726) [Bug]: Kimi Linear APC on/off produced different greedy tokens with zero cache hits on v0.32.0 — scheduler split behavior linked to the KDA internal-checkpoint capability introduced by #68157
- [Bug] [vllm-project/vllm#70755](https://github.com/vllm-project/vllm/issues/70755) [Bug]: EngineCore dies with RuntimeError("unexpected error") in step_with_batch_queue under PP=4 + DP=2 (DeepSeek-V2-Lite, nightly)

### Serving / OpenAI API / Streaming

- [RFC] [sgl-project/sglang#54037](https://github.com/sgl-project/sglang/issues/54037) [RFC] api.v1: Resume an existing Decode generation after gRPC disconnect
- [Bug] [vllm-project/vllm#70817](https://github.com/vllm-project/vllm/issues/70817) [Bug]: Kimi-K3 Python renderer binds tool-result images to the wrong tool call when results arrive out of order
