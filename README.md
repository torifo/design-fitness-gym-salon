# MIDNIGHT CLUB — design-fitness-gym-salon

> **架空ブランド注記**: MIDNIGHT CLUB はデザイン研究のために作成した架空の会員制ジムです。実在の施設・店舗ではありません。

## Overview

**fitness-gym design research series** の「夜の社交場」ペルソナ作品。

都市部の高所得層に向けて、トレーニング・ホテルラウンジ・会員制バーを一つの灯のもとに置く、紹介制クラブの空気を Web 上で立ち上げる試み。婚活サイト化を構造的に拒否し、装飾ではなくタイポグラフィと余白で「下品にならない出会いの場」を成立させる。

## Brand

| | |
|--|--|
| **Brand** | MIDNIGHT CLUB |
| **Tagline** | Where the city slows down. |
| **Aesthetic** | Near-black × Antique gold × Ivory |
| **Concept** | Gym × Hotel lounge × Members' bar |
| **Target Persona** | 30s 前後の外資金融・経営者・クリエイティブ |
| **Color** | `#0b0b0d` near-black + `#c8a96a` antique gold + `#ece7dd` ivory。本文と補足の文字は `#a39c8e`、`#6a5a3a` と `#2a2a30` は線だけ |
| **Display Font** | Cormorant Garamond |
| **JP Display** | Noto Serif JP (500) |
| **Body Font** | Inter |
| **Mono Font** | JetBrains Mono (時刻・番号) |

## Design Approach

- 暗背景 × アンティーク・ゴールド一色 × serif で、ホテルラウンジの夜の質感を作る
- 顔写真はゼロ。メンバー像は SVG シルエット + 抽象タグだけで提示し、婚活サイト化を構造的に拒否
- "By introduction only." を footer に小さく添え、品位のある敷居を可視化（小さく日本語「※紹介制」を併記）
- Hover 演出はゴールド hairline が左から伸びるパターンで統一（クラブのスポットライト由来）
- 催しの行には 17:00〜02:00 の波形。流す位置に合わせて、始まる時刻まで 1 本ずつ灯る
- 狭い画面のメニューは、照明が落ちた中に行き先の文字だけが順に灯る
- 写真は夜のバーの灯り・グラス・カウンター・後ろ姿だけ。中身を目で見てから使い、店の文字と人の顔は切り出しで外す
- 時刻・番号は `JetBrains Mono` + `tabular-nums`、ブランド名には `white-space: nowrap`

## Sections

- `hero` — 夜のバーの灯りの写真 + "Where the city slows down."
- `evenings` — 週ごとの夜のイベント（Jazz / Champagne / Mixer / Slow Sunday）
- `floor` — メンバー像、顔なし SVG シルエット + 職種・時間帯・嗜好タグ
- `lounge` — THE LOUNGE / THE BAR 紹介（トレーニングと同格）
- `rules` — HOUSE RULES（ドレスコード・撮影禁止・紹介制等）
- `membership` — 面談制であることを示唆、具体額は非公開

## Tech

- Vanilla HTML / CSS / 最小限の JS — single file (`index.html`)
- Google Fonts: Cormorant Garamond, Inter, Noto Serif JP, JetBrains Mono
- ビルドツール不要

## Local Development

```bash
open index.html
# または
python3 -m http.server 8080
```

## Deployment

GitHub Pages にて公開済（HTTPS 強制 ON、Let's Encrypt 証明書 approved）。

- **Live**: <https://design.fitness-gym-salon.riumu.net/>
- **Repo**: <https://github.com/torifo/design-fitness-gym-salon>


## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-fitness-gym-salon
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-fitness-gym-salon
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-fitness-gym-salon`). / エージェント再起動後、`description` に基づき自動マッチします。

## ライセンス

© 2026 torifo. All rights reserved.

無断での利用・改変・再配布はできません。

同梱の `SKILL.md` を手元のエージェントに読ませて、デザインの参考にすることはできます。

写真は Unsplash のもので、[Unsplash License](https://unsplash.com/license) に従います。
