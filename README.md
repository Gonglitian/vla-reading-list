# VLA Reading List [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 🗣️➡️🤖 **VLA (Vision-Language-Action)**: A **minimal** reading list for getting started with the dual architecture paradigm — a pretrained Vision-Language Model (VLM) backbone paired with a separate Action Expert (diffusion / flow matching / DiT).

A curated, deliberately short list of papers and code for understanding modern VLA architectures.

> **Scope.** This list focuses on the **VLM + Action Expert** dual architecture that emerged with π₀ and has since become the dominant paradigm (GR00T N1, DexVLA, etc.). End-to-end autoregressive VLAs (RT-2, OpenVLA) are included as essential historical context. For a comprehensive survey covering 80+ papers, see [Awesome-VLA-Papers](https://github.com/Psi-Robot/Awesome-VLA-Papers) and [Awesome-VLA](https://github.com/yueen-ma/awesome-vla).

---

## 📋 Table of Contents

- [Reading Order](#reading-order)
- [A. Historical Foundations](#a-historical-foundations)
- [B. The Dual Architecture (VLM + Action Expert)](#b-the-dual-architecture-vlm--action-expert)
- [C. Survey](#c-survey)
- [Architecture Cheat Sheet](#architecture-cheat-sheet)
- [Citation](#citation)
- [Related Awesome Lists](#related-awesome-lists)
- [License](#license)

---

## Reading Order

1. **RT-2** — where VLA came from
2. **π₀** — the dual architecture blueprint
3. **GR00T N1** — same blueprint at production scale
4. **OpenVLA** — hands-on, open-source, fine-tune on your own robot
5. **π₀.₅** + **DexVLA** — variant designs on the dual architecture theme
6. **Survey** — zoom out for the full landscape

---

## A. Historical Foundations

The papers that established the VLA concept — a VLM fine-tuned to output robot actions.

| Paper | Venue | Year | TL;DR | Links |
|-------|-------|------|-------|-------|
| **RT-2** — Vision-Language-Action Models Transfer Web Knowledge to Robotic Control | CoRL | 2023 | Coined "VLA"; co-fine-tunes PaLI-X (55B VLM) on web + robot data, outputs actions as discrete text tokens. | [[Paper]](https://robotics-transformer2.github.io/assets/rt2.pdf) [[Project]](https://robotics-transformer2.github.io) |
| **OpenVLA** — An Open-Source Vision-Language-Action Model | CoRL | 2024 | Leading open-weight VLA baseline: 7B Llama 2 + DINOv2/SigLIP, autoregressive discrete tokens, LoRA-fine-tunable. | [[Paper]](https://arxiv.org/abs/2406.09246) [[Code]](https://github.com/openvla/openvla) |

---

## B. The Dual Architecture (VLM + Action Expert)

The paradigm shift: a frozen/pre-trained VLM for semantic understanding, plus a separate action expert (flow matching / diffusion / DiT) for continuous, chunked action generation.

| Paper | Venue | Year | TL;DR | Links |
|-------|-------|------|-------|-------|
| **π₀** — A Vision-Language-Action Flow Model for General Robot Control | arXiv | 2024 | **The blueprint.** PaliGemma 3B VLM + 300M flow-matching diffusion action expert. Continuous action chunks, 10k+ hours cross-embodiment data. | [[Paper]](https://arxiv.org/abs/2410.24164) [[Code]](https://github.com/Physical-Intelligence/openpi) |
| **π₀.₅** — a Vision-Language-Action Model with Open-World Generalization | ICML | 2025 | Extends π₀ to open-world mobile manipulation. Hierarchical: predicts semantic subtask → action chunks. 400+ hours in-home data. | [[Paper]](https://arxiv.org/abs/2504.16054) [[Code]](https://github.com/Physical-Intelligence/openpi) |
| **GR00T N1** — An Open Foundation Model for Generalist Humanoid Robots | arXiv | 2025 | NVIDIA's production dual architecture: VLM reasoning (System 2) + DiT action module (System 1). Open-weight, human-focused. | [[Paper]](https://arxiv.org/abs/2503.14734) [[Code]](https://github.com/NVIDIA/Isaac-GR00T) [[Model]](https://huggingface.co/nvidia/GR00T-N1-2B) |
| **DexVLA** — Vision-Language Model with Plug-In Diffusion Expert for General Robot Control | arXiv | 2025 | Most explicit dual-architecture articulation: *plug-in* diffusion expert pre-trained separately on cross-embodiment data, aligned via curriculum learning. | [[Paper]](https://arxiv.org/abs/2502.05855) [[Code]](https://github.com/juruobenruo/DexVLA) |

---

## C. Survey

| Paper | Venue | Year | TL;DR | Links |
|-------|-------|------|-------|-------|
| **Vision-Language-Action Models for Robotics: A Review Towards Real-World Applications** | IEEE Access | 2025 | Comprehensive survey of 80+ VLA papers: architecture taxonomy, modality processing, datasets, benchmarks, robot platforms. | [[Paper]](https://arxiv.org/abs/2510.07077) [[Project]](https://vla-survey.github.io) |

---

## Architecture Cheat Sheet

| Paper | VLM Backbone | Action Expert | Action Format | Open Source |
|-------|-------------|---------------|---------------|-------------|
| RT-2 | PaLI-X (55B) | None (unified) | Discrete text tokens | No |
| OpenVLA | Llama 2 (7B) | None (unified) | Discrete tokens | Yes |
| π₀ | PaliGemma (3B) | Flow Matching (300M) | Continuous chunks | Yes |
| π₀.₅ | PaliGemma (3B) | Flow Matching | Continuous chunks | Yes |
| GR00T N1 | Cosmos-Reason (2B) | DiT | Continuous chunks | Yes |
| DexVLA | VLM | Plug-in Diffusion | Continuous chunks | Yes |

---

## Citation

If this list helps your research, please cite the original papers listed above. This repository is only an index.

## Related Awesome Lists

- [Awesome-VLA-Papers](https://github.com/Psi-Robot/Awesome-VLA-Papers) — from *A Survey on VLA Models: An Action Tokenization Perspective*
- [Awesome-VLA](https://github.com/yueen-ma/awesome-vla) — from *A Survey on VLA Models for Embodied AI*
- [Awesome Embodied AI](https://github.com/fendouai/awesome-embodied-ai) — bilingual reference for VLA models, robotics software, datasets and benchmarks
- [Awesome-Physical-AI](https://github.com/keon/awesome-physical-ai) — broader Physical AI papers

## License

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)
