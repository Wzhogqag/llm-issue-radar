# LLM Serving Issue Radar

_Last run: 2026-12-28T13:24+00:00_

**6 issues** — vllm-project/vllm: 6 — 🆕 **6 new** since last run

## Contents

- [Attention Backend](#attention-backend) — 1
- [Quantization](#quantization) — 1
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 2
- [Build / Install / Platform](#build--install--platform) — 1
- [Uncategorized](#uncategorized) — 1

## Attention Backend

### vllm-project/vllm

- [RFC] 🆕 [#78457](https://github.com/vllm-project/vllm/issues/78457) [RFC]: Allocate ReplaySSM rings per request from the shared KV cache pool

## Quantization

### vllm-project/vllm

- [Bug] 🆕 [#78483](https://github.com/vllm-project/vllm/issues/78483) [Bug][Kernel]: Dynamic per-tensor FP8 reduction (absmax_reduction_flat / segmented_max_reduction_strided) omits min_scaling_factor floor

## Distributed / TP / PP / EP

### vllm-project/vllm

- [Bug] 🆕 [#78486](https://github.com/vllm-project/vllm/issues/78486) [Bug]: Mooncake EP reports healthy after DP4 → DP3 scale-down, then hits a CUDA illegal memory access on vLLM 0.36.0
- [Bug] 🆕 [#78468](https://github.com/vllm-project/vllm/issues/78468) [Bug]: `_selective_scan_update_kernel` in `mamba_ssm.py` casts `state_batch_idx` to `int64` in the indexed branch but leaves `pid_b` as `int32` in the `else` branch

## Build / Install / Platform

### vllm-project/vllm

- [Bug] 🆕 [#78401](https://github.com/vllm-project/vllm/issues/78401) [Bug]: GLM-5.4 NVFP4 on 4x NVIDIA B200 (TP4): stray tokens and runaway loops in output, script linked

## Uncategorized

### vllm-project/vllm

- [Bug] 🆕 [#78469](https://github.com/vllm-project/vllm/issues/78469) [Bug]: `--enable-lora` with `--offload-group-size` crashes at startup: illegal memory access in `_lora_expand`
