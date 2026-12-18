# LLM Serving Issue Radar

_Last run: 2026-12-18T13:23+00:00_

**11 issues** — sgl-project/sglang: 1, vllm-project/vllm: 10 — 🆕 **11 new** since last run

## Contents

- [Scheduler / Batching](#scheduler--batching) — 1
- [Attention Backend](#attention-backend) — 1
- [Quantization](#quantization) — 2
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 2
- [New Model Integration](#new-model-integration) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 2
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 1
- [Build / Install / Platform](#build--install--platform) — 1

## Scheduler / Batching

### vllm-project/vllm

- [Feature] 🆕 [#75501](https://github.com/vllm-project/vllm/issues/75501) [Feature]: P2P KV offload — report partial-prefix fetch results instead of failing the whole round

## Attention Backend

### vllm-project/vllm

- [Bug] 🆕 [#75583](https://github.com/vllm-project/vllm/issues/75583) [Bug][XPU] `xpu_mla_sparse.py` computes `tl.exp2((-1.0e30) - (-1.0e30)) = 1.0` on all-masked `-1` chunks, leaking `e_sum = BLOCK_N` instead of `0.0`

## Quantization

### vllm-project/vllm

- [RFC] 🆕 [#75542](https://github.com/vllm-project/vllm/issues/75542) [RFC]: Unifying Cross-Machine Snapshot and Model Share for Near-Instant Scale-Out
- [RFC] 🆕 [#75539](https://github.com/vllm-project/vllm/issues/75539) [RFC]: Standardize offline test config/layer factories to break the SimpleNamespace "whack-a-mole" loop

## Distributed / TP / PP / EP

### sgl-project/sglang

- [RFC] 🆕 [#59387](https://github.com/sgl-project/sglang/issues/59387) [RFC] Add HostShmAllreduce fallback for non-XGMI / non-P2P PCIe multi-GPU (RDNA3/RDNA4 gfx1100/gfx1201 & consumer CUDA)

### vllm-project/vllm

- [RFC] 🆕 [#75570](https://github.com/vllm-project/vllm/issues/75570) [RFC]: Add HostShmAllreduce as a small-message fallback backend for non-P2P / non-XGMI PCIe multi-GPU setups

## New Model Integration

### vllm-project/vllm

- [Bug] 🆕 [#75496](https://github.com/vllm-project/vllm/issues/75496) [Bug]: RotaryEmbedding.forward_native dispatches CPU tensors to a CUDA-only RoPE kernel

## Sampling / Speculative Decoding

### vllm-project/vllm

- [Bug] 🆕 [#75593](https://github.com/vllm-project/vllm/issues/75593) [Bug][Spec Decode]: Synthetic rejection sampling emits token id 0 when top-p leaves only the draft token
- [RFC] 🆕 [#75571](https://github.com/vllm-project/vllm/issues/75571) [RFC]: Support DSpruce Shortlist-Restricted Serial Correction for Parallel Block Speculative Decoding

## Serving / OpenAI API / Streaming

### vllm-project/vllm

- [Bug] 🆕 [#75510](https://github.com/vllm-project/vllm/issues/75510) [Bug]: Non-streaming Responses with ParsableContext crash on empty output and report partial errors as completed

## Build / Install / Platform

### vllm-project/vllm

- [Bug] 🆕 [#75511](https://github.com/vllm-project/vllm/issues/75511) [Bug]: Whisper verbose_json overestimates segment avg_logprob by counting the opening timestamp
