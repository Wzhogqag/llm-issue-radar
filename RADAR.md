# LLM Serving Issue Radar

_Last run: 2026-12-30T13:23+00:00_

**5 issues** — sgl-project/sglang: 3, vllm-project/vllm: 2 — 🆕 **5 new** since last run

## Contents

- [Scheduler / Batching](#scheduler--batching) — 1
- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 1
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 1
- [New Model Integration](#new-model-integration) — 1
- [Build / Install / Platform](#build--install--platform) — 1

## Scheduler / Batching

### sgl-project/sglang

- [other] 🆕 [#63213](https://github.com/sgl-project/sglang/issues/63213) [CI] [NPU] The NPU nightly on main has failed every night since 2026-12-08 (22/22 runs); the GLM-5.3 32P PCP GPQA case is SIGKILLed on the prefill node

## KV Cache / Connector / PD Disagg

### sgl-project/sglang

- [RFC] 🆕 [#63156](https://github.com/sgl-project/sglang/issues/63156) [RFC] Unified & Pluggable Multimodal Embedding Cache Offload for Colocated and EPD Deployments

## Distributed / TP / PP / EP

### sgl-project/sglang

- [Bug] 🆕 [#63167](https://github.com/sgl-project/sglang/issues/63167) [Bug] `WeightExporter.send_weights_to_remote_instance()` aborts mid-loop without signaling destination `load_model_from_remote_instance_by_nccl()`, causing collective mismatch / NCCL hang

## New Model Integration

### vllm-project/vllm

- [Performance] 🆕 [#79070](https://github.com/vllm-project/vllm/issues/79070) [Performance] LoRA adapters with partial target coverage still execute LoRA kernels on every wrapped projection

## Build / Install / Platform

### vllm-project/vllm

- [Feature] 🆕 [#79010](https://github.com/vllm-project/vllm/issues/79010) [Feature]: Support optional JSON indentation in vllm bench serve
