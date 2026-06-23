# VLA Reading List

A **minimal** reading list for getting started with Vision-Language-Action (VLA) models, with a focus on the dual architecture paradigm: a pretrained Vision-Language Model (VLM) backbone paired with a separate Action Expert (diffusion / flow matching / DiT).

> This list is deliberately short — just enough to understand the core ideas. For a comprehensive survey of the field, see [Awesome-VLA-Papers](https://github.com/Psi-Robot/Awesome-VLA-Papers) and [Awesome-VLA](https://github.com/yueen-ma/awesome-vla).

---

## Papers

### 1. RT-2 — Vision-Language-Action Models Transfer Web Knowledge to Robotic Control

The paper that coined the term "VLA" and established the paradigm of co-fine-tuning a large VLM (PaLI-X / PaLM-E) on both web data and robot trajectories, outputting actions as discrete text tokens.

- **arXiv**: N/A (published via Google DeepMind blog)
- **Paper**: https://robotics-transformer2.github.io/assets/rt2.pdf
- **Project Page**: https://robotics-transformer2.github.io
- **Venue**: CoRL 2023
- **Code**: Proprietary (no official open-source release)

---

### 2. OpenVLA — An Open-Source Vision-Language-Action Model

The leading open-weight VLA baseline. 7B Llama 2 backbone + DINOv2/SigLIP vision encoder, autoregressive discrete action tokens. Fine-tunable via LoRA on new embodiments.

- **arXiv**: https://arxiv.org/abs/2406.09246
- **GitHub**: https://github.com/openvla/openvla
- **Venue**: CoRL 2024

---

### 3. π₀ — A Vision-Language-Action Flow Model for General Robot Control

**The blueprint for the VLM + Action Expert dual architecture.** PaliGemma 3B VLM backbone + a separate 300M flow-matching diffusion action expert. Supports action chunking with continuous action trajectories, trained on 10k+ hours of cross-embodiment robot data.

- **arXiv**: https://arxiv.org/abs/2410.24164
- **GitHub**: https://github.com/Physical-Intelligence/openpi
- **Venue**: arXiv 2024

---

### 4. π₀.₅ — a Vision-Language-Action Model with Open-World Generalization

Extends π₀'s dual architecture to open-world mobile manipulation. Adds hierarchical planning: first predicts a semantic subtask label, then generates action chunks. Trained on 400+ hours of in-home mobile manipulation data.

- **arXiv**: https://arxiv.org/abs/2504.16054
- **GitHub**: https://github.com/Physical-Intelligence/openpi
- **Venue**: ICML 2025

---

### 5. GR00T N1 — An Open Foundation Model for Generalist Humanoid Robots

NVIDIA's production-grade dual architecture: VLM reasoning module (System 2) + Diffusion Transformer action module (System 1). Open-weight, trained on mixtures of real robot demos, simulation, and neural-generated data.

- **arXiv**: https://arxiv.org/abs/2503.14734
- **GitHub**: https://github.com/NVIDIA/Isaac-GR00T
- **HuggingFace**: https://huggingface.co/nvidia/GR00T-N1-2B
- **Venue**: arXiv 2025

---

### 6. DexVLA — Vision-Language Model with Plug-In Diffusion Expert for General Robot Control

The most explicit articulation of the dual architecture: a *plug-in* diffusion expert that is pre-trained separately on cross-embodiment data, then aligned to specific embodiments via a curriculum learning strategy. Supports single-arm, bimanual, and dexterous hand.

- **arXiv**: https://arxiv.org/abs/2502.05855
- **GitHub**: https://github.com/juruobenruo/DexVLA
- **Venue**: arXiv 2025

---

### 7. Vision-Language-Action Models for Robotics: A Review Towards Real-World Applications (Survey)

Comprehensive survey covering 80+ VLA papers: architecture taxonomy, modality processing, datasets, benchmarks, and robot platforms. Good starting point for understanding the full landscape.

- **arXiv**: https://arxiv.org/abs/2510.07077
- **Project Page**: https://vla-survey.github.io
- **Venue**: IEEE Access 2025

---

## Suggested Reading Order

1. **RT-2** — understand where VLA came from
2. **π₀** — understand the dual architecture blueprint
3. **GR00T N1** — see the same blueprint at production scale
4. **OpenVLA** — hands-on, open-source, fine-tune on your own robot
5. **π₀.₅** + **DexVLA** — variant designs on the dual architecture theme
6. **Survey** — zoom out for the full landscape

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
