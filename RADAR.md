# LLM Serving Issue Radar

_Last run: 2026-12-22T13:23+00:00_

**26 issues** — sgl-project/sglang: 4, vllm-project/vllm: 22 — 🆕 **26 new** since last run

## Contents

- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 2
- [Attention Backend](#attention-backend) — 2
- [Quantization](#quantization) — 1
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 2
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 2
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 5
- [Performance / Memory / OOM](#performance--memory--oom) — 1
- [Build / Install / Platform](#build--install--platform) — 10
- [Uncategorized](#uncategorized) — 1

## KV Cache / Connector / PD Disagg

### sgl-project/sglang

- [other] 🆕 [#60553](https://github.com/sgl-project/sglang/issues/60553) [Roadmap] KV Transfer Optimization in PD Disaggregation

### vllm-project/vllm

- [Bug] 🆕 [#76846](https://github.com/vllm-project/vllm/issues/76846) [Bug]: Avoid fully masked `_copy_runs_kernel` programs for mixed-length hybrid KV cache copies

## Attention Backend

### vllm-project/vllm

- [Bug] 🆕 [#76850](https://github.com/vllm-project/vllm/issues/76850) [Bug]: v0.35.0 fails at startup on SM120 ( RTX PRO 6000 Backwell, driver 580.173.02) with "PTX was compile with an unspported toolchain" in ViT flash-attn; v0.34.0 works
- [Bug] 🆕 [#76831](https://github.com/vllm-project/vllm/issues/76831) [Bug]: Mistral-Small-4-119B-2603 with `--kv-cache-dtype fp8` on Hopper selects FLASHMLA and fails: `Only head_size_k == 576 is supported`

## Quantization

### vllm-project/vllm

- [other] 🆕 [#76793](https://github.com/vllm-project/vllm/issues/76793) [Tracking] [MoE] Ensure router weights are applied exactly once across MoE backends

## Distributed / TP / PP / EP

### vllm-project/vllm

- [Bug] 🆕 [#76864](https://github.com/vllm-project/vllm/issues/76864) [Bug]: /health returns 500 on engine death for apps that skip init_app_state
- [Bug] 🆕 [#76783](https://github.com/vllm-project/vllm/issues/76783) [Bug]: [CPU] SHM P2P send/recv dereference an unbounded peer rank

## Sampling / Speculative Decoding

### vllm-project/vllm

- [Bug] 🆕 [#76869](https://github.com/vllm-project/vllm/issues/76869) [Bug]: Silent bf16 accuracy loss on RTX 5090 / RTX PRO 6000 with the pinned torch 2.14.0 (pytorch/pytorch#207005)
- [RFC] 🆕 [#76848](https://github.com/vllm-project/vllm/issues/76848) [RFC]: Sparse Vocabulary Projection and Sampling for Structured Outputs

## Serving / OpenAI API / Streaming

### sgl-project/sglang

- [Feature] 🆕 [#60513](https://github.com/sgl-project/sglang/issues/60513) [Feature] benchmark: Report goodput misses by combination of violated SLOs

### vllm-project/vllm

- [Bug] 🆕 [#76833](https://github.com/vllm-project/vllm/issues/76833) [Bug]: `auto` content format renders string system and assistant content as a Python list for templates that unpack parts only in user turns (Python frontend)
- [Performance] 🆕 [#76785](https://github.com/vllm-project/vllm/issues/76785) [Performance]: Avoid repeated regex compilation and json.loads() in xLAMToolParser streaming
- [Bug] 🆕 [#76813](https://github.com/vllm-project/vllm/issues/76813) [Bug]: [Rust Frontend]: Streaming /v1/chat/completions emits duplicate usage chunks, with prompt_tokens_details missing on the first one
- [Bug] 🆕 [#76781](https://github.com/vllm-project/vllm/issues/76781) [Bug]: [CPU] shm_all_gather divides by zero on empty input

## Performance / Memory / OOM

### vllm-project/vllm

- [Bug] 🆕 [#76868](https://github.com/vllm-project/vllm/issues/76868) [Bug][KV Offload]: `async_init` background pinning fails on CUDA with a large shared region (TP8), so CPU offloading never turns on

## Build / Install / Platform

### sgl-project/sglang

- [Feature] 🆕 [#60512](https://github.com/sgl-project/sglang/issues/60512) [Feature] Docs: Cloud GPU deployment guide for Runcrate

### vllm-project/vllm

- [Bug] 🆕 [#76779](https://github.com/vllm-project/vllm/issues/76779) [Bug]: [CPU] cpu_gemm_wna16 output capacity unchecked
- [Bug] 🆕 [#76778](https://github.com/vllm-project/vllm/issues/76778) [Bug]: [CPU] fused_experts_cpu output capacity unchecked
- [Bug] 🆕 [#76777](https://github.com/vllm-project/vllm/issues/76777) [Bug]: [CPU] cpu_fused_moe output capacity unchecked
- [Bug] 🆕 [#76776](https://github.com/vllm-project/vllm/issues/76776) [Bug]: [CPU] extend_attention_cpu output capacity unchecked
- [Bug] 🆕 [#76774](https://github.com/vllm-project/vllm/issues/76774) [Bug]: [CPU] decode_attention_cpu output capacity unchecked
- [Bug] 🆕 [#76773](https://github.com/vllm-project/vllm/issues/76773) [Bug]: [CPU] dynamic_scaled_int8_quant output capacity unchecked
- [Bug] 🆕 [#76772](https://github.com/vllm-project/vllm/issues/76772) [Bug]: [CPU] static_scaled_int8_quant output capacity unchecked
- [Bug] 🆕 [#76771](https://github.com/vllm-project/vllm/issues/76771) [Bug]: [CPU] bmm_cpu output third dimension unchecked
- [Bug] 🆕 [#76769](https://github.com/vllm-project/vllm/issues/76769) [Bug]: [CPU] vLLM CPU activation output-capacity family

## Uncategorized

### sgl-project/sglang

- [RFC] 🆕 [#60540](https://github.com/sgl-project/sglang/issues/60540) [RFC] api.v1: Optional runtime ownership fencing for external controllers
