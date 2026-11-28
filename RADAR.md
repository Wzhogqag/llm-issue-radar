# LLM Serving Issue Radar

_Last run: 2026-11-28T13:22+00:00_

**8 issues** — sgl-project/sglang: 4, vllm-project/vllm: 4 — 🆕 **8 new** since last run

## Contents

- [Scheduler / Batching](#scheduler--batching) — 1
- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 2
- [Attention Backend](#attention-backend) — 1
- [Quantization](#quantization) — 2
- [Performance / Memory / OOM](#performance--memory--oom) — 1
- [Build / Install / Platform](#build--install--platform) — 1

## Scheduler / Batching

### vllm-project/vllm

- [Bug] 🆕 [#70508](https://github.com/vllm-project/vllm/issues/70508) [Bug]: Missing multimodal encoder payload kills EngineCore instead of failing the request

## KV Cache / Connector / PD Disagg

### sgl-project/sglang

- [other] 🆕 [#53698](https://github.com/sgl-project/sglang/issues/53698) [PD][RFC] Versioned wire format for the PD control plane

### vllm-project/vllm

- [RFC] 🆕 [#70424](https://github.com/vllm-project/vllm/issues/70424) [RFC]: let the served model write its own KV cache from per-layer inputs

## Attention Backend

### vllm-project/vllm

- [RFC] 🆕 [#70505](https://github.com/vllm-project/vllm/issues/70505) [RFC][HiSparse]: Asymmetric residency priority for index-sharing sparse-MLA models: keep the owner layer's pages resident, host-read the share layers

## Quantization

### sgl-project/sglang

- [Bug] 🆕 [#53652](https://github.com/sgl-project/sglang/issues/53652) [Bug] ROCm Qwen3.5 MoE FP8: decode CUDA graph capture fails at batch size > 1
- [Feature] 🆕 [#53739](https://github.com/sgl-project/sglang/issues/53739) [Feature] AWQ: Decide fused-layer precision from the checkpoint's tensor manifest instead of `packed_modules_mapping`

## Performance / Memory / OOM

### sgl-project/sglang

- [Perf] 🆕 ⚠maintainer-authored [#53712](https://github.com/sgl-project/sglang/issues/53712) [Perf] hicache: copy-engine transfers for MiniMax-M3.1 host pool

## Build / Install / Platform

### vllm-project/vllm

- [Feature] 🆕 [#70492](https://github.com/vllm-project/vllm/issues/70492) [Feature]: Intel XPU batch invariant
