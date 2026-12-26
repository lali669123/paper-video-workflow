# Lessons Learned (Distilled from *Attention Is All You Need* v1 → v8.1)

Every entry below records a **real issue encountered**, its **root cause**, and the **verified fix** to reuse on future paper videos.

---

## 1. Narrative, Pacing & Pedagogy

- **Reject "PPT chapter cards" + progress bars**: Full-screen centered dark chapter slides feel like boring slide decks, and persistent bottom progress bars make learners anxious about length.
  - **Fix**: Replace with a floating minimal `ChapterPill` (`~3s` auto-hide) over live canvas motion and zero bottom video progress bar.
- **Prune vs Compress (精简 ≠ 压缩)**: Trying to cram an entire paper into 3 minutes destroys beginner comprehension; cramming 4 concepts into 28 seconds without voiceover fails visually.
  - **Fix**: First write the full, unhurried, jargon-free explanation (10+ min is fine), drop minor engineering patches (`Dropout`, `Label Smoothing`, `Noam warmup`, `Post-LN`, weight tying, `BPE`), then trim *only* dead idle tails at the end of shots.
- **Measure real dead idle tails via script instead of speeding up the whole MP4**: Global speedup (`1.25×` / `1.37×`) rushes the typing hook, breaks emotional silence pauses, and risks harsh audio artifacts.
  - **Fix**: Scan `Act1/2/3` for each shot's max `smoothRange`/`interpolate`/`spring` timestamp (`max_t`). On v8, shots finished **4–12 seconds early** and sat idle! Trimming each shot's tail to `max_t + 2–3s` (and regenerating the synced score) tightened `10m16s → 8m17s` (`-1m59s`) with **zero** rushed animation and **zero** pitch shift.
- **Native everyday examples > stiff literal translations**: Legal sentences like `法律永远不会完美，但它的执行应当公正。` feel alien in Chinese everyday intuition.
  - **Fix**: Use vivid, natural examples mapped to the exact grammatical point:
    - 3-stage Encoder/Decoder stream: `今天窗外下起了雨`
    - 90° coordinate dot product: `雨伞 · 下雨` vs `雨伞 · 香蕉 (= 0)`
    - Word order: `狗追猫` vs `猫追狗`
    - Pronoun `Q/K/V` & Multi-Head: `小明把雨伞递给小红，因为她怕淋湿。`
    - Autoregressive next-token race: `床前明月___` (`光 94%`)
- **Non-linear metrics honesty**: Never turn `BLEU 28.4 vs 24.6` into "1.15× better quality".
  - **Fix**: Lead with real `FLOPs` training-cost multipliers (`7× / 23× / 54×` cheaper on EN–DE, `52×` on EN–FR) and report equal-compute score deltas (`+3.8 BLEU`) with an explicit note that BLEU is non-linear.
- **Explain causal masking (`−∞`) as a core innovation, NOT a defensive patch**: Viewers appreciate why it belongs right after `Q/K/V` once framed as *"blocks future peeking AND lets the whole sentence train in parallel"*.

---

## 2. Visual Craft & Layout

- **Static-text subpixel shimmer**: Wrapping stationary dialogs or formula panels inside `<CameraRig>` Lissajous subpixel drift makes crisp text visibly shimmer/jitter during playback.
  - **Fix**: Mount Type-A dialogs, standalone equation cards (`SHOT 11`), and monumental end titles (`SHOT 18`) **outside** `<CameraRig>` with `Math.round()` integer pixel positions.
- **Architectural perspective > stacked cartoon rounded boxes**: Stacked `rounded-rect` boxes for a "skyscraper" look amateurish.
  - **Fix**: Build 1-point perspective faceted tapering planes, vertical mullion hairlines, floor plates dissolving upward, diagonal specular reflections, vertical atmospheric light shaft, and wet-plaza mirror reflection.
- **Exact SVG geometry in Y-down coordinates**: Drawing a "90°" arrow pair by eyeball produces visually wrong dot products (e.g., `(+208, -42)` and `(+42, -192)` are NOT orthogonal).
  - **Fix**: Compute perpendiculars mathematically (`(+dx, dy) ⟂ (dy, -dx)` or `(-dy, dx)` — e.g., `(+5, +1)` and `(-1, +5)` satisfy `5*(-1) + 1*5 = 0`!), and align the right-angle corner square to the exact unit vectors.
- **Fade out Phase-1 overlays before Phase-3 curved arcs arrive**: In `Shot10QKVScanFuse`, keeping Phase-1 angle-score chips visible caused dashed Phase-3 arcs to slice across text.
  - **Fix**: Fade out earlier-phase labels cleanly (`1 - smoothRange(t, t0, t1)`) before overlapping paths ignite.
- **Chart integrity**: If a bar chart uses log scale to keep `1×` visible next to `54×`, explicitly label `对数刻度`. If comparing `24.6 vs 28.4`, keep bars proportional (`83% vs 96%`) and label `真实比例`.
- **Zero orphan punctuation / characters**: Single trailing characters like `吐」。` or `进` wrapped onto a second line ruin visual polish. Check every line break visually!
- **SVG text tags**: Never nest HTML `<b>` / `<span>` inside SVG `<text>` — always use `<tspan>`.
- **Clean typography over explosion FX**: Do not place translucent dark rectangles behind centered radial-burst end-card text; use pure alabaster text over subtle shockwave rings and a thin flare hairline.
- **Sync visual impacts, audio impacts, and subtitle cues to the exact second**: Shifting a shutter drop from `392s → 380s` meant also shifting the matching subtitle cue boundary to `380.0s` so audio, visual, and text land together.

---

## 3. Audio Design

- **Remove muddy low-pass filters**: Early `880 Hz / 2600 Hz` filtering made music sound muffled behind headphones. Use wider clean filtering (`2400 Hz` pads / `6500–6800 Hz` delay tails).
- **Crisp mechanical keyboard SFX**: Synthesizing tactile bandpass snap + pitch-swept thock + highpass tick + key-release noise makes opening prompt typing feel alive and physical.
- **Intentional silence-before-drop**: Carving `0.6–0.8s` clean zero-envelope silence (`duck_window`) right after a riser and immediately before major reveals (`All-at-Once`, `Glass Monolith`, `Cosmic BOOM`) dramatically boosts emotional impact.
- **Deterministic WAV generation > giant Git blobs**: Keep `scripts/generate_vN_score.py` and tiny `meta.json` in Git; keep 95–120 MB reproducible `.wav` masters untracked locally.

---

## 4. Tooling, Remotion & Windows Quirks

- **Bundled `chrome-headless-shell` can hang with `--headless=new`**: On Windows, Remotion's bundled `chrome-headless-shell.exe` hung until timeout on standalone HTML screenshots.
  - **Fix**: Prefer system `Google Chrome` / `Edge` (`--headless=new`, `timeout=30`) for storyboard & cover HTML→PNG rendering, falling back to `chrome-headless-shell` with plain `--headless`.
- **Remotion 4.0.551 Windows sparse `--frames` audio bug**: Rendering discrete `--frames=f1,f2,... --image-format=png` with `<Audio>` active crashes with `EINVAL: invalid argument, write` in `inline-audio-mixing.js`.
  - **Fix**: Always pass `--muted` when exporting discrete QA PNG frames; full continuous MP4 renders work cleanly with audio. Also note `--sequence` writes PNGs inside a subfolder (`out/qa/frame/element-XXXXX.png`), so inspect recursively.
- **Concurrency tuning on Windows**: On an 8-logical-CPU machine, `--concurrency=4` rendered `18,480` frames in `47m54s` (`~6.4 fps`). Bumping to `--concurrency=6` rendered `14,910` frames in `34m59s` (`~7.1 fps`, noticeably faster without instability).
- **`ffmpeg` location**: If `ffmpeg` is not on system `PATH`, check installed media tools or install FFmpeg explicitly for stream/duration inspection (`ffmpeg -i`).
- **Path-space typos**: Always verify workspace paths with spaces (e.g., `Attention is all you need`) — never let URL-encoded `%20` sneak into literal file tool paths.
- **PowerShell 5.1 quoting**: Avoid `\d+` regexes inside double-quoted `python -c "..."` strings; use single-quoted here-strings (`@' ... '@ | python -`).

---

## 5. Research, Covers, Copyright & Multi-Agent Discipline

- **Always verify paper quotes & modern model names**:
  - Classic `"The animal didn't cross the street..."` comes from Google's 2018 blog post, NOT the 2017 PDF (Appendix Fig. 4 p.14 uses `"The Law will never be perfect..."`).
  - Original PDF §6.1 prose says `41.0` for EN–FR big while Abstract & Table 2 say `41.8`. Always cross-check table vs prose.
  - Verify dictated/recent model names via web search before baking them into subtitles or scenes.
- **Privacy check**: Strip personal names visible in user-uploaded reference screenshots (e.g., greeting usernames like `"<User>"` in chat UIs) before putting UI mockups into videos or covers.
- **Copyright-safe newsreel montage**: Never promise to scrape copyrighted TV news clips into a publishable MP4; default to stylized monochrome original timeline reels with broadcast waveforms & real dates, or offer a hybrid slot where the user supplies 2–3s official clips.
- **AI cover art quota & typography**:
  - Never ask AI image generators to render Chinese cover headlines (garbled glyphs). Generate **text-free architectural art plates** leaving deliberate dark negative space, then composite razor-sharp Chinese/English typography via Chrome HTML/SVG.
  - Firing two image-generation requests simultaneously can trigger burst `HTTP 429` or server `503 No capacity`. Stagger requests **sequentially**; if one aspect ratio hits a longer `429` quota cap, seamlessly extend the succeeded plate using exact edge RGB sampling + feathered CSS mask + continuous horizon hairline, and disclose transparently to the user.
- **Multi-agent discipline**: Freeze the shared contract (`timeline.ts` with local `frame=0` per `<Sequence>`) before spawning parallel builders; keep file ownership strictly mutually exclusive (`Act1.tsx` / `Act2.tsx` / `Act3.tsx`); run an independent read-only code auditor + visual keyframe inspection before full MP4 rendering. Be honest about which subagent models actually exist in the environment.
