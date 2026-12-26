<div align="center">

# AI 论文精讲视频工作流（AI Paper Explainer Video Workflow）

**一套基于 Remotion 的冷感极简 AI 论文矢量动画视频 Agent Skill：无旁白、120 BPM 静音留白配乐、中英双语字幕、Chrome 矢量分镜审稿、多 Agent 并行构建与双层质检。**

[English](./README.md) | **简体中文** | [日本語](./README.ja.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-8FB6D4.svg)](./LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-07090D.svg)](./SKILL.md)
[![Remotion](https://img.shields.io/badge/Animation-Remotion%204-0B84F3.svg)](https://www.remotion.dev/)

</div>

---

## 为什么做这套工作流？

这套 Skill 提炼自《*Attention Is All You Need*》8 分钟、18 镜冷感极简 Remotion 科普片从 `v1` 到 `v8.1` 的真实实战踩坑，把教学叙事、冷感视觉秩序、音频设计和 Remotion 工程避坑沉淀为可直接复用的硬门禁：

- **精简，不是压缩（Prune, Don't Squish）**：果断删掉 `Dropout`、`Label Smoothing`、`Warmup` 等工程调参补丁，把核心架构创新留足呼吸空间讲透；最后靠脚本精确扫描每镜动画真实收尾秒数（`max_t`），只裁末尾死停顿，绝不粗暴全局倍速毁节奏。
- **随用随补背景（Just-in-Time Prerequisites）**：绝不在片头堆一堵吓跑小白的“数学公式墙”，所有前置知识（如坐标系正交点积 `= 0`、`−∞` 因果遮罩）紧贴它第一次登场的前一秒自然补清。
- **冷感极简视觉秩序**：哑光曜石黑底（`#07090D`）、洁白字色（`#F3F6FA`）、单一冰灰蓝主强调（`#8FB6D4`）与克制的陶土红（`#C07B76`，仅用于瓶颈/错误/遮罩）——**零光污染、零 PPT 黑屏章节页、零底部焦虑进度条**。
- **无旁白 ≠ 无情绪**：采用确定性脚本合成的 `120 BPM` 极简电子配乐 + 机械键盘/拨弦/呼啸等拟真音效，并在核心转折前精准挖出 `0.6–0.8s` 纯静音留白再 Drop，把画面张力拉满。
- **契约先行 + 多 Agent 互斥并行 + 双层验收**：先冻结 `timeline.ts` 时间轴契约，再派 3 个子 Agent 严格互斥并行写 `Act1.tsx` / `Act2.tsx` / `Act3.tsx`，渲染前必经**独立只读审计 Agent + 静音关键帧 PNG 逐镜肉眼抽检**。
- **完整踩坑手册**：内置 [`references/lessons_learned.md`](./references/lessons_learned.md)，涵盖静止文字防抖隔离、SVG 坐标正交向量计算、Windows 下 Remotion 稀疏 `--frames` 音频崩溃规避、以及无字 AI 封面底图 + Chrome 矢量排版方案。

---

## 7 阶段制作流水线

```mermaid
flowchart LR
    S0["Stage 0<br/>核验原论文 PDF 与事实"] --> S1["Stage 1<br/>大白话母稿（≤1 个核心公式）"]
    S1 --> G1{{"人类审批门 #1"}}
    G1 --> S2["Stage 2<br/>Chrome 矢量分镜审稿<br/>（2400x1440 PNG）"]
    S2 --> G2{{"人类审批门 #2"}}
    G2 --> S3["Stage 3<br/>冻结 timeline.ts + 120 BPM 配乐<br/>+ Act1/2/3 三路并行构建"]
    S3 --> S4["Stage 4<br/>独立只读代码审计<br/>+ 静音关键帧逐镜抽检"]
    S4 --> S5["Stage 5<br/>裁末尾死停顿 &<br/>1080p CRF 12 导出"]
    S5 --> S6["Stage 6<br/>3:4 & 4:3 双封面<br/>（无字底图 + Chrome 排版）"]
    S6 --> S7["Stage 7<br/>本地干净 Git 闭环"]
```

---

## 安装与使用

将本仓库直接挂载到你的论文视频工作区（兼容 **Claude Code**、**Antigravity**、**Codex**、**Cursor** 等支持 `SKILL.md` 的 AI 编程工具）：

```bash
git clone https://github.com/lali669123/paper-video-workflow.git .agents/skills/paper-video-workflow
```

> **推荐搭配**：可一并挂载 Remotion 官方的 `remotion-best-practices` Skill，补充框架底层 API 规范。

### 快速开始

挂载完成后，直接对你的 AI Agent 说：

> 「按 `paper-video-workflow` 流程，帮我策划并制作一篇《论文名 / arXiv 链接》的极简矢量动画精讲视频。」

Agent 会严格按照 7 阶段推进：先核验原版 PDF、出大白话母稿等你确认、用 Chrome 渲染高清矢量分镜给你批注、再并行编码与双层质检，最终交付 1080p 高清成片与 3:4 / 4:3 双比例封面。

---

## 仓库目录结构

```text
paper-video-workflow/
├── SKILL.md                          # 7 阶段主流程规范与不可妥协红线
├── README.md / README.zh-CN.md / README.ja.md
├── LICENSE                           # MIT 开源协议
└── references/
    └── lessons_learned.md            # 实战提炼的叙事、视觉、音频与 Remotion 避坑手册
```

---

## 开源协议

基于 [MIT License](./LICENSE) 开源。
