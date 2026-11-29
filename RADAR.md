# LLM Serving Issue Radar

_Last run: 2026-11-29T13:22+00:00_

**11 issues** — sgl-project/sglang: 1, vllm-project/vllm: 10 — 🆕 **11 new** since last run

## Contents

- [Quantization](#quantization) — 3
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 5
- [New Model Integration](#new-model-integration) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 2

## Quantization

### sgl-project/sglang

- [Feature] 🆕 [#53791](https://github.com/sgl-project/sglang/issues/53791) [Feature][NPU] Support MemFabric-backed Engram host offload on Ascend A3/A5

### vllm-project/vllm

- [Bug] 🆕 [#70591](https://github.com/vllm-project/vllm/issues/70591) [Bug] DeepSeek-V4-Flash-Vision-Exp hangs at vision encoder cache profiling on 2x GB10 (sm_121) TP=2
- [RFC] 🆕 [#70539](https://github.com/vllm-project/vllm/issues/70539) [RFC]: Landing QuACK kernels in vLLM

## Distributed / TP / PP / EP

### vllm-project/vllm

- [Bug] 🆕 [#70628](https://github.com/vllm-project/vllm/issues/70628) [Bug]: LoRA on NemotronH latent-MoE projections (fc1_latent_proj / fc2_latent_proj) loads silently and is never applied
- [Bug] 🆕 [#70625](https://github.com/vllm-project/vllm/issues/70625) [Bug] StatelessProcessGroup.all_reduce silently ignores unsupported ReduceOp (e.g., ReduceOp.AVG), returning unreduced rank-0 tensor without error
- [Bug] 🆕 [#70568](https://github.com/vllm-project/vllm/issues/70568) [Bug]: fused_a_gemm_kernel (dsv3_fused_a_gemm.cu): all 32 lanes of warp 4 run mbarrier.init on the same barriers
- [Bug] 🆕 [#70559](https://github.com/vllm-project/vllm/issues/70559) [Bug]: ExampleConnector: a prompt one token longer than a stored block-aligned prompt takes the server down (negative matched-token count, or a load of a folder that was never stored)
- [Bug] 🆕 [#70537](https://github.com/vllm-project/vllm/issues/70537) [Bug]:  Qwen3.8-Flash-Next BF16 fails to load on v0.34.0 (input_mix_weight_down_block_inject.weight.2 not initialized)

## New Model Integration

### vllm-project/vllm

- [Bug] 🆕 [#70574](https://github.com/vllm-project/vllm/issues/70574) [Bug]: vllm bench serve accepts --goodput e2el for pooling but omits request goodput

## Sampling / Speculative Decoding

### vllm-project/vllm

- [Bug] 🆕 [#70573](https://github.com/vllm-project/vllm/issues/70573) [Bug]:
- [Bug] 🆕 [#70538](https://github.com/vllm-project/vllm/issues/70538) [Bug]: DFlash2 probabilistic drafting emits runs of token 0 ("!!!!") on Qwen3.8-27B; 31840cf safety guards never landed
