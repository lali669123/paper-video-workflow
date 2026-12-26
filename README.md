<div align="center">

# AI Paper Explainer Video Workflow

**An Agent Skill for turning landmark AI papers into cold-minimalist, beginner-friendly Remotion vector-animation explainer films — zero voiceover, 120 BPM procedural score with silence drops, bilingual subtitles, Chrome vector storyboards, and parallel multi-agent builds.**

**English** | [简体中文](./README.zh-CN.md) | [日本語](./README.ja.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-8FB6D4.svg)](./LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-07090D.svg)](./SKILL.md)
[![Remotion](https://img.shields.io/badge/Animation-Remotion%204-0B84F3.svg)](https://www.remotion.dev/)

</div>

---

## What Makes This Workflow Different?

Distilled from producing an 8-minute, 18-shot *Attention Is All You Need* explainer film (`v1 → v8.1`), this skill encodes hard-won pedagogical, visual, audio, and Remotion engineering guardrails so AI coding agents stop generating jittery, slide-deck-like, or factually sloppy paper videos:

- **Prune, Don't Squish**: Drops minor training patches (`Dropout`, `Label Smoothing`, `Warmup`) to give core architectural breakthroughs room to breathe, then trims *only* measured dead idle tails (`max_t + 2–3s`) instead of speeding up the whole MP4.
- **Just-in-Time Prerequisites**: Never dumps a terrifying "math wall" at the start. Every prerequisite concept (coordinate dot product `= 0`, causal `-∞` masking) appears *immediately before* the shot that uses it.
- **Cold-Minimalist Visual Order**: Matte obsidian (`#07090D`), crisp alabaster (`#F3F6FA`), ice-slate blue (`#8FB6D4`), and restrained terracotta (`#C07B76`) for bottlenecks/masks. Zero glowing neon clutter, zero PPT chapter cards, zero bottom progress bars.
- **No Voiceover ≠ No Emotion**: Driven by a procedural `120 BPM` minimal electronic WAV score, synthesized tactile mechanical SFX, and deliberate `0.6–0.8s` pure-silence drops before major visual reveals.
- **Contract-First Parallel Multi-Agent Builds**: Freezes `timeline.ts` first, fans out strictly mutually exclusive `Act1.tsx` / `Act2.tsx` / `Act3.tsx` builders, then runs an **independent read-only audit + muted keyframe PNG inspection** before rendering 1080p H.264 `CRF 12`.
- **Battle-Tested Pitfall Catalog**: Includes [`references/lessons_learned.md`](./references/lessons_learned.md) covering static-text subpixel jitter locks, exact Y-down SVG perpendicular math, Windows Remotion sparse `--frames` audio crash workarounds, and text-free AI cover plate + Chrome SVG typography compositing.

---

## 7-Stage Pipeline

```mermaid
flowchart LR
    S0["Stage 0<br/>Primary PDF & Fact Check"] --> S1["Stage 1<br/>Plain-Language Script"]
    S1 --> G1{{"Human Gate #1"}}
    G1 --> S2["Stage 2<br/>Chrome Vector Storyboards<br/>(2400x1440 PNG)"]
    S2 --> G2{{"Human Gate #2"}}
    G2 --> S3["Stage 3<br/>Frozen timeline.ts + 120 BPM Score<br/>+ Parallel Act1/2/3 Agents"]
    S3 --> S4["Stage 4<br/>Read-Only Code Audit<br/>+ Muted Keyframe QA"]
    S4 --> S5["Stage 5<br/>Idle-Tail Trim &<br/>1080p CRF 12 Render"]
    S5 --> S6["Stage 6<br/>3:4 & 4:3 Covers<br/>(AI Plate + Chrome SVG)"]
    S6 --> S7["Stage 7<br/>Clean Local Git Closure"]
```

---

## Installation

Mount this repository directly into your paper-video workspace (works with **Claude Code**, **Antigravity**, **Codex**, **Cursor**, and any `SKILL.md`-compatible agent):

```bash
git clone https://github.com/lali669123/paper-video-workflow.git .agents/skills/paper-video-workflow
```

> **Optional companion skill**: Pair with Remotion's official `remotion-best-practices` skill for framework-level Remotion API patterns.

### Quick Start

Once mounted, simply tell your agent:

> *"Start a new paper explainer video for `<Paper Name or arXiv link>` following `paper-video-workflow`."*

The agent will automatically verify the real PDF first, draft the plain-language mother script, render Chrome headless vector storyboards for your review, build the Remotion acts in parallel, audit every shot, and render the final 1080p MP4 and dual-ratio covers.

---

## Repository Structure

```text
paper-video-workflow/
├── SKILL.md                          # Core 7-stage protocol & non-negotiable guardrails
├── README.md / README.zh-CN.md / README.ja.md
├── LICENSE                           # MIT License
└── references/
    └── lessons_learned.md            # Deep engineering, visual, audio & Windows Remotion lessons
```

---

## License

Released under the [MIT License](./LICENSE).
