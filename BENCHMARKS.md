# Verified Hardware Benchmarks (v1.0.0, `2026-12-07`)

**Reference Hardware:** AMD Ryzen 5 5600H · NVIDIA GeForce GTX 1650 (4 GB VRAM) · 16 GB (2×8 GB Dual-Channel) DDR4 · PCIe Gen 3 NVMe SSD · Windows 11

## Curated Model Performance & Quality Retention

| Model | Quantization | Params & Size | Live ConPTY (`4k` / `16k`) | Bench / CPU Tier 1 | Quality Retention |
| --- | --- | --- | --- | --- | --- |
| [Flint 1.1](https://huggingface.co/Blaze-Workshop/Flint-v1.1-NVFP4-GGUF) | `NVFP4` | `39.8B` total / `2.5B` active (`22.91 GB`) | `26.6 t/s` / `26.8 t/s` | `25.15 t/s` bench (`23.92`/`23.61` cold) · `13.38 t/s` CPU | `98.7%` retained (`90.8%` vs `92.0%` across 6 Recursive coding suites) |
| [Qwen4-35B-A3B](https://huggingface.co/Blaze-Workshop/Qwen4-35B-A3B-GGUF) | `IQ4_XS` | `35B` total / `3B` active (`29.25 GiB` / `31.41 GB`) | `24.7 t/s` / `24.6 t/s` | `22.61 t/s` (`4k f16`) / `22.54 t/s` (`16k q8`) cold bench (`3,111`/`3,254 MiB` VRAM) | WikiText-2 PPL `8.2430 +/- 0.40481` (beating 37.30 GB `IQ3_XXS` `8.2865`) |
| Inkling-2-Mini | `Q2_K_XL` | `26.4B` total / `5.4B` eff. (`9.79 GB`) | `14.2 t/s` / `13.8 t/s` | `8.86 t/s` CPU Tier 1 | `98.0%` retained (`~2.0%` diff) |
| Inkling-2-Mini | `IQ3_S` | `26.4B` total / `5.4B` eff. (`11.43 GB`) | `12.9 t/s` / `13.0 t/s` | `12.22 t/s` bench · `7.60 t/s` CPU Tier 1 | `99.2%` retained (`87.86` vs `88.61`) |
| Qwen3.8-Flash-Next | `IQ3_XXS` | `125B` total / `6B` active (`75.84 GB`) | `9.6 t/s` / `9.4 t/s` | `9.71 t/s` (`--fast` 4k) | `99.4%` retained (`92.57` vs `93.12`) |
| DeepSeek-V4.1-Coder | `IQ2_XXS` | `280B` total / `16B` active (`182.72 GB`) | `3.0 t/s` (`4k q4`) / `2.9 t/s` (`16k q8`) | `2.40 t/s` mean · Tier 3 (Beta) CUDA | Async `280B` coding inside 16 GB RAM + 4 GB VRAM |

## 2026-12-07 Head-to-Head 8-Runner Proof Table

Measured on the identical reference laptop (`AMD Ryzen 5 5600H · 16 GB DDR4 · GTX 1650 4 GB · Windows 11`):

| Runner | Flint 1.1 (`NVFP4`, 22.9 GB) | Qwen4-35B-A3B (`IQ4_XS`, 31.4 GB) | Inkling-2-Mini (`IQ3_S`, 11.4 GB) | Qwen3.8-Flash (`IQ3_XXS`, 75.8 GB) | DeepSeek-V4.1 (`IQ2_XXS`, 182.7 GB) |
| --- | --- | --- | --- | --- | --- |
| **KineT-rex v1.0.0** (Auto-Detect) | **26.6 / 26.8 t/s** (`25.15` bench) | **24.7 / 24.6 t/s** (`22.54` bench) | **12.9 / 13.0 t/s** (`12.22` bench) | **9.6 / 9.4 t/s** | **3.0 / 2.9 t/s** |
| **Upstream `llama.cpp b13042`** | `2.9 t/s` `--fit` (`9.02` `-ngl 99 -ncmoe 99`) | `8.7 t/s` `--fit` (`18.73` `-ncmoe 99`) | `7.63–8.0 t/s` `--fit` (`12.35` `-ncmoe 99`) | `FAIL` (tensor count limit) | `FAIL` (tensor count limit) |
| **`ik_llama.cpp d4d74c5`** (CUDA SM 75) | `FAIL` default (`8.14` `-cmoe`) | `FAIL` default (`14.76` `-cmoe`) | `FAIL` default (`9.03` `-cmoe`) | `FAIL` (tensor count limit) | `FAIL` (tensor count limit) |
| **Ollama `0.40.21`** | `3.54 t/s` (92.5s load, 22.9 GB copy) | `FAIL` (disk space on 29.25 GiB dup) | `FAIL` (`cudaMalloc` 5.54 GB OOM) | `FAIL` (shard error + blob dup) | `FAIL` (shard error + blob dup) |
| **LM Studio `0.4.30+2`** | `FAIL` (lacks `flint` / `NVFP4`) | `REFUSED` (`20.22 GiB` guardrail) | `3.97 t/s` mean (3m 23s load) | `REFUSED` (`31.76 GiB` guardrail) | `REFUSED` (`112.21 GiB` guardrail) |
| **KoboldCpp `v1.126.2`** | `28.21 t/s`* (`-ngl 50 -ot blk.4..49=CPU`) | `13.98 t/s`* (`-ngl 19 -ot blk.23..39=CPU`) | `6.22 t/s` (`--usecuda --autofit`) | `FAIL` | `FAIL` |
| **Colibri `v2.4.0`** (CUDA requires SM 8.0+) | `4.75–5.45 t/s` CPU-only | `8.04–8.29 t/s` CPU-only | `2.73–5.52 t/s` (Vulkan+CPU) | `REFUSED` (RAM budget) | `REFUSED` (RAM budget) |
| **AirLLM `4.0.1` / KTransformers `0.7.2` / vLLM `0.34.0`** | `FAIL` on GGUF / No Windows wheels | `FAIL` on GGUF / No Windows wheels | `FAIL` on GGUF / No Windows wheels | `FAIL` on GGUF / No Windows wheels | `FAIL` on GGUF / No Windows wheels |

> **Notes:**
> - \*`KoboldCpp v1.126.2` `--benchmark` repeats a synthetic `"1 1 1 1"` prompt with manual `-ngl`/`-ot` layer splits, repeatedly hitting the same few experts rather than natural multi-turn generation.
> - `Colibri v2.4.0` CUDA backend requires NVIDIA SM 8.0+ (Ampere or newer) and is unsupported on GTX 1650 (Turing SM 7.5).
> - Share your own hardware telemetry via [GitHub Issues](https://github.com/Blaze-Workshop/KineT-rex-Docs/issues/new/choose).
