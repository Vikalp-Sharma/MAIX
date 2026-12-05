<div align="center">

# MAIX — AI, Reinforcement Learning & Voice Audio Academy

*Interactive single-file handbook taking you from foundational intuition to **Transformers, DQN, PPO, RLHF/DPO/GRPO, Multi-Agent Self-Play, and Voice AI**.*

[![Chapters](https://img.shields.io/badge/Chapters-57-4f8ef7?style=for-the-badge)](index.html)
[![Interactive RL](https://img.shields.io/badge/Live%20Lab-5x5%20Q--Learning-34d399?style=for-the-badge)](index.html#ch43)
[![Voice Audio](https://img.shields.io/badge/Voice%20Audio-Built--In%20TTS%20%2B%20Synth-f472b6?style=for-the-badge)](index.html#ch56)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red?style=for-the-badge)](LICENSE)

[TL;DR](#tldr) • [Curriculum Overview](#curriculum-map-57-chapters) • [Interactive Labs](#interactive-labs) • [Quickstart](#quickstart) • [Repository Structure](#repository-structure) • [License](#license)

</div>

---

## TL;DR

**MAIX** bundles a complete **57-chapter interactive AI engineering book**, runnable in any browser from a single zero-build HTML file (`index.html` / identical mirror `MAIX.html`), teaching every topic in parallel **Simple** (plain English) and **Serious** (mathematics & code) tracks.

- **Zero backend required**: Instant search (`/`), persisted dark/light theme & reading progress (`localStorage`), inline personal notes, and one-click code copy.
- **Hands-on browser simulators**: Interactive single-neuron forward pass (`CH21`), live **5×5 GridWorld Q-Learning simulator** (`CH43`) with tunable `α`, `γ`, `ε` & reward charts, plus **Web Audio synthesizer, TTS narration, and quiz** (`CH56`).
- **Open locally in 1 second**: Open [`index.html`](index.html) directly or run `python3 -m http.server 8000`.

---

## Learning Progression

```mermaid
flowchart LR
    P1["Foundations (CH01-09, CH57)"] --> P2["Model Mechanics (CH10-18)"]
    P2 --> P3["Neural Nets & Backprop (CH19-27)"]
    P3 --> P4["CNNs, RNNs & Transformers (CH28-38)"]
    P4 --> P5["Classic & Deep RL (CH39-45, CH51-55)"]
    P4 --> P6["Python, sklearn & Voice AI (CH46-50, CH56)"]
```

---

## Curriculum Map (57 Chapters)

| Module | Chapters | Covered Topics |
| :--- | :--- | :--- |
| **Foundations & Libraries** | `CH01–CH09`, `CH57` | Computing basics, code vs. AI, Supervised/Unsupervised/RL overview, and library function intuition before coding |
| **Model Mechanics** | `CH10–CH18` | Blank models, weights, biases, `X`/`Y` datasets, labels, epochs, loss functions, and learning rate |
| **Neural Networks & Math** | `CH19–CH27` | Neurons, dense layers, forward pass, ReLU, Softmax, decision boundaries, and backpropagation |
| **Modalities & Deep Architectures** | `CH28–CH38` | Tabular, Text, Image & Audio data, over/underfitting, dataset splits, scaling, CNNs, RNNs, and Transformers |
| **Classic & Frontier RL** | `CH39–CH45`, `CH51–CH55` | State/Action/Reward, Q-Tables, Bellman equation, epsilon-greedy, MDPs, DQN + replay, PPO, RLHF/DPO/GRPO, Multi-Agent Self-Play |
| **Engineering Practice & Reference** | `CH46–CH50` | Python crash course, Tkinter GUI apps, `scikit-learn` toolkit, AI function reference, and complete glossary |
| **Voice AI & Audio Lab** | `CH56` | Voice synthesis principles, Web Speech narration, curated audio lessons, spectrum canvas, and mastery quiz |

---

## Interactive Labs

- **5×5 GridWorld Q-Learning Studio (`CH43`)**: Tune `α`, `γ`, and `ε`, toggle obstacle layouts, run single-step or accelerated batch episodes, and inspect live Q-tables alongside reward-per-episode curves.
- **Voice & Sound Synthesizer Lab (`CH56`)**: Built-in Web Speech TTS speed controls (`0.85x / 1.0x / 1.25x`), optional ElevenLabs Neural Voice key slot, real-time `<canvas>` FFT/waveform visualizer, and interactive audio mastery quiz.
- **Adaptive Study UX**: Theme switcher (`theme-select`), **Simple / Serious / Both** reader modes, bookmarkable `#chNN` chapter anchors, and mobile slide-out navigation.

---

## Quickstart

```bash
git clone https://github.com/Vikalp-Sharma/MAIX.git
cd MAIX
python3 -m http.server 8000
```

Then open `http://localhost:8000` (or open [`index.html`](index.html) directly in Chrome, Firefox, or Safari). A plain-text curriculum snapshot is also provided in [`MAIX.txt`](MAIX.txt).

---

## Repository Structure

```text
MAIX/
├── index.html   # Interactive 57-chapter AI & RL Academy web application
├── MAIX.html    # Mirrored HTML build (kept identical to index.html)
├── MAIX.txt     # Plain-text snapshot of the handbook content
├── README.md    # Documentation
└── LICENSE      # Proprietary All-Rights-Reserved license
```

---

## License

Copyright (c) 2026 Vikalp Sharma. **All Rights Reserved.**  
Strict No-Copy Proprietary License — copying, redistribution, modification, or derivative use is strictly prohibited without prior written permission. See [`LICENSE`](LICENSE).
