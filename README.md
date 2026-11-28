# MAIX — Complete AI, Reinforcement Learning & Voice Audio Guide

[![Chapters](https://img.shields.io/badge/Chapters-56-4f8ef7?style=for-the-badge)](#curriculum)
[![Interactive RL](https://img.shields.io/badge/Live%20Lab-5x5%20Q--Learning-34d399?style=for-the-badge)](#interactive-labs)
[![Voice Audio](https://img.shields.io/badge/Voice%20Audio-Built--In%20TTS%20%2B%20Synth-f472b6?style=for-the-badge)](#interactive-labs)
[![License: MIT](https://img.shields.io/badge/License-MIT-a78bfa?style=for-the-badge)](LICENSE)

**MAIX** teaches Artificial Intelligence and Reinforcement Learning from absolute zero to serious modern techniques (**DQN, PPO, RLHF, GRPO, Multi-Agent Self-Play, and Voice/Audio AI**) — in plain English alongside real math, runnable Python/PyTorch code, spoken audio lessons, and an interactive in-browser RL simulator.

---

## ✨ What's New & Improved

- **🎨 Modern Interactive UI (`MAIX.html` / `index.html`)**
  - **Live Search & Category Filters**: Instantly filter across Foundations, Neural Networks, Reinforcement Learning, Voice & Audio AI, Python/sklearn, and Glossary.
  - **🐣 Simple / 🔬 Serious Mode Toggle**: Switch between beginner intuition only, serious math/code only, or both side by side.
  - **Progress Tracker & Copyable Code**: Track completed chapters (`localStorage`) and copy any code snippet in one click.
- **🔊 Voice Audio Examples & Sound Lab**
  - **Listen to Any Chapter**: Built-in Web Speech API narration (`0.85x / 1.0x / 1.25x`) on every chapter.
  - **Curated Spoken Lessons**: Click-to-hear walkthroughs with live transcript for Neural Networks, Backpropagation, Q-Learning, and PPO/RLHF.
  - **Web Audio Visualizer**: Play real waveforms and RL reward chimes (`+10` chime / `-1` wall buzz) on a live `<canvas>` oscilloscope.
- **🤖 Serious Reinforcement Learning Expansion (CH 39–45 & CH 51–55)**
  - **Interactive 5×5 GridWorld Q-Learning Simulator**: Watch an agent explore vs. exploit live, tune `α` and `γ`, or train 200 episodes in one click.
  - **CH 51**: Markov Decision Processes (MDP), Return $G_t$, $V(s)$, and $Q(s,a)$
  - **CH 52**: Deep Q-Networks (DQN), Experience Replay & Target Networks (PyTorch)
  - **CH 53**: Policy Gradients, Actor-Critic & PPO
  - **CH 54**: RLHF, DPO & GRPO (How ChatGPT & Reasoning Models Learn)
  - **CH 55**: Multi-Agent RL & Self-Play
  - **CH 56**: Voice & Audio AI + Interactive Sound Lab

---

## 🚀 Quick Start

1. Open `MAIX.html` (or `index.html`) directly in any modern browser (Chrome, Firefox, Edge, Safari) — **no server or install required**.
2. Or read the plain-text edition in [`MAIX.txt`](MAIX.txt).
3. To serve locally:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000`.
