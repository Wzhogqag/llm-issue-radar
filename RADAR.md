# LLM Serving Issue Radar

_Last run: 2026-12-05T13:22+00:00_

**5 issues** — sgl-project/sglang: 2, vllm-project/vllm: 3 — 🆕 **5 new** since last run

## Contents

- [Quantization](#quantization) — 2
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 1
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 1
- [Build / Install / Platform](#build--install--platform) — 1

## Quantization

### sgl-project/sglang

- [no-prefix] 🆕 ⚠no-prefix [#55502](https://github.com/sgl-project/sglang/issues/55502) `tuning_fused_moe_triton.py`: L2 cache flush runs once before the loop, so tuning measures L2-hot weights

### vllm-project/vllm

- [Bug] 🆕 [#72074](https://github.com/vllm-project/vllm/issues/72074) [Bug]: Qwen4-35B-A3B NVFP4 TP2 on 2x RTX 5060 Ti 16 GB (sm_120): illegal memory access in decode warmup (qsa_select_paged_decode)

## Distributed / TP / PP / EP

### vllm-project/vllm

- [RFC] 🆕 [#72069](https://github.com/vllm-project/vllm/issues/72069) [RFC]: Reuse vision encoder outputs across language-only LoRA adapters

## Serving / OpenAI API / Streaming

### sgl-project/sglang

- [Feature] 🆕 [#55529](https://github.com/sgl-project/sglang/issues/55529) [Feature] [RFC] diffusion/minimax-h3: a tile decode schedule hook in the video VAE, so a backend can schedule tiles across temporal windows

## Build / Install / Platform

### vllm-project/vllm

- [other] 🆕 [#72082](https://github.com/vllm-project/vllm/issues/72082) [Installation]: ppc64le image build fails without a RHEL subscription (`No package matches 'protobuf'`)
