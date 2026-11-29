# Weekly Trends — 2026-11-29

Window: 2026-11-23 → 2026-11-29 (7 snapshots)

**Totals:** 13 → 11  (11 appeared, 13 vanished)

## Movement by category

| Category | Start | End | Δ | Appeared | Vanished |
|---|---:|---:|---:|---:|---:|
| Build / Install / Platform | 1 | 0 | -1 | 0 | 1 |
| Distributed / TP / PP / EP | 1 | 5 | +4 | 5 | 1 |
| New Model Integration | 2 | 1 | -1 | 1 | 2 |
| Quantization | 4 | 3 | -1 | 3 | 4 |
| Sampling / Speculative Decoding | 4 | 2 | -2 | 2 | 4 |
| Uncategorized | 1 | 0 | -1 | 0 | 1 |

## Appeared this week

### Distributed / TP / PP / EP

- [Bug] [vllm-project/vllm#70537](https://github.com/vllm-project/vllm/issues/70537) [Bug]:  Qwen3.8-Flash-Next BF16 fails to load on v0.34.0 (input_mix_weight_down_block_inject.weight.2 not initialized)
- [Bug] [vllm-project/vllm#70559](https://github.com/vllm-project/vllm/issues/70559) [Bug]: ExampleConnector: a prompt one token longer than a stored block-aligned prompt takes the server down (negative matched-token count, or a load of a folder that was never stored)
- [Bug] [vllm-project/vllm#70568](https://github.com/vllm-project/vllm/issues/70568) [Bug]: fused_a_gemm_kernel (dsv3_fused_a_gemm.cu): all 32 lanes of warp 4 run mbarrier.init on the same barriers
- [Bug] [vllm-project/vllm#70625](https://github.com/vllm-project/vllm/issues/70625) [Bug] StatelessProcessGroup.all_reduce silently ignores unsupported ReduceOp (e.g., ReduceOp.AVG), returning unreduced rank-0 tensor without error
- [Bug] [vllm-project/vllm#70628](https://github.com/vllm-project/vllm/issues/70628) [Bug]: LoRA on NemotronH latent-MoE projections (fc1_latent_proj / fc2_latent_proj) loads silently and is never applied

### New Model Integration

- [Bug] [vllm-project/vllm#70574](https://github.com/vllm-project/vllm/issues/70574) [Bug]: vllm bench serve accepts --goodput e2el for pooling but omits request goodput

### Quantization

- [Feature] [sgl-project/sglang#53791](https://github.com/sgl-project/sglang/issues/53791) [Feature][NPU] Support MemFabric-backed Engram host offload on Ascend A3/A5
- [RFC] [vllm-project/vllm#70539](https://github.com/vllm-project/vllm/issues/70539) [RFC]: Landing QuACK kernels in vLLM
- [Bug] [vllm-project/vllm#70591](https://github.com/vllm-project/vllm/issues/70591) [Bug] DeepSeek-V4-Flash-Vision-Exp hangs at vision encoder cache profiling on 2x GB10 (sm_121) TP=2

### Sampling / Speculative Decoding

- [Bug] [vllm-project/vllm#70538](https://github.com/vllm-project/vllm/issues/70538) [Bug]: DFlash2 probabilistic drafting emits runs of token 0 ("!!!!") on Qwen3.8-27B; 31840cf safety guards never landed
- [Bug] [vllm-project/vllm#70573](https://github.com/vllm-project/vllm/issues/70573) [Bug]:

## Vanished this week

_Likely closed, PR merged, or dropped from top 100 by activity — worth spot-checking._

### Build / Install / Platform

- [Bug] [vllm-project/vllm#69350](https://github.com/vllm-project/vllm/issues/69350) [Bug]: FlashInfer 0.7.6rc1 compatibility blocked by cuDNN Frontend <1.33 cap

### Distributed / TP / PP / EP

- [Bug] [vllm-project/vllm#69320](https://github.com/vllm-project/vllm/issues/69320) [Bug]: Transformers backend: OmniASR fails at startup because `padding_mask` is kept on CPU but forwarded to `get_audio_features`

### New Model Integration

- [Feature] [vllm-project/vllm#69391](https://github.com/vllm-project/vllm/issues/69391) [Feature]: Add native block-diffusion support for Clover-35B-A3B-Preview
- [Feature] [vllm-project/vllm#69417](https://github.com/vllm-project/vllm/issues/69417) [Feature]: Support RWKV-7 (Goose) as a model plugin via the V1 Mamba state cache

### Quantization

- [no-prefix] [sgl-project/sglang#52506](https://github.com/sgl-project/sglang/issues/52506) DSPARK draft MoE crashes on SM120: HybridFp8NvFp4Config unconditionally uses TRT-LLM-gen (sm100-only cubins) for MTP layers
- [other] [sgl-project/sglang#52523](https://github.com/sgl-project/sglang/issues/52523) [NPU] [Roadmap] Optimization of GLM-5.2 (DSA / sparse-MLA) inference on Ascend NPU
- [other] [sgl-project/sglang#52574](https://github.com/sgl-project/sglang/issues/52574) [NPU] [Roadmap] DeepSeek-V4.1 Ascend Development & Optimization
- [Bug] [vllm-project/vllm#69377](https://github.com/vllm-project/vllm/issues/69377) [Bug][XPU][INC] ARK weight post-processing fragments the allocator (~9.5 GiB reserved, unused); Qwen3.6-27B-int4-AutoRound cannot boot on one 32 GB B70

### Sampling / Speculative Decoding

- [Bug] [sgl-project/sglang#52543](https://github.com/sgl-project/sglang/issues/52543) [Bug] multimodal_gen: Unfiltered `diffusers_kwargs` in `POST /v1/videos` allows validation bypass and GPU OOM
- [Perf] [vllm-project/vllm#69375](https://github.com/vllm-project/vllm/issues/69375) [Perf][Spec Decode] Support draft windows above 8 tokens in GDN/KDA spec-decode kernels (T=9 for DSpark, T=16 for DFlash/DSpine)
- [Performance] [vllm-project/vllm#69408](https://github.com/vllm-project/vllm/issues/69408) [Performance]: Parallel sampling (n>1) is 10–14% slower in v0.34.0 than v0.28.0; n=1 unchanged
- [Performance] [vllm-project/vllm#69418](https://github.com/vllm-project/vllm/issues/69418) [Performance]: Synchronized attention-page growth causes decode preemption on Qwen3.5 without MTP

### Uncategorized

- [Feature] [sgl-project/sglang#52555](https://github.com/sgl-project/sglang/issues/52555) [Feature] How to use DeepEP transfer Engram fragments likely DeepInfer?
