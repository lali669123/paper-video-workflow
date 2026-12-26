<div align="center">

# AI Paper Explainer Video Workflow

**AI論文を初心者向けの冷感ミニマルな Remotion ベクター解説動画へ仕上げるための Agent Skill。ナレーションなし・120 BPM 静音ドロップBGM・日中/日英バイリンガル字幕・Chromeベクター絵コンテ・マルチエージェント並列構築に対応。**

[English](./README.md) | [简体中文](./README.zh-CN.md) | **日本語**

[![License: MIT](https://img.shields.io/badge/License-MIT-8FB6D4.svg)](./LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-07090D.svg)](./SKILL.md)
[![Remotion](https://img.shields.io/badge/Animation-Remotion%204-0B84F3.svg)](https://www.remotion.dev/)

</div>

---

## 特徴

*Attention Is All You Need*（全18ショット・8分17秒、`v1 → v8.1`）の制作知見から抽出した、Remotion 論文解説動画のための7ステージ標準ワークフローです：

- **圧縮ではなく厳選（Prune, Don't Squish）**：枝葉の学習テクニックを省き、アーキテクチャの本質に十分な尺を確保。全体倍速ではなく、各ショットの実アニメーション終了時刻（`max_t`）を計測して末尾の空白だけを切り詰めます。
- **Just-in-Time の前提解説**：冒頭に数式の壁を並べるのではなく、必要な前提概念（直交内積 `= 0` や `-∞` マスク等）を登場直前のショットに密着させて解説。
- **冷感ミニマルな視覚秩序**：マットオブシディアン（`#07090D`）、クリーンホワイト（`#F3F6FA`）、アイスブルー（`#8FB6D4`）、ボトルネック専用のテラコッタ（`#C07B76`）。過剰な光彩・スライド風の章扉・下部の進捗バーを排除。
- **ナレーションなしでも高揚感ある音響設計**：スクリプトで決定論的に合成する 120 BPM エレクトロBGM、打鍵音・効果音、そして重要な転換点直前の `0.6–0.8秒` 無音ドロップで緩急を演出。
- **契約先行・並列ビルド＆二重QA**：`timeline.ts` を凍結してから `Act1/2/3.tsx` を3つのサブエージェントで排他並列実装し、独立した読み取り専用監査と無音キーフレームPNGの目視確認を通過してから 1080p `CRF 12` 書き出しへ進みます。
- **実践ナレッジ集同梱**：[`references/lessons_learned.md`](./references/lessons_learned.md) に静止文字のサブピクセル揺れ防止、SVG直交ベクトル計算、Windows版Remotionのフレーム書き出し回避策、文字崩れゼロのカバー合成手順を収録。

---

## 7ステージ制作フロー

```mermaid
flowchart LR
    S0["Stage 0<br/>一次PDF・事実検証"] --> S1["Stage 1<br/>平易な台本作成"]
    S1 --> G1{{"人間承認 #1"}}
    G1 --> S2["Stage 2<br/>Chromeベクター絵コンテ<br/>(2400x1440 PNG)"]
    S2 --> G2{{"人間承認 #2"}}
    G2 --> S3["Stage 3<br/>timeline.ts凍結 + 120 BPM音源<br/>+ Act1/2/3 並列実装"]
    S3 --> S4["Stage 4<br/>独立コード監査<br/>+ 無音キーフレームQA"]
    S4 --> S5["Stage 5<br/>末尾空白カット＆<br/>1080p CRF 12 書き出し"]
    S5 --> S6["Stage 6<br/>3:4 & 4:3 カバー合成<br/>(AI背景 + Chrome SVG)"]
    S6 --> S7["Stage 7<br/>ローカルGitコミット"]
```

---

## インストール

```bash
git clone https://github.com/lali669123/paper-video-workflow.git .agents/skills/paper-video-workflow
```

**Claude Code** / **Antigravity** / **Codex** / **Cursor** などの `SKILL.md` 対応エージェントでそのまま利用できます（Remotion 公式の `remotion-best-practices` スキルとの併用も推奨）。

---

## ライセンス

[MIT License](./LICENSE) の下で公開しています。
