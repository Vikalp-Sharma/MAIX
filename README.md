# MAIX — Complete AI, Reinforcement Learning & Voice Audio Academy

[![Chapters](https://img.shields.io/badge/Chapters-57-4f8ef7?style=for-the-badge)](index.html)
[![Interactive RL](https://img.shields.io/badge/Live%20Lab-5x5%20Q--Learning-34d399?style=for-the-badge)](index.html#rl-playground)
[![Voice Audio](https://img.shields.io/badge/Voice%20Audio-Built--In%20TTS%20%2B%20Synth-f472b6?style=for-the-badge)](index.html#ch56)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red?style=for-the-badge)](LICENSE)

**MAIX** teaches Artificial Intelligence and Reinforcement Learning from foundational intuition to deep learning and modern reinforcement learning (**DQN, PPO, RLHF, DPO, GRPO, Multi-Agent Self-Play, and Voice/Audio AI**) — in parallel **Simple** and **Serious** tracks, complete with runnable code examples, voice narration, a live Web Audio synthesizer, a neuron forward-pass playground, a 5×5 Q-Learning simulator, and an interactive quiz.

---

## Features

- **57 Interactive Chapters (`index.html` / `MAIX.html`)**:
  - Live instant search (`/`), category filters, **Simple / Serious / Both** mode toggle, persisted theme & study progress (`localStorage`), local study notes, and copyable code blocks.
- **Voice Audio & Web Audio Visualizer (`CH 56`)**:
  - Built-in browser Web Speech API narration (`0.85x / 1.0x / 1.25x`), optional ElevenLabs Neural Voice playback, curated audio lessons, and real-time `<canvas>` waveform + spectrum visualizer.
- **Interactive AI & RL Labs**:
  - **Live Neuron Simulator (`CH 21`)**: Adjust weights, inputs, and bias to observe `z`, `ReLU`, and sigmoid outputs in real time.
  - **5×5 GridWorld Q-Learning Studio (`CH 43`)**: Tune learning rate `α`, discount `γ`, exploration `ε`, switch obstacle presets, single-step or batch-train episodes, and watch Q-values and reward curves evolve live.
  - **Built-In Mastery Quiz (`CH 56`)**: Instant score feedback and Web Audio reward chimes.

---

## Quick Start

1. Open `index.html` (or `MAIX.html`) directly in any modern browser — **no build step or install required**.
2. Or serve locally:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000`.
3. A plain-text curriculum snapshot is also included in [`MAIX.txt`](MAIX.txt).

---

## Repository Structure

```text
MAIX/
├── index.html   # Interactive AI & RL Academy web app (57 chapters + labs)
├── MAIX.html    # Mirrored HTML build (identical to index.html)
├── MAIX.txt     # Plain-text chapter export snapshot
├── README.md    # Documentation
└── LICENSE      # Proprietary All-Rights-Reserved license
```

---

## License

Copyright (c) 2026 Vikalp Sharma. **All Rights Reserved.**  
Strict No-Copy Proprietary License — copying, redistribution, modification, or derivative use is strictly prohibited without prior written permission. See [`LICENSE`](LICENSE).
