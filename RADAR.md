# LLM Serving Issue Radar

_Last run: 2026-12-02T13:29+00:00_

**15 issues** — sgl-project/sglang: 4, vllm-project/vllm: 11 — 🆕 **15 new** since last run

## Contents

- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 2
- [Attention Backend](#attention-backend) — 1
- [Quantization](#quantization) — 1
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 1
- [New Model Integration](#new-model-integration) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 2
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 5
- [Performance / Memory / OOM](#performance--memory--oom) — 1
- [Build / Install / Platform](#build--install--platform) — 1

## KV Cache / Connector / PD Disagg

### sgl-project/sglang

- [Feature] 🆕 [#54655](https://github.com/sgl-project/sglang/issues/54655) [Feature] PD disaggregation: allow prefill requests with bootstrap_room and unset bootstrap_host

### vllm-project/vllm

- [Bug] 🆕 [#71281](https://github.com/vllm-project/vllm/issues/71281) [Bug][KV Connector] Mooncake PD with one-sided MTP derives incompatible hybrid KV layouts

## Attention Backend

### vllm-project/vllm

- [Feature] 🆕 [#71222](https://github.com/vllm-project/vllm/issues/71222) [Feature]: Step5 (stepfun-ai/Step-5-Preview) DSA attention backend rejects SM120 — three gates, one of them in FlashInfer

## Quantization

### sgl-project/sglang

- [Bug] 🆕 [#54713](https://github.com/sgl-project/sglang/issues/54713) [Bug] Dense AWQ Marlin GEMM intermittently returns incorrect results on SM86

## Distributed / TP / PP / EP

### vllm-project/vllm

- [other] 🆕 [#71213](https://github.com/vllm-project/vllm/issues/71213) [XPU] Track Ray release containing ray-project/ray#67732 (Level Zero GPU detection instead of dpctl)

## New Model Integration

### vllm-project/vllm

- [Feature] 🆕 [#71247](https://github.com/vllm-project/vllm/issues/71247) [Feature]: Multi-turn conversation benchmarking in vllm bench serve

## Sampling / Speculative Decoding

### sgl-project/sglang

- [other] 🆕 ⚠maintainer-authored [#54711](https://github.com/sgl-project/sglang/issues/54711) [CI] test_dflash_logits.py fails on main: SamplingPipeline has no attribute plan_verify

### vllm-project/vllm

- [Performance] 🆕 [#71275](https://github.com/vllm-project/vllm/issues/71275) [Performance]: Closed-Loop Realized-τ Circuit Breaker for V1 EAGLE-3 Speculative Decoding under Non-English / Domain-Mismatched & XGrammar Structured Workloads

## Serving / OpenAI API / Streaming

### sgl-project/sglang

- [Bug] 🆕 [#54694](https://github.com/sgl-project/sglang/issues/54694) [Bug] Kimi-K3 strict tool calls: string arguments with minLength/maxLength can contain <|close|>, so the <|close|>tools<|sep|> stop truncates the call

### vllm-project/vllm

- [Bug] 🆕 [#71307](https://github.com/vllm-project/vllm/issues/71307) [Bug]: Inkling streaming tool parser drops the last argument value when an earlier top-level argument is a number or boolean
- [Bug] 🆕 [#71262](https://github.com/vllm-project/vllm/issues/71262) [Bug]: bench sweep can benchmark an existing server after the launched process fails to bind
- [Bug] 🆕 [#71216](https://github.com/vllm-project/vllm/issues/71216) [Bug]: Anthropic /v1/messages/count_tokens uses the generation cache for images
- [Feature] 🆕 [#71297](https://github.com/vllm-project/vllm/issues/71297) [Feature]: serve a LoRA adapter under several names, like the base model

## Performance / Memory / OOM

### vllm-project/vllm

- [Bug] 🆕 [#71220](https://github.com/vllm-project/vllm/issues/71220) [Bug]: MiniMax-M3.1-Flash default image resize diverges from the checkpoint after #64111, affecting RL rollout probabilities

## Build / Install / Platform

### vllm-project/vllm

- [Feature] 🆕 [#71310](https://github.com/vllm-project/vllm/issues/71310) [Feature]: Fused kernel for `Mixer2RMSNormGated` with `n_groups > 1` (currently always `forward_native`; 14.6% of a NemotronH decode step on MI355X)
