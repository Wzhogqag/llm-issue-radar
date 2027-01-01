# LLM Serving Issue Radar

_Last run: 2027-01-01T13:22+00:00_

**5 issues** — sgl-project/sglang: 1, vllm-project/vllm: 4 — 🆕 **5 new** since last run

## Contents

- [Attention Backend](#attention-backend) — 1
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 2
- [Build / Install / Platform](#build--install--platform) — 2

## Attention Backend

### vllm-project/vllm

- [Bug] 🆕 [#79525](https://github.com/vllm-project/vllm/issues/79525) [Bug][ROCm][gfx1151] Qwen4-35B-A3B (Qwen4Exp): GPU hang / hipErrorInvalidValue at first GDN forward on Strix Halo (WSL2, 0.36.0+rocm101)

## Sampling / Speculative Decoding

### sgl-project/sglang

- [no-prefix] 🆕 ⚠no-prefix [#63811](https://github.com/sgl-project/sglang/issues/63811) DSpark at batch 1 on a 70 W T4: alpha 2.17, c 4.44, speedup 0.71x

### vllm-project/vllm

- [Performance] 🆕 [#79526](https://github.com/vllm-project/vllm/issues/79526) [Performance]: DSpark at batch 1 on a 70 W T4: alpha 2.17, c 4.44, speedup 0.71x

## Build / Install / Platform

### vllm-project/vllm

- [Performance] 🆕 [#79460](https://github.com/vllm-project/vllm/issues/79460) [Performance]: Linux memory compaction slows prefill by about 50% on DGX Spark
- [Bug] 🆕 [#79457](https://github.com/vllm-project/vllm/issues/79457) [Bug]: `--enable-return-routed-experts`: when a cache reset fails because a request loads KV blocks (`/pause?mode=keep`, HTTP 500), the engine dies after `/resume` ("auxiliary output request cannot run and finish in one step")
