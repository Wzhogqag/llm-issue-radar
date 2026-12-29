# LLM Serving Issue Radar

_Last run: 2026-12-29T13:23+00:00_

**8 issues** — sgl-project/sglang: 2, vllm-project/vllm: 6 — 🆕 **8 new** since last run

## Contents

- [Scheduler / Batching](#scheduler--batching) — 1
- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 2
- [Quantization](#quantization) — 1
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 3
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 1

## Scheduler / Batching

### vllm-project/vllm

- [RFC] 🆕 [#78748](https://github.com/vllm-project/vllm/issues/78748) [RFC]: Cache-aware UniBoost for V1 prefill admission with optional adaptive gamma

## KV Cache / Connector / PD Disagg

### sgl-project/sglang

- [Feature] 🆕 [#62859](https://github.com/sgl-project/sglang/issues/62859) [Feature] Request checkpointing and live migration

### vllm-project/vllm

- [Bug] 🆕 [#78714](https://github.com/vllm-project/vllm/issues/78714) [Bug]: NixlBaseConnectorWorker.shutdown() calls executor.shutdown(wait=False) before deregister_memory(), racing with in-flight _nixl_handshake threads

## Quantization

### vllm-project/vllm

- [Bug] 🆕 [#78776](https://github.com/vllm-project/vllm/issues/78776) [Bug]: [Weight Loader] NemotronH_Nano_VL_V2.load_weights discards submodule loaded_params and returns None, bypassing DefaultModelLoader missing-weight checks

## Distributed / TP / PP / EP

### vllm-project/vllm

- [Bug] 🆕 [#78775](https://github.com/vllm-project/vllm/issues/78775) [Bug]: Mistral 5 indexer heads are not padded when VLLM_USE_DEEP_GEMM=0, but scoring still uses DeepGEMM
- [Bug] 🆕 [#78769](https://github.com/vllm-project/vllm/issues/78769) [Bug]: Molmo2 ImagePoolingAttention crashes on first forward when tensor parallel size > num_key_value_heads
- [Feature] 🆕 [#78689](https://github.com/vllm-project/vllm/issues/78689) [Feature]: [EPD] Skip downloading language-only Hub shards for --mm-encoder-only

## Serving / OpenAI API / Streaming

### sgl-project/sglang

- [Bug] 🆕 [#62870](https://github.com/sgl-project/sglang/issues/62870) [Bug] [OpenAI] DecisionRequest.questions has no upper length bound, allowing request amplification on /v1/decisions
