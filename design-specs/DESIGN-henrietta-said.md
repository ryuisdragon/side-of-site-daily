---
version: alpha
name: 罐頭標籤接縫 Label Seam
description: 一只罐頭轉一圈就換一種口味。標籤的直接縫掃過畫面，把背景、大字和插畫一起硬切成下一組三色。
colors:
  primary: "#2E0508"
  tape: "#FFF3DC"
  intro-ground: "#4B0F38"
  intro-title: "#FF8A3D"
  intro-text: "#FFE3CF"
  intro-label: "#FFB53D"
  intro-label-pattern: "#FF9A2B"
  intro-ink: "#2E0722"
  intro-art-a: "#F5391C"
  intro-art-b: "#FFE9B8"
  intro-art-c: "#FF9BC8"
  intro-sticker: "#FFE23D"
  gyro-ground: "#F5391C"
  gyro-title: "#FFD0DC"
  gyro-label: "#FFB8CF"
  gyro-label-pattern: "#FFA0BF"
  gyro-label-text: "#D9230B"
  gyro-ink: "#3A0710"
  gyro-art-b: "#FFF0D9"
  gyro-art-c: "#2456E8"
  tower-ground: "#1C3DE0"
  tower-title: "#FFDD2E"
  tower-text: "#FFF6D0"
  tower-label-pattern: "#FFCB05"
  tower-ink: "#0B1454"
  tower-art-a: "#FF4A2B"
  tower-art-b: "#FFF8E2"
  tower-sticker: "#FF6A4A"
  rain-ground: "#FF9BC8"
  rain-title: "#A80A2C"
  rain-text: "#5A0018"
  rain-label: "#C01038"
  rain-label-text: "#FFC1DB"
  rain-ink: "#4A0014"
  rain-art-a: "#FFB02E"
  rain-art-b: "#FFE9DC"
  rain-sticker: "#8EE6D4"
  clock-ground: "#79CBF2"
  clock-title: "#5C0F45"
  clock-text: "#3D0A2E"
  clock-label: "#FF8A1E"
  clock-label-pattern: "#FFA63F"
  clock-art-a: "#D8336B"
  clock-art-b: "#FFF1DC"
  clock-sticker: "#FF5C8F"
  moss-ground: "#0C6B3E"
  moss-title: "#CFF05A"
  moss-text: "#F0FBD0"
  moss-label: "#D9BFFF"
  moss-label-pattern: "#C9A6FB"
  moss-label-text: "#0C4F30"
  moss-ink: "#0A2E1C"
  moss-art-a: "#3FA34D"
  moss-art-b: "#FFF6D9"
  moss-art-c: "#FF7A59"
  moss-sticker: "#FF8B6B"
typography:
  body:
    fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.7
  sm:
    title:
      fontFamily: '"Dela Gothic One", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 129.9px
      fontWeight: 400
      lineHeight: 1
    score:
      fontFamily: '"Dela Gothic One", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 35px
      fontWeight: 400
      lineHeight: 0.95
      letterSpacing: -0.03em
    line:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 16px
      fontWeight: 500
      lineHeight: 1.55
    tally:
      fontFamily: '"Dela Gothic One", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 33.8px
      fontWeight: 400
      lineHeight: 1.22
    label-action:
      fontFamily: '"Dela Gothic One", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 19px
      fontWeight: 400
      lineHeight: 1
    label-nav:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 11.5px
      fontWeight: 800
      lineHeight: 1.4
  xl:
    title:
      fontFamily: '"Dela Gothic One", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 243.4px
      fontWeight: 400
      lineHeight: 1
    score:
      fontFamily: '"Dela Gothic One", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 150.9px
      fontWeight: 400
      lineHeight: 0.95
      letterSpacing: -0.03em
    line:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 20.9px
      fontWeight: 500
      lineHeight: 1.7
    tally:
      fontFamily: '"Dela Gothic One", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 90.7px
      fontWeight: 400
      lineHeight: 1.22
    lead:
      fontFamily: '"Dela Gothic One", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 36px
      fontWeight: 400
      lineHeight: 1.35
    label-action:
      fontFamily: '"Dela Gothic One", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 25px
      fontWeight: 400
      lineHeight: 1
    label-top:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 17px
      fontWeight: 800
      lineHeight: 1.4
    label-nav:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 14px
      fontWeight: 800
      lineHeight: 1.4
rounded:
  none: 0px
  focus: 6px
  sticker: 52px
spacing:
  focus-width: 3px
  focus-offset: 5px
  seam-shade: 46px
  sm:
    page-margin: 18px
    sticker-size: 70px
    tape-width: 112px
    tape-height: 48px
    action-gap: 14px
    lid-size: 38px
    panel-padding: 10px
  xl:
    page-margin: 37.4px
    sticker-size: 104px
    tape-width: 148px
    tape-height: 62px
    action-gap: 22px
    nav-item: 84px
    lid-size: 52px
    panel-padding: 16px
motion:
  spin-follow:
    duration: 135ms
    delay: 0ms
    timingFunction: ease-out
  spin-follow-drag:
    duration: 45ms
    delay: 0ms
    timingFunction: ease-out
  pointer-follow:
    duration: 180ms
    delay: 0ms
    timingFunction: ease-out
  sticker-fly:
    duration: 430ms
    delay: 0ms
    timingFunction: cubic-bezier(0.45, 0, 0.75, 1)
  sticker-land:
    duration: 380ms
    delay: 430ms
    timingFunction: cubic-bezier(0.34, 1.56, 0.64, 1)
  sticker-remove:
    duration: 200ms
    delay: 0ms
    timingFunction: ease
  can-shake:
    duration: 620ms
    delay: 430ms
    timingFunction: ease-out
  can-inspect:
    duration: 140ms
    delay: 0ms
    timingFunction: ease-out
  action-press:
    duration: 350ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 1.9, 0.5, 1)
  lid-turn:
    duration: 500ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 1.9, 0.5, 1)
components:
  flavor-intro:
    backgroundColor: "{colors.intro-ground}"
    textColor: "{colors.intro-text}"
    typography: "{typography.body}"
    padding: "{spacing.xl.page-margin}"
  flavor-intro-title:
    backgroundColor: "{colors.intro-ground}"
    textColor: "{colors.intro-title}"
    typography: "{typography.xl.title}"
  flavor-intro-label:
    backgroundColor: "{colors.intro-label}"
    textColor: "{colors.intro-ground}"
  flavor-gyro:
    backgroundColor: "{colors.gyro-ground}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.line}"
  flavor-gyro-title:
    textColor: "{colors.gyro-title}"
    typography: "{typography.xl.title}"
  flavor-gyro-label:
    backgroundColor: "{colors.gyro-label}"
    textColor: "{colors.gyro-ink}"
  flavor-gyro-label-title:
    textColor: "{colors.gyro-label-text}"
  flavor-tower:
    backgroundColor: "{colors.tower-ground}"
    textColor: "{colors.tower-text}"
    typography: "{typography.xl.line}"
  flavor-tower-title:
    backgroundColor: "{colors.tower-ground}"
    textColor: "{colors.tower-title}"
    typography: "{typography.xl.title}"
  flavor-tower-label:
    backgroundColor: "{colors.tower-title}"
    textColor: "{colors.tower-ground}"
  flavor-rain:
    backgroundColor: "{colors.rain-ground}"
    textColor: "{colors.rain-text}"
    typography: "{typography.xl.line}"
  flavor-rain-title:
    textColor: "{colors.rain-title}"
    typography: "{typography.xl.title}"
  flavor-rain-label:
    backgroundColor: "{colors.rain-label}"
    textColor: "{colors.rain-label-text}"
  flavor-clock:
    backgroundColor: "{colors.clock-ground}"
    textColor: "{colors.clock-text}"
    typography: "{typography.xl.line}"
  flavor-clock-title:
    backgroundColor: "{colors.clock-ground}"
    textColor: "{colors.clock-title}"
    typography: "{typography.xl.title}"
  flavor-clock-label:
    backgroundColor: "{colors.clock-label}"
    textColor: "{colors.clock-title}"
  flavor-moss:
    backgroundColor: "{colors.moss-ground}"
    textColor: "{colors.moss-text}"
    typography: "{typography.xl.line}"
  flavor-moss-title:
    backgroundColor: "{colors.moss-ground}"
    textColor: "{colors.moss-title}"
    typography: "{typography.xl.title}"
  flavor-moss-label:
    backgroundColor: "{colors.moss-label}"
    textColor: "{colors.moss-label-text}"
  item-score:
    typography: "{typography.xl.score}"
  tally:
    typography: "{typography.xl.tally}"
  intro-lead:
    typography: "{typography.xl.lead}"
  top-line:
    typography: "{typography.xl.label-top}"
  seal-action:
    backgroundColor: "{colors.intro-sticker}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.label-action}"
    rounded: "{rounded.sticker}"
    size: "{spacing.xl.sticker-size}"
  seal-action-tower:
    backgroundColor: "{colors.tower-sticker}"
    textColor: "{colors.tower-ink}"
  seal-action-rain:
    backgroundColor: "{colors.rain-sticker}"
    textColor: "{colors.rain-ink}"
  seal-action-clock:
    backgroundColor: "{colors.clock-sticker}"
    textColor: "{colors.clock-text}"
  seal-action-moss:
    backgroundColor: "{colors.moss-sticker}"
    textColor: "{colors.moss-ink}"
  tape-action:
    backgroundColor: "{colors.tape}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.label-action}"
    rounded: "{rounded.none}"
    width: "{spacing.xl.tape-width}"
    height: "{spacing.xl.tape-height}"
  nav-lid:
    typography: "{typography.xl.label-nav}"
    width: "{spacing.xl.nav-item}"
  nav-lid-art:
    size: "{spacing.xl.lid-size}"
  focus-ring:
    rounded: "{rounded.focus}"
    width: "{spacing.focus-width}"
  art-intro-ink:
    backgroundColor: "{colors.intro-ink}"
  art-intro-pattern:
    backgroundColor: "{colors.intro-label-pattern}"
  art-intro-a:
    backgroundColor: "{colors.intro-art-a}"
  art-intro-b:
    backgroundColor: "{colors.intro-art-b}"
  art-intro-c:
    backgroundColor: "{colors.intro-art-c}"
  art-gyro-pattern:
    backgroundColor: "{colors.gyro-label-pattern}"
  art-gyro-b:
    backgroundColor: "{colors.gyro-art-b}"
  art-gyro-c:
    backgroundColor: "{colors.gyro-art-c}"
  art-tower-pattern:
    backgroundColor: "{colors.tower-label-pattern}"
  art-tower-a:
    backgroundColor: "{colors.tower-art-a}"
  art-tower-b:
    backgroundColor: "{colors.tower-art-b}"
  art-rain-a:
    backgroundColor: "{colors.rain-art-a}"
  art-rain-b:
    backgroundColor: "{colors.rain-art-b}"
  art-clock-pattern:
    backgroundColor: "{colors.clock-label-pattern}"
  art-clock-a:
    backgroundColor: "{colors.clock-art-a}"
  art-clock-b:
    backgroundColor: "{colors.clock-art-b}"
  art-moss-pattern:
    backgroundColor: "{colors.moss-label-pattern}"
  art-moss-a:
    backgroundColor: "{colors.moss-art-a}"
  art-moss-b:
    backgroundColor: "{colors.moss-art-b}"
  art-moss-c:
    backgroundColor: "{colors.moss-art-c}"
---

# 罐頭標籤接縫 Label Seam

## Overview

像在貨架前轉動一只罐頭。罐子立在正中央，捲動或拖曳都會讓它轉。標籤的直接縫轉到正面時，會把整個畫面的顏色一起帶過去。

**大膽全花在顏色：每種口味是三種高彩度大色塊，換口味時硬切，不漸變。** 版面從頭到尾不動，所以顏色怎麼跳都不會亂。

適合 4 到 7 件同類型、想做出系列切換感的內容，例如飲品口味、系列商品、城市或作品精選。不適合嚴肅主題、密集資訊，或品牌色必須固定的場合。

### 來源與狀態

- **狀態：** 視覺語言已確認；互動採風格原生原則，不寫死固定二元按鈕。
- **參考實作：** 本文件的 token 取自一份單檔 HTML 參考實作；兩者衝突時以本文件為準。
- **參考來源：** Veora Day 40，[Henrietta Said](https://henrietta.wearetattoodigital.com/)（UI 9.7／UX 9.0）。
- **取用的觀念：** 捲動轉動一只罐頭，口味切換時整個畫面換色。
- **來源限制：** 讀過原站的程式和樣式，沒有看過實際畫面，影格圖也沒有下載。原站的旋轉和口味切換是兩段機制，本作合成一個。配色、罐身和插畫都是自訂。

## Colors

一種口味是一組顏色，整組切換，不單獨抽用。

| 口味 | 底 | 大字 | 內文 | 標籤底／字 | 貼紙底／字 |
|---|---|---|---|---|---|
| 開場 | #4B0F38 | #FF8A3D | #FFE3CF | #FFB53D／#4B0F38 | #FFE23D／#2E0508 |
| 午睡陀螺 | #F5391C | #FFD0DC | #2E0508 | #FFB8CF／#D9230B | #FFE23D／#2E0508 |
| 摺疊燈塔 | #1C3DE0 | #FFDD2E | #FFF6D0 | #FFDD2E／#1C3DE0 | #FF6A4A／#0B1454 |
| 雨聲留聲筒 | #FF9BC8 | #A80A2C | #5A0018 | #C01038／#FFC1DB | #8EE6D4／#4A0014 |
| 慢半拍的鐘 | #79CBF2 | #5C0F45 | #3D0A2E | #FF8A1E／#5C0F45 | #FF5C8F／#3D0A2E |
| 苔蘚電池 | #0C6B3E | #CFF05A | #F0FBD0 | #D9BFFF／#0C4F30 | #FF8B6B／#0A2E1C |

| Token 類型 | 為什麼存在 | 何時用 | 何時不用 |
|---|---|---|---|
| `*-ground` | 佔掉大部分畫面的那一色 | 頁面底 | 不跨口味使用 |
| `*-title` | 和底色對撞的第二色 | 名稱、數值 | 不用在內文 |
| `*-text` | 可讀性優先 | 說明、導覽 | 不當色塊 |
| `*-label`、`*-label-pattern` | 罐身標籤與它的紋樣 | 罐子 | 不當頁面底色 |
| `*-label-text` | 標籤上的大字 | 罐子上 40px 以上的字 | 陀螺的 #D9230B 對比較低，不寫小字 |
| `*-ink`、`*-art-a/b/c` | 插畫的線與色塊 | 標籤插畫 | 不進介面 |
| `*-sticker` | 圓形封口貼紙要從口味底色跳出來 | 情境圓貼紙控制件與罐上貼標 | 不跨口味混用 |
| `tape` #FFF3DC | 每種口味都相同的中性紙膠帶 | 翻轉檢視、標籤條或次要情境控制件 | 不當頁面底色 |
| `primary` #2E0508 | 共用的深色字 | 貼紙、紙膠帶、陀螺內文 | 不放在深底色上 |

新增口味時，底與大字要色相相對、明度拉開，內文對底至少 4.5:1。

### 已知對比不足

token 照參考版原值記錄，所以 lint 會留下一個對比警告。大字的門檻是 3:1，lint 一律用 4.5:1 檢查。

| 組合 | 目前 | 說明 |
|---|---|---|
| `rain-label-text` 對 `rain-label` | 4.12:1 | 只用在罐身大字，符合 3:1。若要寫小字，底色改 #B50E33 可達 4.52:1（未經確認） |
| `gyro-label-text` 對 `gyro-label` | 3.10:1 | 只用在罐身大字，符合 3:1 |
| `rain-title` 對 `rain-ground` | 3.93:1 | 只用在大字，符合 3:1 |
| `gyro-title` 對 `gyro-ground` | 2.79:1 | **大字也未達 3:1。** 名稱另有 HTML 文字可讀，下次修改時應調亮大字或壓暗底色 |

## Typography

Dela Gothic One 是標籤的聲音，負責名稱、數值與貼紙膠帶文字。Chiron GoRound TC 圓潤好讀，負責其餘。

參考版把兩種字體的子集直接嵌進檔案，頁面因此約 290 KB，但離線也能正確顯示。一般專案可以這樣載入：

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Chiron+GoRound+TC:wght@500;800&family=Dela+Gothic+One&display=swap">
```

`sm` 是 375 × 812 的換算值，`xl` 是 1440 × 900。名稱大小由 `--s` 決定，數值從它換算。

| Token | 桌面 CSS | 手機 CSS | 用途 |
|---|---|---|---|
| `title` | `--s: min(16.9vw, 31svh)` | `min(35vw, 16svh)` | 主題名稱 |
| `score` | `calc(var(--s) * .62)` | `calc(var(--s) * .27)` | 關鍵數值 |
| `line` | `clamp(17px, 1.45vw, 22px)` | 16px，行高 1.55 | 說明 |
| `tally` | `min(6.3vw, 11svh)` | `min(9vw, 6svh)` | 結尾摘要 |
| `lead` | `clamp(24px, 2.5vw, 40px)` | 同左 | 開場摘要 |
| `label-action` | 25px | 19px | 圓貼紙與紙膠帶控制件 |
| `label-top` | 17px | `min(3.2vw, 13px)` | 頂部日期與刊名 |
| `label-nav` | 14px | 11.5px | 罐蓋導覽 |
| `body` | 18px | 同左 | 其他內文 |

名稱拆成左右兩組夾住罐子。三個字的那組用 `scaleX(.68)` 壓窄，手機為 `.86`。不要壓縮內文。

## Layout

罐子永遠在正中央，畫面釘住，捲動軌道 900svh 再加最後 100svh。六個口味步驟各 150svh。

```text
| 日期                                            刊名 |
|                                                      |
|   午 睡         [  罐  ]         陀 螺                |
|                 [  子  ]                              |
|  說明           [      ]         數值                 |
|  (貼紙)[膠帶]                                         |
|        ○  ○  ○  ○  ○  罐蓋導覽                        |
```

- 左右邊距 `max(20px, 2.6vw)`，手機 18px。
- 貼紙與膠帶間距 22px，手機 14px。
- 罐蓋每項寬 84px，蓋子 52px，手機 38px。

### 手機版（≤760px 或 `max-aspect-ratio: 1/1`）

名稱分成罐子上方和下方兩行，說明與情境控制件在畫面下緣。罐蓋導覽排在最底，五個等寬。不得出現橫向捲動。

## Elevation & Depth

只有罐子有立體感。它的明暗來自圓柱的弧面和標籤的變形，不是投影。

- 接縫旁有一道 46px 寬的窄陰影，讓標籤像真的疊了一層。
- 貼紙與紙膠帶是平的，沒有陰影。
- 背景是純色，不加紋理和漸層。

## Shapes

- 罐子是圓柱，標籤是包住它的長方形，接縫是一條垂直直線。
- 圓形貼紙控制項直徑 104px（手機 70px）。`rounded.sticker` 是直徑的一半。
- 紙膠帶控制項為 148 × 62px，左右兩端是鋸齒。
- 鍵盤焦點框圓角 6px。
- 圓貼紙預設傾斜 -9 度，紙膠帶 3 度。其他東西都是正的。

## Motion & Micro-interaction

### Token

| Token | 什麼在動 | 做法 |
|---|---|---|
| `spin-follow` | 罐子追捲動 | 指數追隨，時間常數 135ms |
| `spin-follow-drag` | 拖曳罐子時 | 時間常數 45ms，貼著手指 |
| `pointer-follow` | 罐子朝指標微轉 | 時間常數 180ms |
| `sticker-fly` | 圓貼紙飛向罐身 | 觸發貼標或風味標記後立刻出發 |
| `sticker-land` | 貼紙黏上罐身 | `scale` 由 1.7 或 1.5 回到 1，略微過頭 |
| `sticker-remove` | 撕下罐身貼紙 | 貼紙縮掉收回 |
| `can-shake` | 罐子被貼中或換味到位 | 左右震動後停下 |
| `can-inspect` | 翻轉罐身檢視背面成分與構造 | 罐子轉到背面，時間常數 140ms |
| `action-press` | 圓貼紙與紙膠帶 | 滑過轉到 5 度、`scale(1.07)` |
| `lid-turn` | 罐蓋導覽 | 已選 `scale(1.18) rotate(-60deg)`，滑過 -24 度 |

追隨與 `can-inspect` 沒有固定終點，時間記的是走完 63% 所需。`sticker-land` 在實作裡是 back 緩動，token 的曲線是它的 CSS 近似。

### 轉一圈換一味

每一步的進度 r 先經過 `r − .86 × sin(2πr) ÷ 2π`，所以罐子在正面會慢下來，在背面轉得快。

接縫經過時，它的左邊是舊口味，右邊是新口味。背景、名稱、標籤用同一條垂直線裁切，邊緣是硬的。倒捲時方向相反。

`prefers-reduced-motion: reduce` 時不旋轉，每種口味是一個靜態區塊，罐子正面朝前。

## Voice & Content Strategy

- **語氣：** 罐頭標籤，篤定、熱鬧、一本正經地胡說。
- **項目說明：** 一句話，25 字以內。
- **成分：** 每罐一句，例如「黃銅、北方、四千圈的耐心」。寫物件和數字，不寫形容詞。
- **類別：** 「機械類，午後開罐」。
- **提示：** 「往下捲，或拖著罐子轉。」
- **互動語彙：** 依內容情境設計具體的標籤與動作詞（例如「翻看成分」「換下一味」「貼封口標」「開罐剖面」），絕不寫死通用二元詞彙。
- **結尾：** 「罐子先擺在架上。誰先醒了，誰自己開罐。」
- **狀態回饋：** 放在結尾貨架並設 `aria-live="polite"`，直接陳述目前開過或檢視過的口味與貼標狀態。
- **日期與數字：** 「2026 年 12 月 22 日」，關鍵數值保持俐落單行。
- **空狀態：** 一只沒有標籤的罐子和「今天沒有開罐。」這是延伸，未經確認。

## Components

### 風格原生互動原則

罐頭標籤接縫的互動核心是**轉罐換味硬切（Flavor-Switch Recolor）＋罐蓋切換＋貼紙／膠帶情境操作**：

1. **轉罐驅動整頁換色：** 捲動頁面、水平拖曳罐身，或點選下方罐蓋，都會轉動圓柱並讓標籤接縫掃過畫面，將背景、標題與插畫同步硬切至下一組高彩度三色。
2. **圓貼紙與紙膠帶為情境操作件：** 貼紙與膠帶承載的是與該口味內容直接相關的操作——例如替罐身貼上風味標記（觸發飛貼與罐身震動）、翻轉罐身檢視背面成分表與結構圖，或切換口味變體。
3. **禁止固定二元決策按鈕：** 每次設計都應根據題材決定貼紙、膠帶與旋轉視角的用途，不在每罐下強塞一成不變的是非按鈕對。

### 口味

每種口味是一個 `<article>`，名稱、說明、數值都是真正的 HTML。罐子是畫布，並有等價的文字內容。

### 情境操作件：圓貼紙與紙膠帶

| 狀態 | 圓貼紙（`seal-action`） | 紙膠帶（`tape-action`） |
|---|---|---|
| 預設 | 該口味貼紙色，傾斜 -9 度 | `tape` 底、`primary` 字，傾斜 3 度 |
| 滑過 | 轉到 5 度、`scale(1.07)` | 同左 |
| 已啟用 | 貼紙飛向並黏上罐身，觸發震動與該口味狀態變化 | 罐身旋轉至背面檢視成分、剖面或封條細節 |
| 鍵盤焦點 | 3px 外框，外距 5px，圓角 6px | 同左 |

使用 `<button type="button" aria-pressed>`，鍵數與作用依內容設計，再按一次即可回復正面或撕回貼紙。

### 罐蓋導覽

五個罐蓋對應五種口味，點擊轉到該罐並觸發接縫換色。目前項放大並轉 -60 度，同時設 `aria-current`。

### 貨架

結尾五罐排成一列，呈現每罐當前的貼標或正反面檢視狀態，點選可回轉至該罐。動態摘要放在 `aria-live="polite"`。

## Do's and Don'ts

**要**

- 換色時所有元素用同一條接縫裁切，差 1px 都看得出來。
- 每種口味先定底和大字，再配其他顏色。
- 罐子可以拖曳，也必須能只靠捲動和鍵盤完成。
- 內文對比至少 4.5:1，大字至少 3:1。
- 善用轉罐換色、罐蓋跳轉、圓貼紙標記與紙膠帶翻背檢視等風格原生互動。

**不要**

- 不要寫死固定的是非二元決策按鈕（yes/no 按鈕對）；互動方式應隨內容與情境設計。
- 不要讓顏色漸變、淡入或經過中間色。
- 不要加漸層背景、光暈或玻璃質感。
- 不要讓版面隨口味改變位置；只有顏色和插畫會變。
- 不要替貼紙加陰影或立體邊。
- 不要把兩種口味的顏色混用。
- 不要用真實品牌的罐型或商標樣式。
