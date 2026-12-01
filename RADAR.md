# LLM Serving Issue Radar

_Last run: 2026-12-01T13:30+00:00_

**7 issues** — sgl-project/sglang: 3, vllm-project/vllm: 4 — 🆕 **7 new** since last run

## Contents

- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 1
- [Quantization](#quantization) — 1
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 1
- [Build / Install / Platform](#build--install--platform) — 3

## KV Cache / Connector / PD Disagg

### vllm-project/vllm

- [Bug] 🆕 [#71066](https://github.com/vllm-project/vllm/issues/71066) [Bug]: Packed KV cache planning drops sliding-window layers with uneven page-size counts

## Quantization

### sgl-project/sglang

- [RFC] 🆕 [#54418](https://github.com/sgl-project/sglang/issues/54418) [RFC] DeepSeek-V4.1 on SM80 (A100/A800)

## Distributed / TP / PP / EP

### vllm-project/vllm

- [Performance] 🆕 [#71044](https://github.com/vllm-project/vllm/issues/71044) [Performance][ROCm] No tuned fused_moe Triton config for E=512,N=2688 on AMD_Instinct_MI350_OAM (NemotronH-3-Super shape)

## Sampling / Speculative Decoding

### vllm-project/vllm

- [Bug] 🆕 [#71026](https://github.com/vllm-project/vllm/issues/71026) [Bug]: Qwen3.8-27B (qwen3_5, hybrid GDN) greedy decode emits constant repeated garbage on sm120; MTP acceptance stays at 0%

## Build / Install / Platform

### sgl-project/sglang

- [Bug] 🆕 [#54414](https://github.com/sgl-project/sglang/issues/54414) [Bug] DeepSeek-V4.1-Flash output differences between TP4 and TP8
- [Bug] 🆕 [#54338](https://github.com/sgl-project/sglang/issues/54338) [Bug] diffusion: MiniMax-H3 with a LoRA fails every request at TP 1 since #52480 ('RowParallelLinearWithLoRA' object has no attribute 'tp_size')

### vllm-project/vllm

- [Bug] 🆕 [#71001](https://github.com/vllm-project/vllm/issues/71001) [Bug]: torch.ops._C.selective_scan_fwd crashes with SIGFPE when n_groups == 0
