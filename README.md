### Hi, I'm Ricky 👋

# 🌍 sky-is-green

[![GitHub followers](https://img.shields.io/github/followers/sky-is-green?style=flat&label=Followers&logo=github)](https://github.com/sky-is-green?tab=followers)
[![Public repos](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Fsky-is-green&query=%24.public_repos&style=flat&label=Public%20repos&logo=github)](https://github.com/sky-is-green?tab=repositories)
[![Private repos](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsky-is-green%2Fsky-is-green%2Fmain%2Fprivate-repos.json&query=%24.count&style=flat&label=Private%20repos&logo=github)](https://github.com/sky-is-green?tab=repositories)

*Currently working on: Qwen 4 35b ternarisation and looping adapter, OpenFG, and final Vectorzone polish*
### **[Interactive portfolio](https://sky-is-green.github.io/)**


## 🚀 Featured projects

**[Hive](https://github.com/sky-is-green/hive)** — a local-first stack for memory, verification, and routing in language models. The repo holds [Splinter Memory](https://github.com/sky-is-green/hive/blob/main/splinter/SPLINTER-WHITE-PAPER.md), [The Hive Cascade](https://github.com/sky-is-green/hive/blob/main/cascade/CASCADE-PAPER.md), and HiveBench, the evaluation suite that measures both.
[Papers below](#-papers) · [Visual companion](https://huggingface.co/spaces/SkyIsNotGreen/hive-cascade-paper).

**[Scion](https://github.com/sky-is-green/scion)** — source, notes, tests, parameters, evals behind the Scion series of LLMs I quantized and fine-tuned on rented GPUs and locally, all results recorded, and open-source.
[Scion-35B-A3B](https://huggingface.co/SkyIsNotGreen/Scion-35B-A3B) and
[Scion-FlashNext-176B-A6B](https://huggingface.co/SkyIsNotGreen/Scion-FlashNext-176B-A6B).
Latest: post-hoc ternarization of Qwen4-35B-A3B — eight measured negative results, a native ternary Loom runtime, and why hard reasoning still fails:
[write-up](https://github.com/sky-is-green/scion/tree/scion-test/qwen%204/ternary-research-2026) ·
[HF model files](https://huggingface.co/SkyIsNotGreen/scion-qwen4-ternary-native) ·
[HF dataset](https://huggingface.co/datasets/SkyIsNotGreen/scion-qwen4-ternary-data).

**[Facet](https://github.com/sky-is-green/Facet)** — source, notes, tests, parameters, and evals behind Facet series, a more traditional approach to the same questions Scion tries to answer, all results recorded and open-source.
[Facet-Qwen4-35B-A3B](https://huggingface.co/SkyIsNotGreen/Facet-Qwen4-35B-A4B)

**[PixelQR](https://github.com/sky-is-green/pixelqr)** — pixel art that becomes a real, scannable QR code.
[Live on the site](https://sky-is-green.github.io/pixelqr/).

**[VECTORZONE](https://github.com/sky-is-green/vectorzone)** — a browser-native vector tank game in three.js and TypeScript: destructible tanks, procedural arenas, and a deterministic 60 Hz simulation.
[Play it](https://sky-is-green.github.io/vectorzone/).

**[OpenFG](https://github.com/sky-is-green/openfg)** — MIT-licensed optical-flow frame generation for Linux: an original C++/GLSL backend and Vulkan layer with 2×/3×/4× insertion, same-GPU and cross-GPU DMA-BUF, and adaptive target FPS that won't start FG until below the threshold.

## 📄 Papers

- **[Splinter Memory](https://github.com/sky-is-green/hive/blob/main/splinter/SPLINTER-WHITE-PAPER.md)** — managed-decay context curation for long-horizon conversations: the bounded context, the encoder fleet, the measured verdicts and the negative results.
- **[The Hive Cascade](https://github.com/sky-is-green/hive/blob/main/cascade/CASCADE-PAPER.md)** — a gold-free verification-and-repair loop for local models: solve → detect → repair → escalate, with the controller contract and the measured tier table. [Visual companion](https://huggingface.co/spaces/SkyIsNotGreen/hive-cascade-paper).
- **[OpenFG (WIP)](https://github.com/sky-is-green/openfg/blob/main/docs/OPENFG-WHITEPAPER.md)** — frame generation for Vulkan on Linux: an MIT-licensed optical-flow layer with 2×/3×/4× insertion, same-GPU and same-vendor cross-GPU transport, a static-UI mask for HUD text, and measured RDNA3 results.

## 🛠️ My tech-stack & tools

**LLM & ML**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black) ![Transformers](https://img.shields.io/badge/Transformers-2C2255?style=flat) ![llama.cpp](https://img.shields.io/badge/llama.cpp-000000?style=flat) ![Triton](https://img.shields.io/badge/Triton-4B8BBE?style=flat) ![JAX](https://img.shields.io/badge/JAX-2C8EBB?style=flat) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)

**Systems & performance**

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white) ![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat&logo=nvidia&logoColor=white) ![ROCm](https://img.shields.io/badge/ROCm-ED1C24?style=flat&logo=amd&logoColor=white) ![OpenCL](https://img.shields.io/badge/OpenCL-2E8BC0?style=flat) ![Vulkan](https://img.shields.io/badge/Vulkan-A41E22?style=flat&logo=vulkan&logoColor=white) ![GLSL](https://img.shields.io/badge/GLSL-5586A4?style=flat&logo=opengl&logoColor=white) ![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat&logo=cmake&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

**Web & tooling**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white) ![pnpm](https://img.shields.io/badge/pnpm-F69220?style=flat&logo=pnpm&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white) ![Svelte](https://img.shields.io/badge/Svelte-FF3E00?style=flat&logo=svelte&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black) ![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat&logo=three.js&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

**Data & testing**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat&logo=vitest&logoColor=white) ![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=flat&logo=ruff&logoColor=black) ![Hypothesis](https://img.shields.io/badge/Hypothesis-BD1C2B?style=flat)

## 📬 Connect with me

[![Hugging Face](https://img.shields.io/badge/Hugging_Face-SkyIsNotGreen-FFD21E?style=flat&logo=huggingface&logoColor=black)](https://huggingface.co/SkyIsNotGreen)
[![Portfolio](https://img.shields.io/badge/Portfolio-sky--is--green.github.io-5df08a?style=flat&logo=github)](https://sky-is-green.github.io/)

---

*Some experimental/personal work remains in private repositories while it's in progress.*
