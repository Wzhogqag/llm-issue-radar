# Weekly Trends — 2026-12-20

Window: 2026-12-14 → 2026-12-20 (7 snapshots)

**Totals:** 19 → 10  (10 appeared, 19 vanished)

## Movement by category

| Category | Start | End | Δ | Appeared | Vanished |
|---|---:|---:|---:|---:|---:|
| Attention Backend | 0 | 1 | +1 | 1 | 0 |
| Build / Install / Platform | 3 | 0 | -3 | 0 | 3 |
| Distributed / TP / PP / EP | 1 | 3 | +2 | 3 | 1 |
| KV Cache / Connector / PD Disagg | 3 | 2 | -1 | 2 | 3 |
| New Model Integration | 1 | 0 | -1 | 0 | 1 |
| Performance / Memory / OOM | 1 | 0 | -1 | 0 | 1 |
| Quantization | 3 | 1 | -2 | 1 | 3 |
| Sampling / Speculative Decoding | 1 | 1 | 0 | 1 | 1 |
| Scheduler / Batching | 3 | 2 | -1 | 2 | 3 |
| Serving / OpenAI API / Streaming | 3 | 0 | -3 | 0 | 3 |

## Appeared this week

### Attention Backend

- [Bug] [vllm-project/vllm#75912](https://github.com/vllm-project/vllm/issues/75912) [Bug]: DFlash2 draft pass hits CUDA illegal memory access in startup warmup at the 512-request max_num_active_seqs cap (Muse-Glimmer-1.5 + #75696)

### Distributed / TP / PP / EP

- [Bug] [sgl-project/sglang#59908](https://github.com/sgl-project/sglang/issues/59908) [Bug] RotaryEmbedding crashes with RuntimeError or SIGFPE (0/0 integer division) on idle DP-Attention ranks under DpPaddingMode.SUM_LEN
- [Performance] [vllm-project/vllm#75976](https://github.com/vllm-project/vllm/issues/75976) [Performance]: Group mixed-dimension Matryoshka embeddings by width for L2 normalization
- [Bug] [vllm-project/vllm#75984](https://github.com/vllm-project/vllm/issues/75984) [Bug]: MuseGlimmer declares no embedding_fields, so an EPD encoder/consumer pair rejects every image with 400

### KV Cache / Connector / PD Disagg

- [Bug] [vllm-project/vllm#75894](https://github.com/vllm-project/vllm/issues/75894) [Bug]: DFlash-2 speculative decoding disables sliding-window KV eviction for Muse Glimmer 1.5 — KV capacity drops 14.2x -> ~2x at 1M context
- [Bug] [vllm-project/vllm#75969](https://github.com/vllm-project/vllm/issues/75969) [Bug]: NixlConnector P/D: blocking genNotif against dead remote agents stalls the KV transfer worker ~60s per call → EngineCore fatal (collective RPC deadline) → full DP-unit teardown

### Quantization

- [Performance] [vllm-project/vllm#75952](https://github.com/vllm-project/vllm/issues/75952) [Performance]: Validate UltraQuant strided KV writes across GPUs and serving workloads

### Sampling / Speculative Decoding

- [Bug] [vllm-project/vllm#75935](https://github.com/vllm-project/vllm/issues/75935) [Bug][Perf][V1] Dynamic speculative decoding does not resize or reclaim MambaManager speculative blocks when enable_prefix_caching=False

### Scheduler / Batching

- [no-prefix] [sgl-project/sglang#59884](https://github.com/sgl-project/sglang/issues/59884) Scheduler: a sibling refused with NO_TOKEN stays latched out after its leader publishes the shared prefix
- [RFC] [vllm-project/vllm#75953](https://github.com/vllm-project/vllm/issues/75953) [RFC] Extend KVConnector for external KV memory backing

## Vanished this week

_Likely closed, PR merged, or dropped from top 100 by activity — worth spot-checking._

### Build / Install / Platform

- [RFC] [vllm-project/vllm#74188](https://github.com/vllm-project/vllm/issues/74188) [RFC]: Restore Triton top-k/top-p filtering on XPU after #66792
- [Bug] [vllm-project/vllm#74261](https://github.com/vllm-project/vllm/issues/74261) [Bug]: Rust frontend: `vllm-rs render` memory grows with the number of multimodal requests it prepares at once, and nothing bounds it
- [Bug] [vllm-project/vllm#74271](https://github.com/vllm-project/vllm/issues/74271) [Bug][ROCm]: `import vllm` makes triton-rocm's libtriton segfault when it loads afterwards

### Distributed / TP / PP / EP

- [Bug] [vllm-project/vllm#74192](https://github.com/vllm-project/vllm/issues/74192) [Bug]: Default `opencv` video decoder reads browser-recorded WebM at a wrong frame rate and samples too few frames

### KV Cache / Connector / PD Disagg

- [RFC] [vllm-project/vllm#74195](https://github.com/vllm-project/vllm/issues/74195) [RFC]: Unify MooncakeConnector startup configuration and report effective settings
- [RFC] [vllm-project/vllm#74238](https://github.com/vllm-project/vllm/issues/74238) [RFC]: [KV Connector] Align newly allocated decode KV blocks with prefill runs for NIXL pulls
- [RFC] [vllm-project/vllm#74253](https://github.com/vllm-project/vllm/issues/74253) [RFC] Decouple ReplaySSM rings from paged KV cache and support P/D disaggregation for GDN and Mamba2

### New Model Integration

- [Feature] [vllm-project/vllm#74250](https://github.com/vllm-project/vllm/issues/74250) [Feature]: Support inline compaction_trigger input items for Codex remote compaction v2

### Performance / Memory / OOM

- [no-prefix] [vllm-project/vllm#74189](https://github.com/vllm-project/vllm/issues/74189) Feature request: opt-in early pre-compile of the Triton driver stub at engine startup (avoids gcc OOM/segfault on low-memory machines)

### Quantization

- [other] [sgl-project/sglang#58049](https://github.com/sgl-project/sglang/issues/58049) [NPU] Follow-up: align FP8 SwiGLU clamp-before-SiLU and move npu_clipped_swiglu into sgl-kernel-npu
- [Bug] [vllm-project/vllm#74211](https://github.com/vllm-project/vllm/issues/74211) [Bug]: https://github.com/vllm-project/vllm/issues/new?template=bug.yml
- [Bug] [vllm-project/vllm#74215](https://github.com/vllm-project/vllm/issues/74215) [Bug]: torch.ops._C.gptq_shuffle: SIGFPE (exit 136) when bit == 0 — unguarded host division at q_gemm.cu:1491

### Sampling / Speculative Decoding

- [Bug] [vllm-project/vllm#74200](https://github.com/vllm-project/vllm/issues/74200) [Bug]: DynamicVideoBackend silently samples a single frame when the source fps is 0 but duration is known

### Scheduler / Batching

- [other] [sgl-project/sglang#58029](https://github.com/sgl-project/sglang/issues/58029) [CI] 5090-sm2 and 5090-sm5 hosts: nvidia-smi hangs in Install dependencies, every job times out after 20 min
- [RFC] [vllm-project/vllm#74197](https://github.com/vllm-project/vllm/issues/74197) [RFC]: Per-Iteration Prefill & Decode Scheduler Telemetry (--scheduler-iteration-telemetry)
- [Bug] [vllm-project/vllm#74260](https://github.com/vllm-project/vllm/issues/74260) [Bug]: GLM-5.3-Flash: the engine's per-item video budget disagrees with vllm-rs (scoped kwargs ignored, some frame counts exceed it)

### Serving / OpenAI API / Streaming

- [RFC] [sgl-project/sglang#57998](https://github.com/sgl-project/sglang/issues/57998) [RFC] EPD: Let Prefill provide the final multimodal prompt layout to Decode
- [Bug] [vllm-project/vllm#74196](https://github.com/vllm-project/vllm/issues/74196) [Bug]: Responses store is per API server process: with `--data-parallel-size > 1` or `--api-server-count > 1`, stored responses return 404 at random
- [Bug] [vllm-project/vllm#74293](https://github.com/vllm-project/vllm/issues/74293) [Bug]: MRV2 uses pinned host pointers directly for prompt embeddings on platforms with distinct UVA addresses
