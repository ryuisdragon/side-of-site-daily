---
version: alpha
name: 夾一口 Banh Mi World
description: 滿版粗圓大字被橫切成麵包蓋與麵包底，捲動時張開，露出夾在中間的主題插畫；按住大字就合起來。橘、奶油、焦糖棕整塊切換，平塗加棕色描線。
colors:
  primary: "#EA521F"
  cream: "#F8F1E9"
  brown: "#603811"
  tan: "#EFD9BE"
  ink: "#2A1303"
  brown-deep: "#4F2C0B"
  seed: "#F0713F"
  art:
    face-white: "#FFFCF6"
    shade: "#D9B88F"
    line-soft: "#B98F5F"
    line-faint: "#D8BE9C"
    line-on-brown: "#8A5A2B"
    dot-empty: "#D0AC7F"
    orange-side: "#A63A12"
    orange-light: "#F27A4E"
    pit: "#3A2008"
    tunnel: "#43250A"
    road-unbuilt: "#7A4A1C"
typography:
  note:
    fontFamily: '"Chiron GoRound TC", "Noto Sans TC", sans-serif'
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.6
  logo:
    fontFamily: '"Chiron GoRound TC", "Noto Sans TC", sans-serif'
    fontSize: 21px
    fontWeight: 900
    lineHeight: 1.75
  sm:
    bun-three:
      fontFamily: '"Chiron GoRound TC", "Noto Sans TC", sans-serif'
      fontSize: 118.1px
      fontWeight: 900
      lineHeight: 1
    bun-two:
      fontFamily: '"Chiron GoRound TC", "Noto Sans TC", sans-serif'
      fontSize: 161.3px
      fontWeight: 900
      lineHeight: 1
      letterSpacing: 0.06em
    headline:
      fontFamily: '"Chiron GoRound TC", "Noto Sans TC", sans-serif'
      fontSize: 34px
      fontWeight: 900
      lineHeight: 1.12
      letterSpacing: -0.01em
    slip-title:
      fontFamily: '"LXGW Marker Gothic", "Chiron GoRound TC", cursive'
      fontSize: 30px
      fontWeight: 400
      lineHeight: 1.15
    slip-body:
      fontFamily: '"Chiron GoRound TC", "Noto Sans TC", sans-serif'
      fontSize: 15px
      fontWeight: 500
      lineHeight: 1.65
    body:
      fontFamily: '"Chiron GoRound TC", "Noto Sans TC", sans-serif'
      fontSize: 16px
      fontWeight: 500
      lineHeight: 1.75
    hint:
      fontFamily: '"LXGW Marker Gothic", "Chiron GoRound TC", cursive'
      fontSize: 20px
      fontWeight: 400
      lineHeight: 1.2
    fact-number:
      fontFamily: '"Caprasimo", "Chiron GoRound TC", serif'
      fontSize: 54px
      fontWeight: 400
      lineHeight: 0.95
    count-number:
      fontFamily: '"Caprasimo", "Chiron GoRound TC", serif'
      fontSize: 76px
      fontWeight: 400
      lineHeight: 0.95
  xl:
    bun-three:
      fontFamily: '"Chiron GoRound TC", "Noto Sans TC", sans-serif'
      fontSize: 446.4px
      fontWeight: 900
      lineHeight: 1
    bun-two:
      fontFamily: '"Chiron GoRound TC", "Noto Sans TC", sans-serif'
      fontSize: 477px
      fontWeight: 900
      lineHeight: 1
      letterSpacing: 0.42em
    headline:
      fontFamily: '"Chiron GoRound TC", "Noto Sans TC", sans-serif'
      fontSize: 64.8px
      fontWeight: 900
      lineHeight: 1.12
      letterSpacing: -0.01em
    slip-title:
      fontFamily: '"LXGW Marker Gothic", "Chiron GoRound TC", cursive'
      fontSize: 53.3px
      fontWeight: 400
      lineHeight: 1.15
    slip-body:
      fontFamily: '"Chiron GoRound TC", "Noto Sans TC", sans-serif'
      fontSize: 16.6px
      fontWeight: 500
      lineHeight: 1.65
    body:
      fontFamily: '"Chiron GoRound TC", "Noto Sans TC", sans-serif'
      fontSize: 17.6px
      fontWeight: 500
      lineHeight: 1.75
    hint:
      fontFamily: '"LXGW Marker Gothic", "Chiron GoRound TC", cursive'
      fontSize: 25.9px
      fontWeight: 400
      lineHeight: 1.2
    fact-number:
      fontFamily: '"Caprasimo", "Chiron GoRound TC", serif'
      fontSize: 106.6px
      fontWeight: 400
      lineHeight: 0.95
    count-number:
      fontFamily: '"Caprasimo", "Chiron GoRound TC", serif'
      fontSize: 180px
      fontWeight: 400
      lineHeight: 0.95
    ticker:
      fontFamily: '"Chiron GoRound TC", "Noto Sans TC", sans-serif'
      fontSize: 28.8px
      fontWeight: 900
      lineHeight: 1.4
    stamp-title:
      fontFamily: '"Chiron GoRound TC", "Noto Sans TC", sans-serif'
      fontSize: 34.6px
      fontWeight: 900
      lineHeight: 1.2
rounded:
  none: 0px
  underline: 3px
  focus: 6px
  toy-focus: 8px
  slider-focus: 30px
  full: 9999px
spacing:
  outline-heavy: 6px
  focus-width: 4px
  focus-offset: 4px
  ring-gap: 10px
  scallop-depth: 13px
  scallop-pitch: 30px
  stamp-pitch: 24px
  stamp-hole: 9px
  ticker-padding: 13px
  grid-gutter: 24px
  panel-padding: 24px
  stamp-padding: 30px
  sm:
    page-pad: 20px
    bar: 46px
    slip-padding: 14px
    section-pad: 73px
  xl:
    page-pad: 72px
    bar: 52px
    slip-padding: 18px
    slip-two-width: 348px
    section-pad: 81px
motion:
  hero-open:
    duration: 1500ms
    delay: 300ms
    timingFunction: cubic-bezier(0.65, 0, 0.35, 1)
  filling-pop:
    duration: 1000ms
    delay: 1200ms
    timingFunction: linear(0, 0.009, 0.035 6%, 0.141 12%, 0.318 18%, 0.563 24%, 0.879 30%, 1 32.5%, 0.861 38%, 0.774 45%, 0.75 50%, 0.772 55%, 0.85 61%, 1 69%, 0.95 74%, 0.937 78%, 0.951 82%, 1 89%, 0.986 94%, 1)
  toy-poke:
    duration: 700ms
    delay: 0ms
    timingFunction: linear(0, 0.009, 0.035 6%, 0.141 12%, 0.318 18%, 0.563 24%, 0.879 30%, 1 32.5%, 0.861 38%, 0.774 45%, 0.75 50%, 0.772 55%, 0.85 61%, 1 69%, 0.95 74%, 0.937 78%, 0.951 82%, 1 89%, 0.986 94%, 1)
  ticker-loop:
    duration: 40000ms
    delay: 0ms
    timingFunction: linear
  nav-underline:
    duration: 300ms
    delay: 0ms
    timingFunction: ease
components:
  awning:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.ink}"
    height: "{spacing.xl.bar}"
    padding: "{spacing.xl.page-pad}"
  awning-logo:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.brown}"
    typography: "{typography.logo}"
  bun-on-orange:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.cream}"
    typography: "{typography.xl.bun-two}"
  bun-on-cream:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.bun-three}"
  bun-on-tan:
    backgroundColor: "{colors.tan}"
    textColor: "{colors.brown}"
    typography: "{typography.xl.bun-two}"
  bun-on-dark:
    backgroundColor: "{colors.brown-deep}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.bun-two}"
  bun-ending:
    backgroundColor: "{colors.brown}"
    textColor: "{colors.tan}"
    typography: "{typography.xl.bun-three}"
  slip:
    backgroundColor: "{colors.brown}"
    textColor: "{colors.cream}"
    typography: "{typography.xl.slip-title}"
    rounded: "{rounded.none}"
    padding: "{spacing.xl.slip-padding}"
  slip-two-character:
    width: "{spacing.xl.slip-two-width}"
  slip-on-tan:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.ink}"
    typography: "{typography.xl.slip-body}"
  slip-on-dark:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.ink}"
    typography: "{typography.xl.slip-body}"
  ticker:
    backgroundColor: "{colors.brown}"
    textColor: "{colors.cream}"
    typography: "{typography.xl.ticker}"
    padding: "{spacing.ticker-padding}"
  ticker-aside:
    backgroundColor: "{colors.brown}"
    textColor: "{colors.tan}"
  section-headline:
    textColor: "{colors.ink}"
    typography: "{typography.xl.headline}"
  body-copy:
    textColor: "{colors.ink}"
    typography: "{typography.xl.body}"
  footnote:
    typography: "{typography.note}"
  fact-number:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.fact-number}"
  count-number:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.cream}"
    typography: "{typography.xl.count-number}"
  hint:
    typography: "{typography.xl.hint}"
  stamp:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.ink}"
    typography: "{typography.xl.stamp-title}"
    padding: "{spacing.stamp-padding}"
  seed-ground:
    backgroundColor: "{colors.seed}"
    textColor: "{colors.ink}"
  panel-solid:
    backgroundColor: "{colors.brown}"
    textColor: "{colors.cream}"
    rounded: "{rounded.none}"
    padding: "{spacing.panel-padding}"
  round-window:
    backgroundColor: "{colors.art.face-white}"
    rounded: "{rounded.full}"
  model-shade-face:
    backgroundColor: "{colors.art.shade}"
  bowl-pit:
    backgroundColor: "{colors.art.pit}"
---

# 夾一口 Banh Mi World

## Overview

像把一座城市做成越式麵包。每一章的名稱是一條滿版的粗圓大字，被一刀斜斜橫切成上下兩半；往下捲，麵包蓋和麵包底張開，夾在裡面的主題插畫彈出來。按住大字，麵包會被捏合，放手彈回去。

**大膽只花在「切開的大字」和「夾在中間的料」。** 其他排版保持安靜：靠左、實色、沒有卡片牆。

適合 3 到 7 個具體主題（建築、食物、物件、地點），每個主題有一個 2 到 3 字的短名、一句比喻、一組真數字。不適合抽象概念、長文、需要快速掃讀的清單。

### 怎麼讀這份文件

每條規則都標了來源，重做時請照這個優先序：

| 標記 | 意思 |
|---|---|
| 【實作】 | 直接取自核定的 `index.html`，數值照抄 |
| 【推定】 | HTML 沒有，由畫面規則延伸或由輸出座標反推；可以調整 |
| 【缺口】 | 現有 HTML 的不足；重做時要補上，不要照抄 |

沒有標記的表格與程式碼都是【實作】。範例內容（台中五個新地標）只是示範題材，換主題時換掉文字與插畫，保留切字、配色、動態和版面規則。

### 來源

- **參考實作：** 同資料夾的 `index.html`。`spec.md` 是寫程式前的規格，與 HTML 不一致時以 HTML 為準（差異見「與 spec.md 的出入」）。
- **風格參考：** Banh Mi World（https://banhmiworld.ca/）。只取方法：整塊換色、粗胖字與手寫字互壓、刀模邊、郵票齒邊。沒有使用對方的圖檔、字型檔或構圖。
- **限制：** 來源網站只讀過原始碼，沒看過實際畫面。本文件的數值取自 HTML 原始碼，不是量螢幕截圖。

### 最短重做路徑

1. 建立顏色、字型、間距變數（Colors、Typography、Layout）。
2. 先做一個 `.bun`，確認切口、內裡厚度、開合都對（Shapes 的「切字配方」）。**這一步不對，後面都不用做。**
3. 接上捲動與按住（Motion）。
4. 畫每章的「料」，再畫一張不同角度的細看圖（Components 的「插畫配方」）。
5. 每章配一個不同的動手互動。
6. 跑文末的驗收清單。

## Colors

三個主色整塊切換，膚色是奶油的陰影，墨棕負責可讀性。整個畫面沒有純黑、純白、灰色或冷色。

| Token | 角色 | 何時用 | 何時不用 |
|---|---|---|---|
| `primary` #EA521F | 烤橘 | 橘色章底、奶油底上的大字與大數字、插畫重點 | 不當奶油底上的內文色 |
| `cream` #F8F1E9 | 奶油 | 奶油章底、橘／棕底上的大字、頂欄、刀模邊 | 不在橘底上當小字 |
| `brown` #603811 | 焦糖棕 | 所有插畫描線、紙條底、跑馬燈、收尾底 | 不與橘互為文字和底色 |
| `tan` #EFD9BE | 膚色 | 奶油的陰影面、第三章章底、深底上的次要字 | 不當橘底上的文字 |
| `ink` #2A1303 | 墨棕 | 所有內文、橘底上的小字、焦點框、最深的洞 | 不當大面積章底 |
| `brown-deep` #4F2C0B | 深棕 | 深色章底。比 `brown` 深，橘色大字才過 3:1 | 不當描線 |
| `seed` #F0713F | 芝麻 | 只用在橘底的芝麻紋 | 不當文字或重點色 |

`primary` 是烤橘，因為它是這個風格的識別色。內文前景色是 `ink`。

### 插畫專用色（`colors.art.*`）

這些只出現在插畫裡，不得用於介面。

| Token | 值 | 用在 |
|---|---|---|
| `face-white` | #FFFCF6 | 受光的正面與屋頂 |
| `shade` | #D9B88F | 底面、遠山、未完成路面、地面透視線 |
| `line-soft` | #B98F5F | 側面網線、肋條、步道中線 |
| `line-faint` | #D8BE9C | 正面網線 |
| `line-on-brown` | #8A5A2B | 棕底上的格線、樹冠亮點 |
| `dot-empty` | #D0AC7F | 還沒開張的點位、編織的中線 |
| `orange-side` | #A63A12 | 橘色方塊的側面 |
| `orange-light` | #F27A4E | 座位分區的交錯亮橘 |
| `pit` | #3A2008 | 碗狀內部 |
| `tunnel` | #43250A | 隧道交錯環 |
| `road-unbuilt` | #7A4A1C | 隧道內路面 |

### 章節換色表

相鄰兩章的底色必須不同。每章一次設定四個值：

| 區塊 | 章底 | 大字 `--face` | 內裡 `--crumb` | 紙條底／字 | 紋理 |
|---|---|---|---|---|---|
| 首屏 | `primary` | `cream` | `brown` | `brown`／`cream` | 芝麻 |
| 跑馬燈 | `brown` | `cream`，插話用 `tan` | — | — | — |
| 第 1 章 | `cream` | `primary` | `brown` | `brown`／`cream` | — |
| 第 2 章 | `primary` | `cream` | `brown` | `brown`／`cream` | 芝麻 |
| 第 3 章 | `tan` | `brown` | `primary` | `primary`／`ink` | — |
| 第 4 章 | `brown-deep` | `primary` | `ink` | `cream`／`ink` | — |
| 第 5 章 | `cream` | `primary` | `brown` | `brown`／`cream` | — |
| 第 5 章細看 | `primary` | — | — | — | 芝麻 |
| 收尾 | `brown` | `tan` | `ink` | 不放紙條 | — |

【推定】章數不同時，按 `cream → primary → tan → brown-deep` 循環，並檢查首尾不撞色。

### 對比實測

WCAG 2.x 相對亮度計算。門檻：一般文字 4.5:1；大字（24px 以上，或 18.66px 以上粗體）3:1。

| 前景／底 | 比值 | 可用範圍 |
|---|---|---|
| `ink`／`cream` | 15.72 | 全部 |
| `ink`／`tan` | 12.86 | 全部 |
| `cream`／`brown-deep` | 11.05 | 全部 |
| `cream`／`brown`（雙向） | 9.05 | 全部 |
| `tan`／`brown-deep` | 9.04 | 全部 |
| `tan`／`brown`（雙向） | 7.41 | 全部 |
| `ink`／`seed` | 5.98 | 全部 |
| `ink`／`primary` | 4.80 | 全部，餘裕很小，不可再加深橘色 |

**低於 4.5:1，用途受限：**

| 組合 | 比值 | 限制 |
|---|---|---|
| `primary`／`brown-deep` | 3.37 | 只給滿版切字 |
| `primary`／`cream`（雙向） | 3.28 | 只給切字、`fact-number`、`count-number`、巨型數字 |
| `primary`／`brown` | 2.76 | 禁止當文字；只能是連結底線、插畫色塊 |
| `primary`／`tan` | 2.68 | 禁止當文字；只能是切字內裡、插畫色塊 |
| `cream`／`seed` | 2.63 | 奶油大字會局部壓到芝麻。字高要遠大於芝麻（現況最小 76px），小字禁止 |

注意：來源網站的橘 #F15A28 配奶油只有 3.01:1，所以本作調深成 #EA521F。不要改回去。

## Typography

三種字各有工作。粗圓黑體是麵包，麥克筆手寫是老闆的招牌字，Caprasimo 只寫數字。

| 角色 | 字型 | 字重 |
|---|---|---|
| 切字、標題、內文 | Chiron GoRound TC | 900／500 |
| 紙條標題、提示、跑馬燈插話 | LXGW Marker Gothic | 400 |
| 數字 | Caprasimo | 400 |

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Caprasimo&family=Chiron+GoRound+TC:wght@500;900&family=LXGW+Marker+Gothic&display=swap">
```

- 【實作】HTML 把三個字型做成 WOFF2 子集內嵌，內部名稱是 `GoRound`、`Marker`、`Caprasimo`。**子集只含原頁用到的字，換文案一定要重新子集化，不能直接搬 base64。**
- 【推定】上面的 Google Fonts 連結是替代載入法，本次沒有連線驗證。載入後執行 `document.fonts.check('900 40px "Chiron GoRound TC"', '夾')`，並目視確認筆畫末端是圓的。
- 【推定】找不到粗圓體時，寧可換別的 900 字重圓體，也不要用一般黑體。尖角會讓「麵包」完全不成立。

### 字級算式

Token 的 `sm` 是 375×812、`xl` 是 1440×900 的換算值。實作一律用算式。

| Token | 桌機算式 | 760px 以下 | 用途 |
|---|---|---|---|
| `bun-three` | `min(31vw, 64vh)`，字距 0 | `31.5vw`，縱向拉長 2.15 倍 | 三字切字 |
| `bun-two` | `min(40vw, 53vh)`，字距 `.42em` | `43vw`，縱向拉長 1.55 倍，字距 `.06em` | 兩字切字 |
| `headline` | `clamp(34px, 4.5vw, 72px)`／1.12 | 同左 | 細看段標題 |
| `slip-title` | `clamp(30px, 3.7vw, 58px)`／1.15；兩字章固定 36px | `clamp` 下限 30px | 紙條手寫 |
| `slip-body` | `clamp(15px, 1.15vw, 18px)`／1.65 | 同左 | 紙條內文，最寬 25em |
| `body` | `clamp(16px, 1.22vw, 19px)`／1.75 | 同左 | 內文，最寬 32em |
| `hint` | `clamp(20px, 1.8vw, 28px)`／1.2 | 同左 | 互動提示 |
| `fact-number` | `clamp(54px, 7.4vw, 124px)`／.95 | 同左 | 事實數字 |
| `count-number` | `clamp(76px, 12.5vw, 210px)`／.95 | 同左 | 會跳動的計數 |
| `stamp-title` | `clamp(26px, 2.4vw, 38px)`／1.2 | 23px | 郵票標題 |
| `ticker` | `clamp(20px, 2vw, 30px)`／1.4 | 同左 | 跑馬燈 |
| `logo` | 21px | 16px | 頂欄名稱，導覽字用 `body` 大小、手機 14px |
| `note` | 14px／1.6 | 同左 | 註腳 |
| 里程數字 | `clamp(34px, 4.6vw, 76px)` | 同左 | 里程牌 |
| 雙欄面板標題 | `clamp(24px, 2.6vw, 42px)`／1.25 | 同左 | 館別面板 |
| 路段標題 | `clamp(22px, 2.4vw, 38px)`／1.25 | 19px | 路線圖下方 |
| 收尾手寫 | `clamp(32px, 4vw, 64px)` | 同左 | 收尾句 |

- 標題 `word-break: keep-all; overflow-wrap: anywhere; text-wrap: balance`，避免中文詞被拆開。
- 切字永遠單行（`white-space: nowrap`）。字距會在最後一個字後面多出空白，用同值的負 `margin-right` 抵掉，才會真的置中。
- 手機用 `scaleY` 拉長字，是為了讓窄螢幕仍有足夠高度可切。只准拉高，不准壓扁。

## Layout

### 頁面順序

首屏 → 跑馬燈 → 5 個章節 → 收尾。每章固定兩段：

1. **舞台**：釘住的滿版切字、中間的料、一張紙條。
2. **細看**（`.more`）：每章構圖都不同，至少含一張換了角度的圖和一個動手互動。

### 共用尺寸

| 項目 | 桌機 | 760px 以下 |
|---|---|---|
| 頁邊 `--pad` | `clamp(20px, 5vw, 84px)` | 20px |
| 頂欄高 | 52px，另有 13px 扇形邊 | 46px |
| 章節舞台高 | 190vh，釘住 100svh | 165vh |
| 首屏舞台高 | 150vh | 150vh |
| 收尾切字高 | 92vh | 640px |
| 細看段內距 | 上下 `clamp(56px, 9vh, 110px)`、左右 `--pad` | 同左 |
| 張開量 `--gap` | 三字 42vh、兩字 39vh、收尾 22vh | 24vh |
| 料的寬度 `--aw` | `min(100vw, 166vh)`，收尾 `min(100vw, 1500px)` | 178vw，收尾 150vw |

三字切字在 1440×900 約佔畫面寬 93%，兩字含中間空隙約 80%。這個比例是「滿版」的底線，切字小於畫面寬 75% 就會變成普通標題。

### 舞台內的位置

- 切字與料都以 `left: 50%; top: calc(50% + 22px)` 為中心，22px 用來補償頂欄。手機改 `top: 42%`，下方留給紙條。
- 紙條左邊貼 `--pad`，底部 `clamp(18px, 3.4vh, 34px)`。
- 兩字章在 761px 以上，紙條改放兩字中間的空隙：`left: 50%; width: 348px; margin-left: -180px`。
- 手機紙條左右都貼 `--pad`。

### 每種細看段

| 章 | 桌機格線 | 對齊與留白 | 手機 |
|---|---|---|---|
| 1 轉盤 | `4.2fr / 7.8fr`，欄距 3vw，垂直置中，上內距 4vh | 轉盤往右吃掉 .6 倍頁邊 | 單欄，圖左右各外擴 .7 倍頁邊 |
| 1 底層 | 滿版，高 `clamp(480px, 82vh, 820px)`，上緣 6px 棕線 | 左下圓窗、右下郵票，郵票底 7% | 高 760px，圖寬 230vw，郵票鋪滿底部、左右 20px，圓窗移到上方 28px |
| 2 展場 | 12 欄，欄距 24px；文字 1–7 欄、圓窗 9–12 欄 | 畫布滿版，往上疊 -6vh；計數壓在左下 | 文字滿欄，圓窗 2–11 欄，畫布高 520px |
| 2 面板 | `7fr / 5fr`，內距 24px 28px，框 6px | 左實心棕、右虛線框，代表已完成與未完成 | 單欄，虛線框去掉上邊 |
| 3 開車 | 標題列 `7fr / 5fr`，欄距 4vw，底部對齊 | 路線圖往上疊 -2.5vw，壓住擋風玻璃下緣 | 擋風玻璃滿版，高 400px |
| 3 路段說明 | `57.3fr / 42.7fr` | 比例等於 5.5 ÷ 9.6，版面本身就是資料 | 維持兩欄 |
| 4 掀蓋 | `4fr / 8fr`，欄距 2vw，垂直置中 | 圖往右吃掉 .5 倍頁邊 | 單欄，圖外擴 .8 倍頁邊 |
| 4 編織帶 | 滿版，高 `clamp(200px, 30vh, 280px)`，上下 6px 墨線 | 橘色紙條垂直置中，斜 -2° | 紙條最寬 82vw |
| 5 數字 | 滿欄 SVG，1300×1000 | 253 靠左、707 靠右、108 靠左，形成 S 形 | 左右外擴 .5 倍頁邊，標籤 42 改 64 單位 |
| 5 俯視 | `5fr / 7fr`，欄距 4vw，上距 6vh | 圓圖最寬 480px | 單欄 |
| 收尾 | `1fr / auto`，底部對齊 | 左手寫句與註腳，右連結 | 單欄 |

- 文字一律靠左。內文從不置中。
- 斷點只有一個：760px。【推定】761–1023px 沿用桌機版，實作前要檢查兩字章紙條是否蓋住字。
- 根元素與 `body` 都用 `overflow-x: clip`。不要用 `hidden`，會讓 sticky 失效。

## Elevation & Depth

平塗，沒有陰影、漸層或模糊。深度靠四件事：

1. **疊放。** 由下往上：章底 → 麵包底內裡 → 麵包底字面 → 麵包蓋內裡 → 麵包蓋字面 → 料 → 紙條（z 3）→ 頂欄（z 50）。**料畫在兩片麵包前面**，所以會蓋住部分字。
2. **刀模邊。** 料的剪影外面先描一圈與「章底同色」的粗邊（1400 寬圖面用 30–36 單位），像貼紙裁切後的縫，把料和同色大字分開。第 1 章用 `cream` 30、第 2 章用 `primary` 34、第 4 章用 `brown-deep` 36。
3. **明暗面。** 受光面 `face-white`、側面 `tan`、底面 `shade`。只有三階，不混色。
4. **內裡。** 切字的內裡錯位露出，像麵包剖面的厚度。

唯一用到 `box-shadow` 的是零模糊的實色外圈（圓窗 10px、里程牌 5px，都是 `cream`），那是刀模邊，不是陰影。

## Shapes

### 切字配方（這個風格的核心）

每個切字由四層同樣的字組成：上下兩半，各有內裡和字面。

```html
<div class="bun two" data-bun="ch" role="button" tabindex="0" aria-label="按住，把「會展」夾起來">
  <span class="w" aria-hidden="true">
    <span class="half base"><span class="wi crumb">會展</span><span class="wi face">會展</span></span>
    <span class="half lid"><span class="wi crumb">會展</span><span class="wi face">會展</span></span>
  </span>
  <div class="fill"><svg viewBox="0 0 1400 480" aria-hidden="true"><!-- 料 --></svg></div>
</div>
<div class="tag">
  <h2><span class="vh">台中國際會展中心</span><span class="hand" aria-hidden="true">樹門下，開飯了</span></h2>
  <p>一到兩句說明。</p>
</div>
```

```css
.stage{height:190vh;position:relative}
.pin{position:sticky;top:0;height:100vh;height:100svh;overflow:clip}
/* --o 張開量 0..1；--f 料的進場量 0..1.06。預設 1：沒有 JS 也是切開的 */
.bun{--o:1;--f:1;--fs:min(31vw,64vh);--sy:1;--h:calc(var(--fs)*var(--sy));--gap:42vh;--cut:50%;--aw:min(100vw,166vh);
  position:absolute;inset:0;width:100%;touch-action:pan-y;user-select:none;-webkit-user-select:none;-webkit-touch-callout:none;outline-offset:-10px}
.two{--fs:min(40vw,53vh);--ls:.42em;--gap:39vh}
.w{display:grid;position:absolute;left:50%;top:calc(50% + 22px);width:max-content;height:var(--h);margin-top:calc(var(--h)*-.5);transform:translateX(-50%)}
.wi{display:block;font:900 var(--fs)/1 var(--big);transform:scaleY(var(--sy));transform-origin:0 0;white-space:nowrap;letter-spacing:var(--ls,0);margin-right:calc(var(--ls,0)*-1)}
.half{grid-area:1/1;position:relative;height:var(--h);will-change:transform}
.lid{clip-path:polygon(-20% -30%,120% -30%,120% calc(var(--cut) - 3.8%),-20% calc(var(--cut) + 4.2%));
  transform:translateY(calc(var(--gap)*-.5*var(--o))) rotate(calc(-2.4deg*var(--o)))}
.base{clip-path:polygon(-20% calc(var(--cut) + 4%),120% calc(var(--cut) - 4%),120% 130%,-20% 130%);
  transform:translateY(calc(var(--gap)*.5*var(--o))) rotate(calc(.8deg*var(--o)))}
.crumb{position:absolute;inset:0;color:var(--crumb);clip-path:inherit}
.base .crumb{transform:translateY(calc(-.055*var(--fs)*var(--o))) scaleY(var(--sy))}
.lid .crumb{transform:translateY(calc(.045*var(--fs)*var(--o))) scaleY(var(--sy))}
.w .face{color:var(--face);position:relative}
.fill{position:absolute;left:50%;top:calc(50% + 22px);width:var(--aw);margin-left:calc(var(--aw)*-.5);
  transform:translateY(-52%) scale(calc(.9 + .1*var(--f)),calc(.2 + .8*var(--f)));opacity:calc(var(--f)*5);will-change:transform}
.fill svg{width:100%;height:auto;overflow:visible}
.vh{position:absolute;width:1px;height:1px;overflow:hidden;clip-path:inset(50%);white-space:nowrap}
.hand{display:block;font:400 clamp(30px,3.7vw,58px)/1.15 var(--hand)}
.tag{position:absolute;z-index:3;left:var(--pad);bottom:clamp(18px,3.4vh,34px);pointer-events:none;
  background:var(--slip,var(--br));color:var(--st,var(--cr));padding:14px 26px 18px 22px;transform:rotate(-1.6deg);transform-origin:0 100%}
.tag p{margin-top:6px;max-width:25em;font-size:clamp(15px,1.15vw,18px);line-height:1.65;text-wrap:balance}
@media (min-width:761px){.two+.tag{left:50%;width:348px;margin-left:-180px}.two+.tag .hand{font-size:36px}}
@media (max-width:760px){
  .stage{height:165vh}
  .bun{--fs:31.5vw;--sy:2.15;--gap:24vh;--aw:178vw}
  .two{--fs:43vw;--sy:1.55;--ls:.06em;--gap:24vh}
  .w,.fill{top:42%}
  .tag{right:var(--pad);padding:12px 18px 14px 16px}
}
```

每個數字的理由：

- **刀口是斜的。** 裁切框寬 140%（-20% 到 120%），左低右高，總落差 8%；在字的實際寬度內約是字高的 5.7%。完全水平會像印刷錯位，不像切開。
- **蓋子多留 .2%。** 蓋的切口比底低 .2%，合起來時不會露出髮絲縫。
- **切口位置 `--cut` 要逐字微調。** 避開橫畫密集處，讓上下兩半都還認得出是什麼字。現況：「台中」47.5%、「綠美圖」48.2%、「東豐」46.5%，其餘 50%。
- **蓋子轉 -2.4°，底轉 .8°。** 不對稱才像被手掀開。
- **內裡朝開口錯位。** 底的內裡往上 .055 字高，蓋的內裡往下 .045 字高，合起來時錯位歸零。
- **裁切框要由格線撐開寬度。** 若兩半都用絕對定位，容器寬度會是 0，字整個消失。

### 其他形狀

| 形狀 | 規則 |
|---|---|
| 扇形遮雨棚 | 頂欄下緣，圓徑約 25px、間距 30px、垂 13px：`radial-gradient(circle at 50% 0, cream 12.5px, transparent 13px) 50% 0/30px 13px repeat-x`，`top: calc(100% - 1px)` 避免接縫 |
| 郵票齒邊 | 兩層遮罩：中間實心矩形四周內縮 10px，加上半徑 9px、間距 24px 的圓點並用 `round` 排滿。兩層取聯集 |
| 紙條 | 直角實色矩形，斜 -1.6°，以左下角為軸 |
| 圓窗 | 正圓，6px 棕框，外加 10px 奶油圈 |
| 芝麻紋 | 120×120 圖塊，6 顆 `rx 4 ry 8` 橢圓，色 `seed`。位置／角度：(18,22) 30°、(74,14) -50°、(50,58) 75°、(102,62) 12°、(20,92) -24°、(78,102) 48° |
| 虛線 | 一律代表「還沒完成」，不當裝飾 |

郵票遮罩：

```css
.stamp{--m:linear-gradient(#000 0 0) 50%/calc(100% - 20px) calc(100% - 20px) no-repeat,radial-gradient(circle 9px,#000 96%,transparent) 0 0/24px 24px round;-webkit-mask:var(--m);mask:var(--m)}
```

紙條、郵票、面板都是直角。圓角只出現在焦點框、導覽底線和真正的圓形。所有 SVG 線條用圓頭圓角（`stroke-linecap: round; stroke-linejoin: round`），唯一例外是編織條，用平頭（`butt`）。

## Motion & Micro-interaction

動作只有兩種：麵包開合，以及使用者的手直接推動的東西。沒有通用的淡入上移，沒有進場動畫排隊。

### 開合曲線

`easeInOutCubic(t) = t < .5 ? 4t³ : 1 − (−2t + 2)³ / 2`，`p` 是舞台釘住行程的 0 到 1。

| 舞台 | 張開量 `o` |
|---|---|
| 章節 | `ease(clamp((p − .05) / .65))`，行程 5% 開始、70% 全開 |
| 首屏 | 載入 300ms 後用 1500ms 打開，再乘上 `1 − .75 × ease(clamp((p − .35) / .6))`，離開時合到剩 25% |
| 收尾、減少動態 | 固定 1 |

料的進場量 `f = clamp((o − .22) / .72, 0, 1.06)`：先開口、再出料。料從 `o = .22`（約行程 30%）開始長，`o = .94`（約行程 54%）到位，最後多撐 6%。橫向由 .9 放大，縱向由 .2 放大，像被壓扁的餡彈起來。

往回捲時完全倒著走。

### 開合程式

```js
const $$ = (s) => [...document.querySelectorAll(s)];
const calm = matchMedia('(prefers-reduced-motion: reduce)');
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const io3 = (t) => t < 0.5 ? 4 * t * t * t : 1 - (-2 * t + 2) ** 3 / 2;
// 單一畫格迴圈：工作回傳 true 代表還要下一格，沒工作就停
const jobs = new Set(); let raf = 0, last = 0;
const tick = (t) => { const dt = Math.min(0.033, (t - last) / 1000 || 0.016); last = t; raf = 0;
  for (const j of [...jobs]) if (!j(dt, t)) jobs.delete(j); if (jobs.size) raf = requestAnimationFrame(tick); };
const run = (j) => { jobs.add(j); if (!raf) { last = performance.now(); raf = requestAnimationFrame(tick); } };

const born = performance.now();
const buns = $$('.bun').map((el) => ({ el, stage: el.closest('.stage'), kind: el.dataset.bun, hold: 0, v: 0, down: false, o: -1 }));
function openness(b) {
  if (calm.matches || b.kind === 'end') return 1;
  const r = b.stage.getBoundingClientRect(), p = clamp(-r.top / Math.max(1, r.height - innerHeight));
  if (b.kind === 'hero') return io3(clamp((performance.now() - born - 300) / 1500)) * (1 - 0.75 * io3(clamp((p - 0.35) / 0.6)));
  return io3(clamp((p - 0.05) / 0.65));
}
function paintBun(b, dt = 0) {
  if (calm.matches) { b.hold = b.down ? 1 : 0; b.v = 0; }
  else { b.v += ((b.down ? 1 : 0) - b.hold) * 170 * dt - b.v * 16 * dt; b.hold += b.v * dt; }
  const o = openness(b) * (1 - 0.88 * b.hold);
  if (Math.abs(o - b.o) > 0.0004) { b.o = o;
    b.el.style.setProperty('--o', o.toFixed(4));
    b.el.style.setProperty('--f', clamp((o - 0.22) / 0.72, 0, 1.06).toFixed(4)); }
  return Math.abs(b.v) > 0.002 || Math.abs((b.down ? 1 : 0) - b.hold) > 0.002;
}
for (const b of buns) {
  b.job = (dt) => { const more = paintBun(b, dt); return more || (b.kind === 'hero' && performance.now() - born < 1900); };
  const set = (d) => { if (b.down !== d) { b.down = d; run(b.job); } };
  b.el.addEventListener('pointerdown', (e) => { if (!e.target.closest('.swing,.toy,a')) set(true); });
  for (const n of ['pointerup', 'pointercancel', 'pointerleave', 'blur']) b.el.addEventListener(n, () => set(false));
  b.el.addEventListener('keydown', (e) => { if (e.target === b.el && (e.key === ' ' || e.key === 'Enter')) { e.preventDefault(); set(true); } });
  b.el.addEventListener('keyup', () => set(false));
  b.el.addEventListener('contextmenu', (e) => e.preventDefault());
}
let queued = 0;
addEventListener('scroll', () => { if (!queued) { queued = 1; requestAnimationFrame(() => { queued = 0; buns.forEach((b) => paintBun(b)); }); } }, { passive: true });
addEventListener('resize', () => buns.forEach((b) => paintBun(b)));
calm.addEventListener('change', () => buns.forEach((b) => { b.o = -1; paintBun(b); }));
buns.forEach((b) => paintBun(b)); run(buns[0].job);
```

原頁另外略過離視窗 100px 以上的切字，省下重繪。

### 時間型動態

| Token | 什麼在動 | 做法 |
|---|---|---|
| `hero-open` | 首屏切開 | 由 JS 計算，token 內的貝茲曲線是 `easeInOutCubic` 的近似值 |
| `filling-pop` | 首屏五個小模型 | `translateY(40px) scale(.9)` 到原位，12% 時已不透明；每個錯開 110ms，延遲 `1200ms + i × 110ms` |
| `toy-poke` | 被戳的遊具 | `scale(1.14, .82)` 彈回原形，軸心在底部中央 |
| `ticker-loop` | 跑馬燈 | 內容重複兩份，位移到 -50%；離開視窗就暫停 |
| `nav-underline` | 導覽底線 | 5px 橘線由左長出，懸停或目前章節 |

彈跳曲線是 `filling-pop` 裡那串 `linear()`，兩個 token 共用，CSS 變數名 `--bounce`。

### 手勢

| 手勢 | 觸發 | 狀態變化 | 手感 | 觸控 | 鍵盤 | 減少動態 |
|---|---|---|---|---|---|---|
| 夾起來 | 按住切字 | 張開量乘 `1 − .88 × hold`，剩約 12% | 彈簧 剛性 170、阻尼 16，約 .5 秒停，過衝約 9% | 按住；`pan-y` 讓直向捲動優先，一捲就放開 | 按住空白鍵或 Enter | 立即合起、立即張開 |
| 轉盤 | 橫向拖曳模型 | 水平角，每 px .008 弧度 | 放手慣性每格乘 .94，速度上限 .12，低於 .0006 停 | 單指橫拖 | 左右鍵 ±.14 弧度（約 8°） | 可拖，無慣性 |
| 開攤 | 滑鼠掃過展場，或拖曳 | 已開數量 0 到 2,360，依欄長出 | 直接跟手，兩端留 2% 容錯 | 按下後橫拖 | 方向鍵 ±118（5%），Home／End | 相同 |
| 開車 | 拖路線圖 | 里程 0 到 9.6，每格 .1 | 直接跟手，方向盤擺 `sin(5k) × 9°` | 拖滑桿 | 原生滑桿按鍵 | 相同 |
| 掀蓋 | 拖提把上下 | 蓋子高度 0 到 1，初始 .62 | 彈簧 剛性 190、阻尼 15，過衝約 13% | 拖提把；提把設 `touch-action: none` | 方向鍵 ±.15，Home／End | 立即到位 |
| 推鞦韆 | 點或滑鼠掃過 | 角速度 ±2.3，掃過 ±1.38，上限 ±4.2 | 單擺：`v += (−14.7 sin a − .42 v) dt`，週期約 1.6 秒 | 點左右半邊決定方向 | 【缺口】無 | 【缺口】現況完全沒反應 |
| 戳遊具 | 點 | 壓扁再彈回 | `toy-poke` | 點 | 【缺口】無 | 【缺口】現況完全沒反應 |

捲動帶動的小動作：

- 第 3 章的三台車隨捲動平移，位移 `(p − .75) × [260, −200, 330]`，一台反向。
- 第 5 章的鞦韆在章節上緣超過 -45% 視窗高時自動推一次，左右交錯，全頁只發生一次。

彈簧停止時間與過衝比例由係數換算【推定】，係數本身是【實作】。

### 減少動態與無 JavaScript

`prefers-reduced-motion: reduce`：

- 舞台高度改 `auto`、釘住改 `position: relative`，切字直接是切開狀態。
- 關閉彈跳、跑馬燈、平滑捲動、慣性、車輛平移、鞦韆自動推。
- 按住、拖曳、滑桿、鍵盤都要可用。

無 JavaScript 時 `--o` 與 `--f` 預設 1，切字、靜態插畫與所有文字都看得到。

【缺口】要在重做時補上：

1. 減少動態下，點鞦韆改成直接切換到固定角度（例如 0° 與 12°），戳遊具改成瞬間換色或描粗邊。
2. 鞦韆與遊具目前沒有 `tabindex`、`role`、鍵盤事件，外層 SVG 還設了 `aria-hidden`。請在 SVG 外提供真正的 `<button type="button">`，標籤寫動作，例如「推鞦韆」。
3. 轉盤、擋風玻璃由 JS 產生，兩張畫布也由 JS 繪製，無 JS 時是空白。請先輸出一張預設狀態的靜態圖。

## Voice & Content Strategy

- **語氣：** 麵包攤老闆介紹新料，口語、短、有畫面。比喻負責好玩，數字負責可信，兩者分開寫。
- **切字：** 主題縮成 2 或 3 個字，用在地人真的會講的簡稱。完整名稱放進視覺隱藏的 `h2`。【推定】英文主題用 4 到 7 個字母的大寫短字。
- **紙條標題：** 6 到 10 字的食物比喻，要對得上主題的真實外形，不能只是可愛。
- **紙條內文：** 一到兩句，45 字以內，先說是什麼，再說一個具體特徵。
- **細看標題：** 一句完整的觀察，14 字以內，可用一個逗號切節奏。
- **提示：** 直接說手要怎麼動，8 字以內。
- **數字：** 阿拉伯數字加千分位，單位寫中文；日期寫「2026 年 3 月 23 日」。每個大數字都要有來源，也要能在圖上數得出來或量得出來。
- **狀態：** 未完成的事用烘焙語言，但旁邊一定附年份。
- **誠實註記：** 示意圖就寫明是示意，放在該圖附近。
- **連結：** 動詞短句，延續「吃」的語境。
- **載入與錯誤【推定】：** 「還在烤，等一下。」；失敗時說哪一塊沒出來，並給重新載入的連結。
- **不用：** 驚嘆號連發、「打造、賦能、震撼」這類宣傳詞、表情符號、中英夾雜小標。

實際用句：

| 位置 | 例句 |
|---|---|
| 首屏紙條 | 夾一口，慢慢嚼 |
| 紙條標題＋內文 | 「八塊嫩豆腐，疊一盤」——台中綠美圖由 SANAA 設計。八座白色量體高高低低錯開站，美術館和圖書館住在同一盤裡。 |
| 細看標題 | 東館像一片麵包，攤位是芝麻 |
| 提示 | 拖一拖，轉盤子／抓提把，上下拉 |
| 未完成 | 西館，2031 年：還在等出爐。 |
| 收尾＋連結 | 五樣料，都夾到了／再夾一口 |

## Components

### 介面元件

| 元件 | 做法 |
|---|---|
| 頂欄 `awning` | 固定在上，`cream` 底，左名稱、右章節錨點。目前章節加 `aria-current`，以視窗高 45% 的線判定 |
| 紙條 `slip` | 每個舞台一張。不可點、不擋手勢（`pointer-events: none`） |
| 跑馬燈 `ticker` | 棕底。粗體主題名與手寫插話交錯，裝飾用，設 `aria-hidden` |
| 事實 `fact-number` | 大數字在上，粗體單位在下，間距 .75em。一組最多兩個並排 |
| 計數 `count-number` | 壓在畫布左下，隨互動更新，數字與手勢同步 |
| 提示 `hint` | 手寫，斜 -4° 到 -5°，貼在可動物件旁邊。每個互動一個 |
| 郵票 `stamp` | 橘底墨字，內距 30px 34px，最寬 23em。全頁最多一到兩張 |
| 圓窗 `round-window` | 顯示材質放大或仰視，不當一般圖片框 |
| 焦點框 | 4px `ink`，外距 4px；深色章改 `cream`；切字的框內縮 10px；路線滑桿外距 8px |

拖曳元件用 `role="slider"` 並更新 `aria-valuenow` 與 `aria-valuetext`；能用原生 `<input type="range">` 就用原生，透明疊在圖上。

### 插畫共通規則

1. **先畫剪影。** 遮掉所有細節後，單看輪廓要認得出主題。
2. **固定圖面。** 舞台用 1400×480，地面線在 y 440–456，主體高度佔 75% 以上。需要滿版延伸的地景左右各多畫 700 單位，SVG 設 `overflow: visible`。
3. **線寬。** 舞台輪廓 4–5、次要線 2.5–3、網線 1.3，棕色。放大場景輪廓 5–6。同一張圖最多三種線寬。
4. **管狀物畫兩次。** 先粗的棕線，再細 7–10 單位的亮色線，就有描邊。樹枝、滑梯、步道、欄杆都這樣畫。
5. **橘色佔比。** 插畫中約一到兩成是橘，用在窗、屋頂、遊具，其餘是奶油與膚色。【推定】
6. **料要有食物感。** 每張圖藏一個食物雙關：屋頂的樹是點點佐料、攤位是芝麻、貨車載著麵包、巨蛋是蒸籠。
7. **小人。** 身高約 57 單位，頭是半徑 8 的圓，頂上一頂棕色斗笠弧，身體是寬 20 的上窄下寬圓身，兩條短腿各一筆。沒有五官。衣服在橘、奶油、棕、膚之間輪換。尺寸給出比例感。
8. **樹。** 一根主幹、一根側枝、一朵由六段弧線組成的雲形樹冠，橘或棕單色，粗棕邊。
9. **同一主題的不同角度要共用幾何。** 用同一組三維座標換鏡位，不要每張重想。

### 三維投影

x 向右、y 向遠、z 向上。沒有用任何 3D 函式庫。

```js
function camera({ yaw = 0, pitch = 0, scale = 1, f = 0, cx = 0, cy = 0, ox = 0, oy = 0, oz = 0 }) {
  const c = Math.cos(yaw), s = Math.sin(yaw), cp = Math.cos(pitch), sp = Math.sin(pitch);
  return ([x, y, z]) => {
    x -= ox; y -= oy; z -= oz;
    const X = x * c - y * s, Y = x * s + y * c, k = f ? f / (f + Y * cp - z * sp) : 1; // f=0 為平行投影
    return [cx + X * k * scale, cy - (z * cp + Y * sp) * k * scale];
  };
}
```

畫盒子的順序：依遠近排序盒子 → 每個盒子先畫柱子 → 剔除背向面（投影後有號面積 ≥ 0）→ 每面依序畫底色、窗、網線、描邊。遠近排序比較兩盒在 x、y 軸的分離方向，不要只比中心點。

### 第 1 章：錯落方盒＋轉盤

- **形體：** 8 個方盒，單位公尺，格式 `[x, y, 寬, 深, 底高, 頂高]`：`[0,30,34,30,6,27] [34,18,30,34,7,48] [64,22,28,30,5,20] [92,14,32,34,7,38] [10,60,30,26,5,16] [40,52,34,30,6,33] [74,58,30,30,4,12] [104,48,26,34,6,24]`。頂高差距大，天際線才有節奏。
- **每盒：** 5×4 根細柱架空；正面 `face-white`、側面 `tan`；一到兩扇橘色大窗（不透明度 .9，側面 .75）；兩組斜線交叉成菱形網，菱形高寬比 1.7；屋頂內縮 8% 鋪 `tan`，放 5 個大小不一的棕色圓點當樹。
- **舞台：** 平視斜角，左右攤開約 1100 單位寬，先畫 30 單位奶油刀模邊。【推定】舞台圖的鏡位沒有留在 HTML 裡，可用小俯角（約 .05–.1 弧度）加弱透視重建。
- **轉盤：** 圖面 1000×720。鏡位 `yaw 2.5, pitch .52, scale 6.1, f 700, cx 500, cy 400, ox 65, oy 51`。盤子由下而上是棕橢圓（cy 446）、橘橢圓（cy 420，490×250）、40 顆隨角度轉動的奶油點（452×226 軌道）、膚色內盤（418×206）。最高與最低的盒子插墨色標牌，被遮住時隱藏。
- **底層：** 同一模型的人眼高度，視線在柱廊內，地面是向遠方收斂的透視線，人站在柱間。
- **材質圓窗：** 300×300，菱形網放大，格距 46×68，菱形孔裡露出橘色。

### 第 2 章：樹狀柱大屋頂＋攤位

- **舞台：** 橫跨 40–1360 的淺弧屋頂，厚 32–42，內有細肋。後方棕色大玻璃立面，直線每 38 單位一根、三條橫樑，裡面有一排小攤和人。
- **樹柱：** 三棵，x = 322、700、1078。每棵三層：主幹 → 3 枝 → 每枝再 3 枝，共 9 個端點頂住屋頂。左右兩棵側移 ±99，再 ±34.6；線寬 30／20／10，先畫各加 8 的棕邊。中間那棵用 `cream`，兩側用 `tan`。
- **枝條曲線：** 每段都是 S 形，`C x0 (y0 − .55dy), x1 (y0 − .45dy), x1 (y0 − dy)`，先直上再外彎。
- **仰視圓窗：** 600×600 圓。中心 6 根主枝，每 60° 一根、起始 11.4°，長 120；每根依序分兩次叉，線寬 34／20／10，橘色，先畫各加粗的棕邊。背景是由內向外多圈三角玻璃，每圈 48 片，每三片一片 `tan`、其餘 `cream`，隙縫露棕。中心放同心圓柱頭。
- **展場畫布：** 平行投影。桌機 `yaw -.24, pitch .62`，手機 `yaw -.95, pitch .75`，自動縮放到置中。場地 236×120，掀掉屋頂，只留遠側與左側兩道 20 高的牆。
- **攤位：** 59 欄 × 40 列 = 2,360，**數量必須是真數字**。兩列一組背靠背，組間留走道。每攤是 3.1 高的小方塊，用橘、奶油、棕三色按 `(欄×7 + ⌊列/2⌋×5) mod 11 mod 3` 分配，看起來隨機但每次相同。未開的攤是 2px 小點。由遠往近畫。初始開 620 攤，讓人看出可以繼續。

### 第 3 章：高架橋全景＋擋風玻璃

- **舞台：** 由遠而近：奶油色遠山、`shade` 近山、奶油河床加橘色小波紋、右側棕色山體與隧道口、橋。橋墩間距 165，上寬 92、下寬 40，梯形柱頭。橋面是橘色長條，上有護欄線，立柱間距 30、路燈間距 165。車三台：小車、載著長麵包的貨車、小車。橋從畫面左外一路延伸，看不到起點。
- **擋風玻璃：** 1200×560，單點透視，`x' = 600 + 560x/d`、`y' = 262 − 560(h − 2.1)/d`。畫的順序：天空與山 → 遠處隧道口 → 路面 → 分隔線（每 12 單位、長 5）→ 護欄 → 路燈（每 42 單位，由遠到近）→ 施工柵欄 → 儀表板。1 公里等於 130 單位。
- **狀態由資料決定：** 0–5.5 公里實心棕路配橘護欄；超過 5.5 公里路面變淺、線條全改虛線；6.7–8.7 公里進隧道，底變 `ink`，環形襯砌每 14 單位交錯兩種棕。儀表板上放一條小麵包。
- **路線滑桿：** 1200×150，一條長麵包。已通車段實心橘並有奶油割痕，未通車段奶油底加虛線框，分界在 `50 + 1100 × 5.5 ÷ 9.6`。小車沿 x 走，初始 3.2 公里。

### 第 4 章：編織巨蛋＋掀蓋

- **形體：** 旋轉曲面。底半徑 R，頂環半徑 .662R，剖面近似 `r(h) = R × (1 − .338 × h^2.75)`，h 由 0 到 1，越往上收得越快。【推定】由輸出座標反推的近似式。
- **舞台：** 正面，寬 1090（155–1245）、地面 y 390、頂約 y 90。底下三階基座，每階 13 高、每階外擴 26。
- **編織：** 兩組斜向長條互相壓過，一組 `cream`、一組 `tan`，每條先畫加 5 的棕邊。**條寬依朝向變細**：正面 1、往側邊 .82、.6、.34。不變細，邊緣會糊成一團。全部裁在剪影內，縫隙露出 `ink`。
- **互壓順序：** 每個交會點先畫下層短段，再畫上層短段，相鄰交會點對調。只畫兩組長線疊起來不會有編織感。
- **平面編織帶：** 2300×240，交會點間距 32 且交錯排列，短段 ±18，線寬 34 棕、27 亮色、2 中線。
- **掀蓋：** 1000×900。下層是畫布上的碗，上層是 SVG 蓋子。蓋子底緣橢圓中心 (500,430)、440×191，頂環中心 (500,268.7)、291×126.6。位移 `translateY(180 − 330 × lift)`，旋轉 `-5° × lift`。
- **座位：** 40 圈，半徑 .4 到 .97，第 22 圈後外移留出走道；每圈數量按半徑比例分配，總和必須等於 15,500。每圈切 28 區，兩色交錯，區間留走道縫。中央是橘色球場加奶油線。
- **提把：** 橘色拱形粗線加墨邊，寬 `max(15%, 84px)`，至少 84px 才好抓。

### 第 5 章：公園場景＋數字遊具

- **舞台：** 起伏地面上排五組：彈簧搖馬、塔樓加溜滑梯與坡道、雙座鞦韆（一座有靠背）、與地面齊平的轉盤上坐輪椅的人、有天窗與坡道的公廁。上方一顆笑臉太陽。
- **數字變遊具：** 三組三位數用 Caprasimo 排成 S 形，字級 400，`textLength 760`。遊具長在筆畫上：第一組右側橫桿掛兩座鞦韆，第二組的筆畫變成溜滑梯，第三組的零裡放太陽，尾端接公廁。單位標籤用 `ink` 粗體，**不可用奶油色小字**。
- **俯視圓圖：** 600×600。先畫 52 棕、44 奶油的步道，再加 3 單位虛線中線；橘色遊戲場、圓轉盤、停車格狀座椅、公廁、棕色圓樹冠各帶一個偏左上的亮點。

### 首屏與收尾

首屏把五章的料縮小（橋 1 倍，其餘 .27–.32 倍）排在橋上，用 `<use>` 重複引用。收尾用同一組料，但橋上路燈關掉（`--lamp: 0`），底色是夜晚的棕。

### 換主題時

1. 選 3 到 7 個主題，各取 2–3 字短名與一句食物比喻。
2. 查真實外形，列出三個不能少的特徵，再畫剪影。
3. 每個主題選一個「只有它才合理」的動作：會轉的、會開的、會長出來的、會走的、會盪的。五章不得重複同一種。
4. 讓一個真數字變成可數的東西（點、格、刻度）。
5. 插畫全部重新畫。本文件的座標是示範比例，不是素材庫。

### 與 spec.md 的出入

以 HTML 為準：

| 項目 | spec.md | HTML 實際 |
|---|---|---|
| 戳遊具壓扁 | 1.12／.86 | 1.14／.82 |
| 按住後張開量 | 約 .1 | 約 .12 |
| 建築進場 | 晚 25% | 張開量到 .22 才開始 |
| 可拿起物件懸停歪 3° | 有寫 | 沒有實作 |
| 減少動態時所有操作可用 | 有寫 | 鞦韆與遊具沒有反應 |

## Do's and Don'ts

**要**

- 先把一個切字做對，再做其他。合起來要像完整的字，張開要看得到內裡厚度。
- 切口逐字微調，上下兩半都要保留可辨識的筆畫。
- 每章用不同構圖、不同互動，但共用同一把刀、同一套線寬。
- 料的刀模邊跟章底同色，把料從大字上分開。
- 圖上的數量等於文案的數量。
- 換文案後重新子集化字型，並檢查缺字。
- 說明文字放在實色紙條上。

**不要**

- 不要跨風格重用插畫。同一個主題換到別的設計風格要重新畫，不能把這裡的 SVG 搬過去，也不能把別處的圖搬進來。
- 不要寫死固定的是非二元決策按鈕（yes／no 按鈕對）。互動由主題決定，例如夾、轉、掀、開、推。
- 不要用細字、尖角黑體或襯線中文做切字。
- 不要把切字做成兩張圖片或一條橫線蓋過去；沒有內裡、沒有斜度就只是壞掉的標題。
- 不要讓料小到浮在中間，或大到蓋掉整個字。
- 不要加柔和陰影、漸層、玻璃、紙張髒污或仿木紋。
- 不要用圓角卡片牆，也不要三欄圖示加說明。
- 不要在橘底放奶油小字，或在深棕底放橘色小字。
- 不要把說明直接壓在大字上。
- 不要讓每個區塊都淡入上移。
- 不要用照片、表情符號或現成圖示當料。
- 不要讓編織、網格的線在邊緣糊成一片；線要隨朝向變細並裁在輪廓內。
- 不要攔截捲動。釘住只靠 `position: sticky`。

### 驗收清單

在 1440×900、820×1100、375×812 各跑一次。前七項照抄可驗；數量項目換主題後改成自己的數字。

| # | 檢查 | 通過標準 |
|---|---|---|
| 1 | 章節數 | 導覽連結數等於 `section.ch` 數（參考頁 5），切字總數等於章數加 2（參考頁 7） |
| 2 | 切字層數 | 每個 `.bun` 內有 4 個 `.wi`，文字完全相同 |
| 3 | 橫向溢出 | `document.documentElement.scrollWidth <= innerWidth` |
| 4 | 開合 | 行程 5% 時 `--o` 為 0，37.5% 時約 .5，70% 以後為 1；倒捲數值相同 |
| 5 | 按住 | 全開時按住 800ms，`--o` 小於 .16；放開 1000ms 後回到 .98 以上 |
| 6 | 鍵盤 | Tab 走得到每個互動；空白鍵按住能夾、方向鍵能推滑桿；焦點框看得見 |
| 7 | 對比 | 內文至少 4.5:1、大字至少 3:1，且沒有用到「禁止當文字」的組合 |
| 8 | 切字寬度 | 桌機全開時，字寬佔視窗 75% 到 96%，兩側不裁字 |
| 9 | 合起來 | `--o` 為 0 時字完整，看不到縫 |
| 10 | 章底 | 相鄰章節底色不同 |
| 11 | 真數量 | 開到底是 2,360；`#bowl` 的 `data-seats` 是 15500 |
| 12 | 觸控 | 375px 真機或觸控模擬：直向滑過切字能捲動，橫拖轉盤不會帶動頁面 |
| 13 | 減少動態 | 沒有自動動作，內容全在，每個手勢仍有可見結果 |
| 14 | 無 JavaScript | 切字張開，文字全可讀，主要插畫不是空白 |
| 15 | 字型 | 三種字型都載入，沒有缺字方框或跳字型 |
| 16 | 遮字 | 紙條、提示、頂欄沒有蓋住別的文字 |
| 17 | 固定按鈕 | 全頁沒有成對的是非決策按鈕 |
| 18 | 主控台 | 沒有錯誤；停手 2 秒後，除跑馬燈外沒有持續重繪 |

第 1 到 5 項可在主控台直接執行：

```js
(async () => {
  const wait = (ms) => new Promise((r) => setTimeout(r, ms));
  document.documentElement.style.scrollBehavior = 'auto';
  const buns = [...document.querySelectorAll('.bun')], ch = document.querySelector('.ch .bun'), st = ch.closest('.stage');
  const o = () => +getComputedStyle(ch).getPropertyValue('--o');
  const at = async (p) => { const top = st.getBoundingClientRect().top + scrollY; scrollTo(0, top + p * (st.offsetHeight - innerHeight)); await wait(150); return o(); };
  const out = {
    chapters: document.querySelectorAll('section.ch').length, navLinks: document.querySelectorAll('.awn nav a').length, buns: buns.length,
    layersOk: buns.every((b) => { const t = [...b.querySelectorAll('.wi')].map((e) => e.textContent); return t.length === 4 && new Set(t).size === 1; }),
    noOverflow: document.documentElement.scrollWidth <= innerWidth,
    open5: await at(0.05), open37: await at(0.375), open70: await at(0.72),
  };
  ch.dispatchEvent(new PointerEvent('pointerdown', { bubbles: true })); await wait(800); out.held = o();
  ch.dispatchEvent(new PointerEvent('pointerup', { bubbles: true })); await wait(1000); out.released = o();
  console.table(out);
})();
```

參考頁的已知狀態：第 6、13、14 項因上述【缺口】不完全通過。`spec.md` 記錄作者在 1440×900 與 375×812 做過四輪截圖修正；實機觸控、Safari、Firefox 與螢幕報讀軟體沒有驗證過。
