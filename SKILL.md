---
name: paper-video-workflow
description: End-to-end production workflow for beginner-friendly, cold-minimalist Remotion vector-animation explainer videos of AI papers (no voiceover, 120 BPM score with silence drops, bilingual subtitles, Chrome-rendered vector storyboards, parallel multi-agent builds, and AI art + vector-composited 3:4 / 4:3 covers). Use whenever starting a new paper explainer video, auditing a script or storyboard, fixing Remotion pacing/jitter/audio issues, or exporting final 1080p MP4s and covers.
---

# AI Paper Explainer Video Workflow

A repeatable 7-stage production workflow distilled from building an 8-minute, 18-shot cold-minimalist Remotion explainer film for *Attention Is All You Need* (`v1 → v8.1`). It pairs **verified primary-source research**, **human approval gates**, **Chrome vector storyboards**, **parallel mutually exclusive subagent builds**, and **dual-layer QA**.

## Core Operating Principles

1. **精简，不是压缩（Prune, Don't Squish）**：删掉工程调参补丁（如 `Dropout`、`Label Smoothing`、`Warmup`、`Post-LN`），把真正决定架构成败的核心创新留足时间讲透。时长以质量为准，宁可先做清楚再裁末尾死停顿，不要一开始硬压成听不懂的快进摘要。
2. **随用随补背景（Just-in-Time Prerequisites）**：不要在开头堆一堵「前置数学墙」。每个专家默认会的背景概念，必须**紧贴它第一次登场的那一镜前面**补清（例如：坐标系与点积 `= 0` 紧贴 `Q/K` 评分；`−∞` 黑板防作弊紧贴 `Q/K/V` 后）。
3. **无旁白 ≠ 无情绪**：用 `120 BPM` 极简电子配乐 + 拟真交互音效（机械键盘、回车、流式拨弦、转场呼啸）带节奏，并在 **2–3 个核心转折前挖出 `0.6–0.8s` 纯静音留白再 Drop**。
4. **冷感极简视觉秩序**：哑光曜石黑底（`#07090D`）、洁白文字（`#F3F6FA`）、单一冰灰蓝主强调色（`#8FB6D4`）、克制的陶土红（`#C07B76`）仅用于瓶颈/错误/遮罩。**零光污染、零死黑 PPT 章节页、零底部进度条。**
5. **人审关卡先行，未拍板不动视频代码**：文稿和分镜未通过用户审核前，严禁大改 Remotion 渲染代码。

## 7-Stage Pipeline

| Stage | Goal | Key Gate / Deliverable |
| :--- | :--- | :--- |
| **0. Paper & Facts** | Download real PDF, check header/pages, extract exact formulas/tables/figures, and verify any modern model names/dates via web search. | `papers/*.pdf` verified; discrepancies noted (e.g., Table vs prose typos, blog examples vs paper appendix). |
| **1. Plain Script** | Write a mother script in the user's real speaking style using everyday native-language examples (not stiff literal translations). Limit on-screen equations to the **1 core formula**. | User approves `docs/<paper>_plain_guide.md`. |
| **2. Vector Storyboard** | Render multi-sheet `2400×1440` HTML+SVG storyboards via local **Chrome/Edge Headless** (never AI image gen for text/math diagrams). Visually inspect every sheet for clipping/overlap/orphan wraps. | User annotates & approves `docs/storyboard/*.png`. |
| **3. Contract, Score & Parallel Build** | Freeze `src/vN/timeline.ts` (shot bounds, chapter pills, bilingual cues), synthesize `120 BPM` WAV with silence-before-drop windows, then fan out **3 parallel subagents** with strictly mutually exclusive files (`Act1.tsx`, `Act2.tsx`, `Act3.tsx`), each `<Sequence>` running at local `frame = 0`. | `tsc --noEmit` exit `0`. |
| **4. Dual-Layer QA** | Run an **independent read-only audit subagent** (timeline continuity, static zero-jitter isolation, zero `Math.random()` / CSS animations / SVG HTML tags, privacy, factual honesty) AND export discrete **muted** PNG keyframes across every shot for visual inspection. Fix defects & re-verify. | Audit ALL PASS + every keyframe inspected clean. |
| **5. Pacing Trim & Render** | Measure each shot's real `max_t` animation completion timestamp; trim dead idle tails (keep `2–3s` crisp settling hold without speeding up audio/animations), regenerate synced score, re-check sync frames, then render `1920×1080` `30 fps` H.264 `CRF 12` (`--concurrency=6` on 8 logical CPUs) + `ffmpeg -i` stream verification. | Final MP4 in `out/` + clean stream metadata. |
| **6. Covers (`3:4` & `4:3`)** | Generate **text-free** architectural cover art via an image generator, inspect edges/horizon, then composite razor-sharp Chinese/English typography via Chrome HTML/SVG. If one aspect ratio hits rate-limit quota, seamlessly extend the succeeded plate using exact edge RGB sampling + feathered mask + horizon line matching (disclose honestly!). | `out/covers/cover_3x4.png` + `cover_4x3.png` + untouched raw plate. |
| **7. Git Closure** | Commit clean source, scripts, storyboards, and tiny metadata JSON locally (`git commit`). Keep `out/` and huge reproducible `.wav` files (>50 MB) out of Git. **Never silently `git push` without user confirmation.** | Clean `git status` + local commit SHA. |

## Recommended Directory Layout

```text
<series-root>/                         # e.g. ./ai-paper-videos/
├── WORKFLOW.md                        # Series entry point & quick checklist
├── .agents/skills/
│   ├── paper-video-workflow/          # Mounted from this repository
│   └── remotion-best-practices/       # Optional companion Remotion skill
└── <paper-name>/                      # Own Git repo per paper film
    ├── papers/                        # Verified primary PDF
    ├── docs/
    │   ├── <paper>_plain_guide.md     # Approved plain-language master script
    │   ├── storyboard/                # HTML + 2400×1440 PNG review sheets
    │   └── retrospective.md           # Project lessons & metrics
    ├── scripts/
    │   ├── generate_storyboard*.py    # Chrome headless vector storyboard renderer
    │   ├── generate_vN_score.py       # Deterministic 48 kHz 120 BPM WAV synth
    │   └── generate_covers.py         # 3:4 & 4:3 Chrome typography compositor
    ├── public/audio/                  # meta.json committed; large .wav reproducible locally
    ├── src/
    │   ├── components/                # Reusable CameraRig, BilingualSubtitle, EnergyPulse
    │   └── vN/                        # timeline.ts, ChapterPill.tsx, FilmVN.tsx, Act1..3.tsx
    └── out/                           # Gitignored MP4 renders, QA frames, covers
```

## Progressive Reference

Read [references/lessons_learned.md](references/lessons_learned.md) whenever designing storyboards, debugging Remotion/Chrome rendering on Windows, pacing a film, invoking image generators, or reviewing a finished cut.

## Non-Negotiable Guardrails

- **Static zero-jitter lock**: Opening/closing dialogs, standalone formula cards, and monumental end titles MUST mount **outside** `<CameraRig>` drift on integer pixels (`Math.round()`).
- **Subtitle grammar**: Type A (text-as-hero: opening dialog, final boom statement) → **no bottom subtitle**. Type B (animation-as-hero) → minimal floating `ChapterPill` (`~3s` auto-hide) + centered bilingual ZH+EN bottom subtitle (`bottom` clear by `175px`).
- **SVG hygiene**: Never put HTML tags (`<b>`, `<span>`, `<div>`) inside SVG `<text>` — always use `<tspan>`. Never use `Math.random()` or CSS `transition`/`animation`/`@keyframes`.
- **Facts & privacy**: Never cite a blog post as the original paper; never pretend non-linear scores (like `BLEU`) are linear multipliers (`×`); never leak personal names from user screenshots; never claim to run unavailable subagent models or scrape copyrighted broadcast news clips.
