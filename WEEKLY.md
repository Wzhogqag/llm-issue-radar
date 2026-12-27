# Weekly Trends — 2026-12-27

Window: 2026-12-21 → 2026-12-27 (7 snapshots)

**Totals:** 27 → 6  (6 appeared, 27 vanished)

## Movement by category

| Category | Start | End | Δ | Appeared | Vanished |
|---|---:|---:|---:|---:|---:|
| Attention Backend | 4 | 1 | -3 | 1 | 4 |
| Build / Install / Platform | 4 | 1 | -3 | 1 | 4 |
| KV Cache / Connector / PD Disagg | 2 | 3 | +1 | 3 | 2 |
| New Model Integration | 2 | 0 | -2 | 0 | 2 |
| Quantization | 4 | 1 | -3 | 1 | 4 |
| Sampling / Speculative Decoding | 3 | 0 | -3 | 0 | 3 |
| Scheduler / Batching | 1 | 0 | -1 | 0 | 1 |
| Serving / OpenAI API / Streaming | 7 | 0 | -7 | 0 | 7 |

## Appeared this week

### Attention Backend

- [Bug] [sgl-project/sglang#62106](https://github.com/sgl-project/sglang/issues/62106) [Bug] Non-causal sliding-window attention is ignored in TorchNativeAttnBackend

### Build / Install / Platform

- [Bug] [vllm-project/vllm#78266](https://github.com/vllm-project/vllm/issues/78266) [Bug]: GLM-5.3-Flash on gfx942: the KDA prefill output depends on a Triton autotune pick (num_warps 8 vs 1/2/4), so two engines of one process are not always bit-identical in vLLM's own layers

### KV Cache / Connector / PD Disagg

- [Feature] [vllm-project/vllm#78186](https://github.com/vllm-project/vllm/issues/78186) [Feature]: Per-Request Checkpoint, Restore, and Live Migration Support for vLLM
- [Bugfix] [vllm-project/vllm#78235](https://github.com/vllm-project/vllm/issues/78235) [Bugfix][KV Cache][Prefix Caching] Unify prefix-cache non-reusable state boundary across KV load / reset / transfer paths
- [other] [vllm-project/vllm#78237](https://github.com/vllm-project/vllm/issues/78237) [Benchmark][KV Events] Add benchmark for KV cache events runtime overhead

### Quantization

- [Bug] [vllm-project/vllm#78168](https://github.com/vllm-project/vllm/issues/78168) [Bug]: bitsandbytes pre-quantized MoE with FP4 quant_state is silently dequantized with NF4 (fused QuantState hardcodes quant_type="nf4")

## Vanished this week

_Likely closed, PR merged, or dropped from top 100 by activity — worth spot-checking._

### Attention Backend

- [RFC] [vllm-project/vllm#76280](https://github.com/vllm-project/vllm/issues/76280) [RFC]: Multi-group shared-prefix attention in V1 for batched scoring and parallel sampling
- [Bug] [vllm-project/vllm#76292](https://github.com/vllm-project/vllm/issues/76292) [Bug] compute_token_to_req_indices silently miswrites a non-contiguous `out` tensor (flat-offset store, no stride check)
- [Bug] [vllm-project/vllm#76294](https://github.com/vllm-project/vllm/issues/76294) [Bug] vendored flash_linear_attention ops (GDN path) silently miscompute for non-contiguous inputs and strided cu_seqlens (raw flat-offset loads in 7+ files, zero validation)
- [Bug] [vllm-project/vllm#76299](https://github.com/vllm-project/vllm/issues/76299) [Bug]: concat_mla_q accepts nope_dim != 512 (silently miswriting nope_dim=1024, failing on 0) and omits vector-alignment checks on strided views

### Build / Install / Platform

- [Bug] [vllm-project/vllm#76210](https://github.com/vllm-project/vllm/issues/76210) [Bug]: reasoning parser treats chat-template default `enable_thinking=None` as "thinking off" (entire output becomes content)
- [other] [vllm-project/vllm#76275](https://github.com/vllm-project/vllm/issues/76275) [Misc]: Does the nvidia-cutlass-dsl license allow its shared libraries to be redistributed in the official Docker images?
- [Bug] [vllm-project/vllm#76289](https://github.com/vllm-project/vllm/issues/76289) [Bug] vllm.models.inkling.ops.sink_silu_mul_epilogue ignores strides of the 1-D per-expert alphas/ratios tensors — silent wrong output on strided views
- [Bug] [vllm-project/vllm#76290](https://github.com/vllm-project/vllm/issues/76290) [Bug] vllm.models.inkling.ops.mm_towers (dmel_embed_sum_norm / rmsnorm_gelu) ignore strides of the weight tensors — silent wrong output on strided views

### KV Cache / Connector / PD Disagg

- [Bug] [vllm-project/vllm#76249](https://github.com/vllm-project/vllm/issues/76249) [Bug]: MultiConnector offloads KV from a sibling connector's failed synchronous load, and later requests load it
- [Bug] [vllm-project/vllm#76277](https://github.com/vllm-project/vllm/issues/76277) [Bug]: MooncakeStore LookupKeyClient pre-outage prefetch/async lookup prematurely closes open CircuitBreaker

### New Model Integration

- [Feature] [sgl-project/sglang#60113](https://github.com/sgl-project/sglang/issues/60113) [Feature] Add native EKA-1 support
- [Bug] [sgl-project/sglang#60215](https://github.com/sgl-project/sglang/issues/60215) [Bug] sgl-router /v1/messages rejects Anthropic `tool_addition` blocks: "block type `tool_addition` is not supported; only text"

### Quantization

- [Bug] [vllm-project/vllm#76197](https://github.com/vllm-project/vllm/issues/76197) [Bug][Performance]: ~4.7x FlashInfer CUTLASS MoE autotune regression on H20-3e (SM90a) for DeepSeek-V4.1-Flash in vLLM 0.35.0 (28–34+ min cold start)
- [other] [vllm-project/vllm#76201](https://github.com/vllm-project/vllm/issues/76201) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM)
- [Feature] [vllm-project/vllm#76211](https://github.com/vllm-project/vllm/issues/76211) [Feature]: Let EAGLE-3 drafts merge the target's multimodal embeddings (Eagle3LlamaForCausalLM ignores them)
- [RFC] [vllm-project/vllm#76254](https://github.com/vllm-project/vllm/issues/76254) [RFC]: NemoChonk-Nano on AMD GPUs (MI355X, Radeon AI PRO R9700, Strix Halo): plan and tracking

### Sampling / Speculative Decoding

- [Bug] [vllm-project/vllm#76215](https://github.com/vllm-project/vllm/issues/76215) [Bug]: Retrying a failed disk reload can silently skip the in-checkpoint MTP draft
- [Bug] [vllm-project/vllm#76228](https://github.com/vllm-project/vllm/issues/76228) [Bug] [Performance]：accepted_tokens[accepted_tokens == -1] = 0 in RejectionSampler triggers implicit  performance degradation
- [Bug] [vllm-project/vllm#76293](https://github.com/vllm-project/vllm/issues/76293) [Bug] fused_eh_norm (MTP input fusion, deepseek_v32 / glm5next) silently misreads non-contiguous enorm_w / hnorm_w (flat weight loads while activations get strides)

### Scheduler / Batching

- [RFC] [vllm-project/vllm#76227](https://github.com/vllm-project/vllm/issues/76227) [RFC][KV Offload] Unified store admission for agentic and multi-turn workloads

### Serving / OpenAI API / Streaming

- [RFC] [vllm-project/vllm#76214](https://github.com/vllm-project/vllm/issues/76214) [RFC][Fast Start] Share a preloaded backbone across engines with private heads
- [Bug] [vllm-project/vllm#76288](https://github.com/vllm-project/vllm/issues/76288) [Bug] moe_lora_align_block_size writes sorted_token_ids assuming contiguity / step-1 layout
- [Bug] [vllm-project/vllm#76291](https://github.com/vllm-project/vllm/issues/76291) [Bug] vllm.models.inkling.ops.norm (rmsnorm / add_rmsnorm / embed_rmsnorm) ignore tensor strides — silently wrong (catastrophic for strided weights)
- [Bug] [vllm-project/vllm#76295](https://github.com/vllm-project/vllm/issues/76295) [Bug] beam_silu_mul (Beam DFlash2 draft path, nvidia + amd copies) silently computes wrong results for non-contiguous input (flat-offset loads, zero stride checks)
- [Bug] [vllm-project/vllm#76296](https://github.com/vllm-project/vllm/issues/76296) [Bug] beam_rms_norm (Beam draft path, nvidia + amd copies) silently computes wrong results for a non-contiguous weight (flat weight load while x strides are asserted/plumbed)
- [Bug] [vllm-project/vllm#76297](https://github.com/vllm-project/vllm/issues/76297) [Bug] kimi_k3 index_rope uses positions values as an unvalidated row index into cos_sin_cache (silent OOB read garbage / CUDA illegal memory access)
- [Bug] [vllm-project/vllm#76298](https://github.com/vllm-project/vllm/issues/76298) [Bug] recompute_w_u_fwd (KDA chunk path, kimi_k3 nvidia/amd + glm5next copies) silently computes wrong results for non-contiguous k / v / gk / beta / A (flat-offset loads, no stride checks); gk=None crashes kernel compilation despite the Optional signature
