# MIDNIGHT CLUB — fitness-gym/salon Spec

**Status:** Approved
**Author:** torifo
**Created:** 2026-05-24
**Updated:** 2026-12-24

---

## 1. Overview

### Problem Statement
都市部の高所得層は「自己投資」と「社交」を一体で求めているが、既存のフィットネスサイトはトレーニング機能や肉体の成果に偏り、ジムを「夜の社交場」として扱う設計言語が極めて少ない。一方で、出会いを前面に出すと婚活サイトの空気になり、ターゲットの審美眼に合わない。「上質な大人の社交場としてのジム」を表現する語彙が、Web 上に確立されていない。

### Goal
架空ブランド **MIDNIGHT CLUB** を、ジム × ホテルラウンジ × 会員制バーの三位一体として実装する。b-monster のクラブ的暗背景演出を骨格にしつつ、Aman のような serif の品格と余白で「下品にならない出会いの場」を成立させる。ユーザーが「夜、ここに行けば誰かと自然に話せる」と感じる温度を、装飾ではなくタイポグラフィと光の表現だけで作る。

### Non-Goals
- 婚活サイト化（プロフィール検索・マッチング機能は持たない）
- 男女の出会いを露骨に煽るコピー／写真表現
- 価格・割引キャンペーンの前面化（高級会員制の品位を損なう）
- ビフォーアフター訴求や筋肉強調の写真
- カート／決済／オンライン入会フォーム（来店予約のみ）

---

## 2. User Stories

| ID | Persona | Want to | So that |
|----|---------|---------|---------|
| US-01 | 32歳・外資金融・独身男性 | 仕事帰りに通えて、同レベルの人がいる場所を知りたい | 自然な縁を期待しつつ運動も続けられる |
| US-02 | 29歳・スタートアップPR・独身女性 | 婚活臭がなく、安全に夜の社交ができる場所を見たい | 警戒せず通えるか判断できる |
| US-03 | 36歳・経営者・DINKs | パートナーとイベントに行ける大人の場が欲しい | 既婚層でも疎外感なく社交できる |
| US-04 | 30歳・コンサル・新規検討者 | メンバー層・ドレスコード・夜の雰囲気を事前に把握したい | 場違いにならないか確認してから問い合わせできる |

---

## 3. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-01 | 暗背景（near-black）+ ゴールド差し色 + serif 見出しで構成 | P0 |
| FR-02 | ヒーローに夜のラウンジ／カウンターバーの暗い写真 1 枚と短い serif コピー | P0 |
| FR-03 | EVENINGS（夜のイベントカレンダー）セクション：DJ Night / Champagne Friday / Members' Mixer 等 3〜4 件 | P0 |
| FR-04 | THE FLOOR（メンバー像紹介）：年代・職種・通う時間帯を匿名で抽象的に提示（顔写真は使わず、シルエットまたはタイポのみ） | P0 |
| FR-05 | THE LOUNGE / THE BAR（併設ラウンジ・カウンターバーの紹介）。トレーニングと同格に配置 | P0 |
| FR-06 | HOUSE RULES（ドレスコード・撮影禁止・紹介制等の作法）を明記し、品位の担保を可視化 | P0 |
| FR-07 | MEMBERSHIP（料金は税抜年額・面談制であることを示唆。具体額より「by introduction」のニュアンス） | P0 |
| FR-08 | ナビは固定上部、リンクホバー時のみゴールドの細い下線が左から伸びる。1024px 未満は「Menu」ボタンで開く | P1 |
| FR-09 | 1024px 未満で 1 カラム化（THE FLOOR・HOUSE RULES は 601px から 2 列）。600px 以下の EVENINGS は、時刻と波形・題・説明・札の縦の並びに変形 | P0 |
| FR-10 | フッターに小さく "By introduction only." の一文 | P1 |

---

## 4. Key Design Decisions

| Decision | Chosen | Rationale | Rejected |
|----------|--------|-----------|----------|
| 基調色 | near-black `#0b0b0d` + ゴールド `#c8a96a` | ホテルラウンジ／会員制バーの夜の質感。純黒は重すぎ、紫味の暗色は風俗的になる | 純黒 #000、ネイビー基調 |
| アクセント | くすんだゴールド 1 色のみ | 派手な金は成金的になる。アンティーク金で「静かな格」 | 蛍光イエロー、ローズゴールド |
| 見出し書体 | Cormorant Garamond（serif） | Aman 系の品格。ディスプレイサイズで線の細さが映える | Playfair（やや甘い）、Bodoni（硬すぎ） |
| 本文書体 | Inter（sans）+ Noto Serif JP（和文見出し） | 本文の可読性 × 和文見出しの格を両立 | Noto Sans JP 本文のみ（軽すぎ） |
| 写真 | 顔を映さない。グラス・カウンター・後ろ姿・光の粒のみ | 出会い系の匂いを避け、想像の余地で品位を保つ | メンバー集合写真、男女のツーショット |
| 装飾 | 細いゴールドの hairline（1px）と大きな余白 | "Less but precious"。Aman の余白思想 | グラデーション、ガラス効果 |
| コピートーン | 英語の短いフレーズ + 控えめな和文補足 | "Where the city slows down." のような寡黙な大人の声 | 「出会える」「マッチング」等の直接語 |
| メンバー紹介 | 顔写真なし、職種・時間帯・嗜好の抽象タグのみ | 婚活サイト化を構造的に拒否 | プロフィールカード形式 |
| Hover演出 | ゴールド hairline が左から伸びる + 文字色を ivory に | 「灯がつく」感覚。クラブのスポットライト由来 | スケール拡大、影 |

---

## 5. Design System

```css
/* Palette */
--bg:        #0b0b0d;   /* near-black, 深夜のラウンジ */
--bg-soft:   #15151a;   /* カード／セクション分割 */
--ink:       #ece7dd;   /* ivory, 本文 */
--ink-mute:  #a39c8e;   /* 本文の補足・キャプション。地 2 色に対して 6.6:1 以上 */
--gold:      #c8a96a;   /* 唯一の差し色（アンティーク金）。文字にも線にも使う */
--gold-soft: #6a5a3a;   /* hairline と波形だけ。文字には使わない */
--line:      #2a2a30;   /* 暗背景上の薄い区切り */

/* Typography */
--font-display: 'Cormorant Garamond', 'Noto Serif JP', serif;
--font-body:    'Inter', 'Noto Sans JP', sans-serif;
--font-mono:    'JetBrains Mono', monospace;  /* 時刻・番号用 */

/* Scale */
--fs-hero:  clamp(42px, 8vw, 128px);  /* serif display。1024px 未満は clamp(40px, 3.2vw + 32px, 64px) */
--fs-h2:    clamp(30px, 3.6vw, 56px);
--fs-body:  16px;
--fs-sub:   15px;                     /* 行・カードの説明 */
--fs-cap:   12px;                     /* 欧文の大文字の札。これより小さい文字は置かない */
--lh-body:  1.75;
--tracking-display: 0.02em;
--tracking-eyebrow: 0.2em;   /* "EVENINGS" 等の小見出し */

/* Layout */
--head:     72px;   /* 頭の帯。1024px 未満は 64px */
--max:      1240px;
--pad-x:    clamp(20px, 4vw, 64px);
--gap:      96px;   /* 節の上下。1024px 未満は 64px */

/* Motion */
--ease:     cubic-bezier(.2,.7,.2,1);
--dur:      .3s;
```

### セクション構成

```text
index.html
├── header.top                 固定・透明→スクロール時に near-black（1024px 未満は常に near-black）
├── section.hero               夜のバーの灯りの写真 + "Where the city slows down."
├── section.evenings           夜のイベントカレンダー（4 件。時刻のそばに 17:00〜02:00 の波形）
├── section.floor              THE FLOOR — メンバー像（匿名タグ）
├── section.lounge             THE LOUNGE / THE BAR 紹介
├── section.rules              HOUSE RULES — ドレスコード等
├── section.membership         by introduction の一文と問い合わせ
└── footer                     "By introduction only."
```

---

## ボタンと配置の決まり（2026-12）

| 項目 | 決まり |
|------|--------|
| ボタン | 塗りのボタンは置かない（削ることが敷居になる）。形を持つのは狭い画面の「Menu」1 つで、文字 14px・高さ 48px・太さ 400・角丸 0。押すと 0.97 倍 |
| 押す場所 | 文の途中でないリンクは高さ 44px 以上、開いたメニューの行は 64px。触れると金の線が左から 0.3 秒で伸びる |
| 頭の帯 | 高さ 72px。1024px 未満は 64px で、店名と「Menu」の 1 行。節へ飛ぶと、節の上の線が帯の線に重なる |
| メニュー | 横並びと同じ一覧を `popover` で開く。地より暗い `#060607` で塗り切り、行き先の文字だけが 0.07 秒ずつ遅れて灯る（1 行 0.5 秒、一度だけまたたく）。横向きのスマホは 2 列 |
| 節の間隔 | 上下 96px、1024px 未満は 64px |
| 左端 | 店名・小見出しの線・見出し・一覧・カードを `--pad-x` の 1 本にそろえる。EVENINGS は時刻と札の列の幅を決め、説明の左端をどの行でもそろえる |
| 文字の色 | 見出しと要 `--ink`、本文と補足 `--ink-mute`、差し色 `--gold`。`--gold-soft`・`--line` は線と波形だけ |
| 文字の大きさ | 12px を割らない。本文 16px、行とカードの説明 15px。Cormorant の数字は、1 が I に見える所だけ `lining-nums` にする |
| 折り返し | 和文は `word-break: keep-all` と `<wbr>`。見出しは `.ph` で語のまとまりを包む。区切りの「·」「—」を隠す 600px 以下は、必ずそこで改行する |
| 最初の写真 | 夜のバーの灯り・グラス・カウンター・後ろ姿。店の文字と人の顔は `rect=` の切り出しで外す。600px 以下は縦長の切り出しに替え、暗さを小見出しの位置（`--hero-top`）に合わせる |
| この店の動き | EVENINGS の各行の波形。1 本 15 分で 17:00〜02:00 の 36 本。流す位置に合わせて始まる時刻まで順に灯り、行に触れると 02:00 まで進む（手本：UI Moments の Scrub Wave） |
| 現れ方 | 文字は隠さず、流すと 32px 持ち上がるだけ（`animation-timeline: view()`）。動きを減らす設定では止め、波形は始まる時刻まで灯った形で見せる |

---

## 6. References

### 参照サイト
- [b-monster](https://b-monster.jp/) — 暗背景クラブ型フィットネスの骨格、PERFORMER という名づけ方
- [FEELCYCLE](https://www.feelcycle.com/) — 暗闇 × 音楽の演出パターン
- [Equinox](https://www.equinox.com/) — "It's Not Fitness. It's Life." 高級会員制のコピートーン
- [Barry's Bootcamp](https://www.barrysbootcamp.com/) — Red Room の劇場性、夜のスポットライト演出
- [Aman](https://www.aman.com/) — serif の品格、余白の思想、寡黙な大人の声

### Google Fonts
- [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond) — display serif
- [Inter](https://fonts.google.com/specimen/Inter) — body sans
- [Noto Serif JP](https://fonts.google.com/noto/specimen/Noto+Serif+JP) — 和文見出し
- [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) — 時刻・番号

### 内部参照
- [stationery/mono/spec.md](../../stationery/mono/spec.md) — spec フォーマットの基準
- [seasidebookshop/fuyunagi/spec.md](../../seasidebookshop/fuyunagi/spec.md) — 暗色系トーンの参考
