# Weekly Trends — 2026-12-13

Window: 2026-12-07 → 2026-12-13 (7 snapshots)

**Totals:** 15 → 27  (27 appeared, 15 vanished)

## Movement by category

| Category | Start | End | Δ | Appeared | Vanished |
|---|---:|---:|---:|---:|---:|
| Attention Backend | 2 | 1 | -1 | 1 | 2 |
| Distributed / TP / PP / EP | 3 | 3 | 0 | 3 | 3 |
| KV Cache / Connector / PD Disagg | 2 | 0 | -2 | 0 | 2 |
| New Model Integration | 1 | 0 | -1 | 0 | 1 |
| Performance / Memory / OOM | 0 | 1 | +1 | 1 | 0 |
| Quantization | 3 | 3 | 0 | 3 | 3 |
| Sampling / Speculative Decoding | 2 | 4 | +2 | 4 | 2 |
| Scheduler / Batching | 1 | 0 | -1 | 0 | 1 |
| Serving / OpenAI API / Streaming | 0 | 15 | +15 | 15 | 0 |
| Uncategorized | 1 | 0 | -1 | 0 | 1 |

## Appeared this week

### Attention Backend

- [Bug] [vllm-project/vllm#74004](https://github.com/vllm-project/vllm/issues/74004) [Bug]: indexer_k_quant_and_cache ignores k.stride(0), performs unaligned float2 loads, and bounds tokens by k.size(0) instead of slot_mapping.size(0)

### Distributed / TP / PP / EP

- [Bug] [sgl-project/sglang#57607](https://github.com/sgl-project/sglang/issues/57607) [Bug] [InferHunt] MinimaxM2Detector converts non-null tool arguments to null for nullable schemas
- [Bug] [sgl-project/sglang#57699](https://github.com/sgl-project/sglang/issues/57699) [Bug] row_parallel_weight_loader silently drops rows beyond tp_size × shard size
- [Bug] [vllm-project/vllm#73958](https://github.com/vllm-project/vllm/issues/73958) [Bug]: [InferHunt] Jina ranking incorrectly splits a scalar string into document and query characters

### Performance / Memory / OOM

- [Performance] [vllm-project/vllm#73942](https://github.com/vllm-project/vllm/issues/73942) [Performance]: Transcription audio decoding is ~26x slower since `auto` prefers torchcodec, capping STT request rate

### Quantization

- [Bug] [sgl-project/sglang#57605](https://github.com/sgl-project/sglang/issues/57605) [Bug] MXFP8 KV-cache and quantization Triton kernels suffer from non-pow2 `D` compile crash, negative-slot OOB writes, `int32` offset overflow (`>= 2^31`), and wide/empty grid failures
- [Bug] [sgl-project/sglang#57694](https://github.com/sgl-project/sglang/issues/57694) [Bug] HiCache D2H backup races row reuse: backup content can be silently torn (deterministic reproducer + production-config window measurements)
- [Bug] [vllm-project/vllm#73929](https://github.com/vllm-project/vllm/issues/73929) [Bug]: `--decode-context-parallel-size 2` with online `--quantization fp8` crashes at start-up: `SymmetricMemory does not support device type meta` (MLA DCP query-gather workspace on the meta device)

### Sampling / Speculative Decoding

- [Bug] [sgl-project/sglang#57599](https://github.com/sgl-project/sglang/issues/57599) [Bug] speculative/cache_locs: int32 offset overflows (CUDA IMA on >2^31 tables), topk>128 truncation, strided view bug, empty-batch crash, and Triton 3.3.0 compile error
- [no-prefix] [sgl-project/sglang#57602](https://github.com/sgl-project/sglang/issues/57602) Frontend `select` again scores choices with prompt tokens (#1257 recurred): greedy raises, default method can mis-pick or raise
- [Bug] [sgl-project/sglang#57641](https://github.com/sgl-project/sglang/issues/57641) [Bug] `--enable-lora-overlap-loading`: a `--pp-size 2` server exits and a `--tp-size 2` server hangs
- [Bug] [vllm-project/vllm#74002](https://github.com/vllm-project/vllm/issues/74002) [Bug]: compute_token_logprobs assumes unit inner stride on logits and token_ids, silently returning wrong logprobs on strided views

### Serving / OpenAI API / Streaming

- [Bug] [sgl-project/sglang#57606](https://github.com/sgl-project/sglang/issues/57606) [Bug] [InferHunt] Harmony parser drops tool calls when JSON arguments contain an unmatched literal `<|`
- [Bug] [sgl-project/sglang#57608](https://github.com/sgl-project/sglang/issues/57608) [Bug] [InferHunt] Responses API structured output raises AttributeError when Muse passes a ResponseFormat instance to chat validation
- [Bug] [sgl-project/sglang#57609](https://github.com/sgl-project/sglang/issues/57609) [Bug] [InferHunt] Harmony streaming emits analysis-channel tool arguments as reasoning before the call terminator
- [Bug] [sgl-project/sglang#57610](https://github.com/sgl-project/sglang/issues/57610) [Bug] [InferHunt] MiniMax M3 streaming parser corrupts nested tool arguments with repeated tag names
- [Bug] [sgl-project/sglang#57611](https://github.com/sgl-project/sglang/issues/57611) [Bug] [InferHunt] Cohere Command 4 non-streaming parser silently drops subsequent action blocks
- [Bug] [sgl-project/sglang#57613](https://github.com/sgl-project/sglang/issues/57613) [Bug] [InferHunt] MiniMax M3 streaming converts JSON null to a string for nullable string parameters
- [Bug] [sgl-project/sglang#57614](https://github.com/sgl-project/sglang/issues/57614) [Bug] [InferHunt] ResponseParser prematurely commits shorter overlapping delimiters across streaming chunks
- [Bug] [sgl-project/sglang#57615](https://github.com/sgl-project/sglang/issues/57615) [Bug] [InferHunt] Automatic parser detection fails on dictionary-valued Hugging Face chat templates
- [Feature] [sgl-project/sglang#57695](https://github.com/sgl-project/sglang/issues/57695) [Feature] decisions: Fold single-token case and leading-space variants for yes_no scoring (fixes Qwen4 / multimodal Qwen3.8 label_mass collapse)
- [Bug] [vllm-project/vllm#73940](https://github.com/vllm-project/vllm/issues/73940) [Bug]: Non-streaming `/v1/chat/completions/derender` rejects a `/inference/v1/generate` answer aborted before its first token (HTTP 400 "choice 0 has empty or null token_ids")
- [Bug] [vllm-project/vllm#73947](https://github.com/vllm-project/vllm/issues/73947) [Bug]: gRPC server and run-batch log hf_token and api_key in plain text
- [Bug] [vllm-project/vllm#73949](https://github.com/vllm-project/vllm/issues/73949) [Bug]: bench serve drops streaming latency percentiles with --skip-tokenizer-init
- [Bug] [vllm-project/vllm#73955](https://github.com/vllm-project/vllm/issues/73955) [Bug]: [InferHunt] Hermes streaming parser mistakes a nested argument named `name` for the tool name
- [Bug] [vllm-project/vllm#73956](https://github.com/vllm-project/vllm/issues/73956) [Bug]: [InferHunt] Llama 4 non-streaming Pythonic parser rejects tool names and first keyword arguments beginning with `_`
- [Bug] [vllm-project/vllm#73957](https://github.com/vllm-project/vllm/issues/73957) [Bug]: [InferHunt] Beam parser raises AttributeError for named custom tools in the Responses API

## Vanished this week

_Likely closed, PR merged, or dropped from top 100 by activity — worth spot-checking._

### Attention Backend

- [RFC] [sgl-project/sglang#55951](https://github.com/sgl-project/sglang/issues/55951) [RFC] Resident Block-Sparse Split-KV Attention for Hopper dLLM Block Extend
- [RFC] [vllm-project/vllm#72415](https://github.com/vllm-project/vllm/issues/72415) [RFC] Resident Paged Block-Sparse FA4 Dispatch for DiffusionGemma on Hopper

### Distributed / TP / PP / EP

- [RFC] [vllm-project/vllm#72416](https://github.com/vllm-project/vllm/issues/72416) [RFC]: Inference re-transmit for sharded weight transfer: a worker pulls from a worker
- [other] [vllm-project/vllm#72417](https://github.com/vllm-project/vllm/issues/72417) [Chore]: Burn down the ty baseline
- [RFC] [vllm-project/vllm#72471](https://github.com/vllm-project/vllm/issues/72471) [RFC]: Direct GPU-to-GPU writes for Radeon RDNA4

### KV Cache / Connector / PD Disagg

- [Feature] [sgl-project/sglang#55922](https://github.com/sgl-project/sglang/issues/55922) [Feature] [RFC] Add an optional MFlashKV backend to the SGLang Unified Cache Linker
- [RFC] [vllm-project/vllm#72414](https://github.com/vllm-project/vllm/issues/72414) [RFC]: NixlConnector — bound prefiller KV pinning so one backed-up decoder cannot stall a shared prefiller

### New Model Integration

- [Feature] [sgl-project/sglang#55925](https://github.com/sgl-project/sglang/issues/55925) [Feature] Evaluate MFlashKV integration for SSD-backed KV caching

### Quantization

- [no-prefix] [sgl-project/sglang#55996](https://github.com/sgl-project/sglang/issues/55996) NPU Model Coverage & Automated Validation
- [Bug] [vllm-project/vllm#72398](https://github.com/vllm-project/vllm/issues/72398) [Bug][Batch Invariance] Muse Spark Open is not batch-invariant under VLLM_BATCH_INVARIANT=1
- [Bug] [vllm-project/vllm#72477](https://github.com/vllm-project/vllm/issues/72477) [Bug]: _quantize_pad_fp8_kernel overflows int32 token-stride offsets (s * stride_xs and s * stride_ys)

### Sampling / Speculative Decoding

- [RFC] [vllm-project/vllm#72387](https://github.com/vllm-project/vllm/issues/72387) [RFC]: Support `thinking_temperature` for separate thinking and answer sampling
- [Bug] [vllm-project/vllm#72390](https://github.com/vllm-project/vllm/issues/72390) [Bug]: Startup hangs in FlashInfer attention warmup with TP>1 + PP>1 + speculative decoding

### Scheduler / Batching

- [RFC] [sgl-project/sglang#55997](https://github.com/sgl-project/sglang/issues/55997) [RFC] Expert-Aware Decode Batching for Paged Experts

### Uncategorized

- [Feature] [sgl-project/sglang#55958](https://github.com/sgl-project/sglang/issues/55958) [Feature] Keenable as an opt-in SGLANG_WEB_SEARCH_PROVIDER for built-in web search
