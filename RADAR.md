# LLM Serving Issue Radar

_Last run: 2026-12-12T13:24+00:00_

**6 issues** — sgl-project/sglang: 3, vllm-project/vllm: 3 — 🆕 **6 new** since last run

## Contents

- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 1
- [Quantization](#quantization) — 1
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 1
- [New Model Integration](#new-model-integration) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 1
- [Performance / Memory / OOM](#performance--memory--oom) — 1

## KV Cache / Connector / PD Disagg

### sgl-project/sglang

- [Feature] 🆕 [#57482](https://github.com/sgl-project/sglang/issues/57482) [Feature] Hidden states for radix-cache hits (or a per-request cache bypass) with --enable-return-aux-hidden-states

## Quantization

### sgl-project/sglang

- [no-prefix] 🆕 ⚠no-prefix [#57431](https://github.com/sgl-project/sglang/issues/57431) # [Bug] DeepSeek-V4.1 SWA cache on H200 skips reference FP8 G32 rounding on RoPE channels

## Distributed / TP / PP / EP

### vllm-project/vllm

- [Bug] 🆕 [#73745](https://github.com/vllm-project/vllm/issues/73745) [Bug]: MultiprocExecutor deadlocks after 11 failed all-rank collective_rpc calls (unread stale replies fill worker_response_mq)

## New Model Integration

### vllm-project/vllm

- [RFC] 🆕 [#73816](https://github.com/vllm-project/vllm/issues/73816) [RFC]: Add VisionWeave（a promising token reduction method in mllm） support to vLLM

## Sampling / Speculative Decoding

### vllm-project/vllm

- [Bug] 🆕 [#73786](https://github.com/vllm-project/vllm/issues/73786) [Bug]: Duplicate tensor keys across shards are resolved silently, and the winner disagrees with weight_map

## Performance / Memory / OOM

### sgl-project/sglang

- [Bug] 🆕 [#57486](https://github.com/sgl-project/sglang/issues/57486) [Bug] Mori PD transfer backend accepts unauthenticated REGISTER/TRANSFER control messages and unbounded memory-descriptor lists on the prefill rank socket
