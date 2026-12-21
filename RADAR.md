# LLM Serving Issue Radar

_Last run: 2026-12-21T13:22+00:00_

**27 issues** — sgl-project/sglang: 2, vllm-project/vllm: 25 — 🆕 **27 new** since last run

## Contents

- [Scheduler / Batching](#scheduler--batching) — 1
- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 2
- [Attention Backend](#attention-backend) — 4
- [Quantization](#quantization) — 4
- [New Model Integration](#new-model-integration) — 2
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 3
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 7
- [Build / Install / Platform](#build--install--platform) — 4

## Scheduler / Batching

### vllm-project/vllm

- [RFC] 🆕 [#76227](https://github.com/vllm-project/vllm/issues/76227) [RFC][KV Offload] Unified store admission for agentic and multi-turn workloads

## KV Cache / Connector / PD Disagg

### vllm-project/vllm

- [Bug] 🆕 [#76277](https://github.com/vllm-project/vllm/issues/76277) [Bug]: MooncakeStore LookupKeyClient pre-outage prefetch/async lookup prematurely closes open CircuitBreaker
- [Bug] 🆕 [#76249](https://github.com/vllm-project/vllm/issues/76249) [Bug]: MultiConnector offloads KV from a sibling connector's failed synchronous load, and later requests load it

## Attention Backend

### vllm-project/vllm

- [Bug] 🆕 [#76299](https://github.com/vllm-project/vllm/issues/76299) [Bug]: concat_mla_q accepts nope_dim != 512 (silently miswriting nope_dim=1024, failing on 0) and omits vector-alignment checks on strided views
- [Bug] 🆕 [#76294](https://github.com/vllm-project/vllm/issues/76294) [Bug] vendored flash_linear_attention ops (GDN path) silently miscompute for non-contiguous inputs and strided cu_seqlens (raw flat-offset loads in 7+ files, zero validation)
- [Bug] 🆕 [#76292](https://github.com/vllm-project/vllm/issues/76292) [Bug] compute_token_to_req_indices silently miswrites a non-contiguous `out` tensor (flat-offset store, no stride check)
- [RFC] 🆕 [#76280](https://github.com/vllm-project/vllm/issues/76280) [RFC]: Multi-group shared-prefix attention in V1 for batched scoring and parallel sampling

## Quantization

### vllm-project/vllm

- [Bug] 🆕 [#76197](https://github.com/vllm-project/vllm/issues/76197) [Bug][Performance]: ~4.7x FlashInfer CUTLASS MoE autotune regression on H20-3e (SM90a) for DeepSeek-V4.1-Flash in vLLM 0.35.0 (28–34+ min cold start)
- [Feature] 🆕 [#76211](https://github.com/vllm-project/vllm/issues/76211) [Feature]: Let EAGLE-3 drafts merge the target's multimodal embeddings (Eagle3LlamaForCausalLM ignores them)
- [other] 🆕 [#76201](https://github.com/vllm-project/vllm/issues/76201) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM)
- [RFC] 🆕 [#76254](https://github.com/vllm-project/vllm/issues/76254) [RFC]: NemoChonk-Nano on AMD GPUs (MI355X, Radeon AI PRO R9700, Strix Halo): plan and tracking

## New Model Integration

### sgl-project/sglang

- [Bug] 🆕 [#60215](https://github.com/sgl-project/sglang/issues/60215) [Bug] sgl-router /v1/messages rejects Anthropic `tool_addition` blocks: "block type `tool_addition` is not supported; only text"
- [Feature] 🆕 [#60113](https://github.com/sgl-project/sglang/issues/60113) [Feature] Add native EKA-1 support

## Sampling / Speculative Decoding

### vllm-project/vllm

- [Bug] 🆕 [#76293](https://github.com/vllm-project/vllm/issues/76293) [Bug] fused_eh_norm (MTP input fusion, deepseek_v32 / glm5next) silently misreads non-contiguous enorm_w / hnorm_w (flat weight loads while activations get strides)
- [Bug] 🆕 [#76228](https://github.com/vllm-project/vllm/issues/76228) [Bug] [Performance]：accepted_tokens[accepted_tokens == -1] = 0 in RejectionSampler triggers implicit  performance degradation
- [Bug] 🆕 [#76215](https://github.com/vllm-project/vllm/issues/76215) [Bug]: Retrying a failed disk reload can silently skip the in-checkpoint MTP draft

## Serving / OpenAI API / Streaming

### vllm-project/vllm

- [Bug] 🆕 [#76298](https://github.com/vllm-project/vllm/issues/76298) [Bug] recompute_w_u_fwd (KDA chunk path, kimi_k3 nvidia/amd + glm5next copies) silently computes wrong results for non-contiguous k / v / gk / beta / A (flat-offset loads, no stride checks); gk=None crashes kernel compilation despite the Optional signature
- [Bug] 🆕 [#76297](https://github.com/vllm-project/vllm/issues/76297) [Bug] kimi_k3 index_rope uses positions values as an unvalidated row index into cos_sin_cache (silent OOB read garbage / CUDA illegal memory access)
- [Bug] 🆕 [#76296](https://github.com/vllm-project/vllm/issues/76296) [Bug] beam_rms_norm (Beam draft path, nvidia + amd copies) silently computes wrong results for a non-contiguous weight (flat weight load while x strides are asserted/plumbed)
- [Bug] 🆕 [#76295](https://github.com/vllm-project/vllm/issues/76295) [Bug] beam_silu_mul (Beam DFlash2 draft path, nvidia + amd copies) silently computes wrong results for non-contiguous input (flat-offset loads, zero stride checks)
- [Bug] 🆕 [#76291](https://github.com/vllm-project/vllm/issues/76291) [Bug] vllm.models.inkling.ops.norm (rmsnorm / add_rmsnorm / embed_rmsnorm) ignore tensor strides — silently wrong (catastrophic for strided weights)
- [Bug] 🆕 [#76288](https://github.com/vllm-project/vllm/issues/76288) [Bug] moe_lora_align_block_size writes sorted_token_ids assuming contiguity / step-1 layout
- [RFC] 🆕 [#76214](https://github.com/vllm-project/vllm/issues/76214) [RFC][Fast Start] Share a preloaded backbone across engines with private heads

## Build / Install / Platform

### vllm-project/vllm

- [Bug] 🆕 [#76290](https://github.com/vllm-project/vllm/issues/76290) [Bug] vllm.models.inkling.ops.mm_towers (dmel_embed_sum_norm / rmsnorm_gelu) ignore strides of the weight tensors — silent wrong output on strided views
- [Bug] 🆕 [#76289](https://github.com/vllm-project/vllm/issues/76289) [Bug] vllm.models.inkling.ops.sink_silu_mul_epilogue ignores strides of the 1-D per-expert alphas/ratios tensors — silent wrong output on strided views
- [Bug] 🆕 [#76210](https://github.com/vllm-project/vllm/issues/76210) [Bug]: reasoning parser treats chat-template default `enable_thinking=None` as "thinking off" (entire output becomes content)
- [other] 🆕 [#76275](https://github.com/vllm-project/vllm/issues/76275) [Misc]: Does the nvidia-cutlass-dsl license allow its shared libraries to be redistributed in the official Docker images?
