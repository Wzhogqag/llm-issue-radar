# LLM Serving Issue Radar

_Last run: 2026-12-17T13:25+00:00_

**7 issues** — sgl-project/sglang: 1, vllm-project/vllm: 6 — 🆕 **7 new** since last run

## Contents

- [Scheduler / Batching](#scheduler--batching) — 2
- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 3
- [New Model Integration](#new-model-integration) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 1

## Scheduler / Batching

### vllm-project/vllm

- [Performance] 🆕 [#75232](https://github.com/vllm-project/vllm/issues/75232) [Performance]: [Hybrid Mamba/GDN] --prefix-match-unit causes 0% hit & 2.5x-3.1x TTFT regression on sibling shared-prefix prompts (even with prefix_cache_retention_interval=None)
- [RFC] 🆕 [#75179](https://github.com/vllm-project/vllm/issues/75179) [RFC]: Hot reload for the multimodal Encoder and ECConnector in EPD serving

## KV Cache / Connector / PD Disagg

### vllm-project/vllm

- [Bug] 🆕 [#75269](https://github.com/vllm-project/vllm/issues/75269) [Bug]: Ling 3.0 KDA uses the wrong head_dim with the native transformers config
- [no-prefix] 🆕 ⚠no-prefix [#75228](https://github.com/vllm-project/vllm/issues/75228) Bind the embedded Mooncake bootstrap server to the host it already advertises
- [RFC] 🆕 [#75177](https://github.com/vllm-project/vllm/issues/75177) [RFC]: Hot reload for disaggregated prefill and decode (Phase 7 of #73184)

## New Model Integration

### sgl-project/sglang

- [Feature] 🆕 [#59117](https://github.com/sgl-project/sglang/issues/59117) [Feature] Support inline MP4 video input in Messages and Responses APIs

## Sampling / Speculative Decoding

### vllm-project/vllm

- [Bug] 🆕 [#75260](https://github.com/vllm-project/vllm/issues/75260) [Bug][Multimodal] A repeated identical image can return wrong content when its image span still has to be prefilled (first request is always correct)
