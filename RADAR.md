# LLM Serving Issue Radar

_Last run: 2026-12-13T13:24+00:00_

**27 issues** — sgl-project/sglang: 16, vllm-project/vllm: 11 — 🆕 **27 new** since last run

## Contents

- [Attention Backend](#attention-backend) — 1
- [Quantization](#quantization) — 3
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 3
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 4
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 15
- [Performance / Memory / OOM](#performance--memory--oom) — 1

## Attention Backend

### vllm-project/vllm

- [Bug] 🆕 [#74004](https://github.com/vllm-project/vllm/issues/74004) [Bug]: indexer_k_quant_and_cache ignores k.stride(0), performs unaligned float2 loads, and bounds tokens by k.size(0) instead of slot_mapping.size(0)

## Quantization

### sgl-project/sglang

- [Bug] 🆕 [#57694](https://github.com/sgl-project/sglang/issues/57694) [Bug] HiCache D2H backup races row reuse: backup content can be silently torn (deterministic reproducer + production-config window measurements)
- [Bug] 🆕 [#57605](https://github.com/sgl-project/sglang/issues/57605) [Bug] MXFP8 KV-cache and quantization Triton kernels suffer from non-pow2 `D` compile crash, negative-slot OOB writes, `int32` offset overflow (`>= 2^31`), and wide/empty grid failures

### vllm-project/vllm

- [Bug] 🆕 [#73929](https://github.com/vllm-project/vllm/issues/73929) [Bug]: `--decode-context-parallel-size 2` with online `--quantization fp8` crashes at start-up: `SymmetricMemory does not support device type meta` (MLA DCP query-gather workspace on the meta device)

## Distributed / TP / PP / EP

### sgl-project/sglang

- [Bug] 🆕 [#57699](https://github.com/sgl-project/sglang/issues/57699) [Bug] row_parallel_weight_loader silently drops rows beyond tp_size × shard size
- [Bug] 🆕 [#57607](https://github.com/sgl-project/sglang/issues/57607) [Bug] [InferHunt] MinimaxM2Detector converts non-null tool arguments to null for nullable schemas

### vllm-project/vllm

- [Bug] 🆕 [#73958](https://github.com/vllm-project/vllm/issues/73958) [Bug]: [InferHunt] Jina ranking incorrectly splits a scalar string into document and query characters

## Sampling / Speculative Decoding

### sgl-project/sglang

- [Bug] 🆕 [#57641](https://github.com/sgl-project/sglang/issues/57641) [Bug] `--enable-lora-overlap-loading`: a `--pp-size 2` server exits and a `--tp-size 2` server hangs
- [Bug] 🆕 [#57599](https://github.com/sgl-project/sglang/issues/57599) [Bug] speculative/cache_locs: int32 offset overflows (CUDA IMA on >2^31 tables), topk>128 truncation, strided view bug, empty-batch crash, and Triton 3.3.0 compile error
- [no-prefix] 🆕 ⚠no-prefix [#57602](https://github.com/sgl-project/sglang/issues/57602) Frontend `select` again scores choices with prompt tokens (#1257 recurred): greedy raises, default method can mis-pick or raise

### vllm-project/vllm

- [Bug] 🆕 [#74002](https://github.com/vllm-project/vllm/issues/74002) [Bug]: compute_token_logprobs assumes unit inner stride on logits and token_ids, silently returning wrong logprobs on strided views

## Serving / OpenAI API / Streaming

### sgl-project/sglang

- [Bug] 🆕 [#57615](https://github.com/sgl-project/sglang/issues/57615) [Bug] [InferHunt] Automatic parser detection fails on dictionary-valued Hugging Face chat templates
- [Bug] 🆕 [#57614](https://github.com/sgl-project/sglang/issues/57614) [Bug] [InferHunt] ResponseParser prematurely commits shorter overlapping delimiters across streaming chunks
- [Bug] 🆕 [#57613](https://github.com/sgl-project/sglang/issues/57613) [Bug] [InferHunt] MiniMax M3 streaming converts JSON null to a string for nullable string parameters
- [Bug] 🆕 [#57611](https://github.com/sgl-project/sglang/issues/57611) [Bug] [InferHunt] Cohere Command 4 non-streaming parser silently drops subsequent action blocks
- [Bug] 🆕 [#57610](https://github.com/sgl-project/sglang/issues/57610) [Bug] [InferHunt] MiniMax M3 streaming parser corrupts nested tool arguments with repeated tag names
- [Bug] 🆕 [#57609](https://github.com/sgl-project/sglang/issues/57609) [Bug] [InferHunt] Harmony streaming emits analysis-channel tool arguments as reasoning before the call terminator
- [Bug] 🆕 [#57608](https://github.com/sgl-project/sglang/issues/57608) [Bug] [InferHunt] Responses API structured output raises AttributeError when Muse passes a ResponseFormat instance to chat validation
- [Bug] 🆕 [#57606](https://github.com/sgl-project/sglang/issues/57606) [Bug] [InferHunt] Harmony parser drops tool calls when JSON arguments contain an unmatched literal `<|`
- [Feature] 🆕 [#57695](https://github.com/sgl-project/sglang/issues/57695) [Feature] decisions: Fold single-token case and leading-space variants for yes_no scoring (fixes Qwen4 / multimodal Qwen3.8 label_mass collapse)

### vllm-project/vllm

- [Bug] 🆕 [#73957](https://github.com/vllm-project/vllm/issues/73957) [Bug]: [InferHunt] Beam parser raises AttributeError for named custom tools in the Responses API
- [Bug] 🆕 [#73956](https://github.com/vllm-project/vllm/issues/73956) [Bug]: [InferHunt] Llama 4 non-streaming Pythonic parser rejects tool names and first keyword arguments beginning with `_`
- [Bug] 🆕 [#73955](https://github.com/vllm-project/vllm/issues/73955) [Bug]: [InferHunt] Hermes streaming parser mistakes a nested argument named `name` for the tool name
- [Bug] 🆕 [#73949](https://github.com/vllm-project/vllm/issues/73949) [Bug]: bench serve drops streaming latency percentiles with --skip-tokenizer-init
- [Bug] 🆕 [#73947](https://github.com/vllm-project/vllm/issues/73947) [Bug]: gRPC server and run-batch log hf_token and api_key in plain text
- [Bug] 🆕 [#73940](https://github.com/vllm-project/vllm/issues/73940) [Bug]: Non-streaming `/v1/chat/completions/derender` rejects a `/inference/v1/generate` answer aborted before its first token (HTTP 400 "choice 0 has empty or null token_ids")

## Performance / Memory / OOM

### vllm-project/vllm

- [Performance] 🆕 [#73942](https://github.com/vllm-project/vllm/issues/73942) [Performance]: Transcription audio decoding is ~26x slower since `auto` prefers torchcodec, capping STT request rate
