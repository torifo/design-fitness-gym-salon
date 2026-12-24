---
name: design-fitness-gym-salon
description: "fitness gym / studio landing-page design study — 'salon' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'salon'-style fitness gym / studio site aesthetic. Where the city slows down. fitness gym / studioの「salon」テーマLPのデザイン参照スキル。"
---

# design-fitness-gym-salon

A landing-page **design study** for a fictional **salon**-theme fitness gym / studio (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「salon」テーマのfitness gym / studio LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'salon'-style fitness gym / studio site — match its palette, typography and layout discipline.
- **JP:** 「salon」系のfitness gym / studioサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: design tokens (`:root` in the `<style>` block), layout, markup, and vanilla JS at the end / 1 枚で完結。CSS の変数は `<style>` の `:root`、JS は末尾
- `spec.md` — requirements, design decisions, button & layout rules / 仕様・設計判断・ボタンと配置の決まり
- `DESIGN_LEARNINGS.md` — what to carry into the next build / 次に作るときに効くこと
- `README.md` — brand context and install guide / 店の背景と導入のしかた

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
**fitness-gym design research series** の「夜の社交場」ペルソナ作品。

都市部の高所得層に向けて、トレーニング・ホテルラウンジ・会員制バーを一つの灯のもとに置く、紹介制クラブの空気を Web 上で立ち上げる試み。婚活サイト化を構造的に拒否し、装飾ではなくタイポグラフィと余白で「下品にならない出会いの場」を成立させる。

### Brand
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

### Design Approach
- 暗背景 × アンティーク・ゴールド一色 × serif で、ホテルラウンジの夜の質感を作る
- 顔写真はゼロ。メンバー像は SVG シルエット + 抽象タグだけで提示し、婚活サイト化を構造的に拒否
- "By introduction only." を footer に小さく添え、品位のある敷居を可視化（小さく日本語「※紹介制」を併記）
- Hover 演出はゴールド hairline が左から伸びるパターンで統一（クラブのスポットライト由来）
- 催しの行には 17:00〜02:00 の波形。流す位置に合わせて、始まる時刻まで 1 本ずつ灯る
- 狭い画面のメニューは、照明が落ちた中に行き先の文字だけが順に灯る
- 写真は夜のバーの灯り・グラス・カウンター・後ろ姿だけ。中身を目で見てから使い、店の文字と人の顔は切り出しで外す
- 時刻・番号は `JetBrains Mono` + `tabular-nums`、ブランド名には `white-space: nowrap`

### Buttons & layout / ボタンと配置
| 軸 | 採用 |
|---|---|
| ボタン | 塗りのボタンは置かない。形を持つのは狭い画面の「Menu」1 つ（文字 14px・高さ 48px・太さ 400・角丸 0） |
| 押す場所 | 文の外のリンクは高さ 44px 以上、開いたメニューの行は 64px |
| 頭の帯 | 1024px 以上は 72px で横並び。それ未満は 64px で店名と「Menu」の 1 行 |
| 節の間隔 | 上下 96px、1024px 未満は 64px |
| 文字の大きさ | 本文 16px、行とカードの説明 15px、欧文の大文字の札 12px（これより小さくしない） |
| 動き | 触れたときの線は 0.3 秒。文字は隠さず、流すと 32px 持ち上がるだけ。`prefers-reduced-motion` で止まる |

## 流用するときの決まり / Rules when reusing
- **写真は夜の室内だけ / Night interiors only:** 灯り・グラス・カウンター・後ろ姿。中身を目で見て選び、店の文字と人の顔は Unsplash の `rect=` で切り出しから外す。スマホは `<picture>` で縦長の切り出しに替える。 / Look at every photo before using it; crop out signage and faces with `rect=`, and serve a portrait crop on phones.
- **暗さは文字の位置に合わせる / Anchor the dark overlay to the text:** 写真に重ねる暗さは、画面の割合ではなく文字の上端（`--hero-top`）を基準に置く。灯りは文字の上と右に残す。 / Place the gradient stops relative to `--hero-top`, not to a percentage, and leave the lamps glowing above and beside the copy.
- **金は 1 色、線の金は別 / One gold for text, a dimmer one for lines:** 文字に使うのは `--gold` だけ。`--gold-soft`・`--line` は線と波形にだけ使う。 / Never set text in `--gold-soft` or `--line`.
- **波形は時間のある一覧に 1 か所だけ / One waveform, only where there is a clock:** `--at`（始まりまでの本数）と `--w`（棒の形）を行ごとに替える。営業時間が変わったら 36 と 180px も一緒に直す。文字の情報は必ず別に置く。 / Set `--at` and `--w` per row, update the 36 bars and 180px together when hours change, and keep the time as real text.
- **メニューは同じ一覧を開く / One nav list, two layouts:** `popover` を地より暗い黒で塗り切り、文字だけを順に灯す。広い画面では同じ一覧を帯に並べる。 / Paint the panel fully opaque and light the links one by one; lay the same list inline on wide screens.
- **やらないこと / Avoid:** 塗りのボタンを足す・顔写真・出会いを直接言う言葉、`opacity: 0` から始まる現れ方、`<wbr>` を入れずに和文を差し替えること。 / No filled buttons, faces or matchmaking words; never start content at `opacity: 0`; re-place `<wbr>` when the Japanese copy changes.

## Tech / 技術
- Vanilla HTML / CSS / 最小限の JS — single file (`index.html`)
- Google Fonts: Cormorant Garamond, Inter, Noto Serif JP, JetBrains Mono
- ビルドツール不要

## How to apply / 適用方法
1. Reuse the custom properties in `:root` of `index.html` (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name, content and photos.
3. Keep the palette, font pairing and layout discipline described above, and follow the rules when reusing.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
