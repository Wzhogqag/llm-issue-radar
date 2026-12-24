# LLM Serving Issue Radar

_Last run: 2026-12-24T13:22+00:00_

**13 issues** — sgl-project/sglang: 6, vllm-project/vllm: 7 — 🆕 **13 new** since last run

## Contents

- [Scheduler / Batching](#scheduler--batching) — 3
- [Quantization](#quantization) — 3
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 2
- [New Model Integration](#new-model-integration) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 1
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 3

## Scheduler / Batching

### sgl-project/sglang

- [Bug] 🆕 [#61254](https://github.com/sgl-project/sglang/issues/61254) [Bug] mask_topk_ids: negative num_token_non_padded is cast to uint32 and silently disables the padding mask

### vllm-project/vllm

- [Bug] 🆕 [#77436](https://github.com/vllm-project/vllm/issues/77436) [Bug]: prefill_capacity_bound latches True at max_num_seqs limit, permanently disabling --prefill-schedule-interval and causing 3.45x throughput collapse
- [RFC] 🆕 [#77439](https://github.com/vllm-project/vllm/issues/77439) [RFC]: Hybrid models re-encode the whole video for every follow-up question; keep the encoder output tail instead

## Quantization

### sgl-project/sglang

- [Bug] 🆕 [#61255](https://github.com/sgl-project/sglang/issues/61255) [Bug] fused_k_indexer_norm_rope_store: out-of-range out_cache_loc writes a full page past the cache
- [other] 🆕 [#61212](https://github.com/sgl-project/sglang/issues/61212) [Tracking] GLM-5.4 MXFP4-FP8 on 8× H20: validated fixes and launch configuration

### vllm-project/vllm

- [Bug] 🆕 [#77527](https://github.com/vllm-project/vllm/issues/77527) [Bug]: BitsAndBytes MoE with TP>1 + expert parallel fails to load: expert weights sharded by global TP

## Distributed / TP / PP / EP

### sgl-project/sglang

- [Feature] 🆕 [#61269](https://github.com/sgl-project/sglang/issues/61269) [Feature] Expose model role alongside the active ForwardBatch for debugging

### vllm-project/vllm

- [Bug] 🆕 [#77531](https://github.com/vllm-project/vllm/issues/77531) [Bug]: Direct symmetric-memory DCP kernels `trap` after 1e8 spins; both our cold starts hit `direct DCP A2A timeout`

## New Model Integration

### vllm-project/vllm

- [RFC] 🆕 [#77437](https://github.com/vllm-project/vllm/issues/77437) [RFC]: auto mode for the Rust client in vllm bench serve

## Sampling / Speculative Decoding

### vllm-project/vllm

- [Feature] 🆕 [#77540](https://github.com/vllm-project/vllm/issues/77540) [Feature]: Expose per-dispatch batch metadata to optional worker-side observers in GPU Model Runner V2

## Serving / OpenAI API / Streaming

### sgl-project/sglang

- [Bug] 🆕 [#61262](https://github.com/sgl-project/sglang/issues/61262) [Bug] [CPU] fused_linear_sigmoid_mul silently mis-reads a strided post_mul_mat
- [Bug] 🆕 [#61256](https://github.com/sgl-project/sglang/issues/61256) [Bug] fused_q_indexer_rope_first_quant: out-of-range positions read past cos_sin_cache

### vllm-project/vllm

- [Bug] 🆕 [#77435](https://github.com/vllm-project/vllm/issues/77435) [Bug]: Rust frontend ignores string length bounds in Kimi K3 XTML tool arguments
