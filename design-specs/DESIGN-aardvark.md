---
version: alpha
name: 台中五冊 Aardvark
description: 五項台中建設做成五本書，每本的裝幀學它的建築，操作裝幀就是操作網頁。滿版平塗三色加白，超大圓黑體，書封當主角。
colors:
  primary: "#063D28"
  yellow: "#FFCB1F"
  pink: "#FF6DB4"
  white: "#FFFFFF"
typography:
  body:
    fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", "Noto Sans TC", sans-serif'
    fontSize: 16.96px
    fontWeight: 500
    lineHeight: 1.75
  number-caption:
    fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", "Noto Sans TC", sans-serif'
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.4
  logo:
    fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", "Noto Sans TC", sans-serif'
    fontSize: 24px
    fontWeight: 900
    lineHeight: 1.75
  sm:
    hero:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", "Noto Sans TC", sans-serif'
      fontSize: 114.4px
      fontWeight: 900
      lineHeight: 0.94
      letterSpacing: -0.02em
    title-5:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", "Noto Sans TC", sans-serif'
      fontSize: 72px
      fontWeight: 900
      lineHeight: 0.98
      letterSpacing: -0.03em
    heading:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", "Noto Sans TC", sans-serif'
      fontSize: 30.4px
      fontWeight: 900
      lineHeight: 1.15
    lede:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", "Noto Sans TC", sans-serif'
      fontSize: 16px
      fontWeight: 700
      lineHeight: 1.65
    hand:
      fontFamily: '"Iansui", "Chiron GoRound TC", "PingFang TC", sans-serif'
      fontSize: 24px
      fontWeight: 400
      lineHeight: 1.15
    tab:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", "Noto Sans TC", sans-serif'
      fontSize: 16.8px
      fontWeight: 900
      lineHeight: 1.75
  xl:
    hero:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", "Noto Sans TC", sans-serif'
      fontSize: 267.8px
      fontWeight: 900
      lineHeight: 0.94
      letterSpacing: -0.02em
    title-5:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", "Noto Sans TC", sans-serif'
      fontSize: 276.5px
      fontWeight: 900
      lineHeight: 0.98
      letterSpacing: -0.02em
    title-4:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", "Noto Sans TC", sans-serif'
      fontSize: 345.6px
      fontWeight: 900
      lineHeight: 0.98
      letterSpacing: -0.03em
    contents:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", "Noto Sans TC", sans-serif'
      fontSize: 141.1px
      fontWeight: 900
      lineHeight: 1.16
      letterSpacing: -0.03em
    number:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", "Noto Sans TC", sans-serif'
      fontSize: 489.6px
      fontWeight: 900
      lineHeight: 0.86
      letterSpacing: -0.04em
    heading:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", "Noto Sans TC", sans-serif'
      fontSize: 38.4px
      fontWeight: 900
      lineHeight: 1.15
    lede:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", "Noto Sans TC", sans-serif'
      fontSize: 18.4px
      fontWeight: 700
      lineHeight: 1.65
    hand:
      fontFamily: '"Iansui", "Chiron GoRound TC", "PingFang TC", sans-serif'
      fontSize: 30.4px
      fontWeight: 400
      lineHeight: 1.15
    tab:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", "Noto Sans TC", sans-serif'
      fontSize: 20px
      fontWeight: 900
      lineHeight: 1.75
    spine:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Microsoft JhengHei", "Noto Sans TC", sans-serif'
      fontSize: 40px
      fontWeight: 900
      lineHeight: 1
rounded:
  none: 0px
  spine: 6.4px
  stamp: 11.2px
  tab: 22.4px
  slip: 25.6px
  sm:
    plate: 112px
  xl:
    count: 144px
    plate: 224px
spacing:
  grid-gap: 24px
  tab-height: 62.4px
  sm:
    page-margin: 16px
    tab-width: 200px
    flap-width: 44.8px
  xl:
    page-margin: 31.7px
    tab-width: 248px
    track-width: 736px
    flap-width: 54.4px
    slip-padding: 38.4px
motion:
  hero-land:
    duration: 1100ms
    delay: 120ms
    stagger: 88ms
    timingFunction: elastic-out-0.75
  pop-open:
    duration: 1100ms
    delay: 0ms
    timingFunction: cubic-bezier(0.32, 0.72, 0, 1)
  cover-spring:
    duration: 875ms
    delay: 0ms
    timingFunction: elastic-out-0.72
  sticker-lift:
    duration: 350ms
    delay: 0ms
    timingFunction: elastic-out-0.72
  sticker-drop:
    duration: 875ms
    delay: 0ms
    timingFunction: elastic-out-0.72
  spine-rise:
    duration: 875ms
    delay: 0ms
    timingFunction: elastic-out-0.72
  fold-flatten:
    duration: 350ms
    delay: 0ms
    timingFunction: cubic-bezier(0.32, 0.72, 0, 1)
  stamp:
    duration: 350ms
    delay: 0ms
    stagger: 88ms
    timingFunction: cubic-bezier(0.32, 0.72, 0, 1)
components:
  page-yellow:
    backgroundColor: "{colors.yellow}"
    textColor: "{colors.primary}"
    typography: "{typography.body}"
    padding: "{spacing.xl.page-margin}"
  page-pink:
    backgroundColor: "{colors.pink}"
    textColor: "{colors.primary}"
    typography: "{typography.body}"
  page-green:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.white}"
    typography: "{typography.body}"
  page-white:
    backgroundColor: "{colors.white}"
    textColor: "{colors.primary}"
    typography: "{typography.body}"
  hero-title:
    backgroundColor: "{colors.yellow}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.hero}"
  chapter-title-on-green:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.yellow}"
    typography: "{typography.xl.title-5}"
  footer-title-on-green:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.pink}"
  jacket-flap:
    backgroundColor: "{colors.pink}"
    textColor: "{colors.primary}"
    width: "{spacing.xl.flap-width}"
  pop-tab:
    backgroundColor: "{colors.pink}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.tab}"
    rounded: "{rounded.tab}"
    width: "{spacing.xl.tab-width}"
    height: "{spacing.tab-height}"
  km-ribbon:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.yellow}"
    rounded: "{rounded.tab}"
  date-slip:
    backgroundColor: "{colors.white}"
    textColor: "{colors.primary}"
    rounded: "{rounded.slip}"
    padding: "{spacing.xl.slip-padding}"
  date-stamp:
    backgroundColor: "{colors.pink}"
    textColor: "{colors.primary}"
    rounded: "{rounded.stamp}"
  shelf-spine:
    backgroundColor: "{colors.yellow}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.spine}"
    rounded: "{rounded.spine}"
---

# 台中五冊 Aardvark

## Overview

五項建設，五本書。**每一本的裝幀都學它的建築，而讀者操作那個裝幀的手勢，就是那一章的互動。** 綠美圖穿著鋁網書衣，所以要把書衣拉開。會展中心有樹狀大門，所以是一拉就站起來的立體書。快速道路是 9.6 公里的摺頁。巨蛋的牆是編出來的，所以轉它就會繼續編。美樂地是遊戲場，所以是貼紙書。

看起來要像一本印刷大膽的兒童知識書：滿版平塗、字大到幾乎撐破頁面、插畫只用色塊和線。

適合 4 到 6 個主題、每個主題都有一個獨特物理特徵的內容。不適合資料表、長文，或說不出「這個主題像哪一種裝幀」的題目。

### 五章對照

| 章 | 底色 | 裝幀 | 手勢 | 畫出的角度 |
|---|---|---|---|---|
| 1 台中綠美圖 | 綠 | 鋁網書衣 | 橫拉書衣，露出室內 | 抬高的斜角外觀（含內外兩態）、柱間仰視、正上方屋頂、書封 |
| 2 台中國際會展中心 | 黃，後段綠 | 立體書 | 拉紙籤開合，拖曳場景轉向 | 立體書正面、躺著往上看、空拍、展場地面、書封 |
| 3 東豐快速道路 | 白 | 風琴摺頁 | 橫拉 9.6 公里 | 長立面、空拍彎道、隧道內、橋下仰視、書封 |
| 4 台中巨蛋 | 粉，後段綠 | 編織封面 | 轉動，緯條一條條編上去 | 360 度外觀、屋頂俯瞰、看台、書封 |
| 5 美樂地計畫 | 黃 | 貼紙書 | 撕起、移動、貼下設施 | 公園鳥瞰、掀頂公廁、八件設施立面、書封 |

### 來源與狀態

- **參考網站：** [Aardvark Book Club](https://www.aardvarkbookclub.com/)。取用滿版色塊、超大字、書封當主角、不規則的雜誌版面。
- **從原站程式讀到的：** 平塗區塊色、`Champ` 10em 標題（行高 .8）、旋轉 6 度的手寫字、`energy` 曲線 `M0,0 C0.32,0.72 0,1 1,1`、`elastic.out(1,.72 至 .75)`、時長 .35／.75／.85／.875／1.1 秒、錯開 .088 秒。
- **沒看到的：** 原站的實際畫面。外部截圖被代理擋下，因此沒有做過並排比較。
- **參考實作：** `sandbox/batch5/aardvark/index.html`，可讀原始碼在同資料夾的 `src/`。本文件的數值取自該處。
- **標記方式：** 沒有特別註明的內容都已實作。標「**延伸**」的是本文件補上的建議，參考實作裡沒有。

## Colors

三個主色加紙白。沒有黑色、灰色、漸層或半透明底。

| Token | CSS 變數 | 角色 | 何時用 | 何時不用 |
|---|---|---|---|---|
| `primary` #063D28 | `--g` | 書布綠，同時是墨色 | 所有標題與內文、線稿、暗面、綠色章節底 | 不要換成純黑 |
| `yellow` #FFCB1F | `--y` | 封面黃 | 頁面底、綠底上的標題與數字、受光窗、編織緯條 | 不當白底或粉底上的文字 |
| `pink` #FF6DB4 | `--p` | 書籤粉 | 頁面底、所有可拉的紙片、地面、已通車路面、印章 | 不當白底或黃底上的文字 |
| `white` #FFFFFF | `--w` | 紙 | 建築受光面、書口、道路、綠底內文 | 不當粉底或黃底上的文字 |

### 頁面節奏

```text
hero 黃 → 目錄 粉 → 1 綠 → 2 黃（末段綠）→ 3 白 → 4 粉（末段綠）→ 5 黃 → 還書日期 綠 → 註記條 黃
```

相鄰的大區塊一定換色，分界是硬邊。會展中心的展場段和巨蛋的看台段在章內再換成綠底，用單側大圓角切入。

### 對比

依 WCAG 相對亮度公式計算：

| 配對 | 比值 | 規定 |
|---|---|---|
| 綠／白 | 12.31:1 | 任何大小 |
| 綠／黃 | 8.10:1 | 任何大小 |
| 綠／粉 | 4.75:1 | 可用於內文，是最緊的一組。改動任一色都要重算 |
| 白／粉 | **2.59:1** | 只准當插畫色塊或書封裡的裝飾字，不得承載唯一資訊 |
| 黃／粉 | **1.71:1** | 只准相鄰色塊，不得當文字 |
| 白／黃 | **1.52:1** | 只准相鄰色塊，不得當文字 |

書封 `c3` 的「快速道路」和 `c5` 的「樂」有白字碰到粉底，所以每個封面連結都必須另有完整的 `aria-label` 或綠色文字名稱。白與粉、白與黃的插畫色塊需要辨識邊界時，加綠色線稿。

### 平塗裡的明暗

- 建築受光面用白，側面用黃（柱間仰視那張的側面改用粉），洞口與陰影用綠。
- 摺頁的偶數頁疊一層 13% 的綠，是唯一允許的疊色，用來表示紙的背光面。
- 書脊線是 35% 不透明的綠，2px。
- 目錄滑過某一項時，其他項降到 28% 不透明。這是暫時狀態，不可當靜止樣式。

## Typography

兩套字：**Chiron GoRound TC**（圓角黑體，標題 900、說明 700、內文 500）與 **Iansui**（芫荽，只給手寫註記）。

根字級是 `clamp(16px, 1.111vw, 21px)`，1440px 以下 `1rem = 16px`，1920px 時封頂 21px。前置資料的 `sm` 是 375px 寬、`xl` 是 1440×900 的換算值，**實作一律用下表算式**。

### 標題：把字撐滿頁寬

標題依字數調字級，讓一行大約占滿版面寬度。全部 `white-space: nowrap`，字距 `-.02em`，行高 `.98`。

| 元素 | 字數 | 桌機 | ≤760px |
|---|---|---|---|
| 首頁「把台中／翻開來」 | 3+3，兩行 | `min(18.6vw, 33.5svh)`，行高 .94 | `30.5vw` |
| 台中綠美圖 | 5 | `19.2vw` | `19.2vw`，字距 -.03em |
| 台中國際／會展中心 | 4+4，兩行 | `15.6vw`，第二行靠右 | `23.6vw`，兩行都靠左 |
| 東豐快速道路 | 6 | `15.9vw`，置中，字距 -.01em | `15.9vw` |
| 台中巨蛋 | 4 | `24vw`，字距 -.03em | `23.4vw` |
| 美樂地＋計畫 | 3＋直排 2 | `28.5vw`，行高 .95；直排 `12.4vw` | `26vw`；直排 `11.4vw` |
| 還書日期 | 4 | `17vw` | `22.5vw` |
| 目錄前四項 | 2 到 6 | `9.8vw`，行高 1.16，字距 -.03em | `12.6vw` |
| 目錄最後一項 | 3 | `25vw`，行高 1.02 | `23vw` |

換主題時的起算法（**延伸**）：單行 `字級 vw ≈ 96 ÷ 字數`，再用瀏覽器量實際邊界往下修。

### 數字

數字也是插畫。字重 900、行高 `.86`、字距 `-.04em`，下方接 `1.25rem / 1.4 / 700` 的單位說明，間距 `.6rem`。

| 數字 | 桌機 | ≤760px |
|---|---|---|
| 58,000 | `18.4vw` | `28vw` |
| 2,360 | `24vw` | `35vw` |
| 12,600 | `7vw` | `20vw` |
| 9.6 | `34vw` | `56vw` |
| 15,500 | `26vw` | `29.5vw` |
| 707／253／108 | `36vw`／`15vw`／`22vw` | `53vw`／`38vw`／`46vw` |

### 文字

| 元素 | 樣式 |
|---|---|
| 內文 | `500 1.06rem/1.75`，最寬 `27em`，段距 `.9em` |
| 小標 h3 | `900 2.4rem/1.15`，下距 `1.1rem`；手機 `1.9rem` |
| 首頁導言 | `700 1.15rem/1.65`，寬 `21em`；手機 `1rem`、滿寬 |
| 手寫註記 | `400 1.9rem/1.15 Iansui`，置中，最寬 `10em`，`text-wrap: balance`，旋轉 -5 度（巨蛋那句 +5 度）；手機 `1.5rem` |
| 紙籤字 | `900 1.25rem`；手機 `1.05rem` |
| 書衣拉片字 | 直排，`900 1.3rem`，字距 `.12em`；手機 `1.1rem` |
| 公里數 | `900 2.6rem`，`tabular-nums`，最小寬 `1.9em`，避免跳動 |
| 書架書脊 | 直排，`900 2.5rem/1`；手機 `1.6rem` |
| 頁尾註記 | `700 .95rem` |

每章最多一句手寫註記。手寫字不承載必要資訊。

### 字型嵌入

用 Google Fonts 的 `text=` 參數抓子集（`Chiron+GoRound+TC:wght@500..900` 與 `Iansui`），每批最多 300 字，轉成 base64 woff2 寫進 CSS，`font-display: swap`。子集字元必須包含 **JavaScript 之後才寫入的字**，例如「編好了，繼續轉一圈看看」，否則該句會掉回系統字。

## Layout

### 基準

- 頁邊距 `--pad: clamp(1rem, 2.2vw, 2.5rem)`。
- 內容格線 12 欄 `minmax(0, 1fr)`，欄距 `1.5rem`。圖版可以用負邊距衝出頁邊。
- 章節上內距 `5vw`（手機 `3.2rem`），`overflow: clip`。
- 唯一的版面斷點是 **760px**。首頁手寫註記另在 1240px 以下隱藏。
- 頁首絕對定位，不跟著捲動。桌機顯示五章連結，手機只留「目錄」。

### 每章共同骨架

1. 滿寬標題。
2. 主互動舞台，以負上邊距咬進標題 `2` 到 `9.5vw`，不留空隙（摺頁例外，用正的 `2vw`）。
3. 12 欄雜誌區：一張大圖、一段文字、一個巨大數字、第二張不同外形的圖，彼此重疊。
4. 第 2、4 章再接一段滿版綠色「數量證明」圖。

**同樣的骨架，每章的位置必須不同。** 下表是實際欄位：

| 章 | 圖版 | 文字 | 數字與其他 |
|---|---|---|---|
| 1 | 仰視圖 1–8 欄，貼齊左緣，900:620，右下圓角 14rem；屋頂圓圖 8–12 欄，右側出血 3vw | 9–12 欄 | 58,000 在 1–8 欄，壓在圖下方 |
| 2 | 仰視圓圖 1–5 欄，左出血 6vw；空拍 6–12 欄，上邊距 18rem | 6–10 欄 | 展場段左上圓角 14rem；2,360 左縮 9rem；12,600 絕對定位在右上 |
| 3 | 空拍 1–8 欄，貼左，900:680，右上圓角 14rem；橋下 9–12 欄，貼右，上移 3vw；隧道 6–9 欄，1:1，疊在兩圖接縫 | 8–11 欄，靠下 | 9.6 在 1–7 欄 |
| 4 | 屋頂俯瞰圓圖 8–12 欄，右出血 5vw | 2–6 欄，上內距 9rem | 看台段右上圓角 14rem；15,500 在看台上方 |
| 5 | 公廁 1–7 欄 | 8–12 欄 | 707 靠右 4–12 欄；253 粉色塊 1–4 欄貼左，右上圓角 9rem；108 在 7–12 欄 |

### 舞台尺寸

| 舞台 | 桌機 | 1440×900 換算 | ≤760px |
|---|---|---|---|
| 首頁 | `max(100svh, 50vw)` | 900px | `max(100svh, 40rem)` |
| 書衣 | 寬高比 1440:760，上移 6.5vw | 1440×760 | 高 `118vw`，上移 5vw |
| 立體書 | `--u: min(1vw, 1.5svh)`，高 61u，上移 3vw | u = 13.5px，高 823.5px，書頁寬 972px | `--u: 1.06vw`，高 64u |
| 摺頁 | 頁高 `min(36rem, 68svh)`，單頁 300:520 | 576px 高，單頁約 332px 寬 | 高 27rem |
| 巨蛋 | 高 `56vw`，上移 9.5vw | 806px | 高 `74vw`，上移 3vw |
| 看台 | 高 `62vw` | 893px | 高 `74vw` |
| 貼紙板 | 寬高比 1440:700，上移 4vw | 1440×700 | 高 `112vw`，不上移 |

### 首頁書堆

書寬 `--bw: min(18vw, 36svh)`，書封比例 300:420。DOM 順序就是疊放順序：b1、b2、b3、b5、b4。

| 書 | 桌機 left／top／旋轉 | 手機 left／top（書寬 38vw） |
|---|---|---|
| b1 綠美圖 | 62%／12%／-8° | 5%／39% |
| b2 會展中心 | 80%／10%／7° | 57%／37% |
| b3 東豐 | 46%／67%／9°，底部出血 | 2%／59% |
| b5 美樂地 | 81.5%／49%／-6° | 60%／59% |
| b4 巨蛋 | 63.5%／43%／-3°，加大為 `min(20vw, 40svh)` | 29%／47%，加大為 43vw |

桌機標題約占左 56%，書堆占右側約 44%，導言貼左下，下距 2.4rem。手機改為標題、書堆、導言由上而下，書堆占中間約 37% 到 85% 的高度。

### 手機改動

- `.mag` 與 `.counts` 由格線改為一般流排。
- 14rem 圓角一律改 7rem。
- 圖版不縮小置中，改成出血：仰視圓圖寬 104vw、左移 22vw；屋頂圖往右出血 14vw；巨蛋俯瞰往右出血 18vw。
- 隧道圖寬 62vw，上移 30vw；橋下圖再上移 30vw，右側讓出 26vw。
- 還書單與書架改上下排列，日期列改單欄。

## Elevation & Depth

深度來自紙的厚度、遮擋和透視，**沒有模糊陰影**。

- **書口：** 首頁的書用 1 到 7px 逐像素疊出的白色硬陰影，最外 9px 是綠色。

```css
box-shadow: 1px 1px 0 #fff, 2px 2px 0 #fff, 3px 3px 0 #fff, 4px 4px 0 #fff,
            5px 5px 0 #fff, 6px 6px 0 #fff, 7px 7px 0 #fff, 9px 9px 0 #063D28;
```

- **目錄小書：** `3px 3px 0` 白、`5px 5px 0` 綠，外加 2px 綠框。
- **貼紙：** 白色刀模邊，用 SVG `feMorphology` 向外擴 5 單位後填白，再把原圖疊回去。濾鏡範圍要放大到 `-15% / 130%`，否則邊會被切掉。
- **立體書與建築：** 真的透視，見下方作圖法。
- **屋頂平面：** 量體越高，綠色落影越長，位移是 `(高 × .16, 高 × -.2)` 公尺。
- 拿起的物件用 `z-index` 往上升，計數器每次加一。

## Shapes

- **單側大圓角**是圖版的招牌：一張圖只圓一個角，桌機 14rem、手機 7rem。
- **正圓**給屋頂、仰視、俯瞰三張圖，直接畫在 SVG 裡。
- **拱形**只給隧道：`border-radius: 50% 50% 0 0`，外加 `.8rem` 白框。
- 書本圓角左小右大：`.2rem .6rem .6rem .2rem`。
- 紙籤只圓上方兩角 `1.4rem`；公里牌只圓下方兩角 `1.4rem`；書衣拉片只圓右側兩角 `1.6rem`。
- 還書單 `1.6rem`，旋轉 -1.6 度；印章 `.7rem`，旋轉 -5 度與 +3 度。
- 線稿端點與轉角用 `round`，跟著字型的圓角走。

## Motion & Micro-interaction

### 曲線

```js
// p 是週期。0.75 給首頁的書，0.72 給其他彈性動作
const elasticOut = p => t =>
  t <= 0 ? 0 : t >= 1 ? 1 : 2 ** (-10 * t) * Math.sin(((t - p / 4) * 2 * Math.PI) / p) + 1;
// 轉成 CSS：取樣 40 段（首頁的書 60 段）
const css = (f, n = 40) =>
  `linear(${Array.from({ length: n + 1 }, (_, i) => +f(i / n).toFixed(3)).join(',')})`;
```

- 前置資料的 `elastic-out-0.75` 與 `elastic-out-0.72` 就是上面的 `elasticOut(.75)` 與 `elasticOut(.72)`。
- `p = .75` 在 29% 時程衝過頭約 10%；`p = .72` 在 28% 時程衝過頭約 11%。
- `energy` 等同 `cubic-bezier(.32, .72, 0, 1)`。
- 不支援 `linear()` 時的備援：彈性用 `cubic-bezier(.34, 1.56, .64, 1)`，energy 用 `cubic-bezier(.2, .8, .1, 1)`。

### 手勢總表

| 手勢 | 觸發 | 跟手比例與範圍 | 放開後 | 鍵盤 | 減少動態 |
|---|---|---|---|---|---|
| 丟書 | 按住首頁的書 | 1:1 雙軸 | 每幀速度 ×.93，低於 .2px 停；撞界反彈 ×-.6 | Tab、Enter 開章 | 放開即停 |
| 開章 | 點一下，累計移動 ≤6px | 無 | 平滑捲到該章 | Enter | 直接跳到 |
| 目錄彈書 | 滑過或聚焦 | 小書放大 3 倍，最後一本 1.35 倍 | .875 秒彈性回位 | Tab | 直接切換 |
| 書衣 | 橫拖整個舞台 | 拖一個舞台寬 = 100% | 停在原處，無慣性 | 方向鍵 ±5，Home 0，End 100 | 相同 |
| 紙籤 | 橫拖粉色籤 | 拖滿軌道 = 0 到 100% | 停在原處 | 方向鍵 ±10%，Home、End | 相同，初始即全開 |
| 轉立體書 | 橫拖場景 | `.12°` 每 px，限 ±38° | 停在原處 | 方向鍵 ±5° | 相同 |
| 摺頁 | 滑鼠橫拖、滾輪、觸控橫滑 | 1:1 | 滑鼠每幀 ×.94，低於 .6px 停；觸控用系統慣性 | 瀏覽器原生方向鍵捲動 | 無慣性，摺角不變 |
| 編巨蛋 | 橫拖 | 拖一個舞台寬 = 3.4 弧度（約 195°） | 每幀 ×.94，低於 .0008 弧度停，慣性也會編 | 方向鍵 ±.14 弧度 | 無慣性 |
| 貼紙 | 雙軸拖曳 | 1:1，中心不得離開板子 | 縮放與旋轉彈回 | 方向鍵 ±16px | 直接切換 |

速度估計一律用 `v = v * .5 + 本次位移 * .5`。

### 自動播放的動作

| 動作 | 觸發 | 內容 |
|---|---|---|
| 書落桌 | 載入 | 從 `110vh` 下方、左右 `30vw` 或 `-20vw`、旋轉 `40°` 或 `-50°` 進來。1.1 秒，先等 120ms，每本再錯開 88ms，最後一本約在 1.57 秒定位 |
| 立體書站起 | 舞台頂端進到視窗 72% 處，只一次 | 0 → 1，1.1 秒，`energy`。使用者碰到紙籤就立刻中止自動播放 |
| 蓋章 | 還書單進到 72% 處，只一次 | `scale 2.4 → 1`、透明到不透明，350ms，錯開 88ms |

沒有捲動淡入上移。除上表外，畫面在沒人碰時完全靜止。

### 動作實作要點

- 指標事件統一用 Pointer Events 加 `setPointerCapture`，並同時處理 `pointercancel`。
- 橫拖元件設 `touch-action: pan-y`，讓直向滑動照常捲頁。書和貼紙是雙軸，設 `touch-action: none`。
- **延伸：** 參考實作的摩擦是逐幀計算，120Hz 螢幕會較快停下。要一致請改成 `v *= .94 ** (dt / 16.667)`。
- **延伸：** 手機首頁的書占去大片畫面又是 `touch-action: none`，手指從書上起滑無法捲頁。可改為長按 200ms 才拿起。

### 減少動態

`prefers-reduced-motion: reduce` 時：書已在桌上、立體書已全開、印章已蓋好、沒有任何慣性、所有轉場 .01ms、平滑捲動關閉。**每個手勢仍然能用。**

## Voice & Content Strategy

語氣像一個懂建築的圖書館員在介紹新書，短句，講得出具體的東西。

- **章節小標：** 一句話說出建築的關鍵，6 到 12 字。「書衣是一層擴張鋁網」「大門是一片樹林」「牆是編出來的」。
- **內文：** 每章兩段，每段 1 到 2 句。先講看得到的形，再講日期或數量。
- **手寫註記：** 旁觀者的一句俏皮話或操作提示，20 字內。「從天上看，像八本攤在桌上的書」「河床上的石頭看到的路」。
- **操作提示：** 用動詞說會發生什麼。「拉我，讓樹站起來」，開啟後換成「推回去，把書闔上」。
- **數字說明：** 補一句證明。「個攤位，一格都沒少畫」。
- **未完成的事：** 一律寫「目標」或「預定」，不寫成已完成。
- 不用驚嘆號、口號、形容詞堆疊。

### 完整文案

| 位置 | 文字 |
|---|---|
| 頁首 | 台中五冊｜綠美圖、會展中心、東豐快速道路、巨蛋、美樂地｜目錄 |
| 首頁標題 | 把台中／翻開來 |
| 首頁導言 | 五項建設，五本書。每一本的裝幀都學它的建築：有的穿書衣，有的會站起來，有的一拉就是九公里。 |
| 首頁手寫 | 書可以拿起來丟，點一下就翻開 |
| 1 拉片 | 拉開網衣看裡面 |
| 1 小標與內文 | **書衣是一層擴張鋁網。** SANAA 把美術館和圖書館拆成八個白色量體，高高低低地錯開，最矮 12 公尺，最高 48 公尺。鋁網罩在外面，白天像霧，靠近才看見一格一格的孔。／量體由細柱撐離地面，一樓整片留空。不看展、不借書，也能從底下走過去。 |
| 1 數字與手寫 | 58,000 平方公尺，約略的總樓地板面積｜從天上看，像八本攤在桌上的書 |
| 2 小標與內文 | **大門是一片樹林。** Tree Gate 用樹狀柱撐起一大片屋頂。樹幹往上分枝，枝條托住格架，走進會場之前，先走過一段樹蔭。／東館在 2026 年 3 月 23 日啟用。隔著大門的另一側留給西館，預定 2031 年補上。 |
| 2 數字與手寫 | 2,360 個攤位，一格都沒少畫｜12,600 人，東館可容納｜虛線這一半，要等 2031 |
| 3 小標與內文 | **一本拉得開的摺頁書。** 東勢到石岡這 5.5 公里，2026 年 11 月 23 日先通車。長卷上，粉紅色的路面就是已經能開的這一段。／其餘路段有高架，也有隧道，全線目標 2029 年通車。 |
| 3 數字與手寫 | 9.6 公里全長，拉平了才看得完｜河床上的石頭看到的路 |
| 4 小標與內文 | **牆是編出來的。** 隈研吾從藺草編織找到這座球場的立面：兩個方向的斜條一上一下交錯，繞著橢圓的場館編成一圈格柵。／白色是經，黃色是緯。目標 2030 年完工。 |
| 4 數字與手寫 | 15,500 席。每一點是一個位子，你坐哪裡？｜往旁邊轉，黃色的藺草會一條條編上去 |
| 5 小標與內文 | **最後一本，要自己動手貼。** 共融的意思是同一座公園裡，坐輪椅的孩子、剛學走路的孩子和陪他們來的長輩都有得玩。盪鞦韆有包覆座椅，沙坑抬高到輪椅推得進去的高度。／公廁也重做。光從屋頂和高窗進來，裡面亮，才讓人願意用。 |
| 5 數字與手寫 | 707 處遊戲場｜253 座共融公園｜108 座陽光公廁｜貼紙撕下來，貼到你想要的位置 |
| 還書單 | 到期日就是啟用日。蓋了章的，已經可以去。 |
| 還書單各列 | 2026.3.23 國際會展中心東館啟用（蓋章）｜2026.11.23 東豐快速道路，東勢到石岡通車（蓋章）｜2029 東豐快速道路，全線目標｜2030 台中巨蛋，完工目標｜2031 國際會展中心西館 |

### 事實表，不可更動

| 章 | 事實 |
|---|---|
| 綠美圖 | SANAA 設計；八個錯落白色量體，12 至 48 公尺；擴張鋁網外皮；底層架空；約 58,000 平方公尺；美術館加圖書館 |
| 會展中心 | Tree Gate；東館 2,360 攤位、12,600 人；2026.3.23 啟用；西館 2031 |
| 東豐 | 全長 9.6 公里；東勢到石岡 5.5 公里，2026.11.23 通車；全線目標 2029；高架加隧道 |
| 巨蛋 | 隈研吾；藺草編織格柵立面；15,500 席；目標 2030 |
| 美樂地 | 253 座共融公園；108 座陽光公廁；707 處遊戲場 |

頁尾必須保留：「圖為原創示意，量體配置、柱距、路線與隧道位置不是工程圖。」建築外形依文字資料與常識繪製，沒有核對照片。

## Components

### 招牌技法：一套尺寸，多個鏡位

所有建築先用**公尺**建成簡單模型，再由同一支投影函式算出每個角度，最後輸出平塗多邊形。角度之間才會互相吻合，也不必描圖。座標是 x 向右、y 向遠、z 向上。

#### 步驟 1：投影

```js
const sub = (a, b) => a.map((v, i) => v - b[i]);
const dot = (a, b) => a[0]*b[0] + a[1]*b[1] + a[2]*b[2];
const cross = (a, b) => [a[1]*b[2]-a[2]*b[1], a[2]*b[0]-a[0]*b[2], a[0]*b[1]-a[1]*b[0]];
const unit = a => { const l = Math.hypot(...a); return a.map(v => v / l); };
const lerp = (a, b, t) => a + (b - a) * t;
const clamp = (v, a, b) => Math.min(b, Math.max(a, v));
// 固定種子亂數，重整後圖不變
const rng = s => () => (s = (s * 16807) % 2147483647) / 2147483647;

// eye 眼睛、target 注視點、f 焦距(px)、cx cy 畫面中心
function camera(eye, target, f, cx, cy) {
  const d = unit(sub(target, eye));
  const r = unit(cross(d, Math.abs(d[2]) > .999 ? [0,1,0] : [0,0,1]));
  const u = cross(r, d);
  const c = p => {
    const v = sub(p, eye), z = Math.max(.1, dot(v, d));
    return [cx + f * dot(v, r) / z, cy - f * dot(v, u) / z, f / z]; // 第三值 = 該處每公尺幾 px
  };
  c.eye = eye;
  c.depth = p => dot(sub(p, eye), d);
  return c;
}
```

線寬以「公尺 × 第三值」計算，遠處自然變細。

#### 步驟 2：盒子只畫看得見的面

對軸向盒 `(x, y, z, w, d, h)`，每面記成「原點 + 兩條邊向量」，以眼睛位置判斷可見：

| 面 | 條件 | 原點 | 邊 a | 邊 b |
|---|---|---|---|---|
| 南 s | `eye.y < y` | `x, y, z` | `w,0,0` | `0,0,h` |
| 北 n | `eye.y > y+d` | `x+w, y+d, z` | `-w,0,0` | `0,0,h` |
| 西 w | `eye.x < x` | `x, y+d, z` | `0,-d,0` | `0,0,h` |
| 東 e | `eye.x > x+w` | `x+w, y, z` | `0,d,0` | `0,0,h` |
| 頂 t | `eye.z > z+h` | `x, y, z+h` | `w,0,0` | `0,d,0` |
| 底 b | `eye.z < z` | `x, y, z` | `w,0,0` | `0,d,0` |

面上任一點是 `原點 + a·u + b·v`，窗、書、網格都用 u、v 放置，自動帶透視。

#### 步驟 3：遮擋

不做深度緩衝，用畫家演算法：量體依中心到眼睛的水平距離由遠到近畫，柱子先畫、量體後畫。仰視圖例外，柱子要在量體後再畫一次，因為柱子在前面。

#### 步驟 4：上色與描線

依固定規則給色：受光白、側面黃、地面粉、洞口綠。最後補一圈約 1.3 至 2px 的綠邊。沒有漸層，也沒有第五色。

#### 鏡位表

| 圖 | 畫布 | eye | target | f | cx, cy |
|---|---|---|---|---|---|
| 綠美圖外觀／室內 | 1440×760 | -78, -170, 58 | 60, 20, 14 | 2180 | 740, 400 |
| 綠美圖柱間 | 900×620 | 24, -25, 1.7 | 58, 12, 11 | 430 | 450, 330 |
| 綠美圖屋頂 | 600×600 | 62, 20, 3000 | 62.01, 27, 0 | 11600 | 300, 300 |
| 會展仰視 | 600×600 | 0, 0, .6 | 0, 0, 20 | 205 | 300, 300 |
| 會展空拍 | 裁切 `0 130 900 340` | -70, -230, 150 | 4, 20, 0 | 700 | 474, 290 |
| 展場地面 | 1440×700 | -6, -30, 26 | 29.5, 20, 0 | 1290 | 722, 215 |
| 東豐空拍 | 900×680 | -60, -130, 105 | 40, 60, 0 | 700 | 440, 330 |
| 東豐橋下 | 560×760 | -15, -6, 1.6 | 2, 60, 15 | 420 | 250, 470 |
| 巨蛋互動 | canvas w×h | 0, -205, 100 | 0, 0, 17 | `min(1.42w, 2.48h)` | w/2, .46h |
| 巨蛋俯瞰 | 600×600 | 30, -120, 215 | 0, 2, 10 | 1000 | 300, 300 |
| 看台 | canvas w×h | 0, -112, 92 | 0, -3, 4 | `min(.98w, 1.75h)` | w/2, .52h |
| 掀頂公廁 | 760×640 | -7, -11, 9.5 | 2.9, 2.2, 1.9 | 1010 | 375, 338 |

滿版圖用 `preserveAspectRatio="xMidYMid slice"`。

### 第 1 章：鋁網書衣

**模型。** 八個量體，每列是 `x, y, 寬, 深, 頂高`，底部都抬高 5.5 公尺：

```js
const VOL = [[0,4,34,30,30],[34,-10,28,34,48],[62,2,32,28,21],[94,-8,26,32,38],
             [8,34,30,30,18],[38,24,32,32,34],[70,30,30,30,42],[100,24,26,24,12]];
```

- 每個量體下 4×4 根細柱，距邊 1.5 公尺，粗 .45 公尺。地面是外擴 1 公尺的粉色塊。
- 屋頂畫一圈內縮 8% 的細線，加一個綠色天窗（u .2–.55、v .55–.82）。

**外層：鋁網。** 每個立面畫兩組反向的 45 度平行線，間距 2.6 公尺，形成菱形。沿寬度走到底後要轉到側邊繼續，否則角落會缺線：

```js
for (let k = cell; k < wd + ht; k += cell) {
  const p = k <= wd ? [k, 0] : [wd, k - wd];
  const q = k <= ht ? [0, k] : [k - ht, ht];
  // 畫 p→q，再畫 u 軸鏡射的一條；u = x/wd，v = y/ht
}
```

**內層：剖開的室內。** 同一鏡位、同一模型，立面換成每 6 公尺一層的樓層。樓層隨機為圖書館（寬 .7–1.8 公尺、高占樓層 .45–.8 的書，黃粉綠三色，留 14% 空隙）或美術館（每 8.5 公尺一幅 3–6 公尺寬的粉或黃畫，旁邊一個綠色人影方塊）。種子固定為 11。

**書衣。** 內外兩張 SVG 完全疊合，用一個變數裁切：

```css
.jacket .out { clip-path: inset(0 calc(100% - var(--v)) 0 0); }
.jacket .in  { clip-path: inset(0 0 0 var(--v)); }
.flap { left: var(--v); top: 16%; bottom: 3%; width: 3.4rem;
        transform-origin: left; transform: skewY(6deg); }
```

`--v = 值 × .96 %`，留 4% 讓拉片不會跑出畫面。初始值桌機 62、手機 55。拉片左側再加一條 6px 粉色細條，上下各多 1.2rem，像摺線。

**其他角度。** 柱間仰視加 6 個站在地面的人，每個 1.7 公尺高，用來給尺度。屋頂平面按高度由低到高畫，每第三棟的屋頂改粉色並放 7 個綠色圓形樹叢。

### 第 2 章：立體書

**紙層。** 五張平面 SVG 放在 `preserve-3d` 場景裡，`--u` 是唯一尺寸單位：

| 層 | viewBox | 內容 | 立起後的 Z |
|---|---|---|---|
| floor | 1000×420 | 白底、8×16 攤位格、中央粉色走道 | 水平 |
| back | 1000×420 | 粉底、黃色大圓、左右兩側白綠直條展館 | 0 |
| l1 | 1000×360 | 白色樹三棵（x 240／500／760）與白屋架 | 8u |
| l2 | 1000×400 | 綠色樹三棵（x 130／500／870）與黃色鋸齒屋架 | 17u |
| l3 | 1000×110 | 17 個人影，綠白綠粉循環 | 26u |

```css
.pop   { perspective: calc(var(--u)*130); perspective-origin: 50% 20%; pointer-events: none; }
.scene { position: absolute; left: 50%; top: calc(var(--u)*34); width: 0; height: 0;
         transform-style: preserve-3d; pointer-events: auto;
         transform: rotateX(-24deg) rotateY(var(--ry)); }   /* 初始 -14deg，手機 -10deg */
.pg    { position: absolute; width: calc(var(--u)*72); left: calc(var(--u)*-36); }
.floor { top: 0; transform-origin: 50% 0; transform: rotateX(90deg); }
.back, .l1, .l2, .l3 { bottom: 0; transform-origin: 50% 100%; }
.back  { transform-style: preserve-3d; transform: rotateX(calc(-90deg*(1 - var(--p0)))); }
.l1    { transform: translateZ(calc(var(--u)*8*var(--p1)))  rotateX(calc(-90deg*(1 - var(--p1)))); }
.l2    { transform: translateZ(calc(var(--u)*17*var(--p2))) rotateX(calc(-90deg*(1 - var(--p2)))); }
.l3    { transform: translateZ(calc(var(--u)*26*var(--p3))) rotateX(calc(-90deg*(1 - var(--p3)))); }
```

**開合。** 拉籤進度 `p`，逐層延遲 `.12`：

```js
[0,1,2,3].forEach(i =>
  box.style.setProperty('--p'+i, clamp(lerp(.02, 1.36, p) - i*.12, i ? .004 : .05, 1)));
```

四層分別在 `p ≈ .73 / .82 / .91 / 1.00` 完全立起。背板最小留 .05，闔上時仍看得出書的厚度；背板反面用 `::after` 做成綠底粉字的封面「會展中心」，字級 15u。

**樹。** 樹幹是下寬上窄的弧邊形，到樹高一半；在 42% 高處分出 6 根主枝，散開係數 `-1, -.62, -.24, .24, .62, 1`；每根主枝在 74% 高處再分 3 根細枝托住屋架。線寬比是主枝 .62、細枝 .3。

**立體版的樹（仰視、空拍、書封）。** 高 17 公尺。樹幹到 .42 高、粗 1.5 公尺；6 根主枝到 .74 高、半徑 .45R、粗 .85；每根再分 3 根到頂，張開 ±.42 弧度、粗 .42 公尺。仰視圖把每段畫成梯形，並在兩端補圓，否則關節會裂開。

**空拍。** 右側是東館 128×92×26 公尺，粉白條屋頂；中間是 62×100 公尺的格狀屋頂與樹柱；左側西館只畫 3px 綠色虛線（`10 9`），因為還沒蓋。

**展場地面。** 剛好 59×40 = 2,360 格，每格 .72、間隔 .28。白 62%、黃 22%、粉 16%，種子 5。按顏色併成三條 path。

### 第 3 章：風琴摺頁

一張 2400×520 的長圖，2400 單位等於 9.6 公里，切成 8 頁各 300 單位。

**繪製順序：** 黃天空與白太陽（700, 120，半徑 74）→ 粉色遠山 → 綠色近山 → 白色河床與綠色水紋 → 黃色樹 → 橋墩 → 橋面 → 車輛 → 山洞與隧道 → 路牌。

- 橋面高度函式：`y = 268 − 26·sin(x/260) − .012x`，所有橋墩、車、路牌都用它定位。
- **分界在 x = 2400 × 5.5 / 9.6 = 1375。** 左側已通車：綠色 34 寬打底，粉色 22 寬路面，白虛線 `22 16`。右側未通車：綠 30 寬打底，疊白色虛線 `20 12`，橋墩也改虛線。
- 橋墩間距 110，頂部外張。隧道洞口在 x = 1700 與 2130，中間以黃色圓點線示意路徑。
- 路牌：東勢 x 56、石岡 x 1318、豐原 x 2250。

**摺痕：**

```css
.strip { display: flex; width: max-content; padding: 0 50vw; } /* 兩端都能到達中央指針 */
.leaf  { margin-right: -.5px; transform: skewY(var(--f)); transform-origin: 0 50%;
         transition: transform .35s var(--energy); }
.leaf:nth-child(even) { transform: skewY(calc(var(--f)*-1)); transform-origin: 100% 50%; }
.leaf:nth-child(even)::after { content: ""; position: absolute; inset: 0;
                               background: #063D28; opacity: .13; }
```

靜止時 `--f` 是 4 度。每次捲動事件改成 `clamp(4 − 位移px × .12, .6, 4)` 度，位移達 28px 以上就幾乎拉平；停 120ms 後摺回。

**讀數。** 畫面正中有一根 4px 綠色指針，下接公里牌。`km = Math.round(t × 96) / 10`，t 是捲動比例。`km ≤ 5.5` 顯示「2026.11.23 已通車」，其餘顯示「目標 2029 年通車」。**先四捨五入再比較**，否則 5.5 會顯示錯誤狀態。初始位置桌機 t = .26（2.5 公里），手機 t = .1。

**其他角度。**

- **空拍：** 路線 `x: -120→300, y: 60 + 62·sin(5.4t − .9), z: 20`，半寬 9 公尺，切 110 段由遠到近畫。河道是兩條正弦曲線圍成的白帶。
- **隧道：** 八層同心拱，比例 `1, .76, .58, .44, .335, .255, .195, .15`，粉綠交替；盡頭黃色出口 .115；消失點 (300, 330)。
- **橋下：** 橋面底分三片，黃綠黃；每 5 段一座白色 Y 形橋墩；河床散 40 顆石頭。

### 第 4 章：編織巨蛋

**外形。** 橢圓鼓，中段外鼓、上緣微收：

```js
function domePoint(th, h) {               // h: 0 底 → 1 頂
  const r = .9 + .17 * Math.sin(h * 2.1 + .25), top = 32 + 1.6 * Math.cos(2 * th);
  return [62 * r * Math.cos(th), 50 * r * Math.sin(th), 1 + h * top];
}
```

屋頂是六圈同心環 `1, .84, .68, .52, .36, .2`，粉黃交替，再加 36 條放射線，中央隆起 5 公尺。

轉動時不動鏡頭，只把模型上的點繞 z 軸旋轉 `rot`，再送進投影：

```js
const S = (th, h) => { const p = domePoint(th, h), C = Math.cos(rot), Q = Math.sin(rot);
  return [p[0]*C - p[1]*Q, p[0]*Q + p[1]*C, p[2]]; };
const facing = th => {                    // 1 = 正對眼睛，≤0 = 背面
  const nx = Math.cos(th)/62, ny = Math.sin(th)/50, C = Math.cos(rot), Q = Math.sin(rot);
  return dot(unit([nx*C - ny*Q, nx*Q + ny*C, 1e-9]), unit(sub(cam.eye, S(th, .6))));
};
// 一段條片的四角：S(f(h0)-w,h0)、S(f(h0)+w,h0)、S(f(h1)+w,h1)、S(f(h1)-w,h1)，f 是經或緯
```

**編織。** 每個方向 36 條，每條從底到頂繞過 4 個間距（40 度），共 9 層交叉（n = 0…8）。在每個交叉點，用奇偶決定誰在上：

```js
const N = 36, K = 4, D = 2*Math.PI / N, w = D * .27;   // w 是半寬
for (let n = 0; n <= 2*K; n++) for (let i = 0; i < N; i++) {
  const h0 = Math.max(0, (n-.52)/(2*K)), h1 = Math.min(1, (n+.52)/(2*K));
  const warp = h => i*D + h*K*D;                 // 經：白
  const weft = h => ((i+n) % N)*D - h*K*D;       // 緯：黃
  const face = facing(warp(n/(2*K)));            // 法線與視線夾角餘弦
  if (face < .07) continue;                      // 背面與極斜面不畫
  // 經條：n 為奇數放進「下層」，偶數放進「上層」；緯條相反
  // 緯條只在 (i+n) % N < 進度*N 時加入
}
// 繪製：屋頂 → 綠色鼓身 → 下層全部條片 → 下層邊線 → 上層全部條片 → 上層邊線
```

- 每段前後多畫 `.02`（用 .52 而不是 .5），蓋住接縫。邊線則剛好 .5。
- `face < .16` 的條片不描邊，否則輪廓會糊成一團黑。
- 鼓身每 5 度一片，沿高度取 6 點，輪廓才會圓。
- 地面是 72×54 公尺的黃色橢圓。
- **效能：** 相鄰同色的多邊形併進同一個 `Path2D` 再一次填色。畫布解析度上限 2 倍。重畫請求合併到下一幀。

**轉與編的關係。** 初始角度 .35 弧度、進度 .3。`進度 += |轉角| × .13`，往哪邊轉都會編，不會拆。從初始到編滿約需轉 5.4 弧度（309 度），也就是拖約 1.6 個舞台寬。編滿時提示改成「編好了，繼續轉一圈看看」。

**看台。** 44 排橢圓，第 i 排半軸 `21 + .95i` 與 `14 + .95i`，高 `1 + .52i`；第 21 排起外推 3、升高 2.6，形成走道。每排座位數按橢圓周長分配，最後一排補足餘數，**總數剛好 15,500**。每點是邊長 .42 公尺的方塊，分 20 個扇區，下層粉白、上層黃白交替。中間是 28×15 公尺的黃色球場。

### 第 5 章：貼紙書

底圖是 1440×700 的公園鳥瞰：綠色不規則草地、62 寬的白色曲線步道、兩塊粉色遊戲場、兩塊黃色沙區、六棵圓樹。上面八張貼紙，各 200×200，只有平塗與 4 到 26 單位的粗線。

| 貼紙 | 畫法重點 | 桌機 left%／top%／旋轉 | 手機 |
|---|---|---|---|
| 溜滑梯 | 綠梯、黃三角頂、26 寬粉色 S 形滑道 | 27／34／-4 | 22／30／-4 |
| 包覆座椅鞦韆 | 兩側 A 形架；一個平板座、一個黃色包覆座 | 44／58／3 | 56／20／3 |
| 陽光公廁 | 白牆綠門、斜粉色屋頂、後方黃太陽 | 72／26／2 | 82／44／3 |
| 攀爬網 | 白三角底，粉色放射線加橫線，中央綠柱 | 56／26／-2 | 50／50／0 |
| 轉盤 | 兩層橢圓盤做厚度，兩個粉色靠背 | 66／68／4 | 20／62／-3 |
| 高架沙桌 | 桌腳離地，粉色梯形槽，黃沙堆與鏟子 | 23／78／-5 | 78／74／5 |
| 樹 | 三個綠圓、四顆黃果、粉色樹幹 | 88／34／5 | 90／12／-5 |
| 翹翹板 | 黃三角支點、17 寬粉色斜板、綠扶手 | 85／76／-8 | 46／86／7 |

寬度桌機 12vw、手機 23vw。

```css
.st { translate: calc(-50% + var(--x, 0px)) calc(-50% + var(--yy, 0px));  /* 位置 */
      transform: rotate(var(--r));                                         /* 原始歪斜 */
      transition: scale .875s var(--elastic), rotate .875s var(--elastic); }
.st.held { scale: 1.18; rotate: 5deg; transition-duration: .35s; z-index: 9; }
```

位置必須放在 `translate`，拿起的效果放在 `scale` 與 `rotate`，三者分開。

**掀頂公廁。** 6×4.4 公尺的房間，前牆切到 1 公尺高，後牆 2.7 公尺附四扇黃色高窗，內有隔間、馬桶與兩支扶手、尿布台。粉色屋頂抬到 4.3 至 5.1 公尺，四片黃色天窗，用虛線連回牆角。

### 書封

五張 300×420 SVG，定義成 `<symbol>`，首頁與目錄用 `<use>` 重複引用。書名就是構圖的主體，同一套鏡頭與模型，換鏡位重畫。

| 書封 | 底 | 主圖 | 書名 |
|---|---|---|---|
| c1 | 綠 | 網衣量體，f 560 | 「綠美圖」黃 91，上方 |
| c2 | 粉，下 47% 綠 | 樹狀大門一點透視 | 「會展」黃 92、「中心」白 92，錯開兩行 |
| c3 | 粉 | 綠山白雪、黃色蜿蜒道路 | 「東豐快速道路」62，右側直排，前兩字綠、後四字白 |
| c4 | 白 | 粉黃編織巨蛋 | 「巨蛋」綠 142，上方 |
| c5 | 粉 | 黃太陽、白滑梯、綠丘 | 「美」綠 104、「樂」白 86 轉 -7°、「地」綠 78 轉 9° |

### 目錄

不是卡片，是一段排不下的大字。五個書名連續換行，每個名字後面夾一本小書（寬 5.6vw，輪流旋轉 7 度與 -8 度）。最後一項放大到 25vw、小書 14vw，形成明確層級。

滑過時小書左移 1vw、反向旋轉 1.4 倍、放大 3 倍蓋過旁邊的字，其他項變淡。手機只放大 1.25 倍。

**已知瑕疵：** 參考實作用 `<i>` 包小書，瀏覽器預設斜體會傳進書封文字，縮圖上的書名因此歪斜。重做時改用 `<span>`，或加 `font-style: normal`。

### 還書單與書架

- 還書單是白紙，日期 `900 2.3rem`，每列高至少 4.6rem，以 3px 綠線分隔。已啟用的兩筆蓋粉色印章，其他只有字。
- 書架是五本直立書脊，高 `28／32／25／21／26rem`，寬度比 `1／1.35／1／1.5／.9`，間距 .35rem。滑過或聚焦時上升 1.8rem，書脊底部要多留 3rem，免得露出空隙。

### 狀態與無障礙

| 元件 | 角色與標示 | 狀態回饋 |
|---|---|---|
| 書衣 | `role="slider"`，0–100，`aria-valuetext="網衣蓋住 62%"` | 拉片跟著移動 |
| 紙籤 | `role="slider"`，0–100 | 過半時換文案 |
| 立體書場景 | `role="slider"`，-38 至 38 | 場景轉向 |
| 摺頁 | `role="region"`，`tabindex="0"`；讀數 `aria-live="off"`，避免連續播報 | 公里牌更新 |
| 巨蛋 | `role="slider"`，`aria-valuetext="外牆編好 30%"` | 緯條增加、提示改字 |
| 貼紙 | `role="group"`，`aria-roledescription="可移動的貼紙"` | 放大 1.18 倍 |
| 圖版 | `role="img"` 加一句描述視角的 `aria-label` | 無 |

- 焦點框 4px `currentColor`，外距 4px；滿版舞台改內縮 -6px，否則會被裁掉。
- 第一個可聚焦元素是「跳到目錄」。
- 整頁單一 HTML，零網路請求，沒有載入或錯誤狀態。JavaScript 失效時標題、內文、數字與連結仍可讀，插畫不會出現。
- **延伸：** 巨蛋的 Home 與 End 目前沒有作用，可補成 30% 與 100%。

## Do's and Don'ts

**要**

- 先問「這棟建築像哪一種裝幀」，再決定互動。答不出來就換題目。
- 每棟至少三個真正不同的視角，全部出自同一套尺寸。
- 數量要真的畫出來：2,360 就是 2,360 格，15,500 就是 15,500 點。
- 每一章換一種圖版位置與外形，讓圖、字、數字互相重疊。
- 未完成的工程用虛線，已完成的用實色。

**不要**

- 不要放固定的是非二選一按鈕。操作的對象是書衣、紙籤、摺頁、牆、貼紙。
- 不要跨風格重用插畫。別的風格要用同一棟建築，就換模型細節、鏡位與構圖重畫。
- 不要用照片、圖示庫或外部素材。
- 不要漸層、模糊陰影、玻璃面板、黑色或第五種顏色。
- 不要把內容做成等寬圓角卡片格，也不要四角同圓。
- 不要把標題縮到「剛好舒服」。標題沒有接近滿寬，這個風格就不成立。
- 不要捲動淡入上移，也不要讓插畫自己循環播放。
- 不要在粉底或黃底上放白色說明字。

### 做壞的樣子與修法

大多來自參考實作的修正紀錄。「編織像格子布」與最後一項是依作法推得的預防項，目錄縮圖那一項至今仍存在。

| 症狀 | 原因 | 修法 |
|---|---|---|
| 點書沒反應 | `pointerdown` 時用 `append` 把節點移到最上層，瀏覽器取消 click | 只改 `z-index`，不搬 DOM |
| 移動過的貼紙一拿起就跳開（實測 86px） | 位移和縮放寫在同一條 `transform`，縮放連位移一起放大 | 位置用 `translate`，拿起用 `scale` 與 `rotate` |
| 石岡 5.5 公里顯示「目標 2029」 | 用未四捨五入的值比較 | 先取到小數一位，顯示與判斷用同一個值 |
| 摺頁慣性和滾輪互搶 | 放開後的動畫沒有停 | `pointerdown`、`wheel`、`keydown` 都取消慣性 |
| 立體書闔不平，紙層浮在外面 | 各層 Z 位移固定 | `translateZ` 乘上該層進度 |
| 編織邊緣一團黑、輪廓鋸齒 | 極斜面仍描邊，鼓身取樣太少 | 用 .07 與 .16 兩個門檻，沿高度取 6 點 |
| 編織像格子布，看不出上下 | 沒有分上下兩層繪製 | 依奇偶分組，先畫完下層再畫上層 |
| 仰視的樹枝關節裂開 | 只畫梯形，端點沒補圓 | 每段兩端加圓 |
| 轉巨蛋卡頓 | 每條片各自填色描邊 | 同色併成一個 `Path2D` |
| 提示換字後字型變了 | 子集沒收動態文字 | 建置時把 JS 內的文案一起收進子集 |
| 展場或長圖交界露出底色 | 山與河床邊界沒重疊 | 後層往下多畫，讓前層蓋住 |
| 目錄縮圖書名歪斜 | `<i>` 的斜體傳進 SVG | 見「目錄」已知瑕疵 |
| 看起來廉價、像套版 | 標題太小、每章同版型、圖沒有出血 | 對照 Layout 的欄位表重排 |

## Acceptance Checklist

全部要用實際瀏覽器檢查，不能只讀程式碼。桌機 1440×900，手機 375×812。

### 內容與畫面

- [ ] 五章齊全，事實表的每個數字與日期都出現在頁面文字裡。
- [ ] 頁面 CSS 與 SVG 只有四個色碼：#063D28、#FFCB1F、#FF6DB4、#FFFFFF（`#fff` 視為相同）。搜尋 `gradient` 結果為 0。
- [ ] 展場三條 path 的 `Z` 合計為 2,360；座位陣列長度為 15,500。
- [ ] 每棟建築除書封外至少兩張不同鏡位的圖。
- [ ] SVG 輸出不含 `NaN`、`undefined`、`Infinity`。
- [ ] 1440px 時，五章標題最寬的一行占視窗寬 85% 以上（美樂地含直排「計畫」，會展中心兩行合看左右邊界）。
- [ ] 沒有固定的是非二選一按鈕，沒有外部圖片。
- [ ] 目錄縮圖的書名是正體，不歪斜。

### 對比與版面

- [ ] 綠白 12.31、綠黃 8.10、綠粉 4.75，誤差 ±.05。所有承載資訊的文字 ≥4.5:1。
- [ ] 在 320、375、600、760、761、1024、1920px 寬，`scrollWidth − innerWidth ≤ 0`，標題、內文、數字都沒有被切掉。

### 手勢

- [ ] 書拖 300px 位移超過 250px，而且不會開章；直接點一下會開到 `#ch1` 到 `#ch5`。
- [ ] 用力往外丟四次，書仍有一部分在首頁內。
- [ ] 書衣拖 -500px，數值下降超過 25；End 為 100，Home 為 0，再按左鍵仍為 0。
- [ ] 立體書捲到定位後自動到 100；拉籤 -240px 時介於 10 與 90；拉到底為 0。
- [ ] 立體書場景拖 330px，角度大於 10 度，且不超過 ±38 度。
- [ ] 摺頁在 0、5.5、5.6、9.6 公里分別顯示 `0.0`、已通車、目標 2029、`9.6`。
- [ ] 巨蛋來回轉動後到 100，提示換字且仍是手寫字型。
- [ ] 貼紙拖 260px 的誤差小於 6px；拿起已移動過的貼紙，中心離指標小於 6px；拖出 3000px 時中心仍在板內。
- [ ] 只用 Tab 可到達書衣、立體書、紙籤、摺頁、巨蛋、貼紙。
- [ ] 觸控：在書衣上橫滑會移動書衣，直滑仍會捲頁。

### 動態與穩定

- [ ] 首頁的書在載入後約 1.6 秒內全部定位。
- [ ] 減少動態時：立體書初始為 100、沒有執行中的動畫、巨蛋放手後數值不再變。
- [ ] 沒有 console 錯誤，載入時網路請求為 0。
- [ ] 一般有 GPU 的電腦轉動巨蛋時每幀低於 34ms（**延伸目標**；參考實作只在無 GPU 環境測過，約 80ms）。
- [ ] 首頁與每章的桌機、手機截圖都看過，至少兩輪「截圖 → 缺陷 → 修正」。

### 尚未驗證

參考實作沒有在實體手機、Safari 或 Firefox 測過，沒有與原站畫面並排比較，建築外形也沒有核對照片。重做時請補上，或在交付時照實說明。
