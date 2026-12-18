# Hi, I'm Nik

CS freshman at Washington University in St. Louis (Class of 2030), minoring in Philosophy-Neuroscience-Psychology and Computational AI. I build ML systems from scratch so I understand what's happening under the hood, not just which library function to call.

## Currently

- Working on a non-invasive EEG brain-computer interface project in Prof. Eric Leuthardt's lab (WashU Neurosurgery), starting with the lab's EEG data before we build a head-worn EEG wearable in spring 2027
- Doing for-credit research in Prof. ShiNung Ching's lab (ESE 2991), learning neural signal processing
- Swimming distance freestyle on the WashU varsity team
- Looking for internships and research opportunities: nikbrus0112@gmail.com

## Projects

**Apps and tools I use myself**
- [open-audio-router](https://github.com/nikbrus0112-sketch/open-audio-router): a free Chrome extension that sends any tab's audio to any output device, with per-site memory, 0–300% volume boost, live level meters and hotkeys. v0.3.0 adds a macOS menu bar app that routes whole apps (Spotify, Zoom, Music) through Core Audio process taps. CI-tested, three releases
- **DJUI** (private): a local web app for planning DJ sets on my Pioneer DDJ-FLX4. It analyzes my library (BPM, key, vocals, energy), suggests and ranks the next song, renders previews of different ways to mix two tracks, and coaches the transition on a 3D model of the controller while judging my moves over MIDI. Python/FastAPI, Demucs, librosa, React, three.js
- **Driftless** (private): an Android app that keeps Instagram useful and stops the endless scroll, with a daily Reels limit, a feed that stops at "You're all caught up", quiet hours and anti-cheat delays. Kotlin, Accessibility Service, signed APKs built in CI
- [resume-tailor](https://github.com/nikbrus0112-sketch/resume-tailor): scores a resume against a target role and rewrites it as a tailored one-page .docx

**From scratch**
- [micrograd](https://github.com/nikbrus0112-sketch/micrograd): a tiny autograd engine, backprop from first principles
- [makemore](https://github.com/nikbrus0112-sketch/makemore): character-level language models from bigram up to a WaveNet-style architecture; a hand-tuned MLP beat the reference loss (2.011 vs 2.17)
- [nanogpt](https://github.com/nikbrus0112-sketch/nanogpt): a GPT-style transformer with self-attention built from scratch
- [build-nanogpt](https://github.com/nikbrus0112-sketch/build-nanogpt): reproducing GPT-2 (124M) with mixed precision, gradient accumulation and LR scheduling
- [Encoder](https://github.com/nikbrus0112-sketch/Encoder): a byte-pair encoding tokenizer, including a GPT-4-style regex tokenizer; I wrote a basic version before looking at any reference code
- [gp-bayesopt](https://github.com/nikbrus0112-sketch/gp-bayesopt): Bayesian optimization with a Gaussian process and Expected Improvement in NumPy only; beat hand-tuned hyperparameters (p = 0.00026)

**Multi-agent RL**
- [gridworld-vdn](https://github.com/nikbrus0112-sketch/gridworld-vdn): DQN, Independent Q-Learning and Value Decomposition Networks under a shared team reward; found and fixed a discount-factor bug, reaching 100% success over 1,000 evaluation episodes
- [gridworld-adversarial-reward](https://github.com/nikbrus0112-sketch/gridworld-adversarial-reward): tests whether VDN's shared credit assignment holds up under reward corruption. VDN beats IQL by 8.9 pp (p ≈ 1.4×10⁻⁶, n = 20). Continuous corruption at 25% reverses that advantage, and transient corruption widens it to +14.3 pp

**LLM evaluation**
- [self-consistency-study](https://github.com/nikbrus0112-sketch/self-consistency-study): chain-of-thought self-consistency on GSM8K with Qwen2.5-1.5B-Instruct; majority-vote sampling raised accuracy from 65.1% to 79.1%, with confidence calibration and failure-mode analysis

## Outside of code

Distance swimmer (500/1000/1650 free). Also into DJing, poker, philosophy, Greek and Roman history, fishing, hiking and carpentry.
