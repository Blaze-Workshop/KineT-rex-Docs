# KineT-rex v1.0.0 — Documentation, Benchmarks & Issue Tracker

**Run 26B–280B Mixture-of-Experts models locally on ordinary Windows laptops (4 GB GPU or CPU-only).**

- **Website & Interactive Benchmarks:** https://kinet-rex.pages.dev/
- **Installers (Hugging Face):** https://huggingface.co/Blaze-Workshop/KineT-rex
- **Model Weights (Hugging Face):** [Flint-v1.1-NVFP4-GGUF](https://huggingface.co/Blaze-Workshop/Flint-v1.1-NVFP4-GGUF) · [Qwen4-35B-A3B-GGUF](https://huggingface.co/Blaze-Workshop/Qwen4-35B-A3B-GGUF)
- **Bug Reports & Feedback:** [Open an Issue](https://github.com/Blaze-Workshop/KineT-rex-Docs/issues/new/choose)

## Windows Installers (v1.0.0)

| Edition | Target Hardware | Size | SHA-256 | VirusTotal |
| --- | --- | --- | --- | --- |
| **CUDA Edition** (`KineT-rex-v1.0.0-Setup-CUDA.exe`) | Tier 2: NVIDIA GTX 1650 (4 GB VRAM) and newer | `559.23 MiB` (`586,400,077` bytes) | `8d918ce79a123de6b2a3f351e711d4d9cb7b7a6f72fb789b0dc1202f56055964` | [VirusTotal Report](https://www.virustotal.com/gui/file/8d918ce79a123de6b2a3f351e711d4d9cb7b7a6f72fb789b0dc1202f56055964) |
| **CPU-Only Edition** (`KineT-rex-v1.0.0-Setup-CPU.exe`) | Tier 1: Any modern x86_64 Windows PC (AVX2 / AVX-512) | `34.17 MiB` (`35,831,076` bytes) | `1b15b8c5141f80da99e20145c33f3e8b725f5ce7988dc7e980974c554d6c9492` | [VirusTotal Report](https://www.virustotal.com/gui/file/1b15b8c5141f80da99e20145c33f3e8b725f5ce7988dc7e980974c554d6c9492) |

## Quick Start

```powershell
kinetrex doctor
kinetrex fit flint
```

Pull any of the 5 curated models (aliases supported):

```powershell
kinetrex pull flint          # or: kinetrex pull flintv1.1
kinetrex pull qwen4-35b      # or: kinetrex pull qwen4-35B
kinetrex pull inkling        # or: kinetrex pull inkling2mini (IQ3_S on CUDA, Q2_K_XL on CPU)
kinetrex pull qwen3.8        # or: kinetrex pull qwen3.8-125b
kinetrex pull deepseek-v4.1  # or: kinetrex pull deepseekv4.1-coder (CUDA Tier 3 Beta)
```

Launch interactive chat:

```powershell
kinetrex chat flint
```

Inside chat: `/model`, `/kv`, `/ram clean`, `Alt+T` (thinking budget), `Alt+W` (web search), `Alt+F` (feedback), `/help`.

## Repository Contents

- [BENCHMARKS.md](./BENCHMARKS.md) — Verified hardware telemetry (`2026-12-07`) & 8-runner Proof Table on Ryzen 5 5600H + GTX 1650 (4 GB VRAM) + 16 GB DDR4
- [SHA256SUMS.txt](./SHA256SUMS.txt) — SHA-256 checksums for `KineT-rex-v1.0.0-Setup-CUDA.exe` and `KineT-rex-v1.0.0-Setup-CPU.exe`
- [PRIVACY.md](./PRIVACY.md) — Offline & privacy guarantees
- [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md) — Open-source attributions (`llama.cpp` MIT License)

## License

KineT-rex is distributed as closed-source freeware. See [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md) for open-source component notices.
