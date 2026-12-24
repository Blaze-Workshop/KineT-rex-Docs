# KineT-rex v1.0.2 — Documentation, Benchmarks & Issue Tracker

**Run 26B–280B Mixture-of-Experts models locally on ordinary Windows laptops (2–4 GB+ GPU or CPU-only).**

- **Website & Interactive Benchmarks:** https://kinet-rex.pages.dev/
- **Primary Releases & Open-Core CLI:** https://github.com/Blaze-Workshop/KineT-rex/releases/tag/v1.0.2
- **Installers (Hugging Face):** https://huggingface.co/Blaze-Workshop/KineT-rex
- **Model Weights (Hugging Face):** [Flint-v1.1-NVFP4-GGUF](https://huggingface.co/Blaze-Workshop/Flint-v1.1-NVFP4-GGUF) · [Qwen4-35B-A3B-GGUF](https://huggingface.co/Blaze-Workshop/Qwen4-35B-A3B-GGUF)
- **Bug Reports & Feedback:** [Open an Issue](https://github.com/Blaze-Workshop/KineT-rex-Docs/issues/new/choose)
- **Instagram:** https://www.instagram.com/blaze_workshop/

## Windows Installers (`v1.0.2` CUDA & Legacy Beta · `v1.0.1` CPU-Only)

| Edition | Target Hardware | Size | SHA-256 | VirusTotal |
| --- | --- | --- | --- | --- |
| **CUDA Edition** (`KineT-rex-v1.0.2-Setup-CUDA.exe`) | Tier 2: NVIDIA GTX 1650 (4 GB VRAM) & RTX 20/30/40/50 (CUDA 13.5) | `559.38 MiB` (`586,551,972` bytes) | `af2d343e90d7c99f0520bc81cb1833be2bce3de9fae77119cea88067b8638966` | [VirusTotal Report](https://www.virustotal.com/gui/file/af2d343e90d7c99f0520bc81cb1833be2bce3de9fae77119cea88067b8638966) |
| **Legacy CUDA 12 Beta** (`KineT-rex-v1.0.2-Setup-Legacy.exe`) | Maxwell (`GTX 750/750 Ti`, `GTX 900`), Pascal (`GTX 10-series`, `GT 1030`, `MX150–350`), Volta (`2–3 GB+ VRAM`, driver `≥528.33`) | `527.97 MiB` (`553,613,080` bytes) | `6d61a742b5e246c4134e308559d69efe7155dc55f89317d1db25425de57eebe6` | [VirusTotal Report](https://www.virustotal.com/gui/file/6d61a742b5e246c4134e308559d69efe7155dc55f89317d1db25425de57eebe6) |
| **CPU-Only Edition** (`KineT-rex-v1.0.1-Setup-CPU.exe`) | Tier 1: Any modern x86_64 Windows PC (AVX2 / AVX-512) — includes all `v1.0.2` fixes | `48.77 MiB` (`51,138,232` bytes) | `2d83d19f01631ba00429a7e6a9a338d84f461e041d88562addeb8b8011c665b2` | [VirusTotal Report](https://www.virustotal.com/gui/file/2d83d19f01631ba00429a7e6a9a338d84f461e041d88562addeb8b8011c665b2) |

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
