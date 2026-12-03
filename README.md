# KineT-rex v1.0.0 — Documentation, Benchmarks & Issue Tracker

**Run 26B–280B Mixture-of-Experts models locally on ordinary Windows laptops (4 GB GPU or CPU-only).**

- **Website & Interactive Benchmarks:** https://kinet-rex.pages.dev/
- **Installers & Checksums (Hugging Face):** https://huggingface.co/Blaze-Workshop/KineT-rex
- **Bug Reports & Feedback:** [Open an Issue](https://github.com/Blaze-Workshop/KineT-rex-Docs/issues/new/choose)

## Quick Start

```powershell
kinetrex doctor
kinetrex fit flint
kinetrex pull flint
kinetrex chat flint
```

Inside chat: `/model`, `/kv`, `/ram clean`, `Alt+T` (thinking budget), `Alt+W` (web search), `Alt+F` (feedback), `/help`.

## Repository Contents

- [BENCHMARKS.md](./BENCHMARKS.md) — Verified hardware telemetry on Ryzen 5 5600H + GTX 1650 (4 GB VRAM) + 16 GB DDR4
- [SHA256SUMS.txt](./SHA256SUMS.txt) — SHA-256 checksums for `KineT-rex-v1.0.0-Setup-CUDA.exe` and `KineT-rex-v1.0.0-Setup-CPU.exe`
- [PRIVACY.md](./PRIVACY.md) — Offline & privacy guarantees
- [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md) — Open-source attributions (`llama.cpp` MIT License)

## License

KineT-rex is distributed as closed-source freeware. See [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md) for open-source component notices.
