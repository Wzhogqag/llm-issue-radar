# LLM Serving Issue Radar

_Last run: 2026-12-14T13:28+00:00_

**19 issues** — sgl-project/sglang: 3, vllm-project/vllm: 16 — 🆕 **19 new** since last run

## Contents

- [Scheduler / Batching](#scheduler--batching) — 3
- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 3
- [Quantization](#quantization) — 3
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 1
- [New Model Integration](#new-model-integration) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 1
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 3
- [Performance / Memory / OOM](#performance--memory--oom) — 1
- [Build / Install / Platform](#build--install--platform) — 3

## Scheduler / Batching

### sgl-project/sglang

- [other] 🆕 ⚠maintainer-authored [#58029](https://github.com/sgl-project/sglang/issues/58029) [CI] 5090-sm2 and 5090-sm5 hosts: nvidia-smi hangs in Install dependencies, every job times out after 20 min

### vllm-project/vllm

- [Bug] 🆕 [#74260](https://github.com/vllm-project/vllm/issues/74260) [Bug]: GLM-5.3-Flash: the engine's per-item video budget disagrees with vllm-rs (scoped kwargs ignored, some frame counts exceed it)
- [RFC] 🆕 [#74197](https://github.com/vllm-project/vllm/issues/74197) [RFC]: Per-Iteration Prefill & Decode Scheduler Telemetry (--scheduler-iteration-telemetry)

## KV Cache / Connector / PD Disagg

### vllm-project/vllm

- [RFC] 🆕 [#74253](https://github.com/vllm-project/vllm/issues/74253) [RFC] Decouple ReplaySSM rings from paged KV cache and support P/D disaggregation for GDN and Mamba2
- [RFC] 🆕 [#74238](https://github.com/vllm-project/vllm/issues/74238) [RFC]: [KV Connector] Align newly allocated decode KV blocks with prefill runs for NIXL pulls
- [RFC] 🆕 [#74195](https://github.com/vllm-project/vllm/issues/74195) [RFC]: Unify MooncakeConnector startup configuration and report effective settings

## Quantization

### sgl-project/sglang

- [other] 🆕 [#58049](https://github.com/sgl-project/sglang/issues/58049) [NPU] Follow-up: align FP8 SwiGLU clamp-before-SiLU and move npu_clipped_swiglu into sgl-kernel-npu

### vllm-project/vllm

- [Bug] 🆕 [#74215](https://github.com/vllm-project/vllm/issues/74215) [Bug]: torch.ops._C.gptq_shuffle: SIGFPE (exit 136) when bit == 0 — unguarded host division at q_gemm.cu:1491
- [Bug] 🆕 [#74211](https://github.com/vllm-project/vllm/issues/74211) [Bug]: https://github.com/vllm-project/vllm/issues/new?template=bug.yml

## Distributed / TP / PP / EP

### vllm-project/vllm

- [Bug] 🆕 [#74192](https://github.com/vllm-project/vllm/issues/74192) [Bug]: Default `opencv` video decoder reads browser-recorded WebM at a wrong frame rate and samples too few frames

## New Model Integration

### vllm-project/vllm

- [Feature] 🆕 [#74250](https://github.com/vllm-project/vllm/issues/74250) [Feature]: Support inline compaction_trigger input items for Codex remote compaction v2

## Sampling / Speculative Decoding

### vllm-project/vllm

- [Bug] 🆕 [#74200](https://github.com/vllm-project/vllm/issues/74200) [Bug]: DynamicVideoBackend silently samples a single frame when the source fps is 0 but duration is known

## Serving / OpenAI API / Streaming

### sgl-project/sglang

- [RFC] 🆕 [#57998](https://github.com/sgl-project/sglang/issues/57998) [RFC] EPD: Let Prefill provide the final multimodal prompt layout to Decode

### vllm-project/vllm

- [Bug] 🆕 [#74293](https://github.com/vllm-project/vllm/issues/74293) [Bug]: MRV2 uses pinned host pointers directly for prompt embeddings on platforms with distinct UVA addresses
- [Bug] 🆕 [#74196](https://github.com/vllm-project/vllm/issues/74196) [Bug]: Responses store is per API server process: with `--data-parallel-size > 1` or `--api-server-count > 1`, stored responses return 404 at random

## Performance / Memory / OOM

### vllm-project/vllm

- [no-prefix] 🆕 ⚠no-prefix [#74189](https://github.com/vllm-project/vllm/issues/74189) Feature request: opt-in early pre-compile of the Triton driver stub at engine startup (avoids gcc OOM/segfault on low-memory machines)

## Build / Install / Platform

### vllm-project/vllm

- [Bug] 🆕 [#74271](https://github.com/vllm-project/vllm/issues/74271) [Bug][ROCm]: `import vllm` makes triton-rocm's libtriton segfault when it loads afterwards
- [Bug] 🆕 [#74261](https://github.com/vllm-project/vllm/issues/74261) [Bug]: Rust frontend: `vllm-rs render` memory grows with the number of multimodal requests it prepares at once, and nothing bounds it
- [RFC] 🆕 [#74188](https://github.com/vllm-project/vllm/issues/74188) [RFC]: Restore Triton top-k/top-p filtering on XPU after #66792
