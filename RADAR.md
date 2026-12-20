# LLM Serving Issue Radar

_Last run: 2026-12-20T13:25+00:00_

**10 issues** — sgl-project/sglang: 2, vllm-project/vllm: 8 — 🆕 **10 new** since last run

## Contents

- [Scheduler / Batching](#scheduler--batching) — 2
- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 2
- [Attention Backend](#attention-backend) — 1
- [Quantization](#quantization) — 1
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 3
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 1

## Scheduler / Batching

### sgl-project/sglang

- [no-prefix] 🆕 ⚠no-prefix [#59884](https://github.com/sgl-project/sglang/issues/59884) Scheduler: a sibling refused with NO_TOKEN stays latched out after its leader publishes the shared prefix

### vllm-project/vllm

- [RFC] 🆕 [#75953](https://github.com/vllm-project/vllm/issues/75953) [RFC] Extend KVConnector for external KV memory backing

## KV Cache / Connector / PD Disagg

### vllm-project/vllm

- [Bug] 🆕 [#75969](https://github.com/vllm-project/vllm/issues/75969) [Bug]: NixlConnector P/D: blocking genNotif against dead remote agents stalls the KV transfer worker ~60s per call → EngineCore fatal (collective RPC deadline) → full DP-unit teardown
- [Bug] 🆕 [#75894](https://github.com/vllm-project/vllm/issues/75894) [Bug]: DFlash-2 speculative decoding disables sliding-window KV eviction for Muse Glimmer 1.5 — KV capacity drops 14.2x -> ~2x at 1M context

## Attention Backend

### vllm-project/vllm

- [Bug] 🆕 [#75912](https://github.com/vllm-project/vllm/issues/75912) [Bug]: DFlash2 draft pass hits CUDA illegal memory access in startup warmup at the 512-request max_num_active_seqs cap (Muse-Glimmer-1.5 + #75696)

## Quantization

### vllm-project/vllm

- [Performance] 🆕 [#75952](https://github.com/vllm-project/vllm/issues/75952) [Performance]: Validate UltraQuant strided KV writes across GPUs and serving workloads

## Distributed / TP / PP / EP

### sgl-project/sglang

- [Bug] 🆕 [#59908](https://github.com/sgl-project/sglang/issues/59908) [Bug] RotaryEmbedding crashes with RuntimeError or SIGFPE (0/0 integer division) on idle DP-Attention ranks under DpPaddingMode.SUM_LEN

### vllm-project/vllm

- [Bug] 🆕 [#75984](https://github.com/vllm-project/vllm/issues/75984) [Bug]: MuseGlimmer declares no embedding_fields, so an EPD encoder/consumer pair rejects every image with 400
- [Performance] 🆕 [#75976](https://github.com/vllm-project/vllm/issues/75976) [Performance]: Group mixed-dimension Matryoshka embeddings by width for L2 normalization

## Sampling / Speculative Decoding

### vllm-project/vllm

- [Bug] 🆕 [#75935](https://github.com/vllm-project/vllm/issues/75935) [Bug][Perf][V1] Dynamic speculative decoding does not resize or reclaim MambaManager speculative blocks when enable_prefix_caching=False
