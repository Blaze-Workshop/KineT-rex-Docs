# Verified Hardware Benchmarks (v1.0.0)

**Reference Hardware:** AMD Ryzen 5 5600H · NVIDIA GeForce GTX 1650 (4 GB VRAM) · 16 GB DDR4 · Gen 3 NVMe SSD · Windows 11

| Model | Quantization | Params | 4k ctx | 16k ctx | Tier |
| --- | --- | --- | --- | --- | --- |
| Flint 1.1 | NVFP4 | 39.8B total / 2.5B active | 26.6 t/s | 26.8 t/s | Tier 2 CUDA |
| Qwen4-35B-A3B | IQ4_XS | 35B total / 3B active | 24.7 t/s | 24.6 t/s | Tier 2 CUDA |
| Inkling-2-Mini | Q2_K_XL | 26.4B total / 5.4B eff. | 14.2 t/s | 13.8 t/s | Tier 1 & 2 |
| Inkling-2-Mini | IQ3_S | 26.4B total / 5.4B eff. | 12.9 t/s | 13.0 t/s | Tier 2 CUDA |
| Qwen3.8-Flash-Next | IQ3_XXS | 125B total / 6B active | 9.6 t/s | 9.4 t/s | Tier 2 CUDA |
| DeepSeek-V4.1-Coder | IQ2_XXS | 280B total / 16B active | 3.0 t/s | 2.9 t/s | Tier 3 (Beta) |

> **Notes:**
> - Numbers above reflect live ConPTY warm-cache token generation throughput measured on the reference laptop (re-verified 2026-12-07).
> - First-turn time-to-first-token (TTFT) includes cold paging from NVMe when a model exceeds available RAM/VRAM.
> - Share your own hardware telemetry via [GitHub Issues](https://github.com/Blaze-Workshop/KineT-rex-Docs/issues/new/choose).
