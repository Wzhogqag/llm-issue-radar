# LLM Serving Issue Radar

_Last run: 2026-12-19T13:22+00:00_

**23 issues** — sgl-project/sglang: 5, vllm-project/vllm: 18 — 🆕 **23 new** since last run

## Contents

- [Scheduler / Batching](#scheduler--batching) — 2
- [KV Cache / Connector / PD Disagg](#kv-cache--connector--pd-disagg) — 2
- [Attention Backend](#attention-backend) — 3
- [Quantization](#quantization) — 6
- [Distributed / TP / PP / EP](#distributed--tp--pp--ep) — 2
- [Sampling / Speculative Decoding](#sampling--speculative-decoding) — 3
- [Serving / OpenAI API / Streaming](#serving--openai-api--streaming) — 1
- [Performance / Memory / OOM](#performance--memory--oom) — 1
- [Build / Install / Platform](#build--install--platform) — 3

## Scheduler / Batching

### vllm-project/vllm

- [RFC] 🆕 [#75785](https://github.com/vllm-project/vllm/issues/75785) [RFC]: Arbitrary tree-verification hook for V2 BaseSpeculator plugins (Spancast reference implementation)
- [RFC] 🆕 [#75753](https://github.com/vllm-project/vllm/issues/75753) [RFC]: Group short suffixes by document for shared-prefix scoring with causal pooling

## KV Cache / Connector / PD Disagg

### vllm-project/vllm

- [RFC] 🆕 [#75778](https://github.com/vllm-project/vllm/issues/75778) [RFC][HiSparse] Share host KV capacity and reuse prefixes across local DP replicas
- [RFC] 🆕 [#75715](https://github.com/vllm-project/vllm/issues/75715) [RFC]: KV Cache Manager overhaul

## Attention Backend

### sgl-project/sglang

- [RFC] 🆕 [#59631](https://github.com/sgl-project/sglang/issues/59631) [RFC] Batch-size-adaptive draft_token_num for NgramVerifyInput / CustomSpecAlgo tree workers

### vllm-project/vllm

- [Bug] 🆕 [#75740](https://github.com/vllm-project/vllm/issues/75740) [Bug]: `csrc/cache_kernels.cu` (`concat_and_cache_mla`, `convert_fp8`) silently poisons CUDA stream with `cudaErrorInvalidValue` on empty (`num_tokens == 0`) batches
- [Performance] 🆕 [#75750](https://github.com/vllm-project/vllm/issues/75750) [Performance] Benchmark short-query attention with shared KV pages across groups of requests

## Quantization

### sgl-project/sglang

- [other] 🆕 [#59629](https://github.com/sgl-project/sglang/issues/59629) [NPU] [Roadmap] Muse Glimmer 1.5 (30B + DFlash-2) Day-0 Support & Optimization on Ascend 950 (arch35)

### vllm-project/vllm

- [Bug] 🆕 [#75788](https://github.com/vllm-project/vllm/issues/75788) [Bug]: rms_norm_per_block_quant divides by zero when hidden_size / group_size > blockDim.x
- [Bug] 🆕 [#75787](https://github.com/vllm-project/vllm/issues/75787) [Bug]: Multi-slice FP8 LoRA kernels hardcode float8e4nv pointer cast (corrupting float8_e5m2) and break non-quantized shrink
- [Bug] 🆕 [#75786](https://github.com/vllm-project/vllm/issues/75786) [Bug]: Blockwise FP8 LoRA shrink/expand kernels can read out-of-bounds b_scale entries when N is not a multiple of BLOCK_N
- [Bug] 🆕 [#75741](https://github.com/vllm-project/vllm/issues/75741) [Bug]: Quantization CUDA kernels (`scaled_fp8_quant`, `scaled_int8_quant`, `rms_norm_dynamic_per_token_quant`) silently poison CUDA stream with `cudaErrorInvalidValue` on empty (`num_tokens == 0`) batches
- [Bug] 🆕 [#75732](https://github.com/vllm-project/vllm/issues/75732) [Bug]: Weight cache restart raises `RuntimeError` on compressed-tensors `attn_head` KV cache scales: `.item()` on the per-head `_k_scale`

## Distributed / TP / PP / EP

### vllm-project/vllm

- [Bug] 🆕 [#75739](https://github.com/vllm-project/vllm/issues/75739) [Bug]: `SwigluOAIAndMul.forward_cuda()` and `vllm._custom_ops.moe_sum()` silently poison CUDA stream with `cudaErrorInvalidValue` on empty (`num_tokens == 0`) batches
- [Bug] 🆕 [#75730](https://github.com/vllm-project/vllm/issues/75730) [Bug]: runai_streamer load format silently accepts a checkpoint missing a tensor (no completeness check)

## Sampling / Speculative Decoding

### sgl-project/sglang

- [Feature] 🆕 [#59652](https://github.com/sgl-project/sglang/issues/59652) [Feature] Honor per-request sampling seeds in UNO speculative decoding

### vllm-project/vllm

- [Bug] 🆕 [#75717](https://github.com/vllm-project/vllm/issues/75717) [Bug]: Mistral 5 MTP draft layer feeds the shortcut MoE the post-attention residual
- [Bug] 🆕 ⚠maintainer-authored [#75708](https://github.com/vllm-project/vllm/issues/75708) [Bug]: Ergo: with tools, the grammar masks a second <ctrl2>, so a model that keeps reasoning after closing its block loops until max_tokens

## Serving / OpenAI API / Streaming

### sgl-project/sglang

- [no-prefix] 🆕 ⚠no-prefix [#59653](https://github.com/sgl-project/sglang/issues/59653) SM120: a transfer-ordering test measures CUDA's lazy module load, not the flush

## Performance / Memory / OOM

### vllm-project/vllm

- [Performance] 🆕 [#75806](https://github.com/vllm-project/vllm/issues/75806) [Performance]: [DSv4.1] SM90 (8× H800, TP8) decode regression after #74658: ITL 10.2 → 11.9 ms, single-stream −8%

## Build / Install / Platform

### sgl-project/sglang

- [Bug] 🆕 [#59561](https://github.com/sgl-project/sglang/issues/59561) [Bug][ROCm] Phi-3-mini-4k-instruct returns incoherent text with the aiter attention backend on MI300X (triton is fine)

### vllm-project/vllm

- [Bug] 🆕 [#75711](https://github.com/vllm-project/vllm/issues/75711) [Bug][KV Offload]: FS-tier files are sized by the host page size, so 64 KiB-page hosts (GH200/GB200) fail to load and delete files written on 4 KiB-page hosts
- [Feature] 🆕 [#75802](https://github.com/vllm-project/vllm/issues/75802) [Feature]: [ROCm] Support Mistral 5 NemoChonk Nano on gfx942 (MI300X / MI325X)
