# LLM Serving Issue Radar

_Last run: 2026-12-15T13:26+00:00_

**13 issues** — sgl-project/sglang: 3, vllm-project/vllm: 10 — 🆕 **13 new** since last run

## Contents

- [Scheduler / Batching](#scheduler--batching) — 2
- [Attention Backend](#attention-backend) — 1
- [Quantization](#quantization) — 2
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 1
- [New Model Integration](#new-model-integration) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 4
- [Performance / Memory / OOM](#performance--memory--oom) — 1
- [Build / Install / Platform](#build--install--platform) — 1

## Scheduler / Batching

### sgl-project/sglang

- [Bug] 🆕 [#58450](https://github.com/sgl-project/sglang/issues/58450) [Bug] UnifiedRadixCache.release_host_resources() destroys host pools without waiting for _fenced_write_acks
- [Bug] 🆕 [#58443](https://github.com/sgl-project/sglang/issues/58443) [Bug] get_scheduler_metadata silently accepts negative cache_seqlens at plan time

## Attention Backend

### vllm-project/vllm

- [Bug] 🆕 [#74596](https://github.com/vllm-project/vllm/issues/74596) [Bug]: causal_conv1d_fn() calls .resize_() on caller metadata.batch_ptr inside Triton grid(META)

## Quantization

### vllm-project/vllm

- [Bug] 🆕 [#74630](https://github.com/vllm-project/vllm/issues/74630) [Bug]: CompressedTensorsWNA8O8Int._take_act_scale() breaks CUDA Graph pointer stability on reload_weights()
- [RFC] 🆕 [#74552](https://github.com/vllm-project/vllm/issues/74552) [RFC]: Expert-wise MoE offloading on NVLink-C2C coherent systems (GH200 / GB200) with NUMA-placed expert tensors

## Distributed / TP / PP / EP

### vllm-project/vllm

- [Bug] 🆕 [#74632](https://github.com/vllm-project/vllm/issues/74632) [Bug][XPU]: pipeline parallelism hangs during engine start-up in the default graphs mode

## New Model Integration

### vllm-project/vllm

- [RFC] 🆕 [#74604](https://github.com/vllm-project/vllm/issues/74604) [RFC]: Add Heterogeneous runner to vllm-ci

## Sampling / Speculative Decoding

### vllm-project/vllm

- [Bug] 🆕 [#74634](https://github.com/vllm-project/vllm/issues/74634) [Bug]: Qwen4Exp MTP drafter reads every checkpoint shard (target experts included) at load time
- [Bug] 🆕 [#74562](https://github.com/vllm-project/vllm/issues/74562) [Bug]: FlexAttention hits the dynamo recompile limit on Gemma 3 (sliding-window + full layers)
- [Bug] 🆕 [#74612](https://github.com/vllm-project/vllm/issues/74612) [Bug]: Mamba checkpoint missing from CPU cache after async MTP decode
- [no-prefix] 🆕 ⚠no-prefix [#74618](https://github.com/vllm-project/vllm/issues/74618) Follow-up to #70767: structured output and BOS-sensitivity — regression and opt-in mitigation

## Performance / Memory / OOM

### sgl-project/sglang

- [no-prefix] 🆕 ⚠no-prefix [#58440](https://github.com/sgl-project/sglang/issues/58440) DeepSeek-V4.1-Flash-1214: BOS-sensitive short-context collapse — regression and opt-in mitigation

## Build / Install / Platform

### vllm-project/vllm

- [Bug] 🆕 [#74610](https://github.com/vllm-project/vllm/issues/74610) [Bug]: [CPU Backend] ARM auto binding assumes no SMT and shares reserved physical cores with workers
