# LLM Serving Issue Radar

_Last run: 2026-12-25T13:22+00:00_

**7 issues** — sgl-project/sglang: 1, vllm-project/vllm: 6 — 🆕 **7 new** since last run

## Contents

- [Scheduler / Batching](#scheduler--batching) — 1
- [Quantization](#quantization) — 2
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 1
- [Performance / Memory / OOM](#performance--memory--oom) — 1
- [Build / Install / Platform](#build--install--platform) — 1

## Scheduler / Batching

### vllm-project/vllm

- [Feature] 🆕 [#77840](https://github.com/vllm-project/vllm/issues/77840) [Feature]: Move weights to CPU only under GPU memory pressure and restore them when demand falls

## Quantization

### vllm-project/vllm

- [Bug] 🆕 [#77799](https://github.com/vllm-project/vllm/issues/77799) [Bug]: BitsAndBytes in-flight loader shards k_proj/v_proj by TP when KV heads are replicated (tp_size > num_kv_heads), crashing model load
- [Bug] 🆕 [#77749](https://github.com/vllm-project/vllm/issues/77749) [Bug] Qwen4-35B-A3B BF16 produces incorrect visual understanding even on solid-color images, while Transformers works correctly

## Distributed / TP / PP / EP

### vllm-project/vllm

- [Bug] 🆕 [#77796](https://github.com/vllm-project/vllm/issues/77796) [Bug]: [Multimodal] EmbeddingGemma2MultiModalProcessor does not reject num_frames nested inside videos_kwargs

## Sampling / Speculative Decoding

### vllm-project/vllm

- [RFC] 🆕 [#77779](https://github.com/vllm-project/vllm/issues/77779) [RFC] Target-Aware Draft Attention for Speculative Decoding

## Performance / Memory / OOM

### sgl-project/sglang

- [Feature] 🆕 [#61471](https://github.com/sgl-project/sglang/issues/61471) [Feature] Avoid eager-decode cliff from default cuda_graph_max_bs_decode=8 on <20 GB GPUs

## Build / Install / Platform

### vllm-project/vllm

- [Bug] 🆕 [#77852](https://github.com/vllm-project/vllm/issues/77852) [Bug]: DeepSeek-V4.1 Engram CPU offload stalls during TP=4 startup
