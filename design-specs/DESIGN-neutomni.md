---
version: alpha
name: 由方入圓 neutomni
description: 一顆輪子載著讀者滾過整頁。它從四邊形開始，每一章多幾個邊，最後變成圓；路面跟著由拱變平，建築跟著輪子轉。只有紅、白、黑三色。
colors:
  primary: "#CF1830"
  white: "#FFFFFF"
  black: "#000000"
typography:
  body:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.75
  name:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 17px
    fontWeight: 700
    lineHeight: 1.75
  label:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 15px
    fontWeight: 700
    lineHeight: 1.5
  unit:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: 0px
  note:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.6
  sm:
    body:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 15px
      fontWeight: 400
      lineHeight: 1.65
    hero-first:
      fontFamily: '"Noto Serif TC", "Songti TC", "PMingLiU", serif'
      fontSize: 179.4px
      fontWeight: 600
      lineHeight: 1
    hero-second:
      fontFamily: '"Noto Serif TC", "Songti TC", "PMingLiU", serif'
      fontSize: 92px
      fontWeight: 600
      lineHeight: 1
    display:
      fontFamily: '"Noto Serif TC", "Songti TC", "PMingLiU", serif'
      fontSize: 124.8px
      fontWeight: 600
      lineHeight: 1
    display-split:
      fontFamily: '"Noto Serif TC", "Songti TC", "PMingLiU", serif'
      fontSize: 175.5px
      fontWeight: 600
      lineHeight: 1
    numeral-hero:
      fontFamily: '"Bodoni Moda", "Bodoni 72", "Didot", Georgia, serif'
      fontSize: 187.2px
      fontWeight: 500
      lineHeight: 0.86
      letterSpacing: -0.05em
      fontFeature: '"lnum"'
    numeral-fact:
      fontFamily: '"Bodoni Moda", "Bodoni 72", "Didot", Georgia, serif'
      fontSize: 38px
      fontWeight: 500
      lineHeight: 0.9
      letterSpacing: -0.02em
      fontFeature: '"lnum"'
    end-title:
      fontFamily: '"Noto Serif TC", "Songti TC", "PMingLiU", serif'
      fontSize: 81.9px
      fontWeight: 600
      lineHeight: 1.08
  xl:
    hero:
      fontFamily: '"Noto Serif TC", "Songti TC", "PMingLiU", serif'
      fontSize: 302.4px
      fontWeight: 600
      lineHeight: 1
    display:
      fontFamily: '"Noto Serif TC", "Songti TC", "PMingLiU", serif'
      fontSize: 345.6px
      fontWeight: 600
      lineHeight: 1
    display-split:
      fontFamily: '"Noto Serif TC", "Songti TC", "PMingLiU", serif'
      fontSize: 403.2px
      fontWeight: 600
      lineHeight: 1
    display-vertical:
      fontFamily: '"Noto Serif TC", "Songti TC", "PMingLiU", serif'
      fontSize: 211px
      fontWeight: 600
      lineHeight: 1.02
    subtitle:
      fontFamily: '"Noto Serif TC", "Songti TC", "PMingLiU", serif'
      fontSize: 34px
      fontWeight: 600
      lineHeight: 1.25
    numeral-hero:
      fontFamily: '"Bodoni Moda", "Bodoni 72", "Didot", Georgia, serif'
      fontSize: 388.8px
      fontWeight: 500
      lineHeight: 0.86
      letterSpacing: -0.05em
      fontFeature: '"lnum"'
    numeral-choice:
      fontFamily: '"Bodoni Moda", "Bodoni 72", "Didot", Georgia, serif'
      fontSize: 103.5px
      fontWeight: 500
      lineHeight: 0.86
      letterSpacing: -0.02em
      fontFeature: '"lnum"'
    numeral-date:
      fontFamily: '"Bodoni Moda", "Bodoni 72", "Didot", Georgia, serif'
      fontSize: 77.4px
      fontWeight: 500
      lineHeight: 0.9
      letterSpacing: -0.02em
      fontFeature: '"lnum"'
    numeral-fact:
      fontFamily: '"Bodoni Moda", "Bodoni 72", "Didot", Georgia, serif'
      fontSize: 50px
      fontWeight: 500
      lineHeight: 0.9
      letterSpacing: -0.02em
      fontFeature: '"lnum"'
    end-title:
      fontFamily: '"Noto Serif TC", "Songti TC", "PMingLiU", serif'
      fontSize: 106.6px
      fontWeight: 600
      lineHeight: 1.08
rounded:
  none: 0px
  wheel-hit: 48px
spacing:
  rule: 2px
  rule-thin: 1px
  rule-current: 3px
  focus-ring: 3px
  focus-offset: 4px
  fact-top: 10px
  fact-bottom: 14px
  choice-indent: 14px
  touch-min: 44px
  stop-button: 40px
  stop-bar: 52px
  wheel-hit: 96px
  stage-min: 620px
  sm:
    page-margin: 18px
    nav-height: 54px
    text-bottom: 130px
    wheel-radius: 27px
    ground: 62px
  xl:
    page-margin: 40px
    nav-height: 64px
    text-bottom: 170px
    wheel-radius: 42px
    ground: 74px
motion:
  hero-wheel-roll:
    duration: 1700ms
    delay: 0ms
    timingFunction: cubic-bezier(0.215, 0.61, 0.355, 1)
  hero-char-tumble:
    duration: 800ms
    delay: 150ms
    timingFunction: cubic-bezier(0.2, 0.9, 0.25, 1)
  camera-follow:
    duration: 90ms
    delay: 0ms
    timingFunction: ease-out
components:
  stage-white:
    backgroundColor: "{colors.white}"
    textColor: "{colors.black}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: "{spacing.xl.page-margin}"
  stage-red:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.white}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: "{spacing.xl.page-margin}"
  stage-black:
    backgroundColor: "{colors.black}"
    textColor: "{colors.white}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: "{spacing.xl.page-margin}"
  display-on-white:
    backgroundColor: "{colors.white}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.hero}"
  display-on-red:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.black}"
    typography: "{typography.xl.display}"
  display-split:
    textColor: "{colors.black}"
    typography: "{typography.xl.display-split}"
  display-vertical:
    textColor: "{colors.white}"
    typography: "{typography.xl.display-vertical}"
  numeral-hero:
    textColor: "{colors.white}"
    typography: "{typography.xl.numeral-hero}"
  subtitle:
    textColor: "{colors.white}"
    typography: "{typography.xl.subtitle}"
  wheel-handle:
    rounded: "{rounded.wheel-hit}"
    size: "{spacing.wheel-hit}"
  nav:
    typography: "{typography.label}"
    height: "{spacing.xl.nav-height}"
  stop-button:
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    height: "{spacing.stop-button}"
  fact:
    typography: "{typography.xl.numeral-fact}"
    padding: "{spacing.fact-top}"
  choice:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.white}"
    typography: "{typography.xl.numeral-choice}"
    rounded: "{rounded.none}"
  choice-pressed:
    backgroundColor: "{colors.white}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.numeral-choice}"
    padding: "{spacing.choice-indent}"
  date-row:
    backgroundColor: "{colors.black}"
    textColor: "{colors.white}"
    typography: "{typography.xl.numeral-date}"
  date-row-done:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.white}"
    typography: "{typography.xl.numeral-date}"
  end-title:
    textColor: "{colors.white}"
    typography: "{typography.xl.end-title}"
  note:
    typography: "{typography.note}"
---

# 由方入圓 neutomni

## Overview

一顆輪子從頁首滾到頁尾。它一開始是正方形，走在一格一格的拱形路面上；每進一章就多幾個邊，路面也跟著平一點；到最後一章輪子是圓的，路是平的。讀者的捲動就是推輪子，每一章的建築跟著輪子轉。輪子滾到路的盡頭會脹大，撐滿畫面，變成下一章的底色。

**大膽全花在一個機制上：輪子。** 它同時是進度條、章節轉場、可以拖的滑桿，也是全頁的主題。其他東西都要安靜：三個顏色、沒有卡片、沒有漸層、沒有裝飾動畫。

適合 4 到 6 個主題、彼此能排出「由方到圓」或其他幾何進程、每個主題都能畫成一座立體模型的紀實內容。不適合長文、即時更新，或主題之間沒有順序的清單。

### 怎麼讀這份文件

這份文件的目標是：不看原始檔也能做出同樣的效果。每個段落用以下標記說明根據。

| 標記 | 意思 |
|---|---|
| 【實作】 | 數值或程式直接取自 `index.html`，已經做出來 |
| 【實算】 | 由 `index.html` 的程式或 CSS 算式，在 1440×900 與 390×844 兩個視窗算出 |
| 【推論】 | HTML 裡沒有，是為了套用到新主題或補強而延伸的規則 |

沒有標記的數值一律是【實作】。前頁的 token 也都是【實作】或【實算】：`xl` 是 1440×900 的換算值，`sm` 是 390×844 的換算值；真正實作請用各節的算式。

### 核定與來源

- **基準成品：** 同資料夾的 `index.html`，已核定的仿作。本文件與它衝突時，以 `index.html` 為準。
- **動工前規格：** `spec.md`。它和成品有出入，見下表。
- **參考來源：** [neutomni.com](https://neutomni.com/)。取用的觀念只有一個：多邊形輪子在懸鏈線拱路上滾，邊數漸增直到變圓。
- **來源限制：** `spec.md` 記載當時只讀過原站的程式碼，沒看過實際畫面。構圖、建築、文案都是本作自訂。
- **本文件的限制：** 撰寫時環境沒有瀏覽器，數值來自讀程式與在 Node 執行原繪圖函式，沒有截圖比對。

`spec.md` 與成品不同之處，全部以成品為準：

| 項目 | `spec.md` | `index.html` 實際 |
|---|---|---|
| 白字在紅底的對比 | 5.6:1 | 5.49:1 |
| 黑字在紅底的對比 | 3.7:1 | 3.83:1 |
| 每章捲動長度 | 200vh | 190svh；開場 50svh，尾頁 45svh |
| 展館屋頂收合 | 進度 25% 到 45% | 22% 到 46% |
| 攤位變人潮 | 進度 58% 到 88% | 60% 到 90% |
| 輪子觸控範圍 | 至少 48px | 固定 96px |
| 數字字級 | 60 到 400px | 24 到約 389px |

## Colors

只有三個顏色，而且三個都當過整面底色。

| Token | 何時用 | 何時不用 |
|---|---|---|
| `primary` #CF1830 | 整面色場、白底上的大標題、建築的線與構件、已完成的日期列 | 黑底上的文字 |
| `white` #FFFFFF | 整面色場、建築的面、紅底與黑底上的文字 | 不改成米白或灰白 |
| `black` #000000 | 整面色場、白底內文、影子、玻璃、地面 | 紅底上的小字 |

**深淺只靠線的密度。** 要「灰」就畫排線或網格：線越密越深。不准用透明度、漸層、淺紅、灰色。

### 每一章的配色

`底` 是整面背景，`輪` 是輪子填色，`線` 是輪廓與車軸虛線，`輻` 是輪輻與軸心點。

| 章 | 邊數 | 底 | 內文 | 大標題 | 路面 | 輪 | 線 | 輻 |
|---|---|---|---|---|---|---|---|---|
| 開場 | 4 | 白 | 黑 | 紅 | 紅 | 紅 | 黑 | 白 |
| 1 綠美圖 | 4 | 紅 | 白 | 黑 | 黑 | 白 | 黑 | 黑 |
| 2 會展中心 | 6 | 白 | 黑 | 紅 | 紅 | 黑 | 黑 | 白 |
| 3 東豐快速道路 | 8 | 黑 | 白 | 白 | 紅色橋面，未通車段為白虛線 | 白 | 白 | 黑 |
| 4 巨蛋 | 12 | 白 | 黑 | 黑 | 黑 | 紅 | 黑 | 白 |
| 5 美樂地 | 圓 | 紅 | 白 | 白 | 黑 | 黑 | 黑 | 白 |
| 尾頁 | 圓 | 黑 | 白 | 白 | 紅 | 白 | 白 | 黑 |

**鐵則：輪子的填色永遠等於下一章的底色。** 輪子脹大成下一章的轉場全靠這條成立。尾頁的輪子是白的，因為「回到方」會回到白底開場。相鄰兩章底色不得相同。

### 對比（WCAG 相對亮度，【實算】）

| 組合 | 對比 | 可以用在 |
|---|---|---|
| 白與黑 | 21.00:1 | 任何文字 |
| 白與紅（兩個方向） | 5.49:1 | 任何文字，含 13px 註記 |
| **黑與紅（兩個方向）** | **3.83:1，低於 4.5:1** | 只准 24px 以上文字（粗體 18.66px 以上）與圖形。成品只用在「綠美圖」三個大字、影子、輪廓線與橋面 |

`display-on-red` 會讓 lint 發出一則對比警告。這是刻意保留的：它只用於約 100px 以上的標題（320px 寬時最小，為 102px），高於大字的 3:1 門檻。

## Typography

三種字，各做一件事：Noto Serif TC 600 是標題，Bodoni Moda 斜體 500 是數字，Noto Sans TC 400 與 700 是其他所有文字。

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bodoni+Moda:ital,opsz,wght@1,6..96,500&family=Noto+Sans+TC:wght@400;700&family=Noto+Serif+TC:wght@600&display=block">
```

- 【實作】成品不連網：把字型裁成只含用到的字，轉成 WOFF2，以 base64 寫進 `@font-face`，`font-display:block`。
- 【實作】Bodoni 有兩個視覺尺寸：大數字用 28pt 切，`.facts` 裡的小數字用 11pt 切（髮絲線較粗，縮小不會斷）。
- 【推論】改用上面的 Google Fonts 連結時，大數字寫 `font-variation-settings:"opsz" 28`，小數字寫 `"opsz" 11`，並關閉 `font-optical-sizing`。
- 【推論】換文案時必須重新裁字，否則缺字會掉到系統字型。

### 大字算式

`--h` 是舞台高 `max(100svh, 620px)`。大標題同時受寬與高限制，取小的，才不會壓到建築。

| 元素 | 桌面 | 1440×900 | 手機版型 | 390×844 |
|---|---|---|---|---|
| 開場第一行「台中」 | `min(21vw, (var(--h) - 245px)*.47)` | 302.4px | `46vw` | 179.4px |
| 開場第二行「由方入圓」 | 同上 | 302.4px | `23.6vw` | 92px |
| 綠美圖 | `min(24vw, (var(--h) - 420px)*.72)` | 345.6px | `32vw` | 124.8px |
| 會展中心 | `min(23.2vw, (var(--h) - 300px)*.55)` | 330px | `24.4vw` | 95.2px |
| 9.6（數字） | `min(27vw, (var(--h) - 330px)*.72)` | 388.8px | `48vw` | 187.2px |
| 9.6 的「公里」（宋體 600） | `min(5vw, (var(--h) - 330px)*.13)` | 72px | `8vw` | 31.2px |
| 巨、蛋 | `min(28vw, (var(--h) - 375px)*.8)` | 403.2px | `45vw` | 175.5px |
| 美樂地（直排三字） | `min(20vw, (var(--h) - 250px)/3.08)`，行高 1.02 | 211px | `32vw`，改橫排，行高 1 | 124.8px |
| 尾頁標題 | `min(7.4vw, var(--h)*.12)`，行高 1.08 | 106.6px | `21vw`，分兩行 | 81.9px |

算式放進 `font-size` 時，含乘除的 `min()` 參數可直接寫，不必再包 `calc()`。

### 中小字

| 元素 | 桌面 | 手機版型 | 其他 |
|---|---|---|---|
| 內文 | 17px / 1.75 | 15px / 1.65 | 段距 .8em，`text-wrap:pretty` |
| 主題名（內文開頭） | 同內文，700 | 同左 | 用粗體帶出全名 |
| 導覽、停點鍵、圖說 | 15px，700 | 停點鍵 14px | |
| 數據標籤 `dt` | 15px / 1.5，700 | 13px | 下距 7px |
| 註記 | 13px / 1.6 | 同左 | |
| 東豐小標 | 34px / 1.25，宋體 600 | 27px | 下距 12px，手機 6px |
| 數據數字 | 綠美圖 50、會展 50、東豐 46、巨蛋 52px | 38、44、38、42px | 行高 .9，字距 -.02em，`"lnum"` |
| 數字後的單位 | 16px，黑體 700，字距 0 | 14px | 左距 8px，手機 5px |
| 園區三個大數字 | `min(104px, var(--h)*.115)` | 52px | 行高 .86 |
| 里程讀數 | 30px | 24px | |
| 尾頁日期 | `min(var(--h)*.086, 6.4vw)` | `8.2vw` | |
| 尾頁事件 | `min(3.4svh, 28px)` / 1.3，宋體 600 | 17px | |

規則：中文一律不加字距；數字一律斜體、不換行；單位永遠是黑體小字，不可用 Bodoni。

## Layout

### 骨架

```html
<main>
  <section class="sec" id="museum" aria-label="台中綠美圖">
    <div class="stage on-red">
      <!-- JS 插入 <nav> -->
      <h2 class="disp">綠美圖</h2>
      <canvas role="img" aria-label="這座建築長什麼樣，一句話"></canvas>
      <div class="txt">數據 dl、內文 p</div>
      <!-- JS 插入 <svg class="road">、<div class="stops">、<div class="wheel"> -->
    </div>
  </section>
</main>
```

一頁共 7 個 `section`：開場、五章、尾頁。每個 `section` 有一個 `.stage`，寬 100%、高 `max(100svh, 620px)`、`overflow:hidden`。內容寫在 HTML 裡，關掉 JavaScript 仍可由上往下讀完。

### 圖層

| z-index | 元素 |
|---|---|
| 1 | 大標題（建築會蓋住它的一部分） |
| 2 | 建築 canvas |
| 3 | 內文、圖說 |
| 4 | 路面與輪子 SVG，`pointer-events:none` |
| 5 | 園區數字鍵、尾頁列表 |
| 6 | 停點鍵、里程讀數 |
| 7 | 輪子的隱形把手 |
| 8 | 導覽 |
| 9 | 「回到方」 |

標題在建築後面，內文在建築前面。這個夾層是版面深度的主要來源。

### 捲動版（`.flow`）的高度

所有章節重疊釘住，後一章蓋在前一章上面。

```css
.flow .sec{height:470svh;pointer-events:none}
.flow .sec + .sec{margin-top:-190svh}
.flow #top{height:240svh}
.flow #end{height:235svh}
.flow .stage{position:sticky;top:0;pointer-events:auto}
.flow .off{visibility:hidden}
```

每個 `vh` 宣告後面再寫一次 `svh`，讓舊瀏覽器有備援。換算結果【實算】：

| 段落 | 長度 |
|---|---|
| 開場輪子滾動 | 50svh |
| 每次轉場 | 90svh |
| 每章輪子滾動 | 190svh |
| 尾頁輪子滾動 | 45svh |
| 全頁總高 | 1685svh |

`pointer-events:none` 不能省：下一章的空盒子會提早疊上來，少了它，上一章的按鈕會點不到。

### 各章構圖（桌面）

頁邊 40px，文字全部靠左，數據靠左或靠右都不置中。

| 章 | 大標題 | 建築 | 文字 |
|---|---|---|---|
| 開場 | 左緣 `40px - .9vw`；第一行 top 66px，第二行 top `68px + 字級*1.01` | 無，輪子本身是主角 | left 52vw、right 40px、top 96px，兩等欄、欄距 32px：引言與索引 |
| 1 | 左上，left `40px - 1vw`，top 66px | 偏右，中心 x = 67.5% 寬 | 左下，寬 350px，bottom 170px，數據在內文上方 |
| 2 | 滿版置中，top 64px | 偏右，中心 x = 62.5% 寬 | 左下，寬 300px，bottom 170px，數據在內文下方 |
| 3 | 左上，left 32px，top 78px，是數字不是字 | 橫跨全寬的長立面 | left 51vw，top 96px，寬 286px；右上角是剖面窗 |
| 4 | 兩字分置左右上角，各外推 1vw，top 66px | 正中，夾在兩字之間 | 左下寬 270px（bottom 170px），右下寬 200px（bottom 166px） |
| 5 | 左側直排，left 36px，top 76px，寬 1.05em 迫使一字一行 | 中央偏左，中心 x = 47.8% 寬 | 右側寬 264px，top 92px，三個數字鍵加一段文字 |
| 尾頁 | 左上，left 40px，top 84px | 無 | 列表貼底 bottom 176px，欄寬 `36% 1fr auto` |

**相鄰兩章不得同構圖。** 標題位置依序是左上、滿版、數字、左右對開、直排。

建築佔畫面的範圍（寬 × 高的百分比，含影子與地面線，超出 100% 的部分被畫面裁掉）【實算】：

| 章 | 進度 | 1440×900 | 390×844 |
|---|---|---|---|
| 1 | 0 | x 35–112，y 38–73 | x 3–115，y 30–45 |
| 1 | .5 | x 27–118，y 31–98 | x -5–119，y 29–56 |
| 1 | 1 | x 37–103，y 9–117 | x 16–90，y 27–62 |
| 2 | 0 | x 21–105，y 49–81 | x -4–107，y 34–52 |
| 2 | .5 與 1 | x 41–84，y 38–82 | x 5–95，y 29–56 |
| 5 | 全程 | x 21–75，y 約 23–78 | x 2–98，y 約 32–59 |

巨蛋在 1440×900 的牆身寬約為畫面寬的 63%，開頂俯視時縮到約 48%。

### 路面與輪子的位置

單位 px，`H` 是舞台高，`W` 是舞台寬。`車軸 y = H - 地高 - 輪半徑`。

| 章 | 桌面半徑 | 桌面地高 | 手機半徑 | 手機地高 |
|---|---|---|---|---|
| 開場 | `min(80, H*.086)` | `max(56, H*.066)` | 52 | 48 |
| 東豐 | 30 | `min(246, H*.273)` | 22 | 168 |
| 其他 | 42 | 74 | 27 | 62 |

輪子從 `x0 = 頁邊 + 半徑` 走到 `x1 = W - 頁邊 - 半徑`。桌面開場例外，`x0 = W*.6`，讓輪子停在標題右下的空處。

CSS 裡宣告的 `--gh`（88px／76px）沒有被使用，請勿照抄；地高以上表為準。

### 斷點

| 條件 | 改變 |
|---|---|
| 寬 1001 到 1100px | 導覽間距 16px、字 14px；東豐文字寬 260px；園區側欄 200px、數字 78px |
| 高 ≤790px 且橫式 | 內文 15px / 1.55；數據數字 42px（東豐 38px）；文字 bottom 164px；巨蛋縮為 .88 倍 |
| 寬 ≤1000px，**或** 直式（寬高比 ≤1:1） | 手機版型，見下 |
| 寬 ≤1000px 且橫式 | 手機版型，舞台高 `max(100svh, 140vw)`，不釘住 |
| 視窗高 <560px | 不釘住，章節直接堆疊 |

### 手機版型

一律由上到下：標題、建築、文字、路。平板直拿也用這套。

- 頁邊 18px，導覽高 54px。
- 導覽只剩五個多邊形圖示，每個寬 44px，文字以視覺隱藏方式保留給輔助科技。
- 開場引言只留第一段，索引改在引言下方。
- 綠美圖、會展文字左右撐滿，bottom 130px。
- 東豐文字移到數字下方，top `62px + 45vw`；剖面窗在高度 59.5% 處靠右，圖說靠左。
- 巨蛋內文 bottom 222px，數據 bottom 126px 並排。
- 美樂地標題改橫排；三個數字鍵排成三等欄，說明文字移到最上。
- 尾頁標題在逗號後斷成兩行，列表兩欄 `47% 1fr`，隱藏註記。
- 只在 `body` 設 `overflow-x:clip`，不可用 `hidden`，否則 sticky 失效。

## Elevation & Depth

沒有陰影 token、沒有模糊、沒有透明度。深度來自四件事：

1. **夾層。** 大標題在建築後面，內文在前面。
2. **真的立體投影。** 每座建築是以公尺建模的模型，用正投影（平行投影，沒有遠近透視）畫，角度可任意轉，不是固定的等角圖。
3. **實心投影。** 影子是純黑的多邊形（綠美圖），或 45 度黑色排線（巨蛋），沒有柔邊。
4. **章節本身的層次。** 下一章永遠從輪子的形狀裡長出來，蓋在上一章上。

網格與排線的實際密度，也就是這個風格的「灰階」：

| 用途 | 間距 | 線寬 |
|---|---|---|
| 綠美圖鋁網，正面／側面 | 2.1／1.35 公尺，斜率 .62 | .7／.85px，手機 .45px |
| 會展入口屋頂網 | 7 公尺，斜率 .7 | 1.2px |
| 會展外牆直線，長邊／短邊 | 1.9／4 公尺 | .8／.9px |
| 巨蛋地面影子 | 7px，手機 4px，45 度 | 1.6px，手機 1px |
| 東豐遠山，後／前 | 9／5px，手機 6／4px | .7px |

## Shapes

形狀就是內容：**邊數等於章節進度**，4 → 6 → 8 → 12 → 圓。

- 介面元素全部直角（`rounded.none`），沒有膠囊鍵、沒有圓角卡片。
- 圓只屬於輪子、圓形建築、樹、人和車輪。
- 分隔一律用 2px 實線，索引列內線 1px。不用外框把內容包起來。
- 建築的輪廓線 1.3 到 2px，強調邊（屋簷、開口）2 到 3.4px，細節 .7 到 1.2px。
- 虛線只有一個意思：**還沒蓋好**。西館 `5 5`、未通車橋面 `9 7`、未通車橋墩 `4 4`。隧道壁 `3 5` 與車軸線 `5 10` 是工程製圖的隱藏線與中心線，算例外。
- 導覽與索引的章節圖示就是同一套多邊形，20×20 視框，方形外接半徑 11.5、其他 10、圓 9。導覽圖示 17px、2px 線框，目前章節填滿；索引圖示 18px、填紅。

### 招牌技法一：多邊形輪子與懸鏈線路面

原理：正多邊形的輪子若要讓車軸保持水平，路面必須是一節一節倒過來的懸鏈線，每節弧長等於多邊形一個邊長。

設外接半徑 `R`、邊數 `n`：

| 量 | 算式 |
|---|---|
| 邊心距 | `a = R*cos(π/n)` |
| 一節拱的半寬 | `L = a*asinh(tan(π/n))` |
| 路面高度 | `y = 車軸y + a*cosh(x/a)`，`x` 由該節中心量起，介於 `-L` 與 `L` |
| 輪子轉角 | `第幾節*2π/n + atan(sinh(x/a))` |

輪子頂點壓在兩拱之間的谷底，邊的中點壓在拱頂。用原函式驗算，接觸誤差小於 0.000001px【實算】。

以下照抄即可，`CIRC = 96` 代表圓：

```js
const TAU=Math.PI*2, CIRC=96;
const clamp=(v,a=0,b=1)=>Math.min(b,Math.max(a,v)), lerp=(a,b,t)=>a+(b-a)*t;
const ss=(t,a=0,b=1)=>{t=clamp((t-a)/(b-a));return t*t*(3-2*t)};   // smoothstep
function geo(n,R){const a=R*Math.cos(Math.PI/n);return{n,R,a,L:a*Math.asinh(Math.tan(Math.PI/n))}}
// 多邊形在角度 f 的半徑
function polyR(R,n,f){const st=TAU/n,a=R*Math.cos(Math.PI/n);let d=((f%st)+st)%st-st/2;return a/Math.cos(d)}
// 固定 96 個取樣點；k=0 是多邊形，k=1 是圓
function wheelPts(cx,cy,R,n,k,rot){const o=[];for(let j=0;j<96;j++){
  const f=j*TAU/96,r=lerp(polyR(R,n,f),R,k),g=Math.PI/2+Math.PI/n+f+rot;
  o.push([cx+r*Math.cos(g),cy+r*Math.sin(g)])}return o}
function roll(g,dx){const per=2*g.L,i=Math.round(dx/per),x=dx-i*per;return i*TAU/g.n+Math.atan(Math.sinh(x/g.a))}
function roadPts(g,x0,W,axle){const o=[],per=2*g.L;let i=Math.floor((-20-x0)/per)-1;
  if(g.n>=CIRC)return[[-20,axle+g.R],[W+20,axle+g.R]];              // 圓輪走平路
  for(;;i++){const c=x0+i*per;if(c-g.L>W+20)break;const N=g.n<6?18:10;
    for(let s=0;s<=N;s++){const x=-g.L+per*s/N;o.push([c+x,axle+g.a*Math.cosh(x/g.a)])}}
  return o}
```

96 是 4、6、8、12 的公倍數，所以每個角都剛好落在取樣點上，角才會尖。換邊數時必須整除 96，可用 3、4、6、8、12、16、24。

算出來的樣子，輪半徑 42px【實算】：

| 邊數 | 每節寬 | 拱高 | 1440px 寬時一章轉幾圈 |
|---|---|---|---|
| 4 | 52.4px | 12.3px | 6.10 |
| 6 | 40.0px | 5.6px | 5.32 |
| 12 | 21.5px | 1.4px | 4.95 |
| 圓 | 平路 | 0 | 4.84 |

東豐的八邊輪半徑是 30px，每節寬 22.4px、拱高 2.3px。

**SVG 由下往上的順序：**

1. 路面：`roadPts` 連成線，再往下封到 `H+20`，填路面色，無框線。
2. 車軸線：`y = 車軸`，橫貫全寬，1px，虛線 `5 10`。
3. 輪子：`wheelPts` 封閉路徑，填輪色，框 2px，`stroke-linejoin:round`。
4. 輪輻：由軸心往上（起始角 -90 度）一條 2px 線，長 `.86*a`，隨輪子轉。圓輪若沒有它，看不出在滾。
5. 軸心點：半徑 4px。

圓輪轉角改為 `(x - x0)/R`。

### 招牌技法二：手寫正投影立體繪圖

不用 Three.js，不用圖檔。所有建築由一個 Canvas 2D 小投影器畫出，單位是公尺，z 朝上，y 負向是正面。

```js
const D=Math.PI/180;
// yaw 水平轉、pitch 俯角、s 每公尺幾像素、cx cy 畫面錨點、o 模型旋轉中心
function mkCam(yaw,pitch,s,cx,cy,o){const c=Math.cos(yaw),n=Math.sin(yaw),cp=Math.cos(pitch),sp=Math.sin(pitch);
  const P=(x,y,z=0)=>{x-=o[0];y-=o[1];return[cx+(x*c-y*n)*s,cy-(z*cp+(x*n+y*c)*sp)*s]};
  return{P,c,n,cp,sp,s,
    dep:(x,y,z=0)=>(x*n+y*c)*cp-z*sp,                       // 越大越遠
    see:(nx,ny,nz)=>-(nx*n+ny*c)*cp+nz*sp>1e-3}}            // 法線朝鏡頭才畫
// 三個停點之間插值；ks 是三組 [yaw°, pitch°, 縮放…]
function key(p,ks){const q=p*2,i=q<1?0:1,t=ss(q-i);return ks[i].map((v,j)=>lerp(v,ks[i+1][j],t))}
// 沿面座標 (u,v) 畫菱形網，超出面的線段用算的裁掉
function mesh(x,F,lu,lv,step,run,col,w){x.beginPath();const T=lv*run;
  for(const dir of[1,-1])for(let k=-T;k<lu+T;k+=step){let u0=k,u1=k+dir*T,t0=0,t1=1;const du=u1-u0;
    let a=(0-u0)/du,b=(lu-u0)/du;if(a>b)[a,b]=[b,a];t0=Math.max(t0,a);t1=Math.min(t1,b);if(t0>=t1)continue;
    const p=F(u0+du*t0,lv*t0),q=F(u0+du*t1,lv*t1);x.moveTo(p[0],p[1]);x.lineTo(q[0],q[1])}
  x.strokeStyle=col;x.lineWidth=w;x.stroke()}
```

另需四個小工具，寫法自由：`poly`（封閉多邊形，先填後描）、`path`（折線）、`hull`（凸包，用來做影子與盤子厚度）、`order`（方盒前後排序：反覆取出不擋住任何剩餘盒子的那一個；用分離軸比 x 與 y 範圍，不可只比中心深度）。

**每座建築的通用畫法：**

1. 先影子，再地面線，再後方配件，再本體（遠到近），再前方配件，最後人。
2. 只畫 `see` 為真的面。每個面：先填白，再畫黑色開口，再畫紅色網或線，最後描黑邊。
3. 三個停點固定是「正面、轉角、俯視」的變化，俯角由小到大，讓同一座建築變成立面、量體、平面三張圖。
4. 線寬以 `s` 為基準時要設下限，例如 `max(1, .42*s)`，縮小才不會消失。
5. canvas 以 `min(devicePixelRatio, 2)` 倍解析度繪製；`lineJoin` 設 `round`。

### 各章怎麼畫

`p` 是該章進度 0 到 1，`ss(p,a,b)` 是在 a 到 b 之間走完的 smoothstep。

#### 1 綠美圖：八個方盒

- **鏡頭 [yaw, pitch, 縮放]：** 桌面 `[-3,5,.76] → [-34,26,.78] → [-56,72,.61]`；手機 `[-3,5,.88] → [-34,26,.84] → [-56,72,.54]`。基準比例 `min(W/190, H/118)`，手機 `W/150`。旋轉中心 `(79,35)`。錨點 x 為 `.675W`（手機 `.5W`），y 為 `.7H - 1.75*pitch`（手機 `.43H - .1*pitch`）。
- **量體，`[x, y, 寬, 深, 底高, 頂高]` 公尺：** `[0,0,40,38,5,30]`、`[40,-6,36,40,7,48]`、`[76,4,42,36,5,24]`、`[118,-2,34,38,6,36]`、`[10,38,34,34,5,18]`、`[44,34,32,40,6,33]`、`[82,40,36,34,4,12]`、`[118,36,40,38,6,27]`。高低錯落，彼此貼合或微疊。
- **架空：** 每盒底下是白色細柱，x 每 6.6、y 每 8 公尺一根，線寬 `max(1, .42s)`。
- **立面：** 白底，一到兩塊黑色矩形當玻璃（大塊約佔面寬 40%、面高 30%，位置隨盒子編號輪換），上面罩紅色菱形網，最後 1.4px 黑邊。網蓋在玻璃上，才像鋁網。
- **屋頂：** 白面，內縮 2 公尺一圈 1px 紅線。8 座屋頂中有 6 座各撒 16 個橢圓植栽，黑多紅少（3:1）；另外 2 座（第 3 與第 6 盒）畫四條黑色長天窗。植栽位置用黃金比例類的固定數列，不用亂數，重繪才不會跳。
- **影子：** 每盒把頂與底的角點往 `(+.62z, +.5z)` 推，取凸包，填純黑。
- **配角：** 11 棵樹（一根線加黑圓、白邊 1.2px），依深度分成建築前後兩批；8 個白色小人，身高 1.8 公尺。人是唯一的尺度參考，不可省。
- **停點：** 正面、轉角、屋頂。

#### 2 會展中心：攤位變成人

- **鏡頭 [yaw, pitch, 縮放, 中心 x]：** 桌面 `[24,15,1,18] → [0,56,1.36,89] → 同前`；手機 `[36,22,1,16] → [0,62,2.1,89] → 同前`。基準比例 `min(W/372, H/232)`，手機 `W/275`。後半段鏡頭不動，讓點自己動。手轉的角度在 `p` .2 到 .45 之間歸零。
- **東館：** x 30 到 148、y -40 到 40、牆高 17。長邊下方 30% 為黑色帶，內有白色門（寬 7，每 22 公尺一扇）；上方是密直線。短邊全黑加白直線。
- **屋頂：** 6 跨拱頂沿 x 排列，矢高 6 公尺，每跨 10 段折面，白底、.7px 黑線。
- **入口樹狀柱：** 3 × 4 根，x 為 -13、3、19，y 為 ±10、±30。每根紅色主幹高 8，分 4 枝到高 13，每枝再分 3 枝頂到高 19 的屋頂。線寬三級：1.5s、.9s、.45s，下限 2.4、1.6、1px，圓頭。屋頂為白面加紅色菱形網，紅邊 2px。
- **西館：** x -112 到 -24，只有虛線框 `5 5`。`p` .04 到 .20 由外往內收掉。
- **過程：** 入口在 `p` .28 到 .44 收起；東館屋頂在 `p` .22 到 .46 由前往後收，露出地板。
- **攤位：** 59 × 40 = 2,360 個黑方格，邊長為格距的 .68。
- **人潮：** `p` .60 到 .90，方格散成 140 × 90 = 12,600 個紅點。每個點從所屬攤位的中心移到自己的格位；變形量 .35 以前畫方、之後畫圓；半徑由 `.26*攤位格距` 走到 `.38*人格距`（手機 .34）。
- **停點：** 大門、攤位、人潮。進度 .3 與 .7 是左側兩個數據換紅的門檻。

#### 3 東豐快速道路：整個螢幕是一條路

- **比例：** 畫面寬 `x0` 到 `x1` 等於 9.6 公里，輪子上方的讀數就是目前里程（一位小數）。
- **橋面：** 用八邊輪的拱路當橋面上緣，下緣在 `車軸 + R + 14px`（手機 9px）。5.5 公里以前填紅、3px 紅框；以後黑底、2px 白虛線 `9 7`。兩段用 `clipPath` 切開。
- **橋墩：** 每 38px 一支（手機 17px），T 形，頂寬 26、柱寬 12px。已通車段實心白，未通車段虛線 `4 4`。
- **遠山：** 兩層稜線，各由三個正弦相加，振幅 `150*sc` 與 `86*sc`（`sc = min(1, H/900)`，手機 .5）。先填黑蓋住後面，1.4px 白稜線，再往下畫長短不一的垂直排線。
- **隧道山：** 6.7 到 8.5 公里之間一座圓丘，內有 7 圈等高線，中間一條虛線隧道。
- **溪流：** 橋墩底下 4 條斷續的波紋。
- **剖面窗：** 右上角，半徑 `min(.115W, .19H, .33(H-380))`。`p` .35 到 .75，外形由方變圓，窗內的高架橋剖面往左滑出、隧道剖面從右滑入。高架是箱型梁加橋墩；隧道是 20 片環片的圓管加兩座風扇。兩者各有一紅一黑兩台車。圖說在 `p` .55 換字。
- **此章的建築不能轉**，因為它是長立面。
- **停點：** 東勢、石岡、全線，位置在 0、5.5/9.6、1，不是等分。

#### 4 巨蛋：編織外牆與座位

- **鏡頭：** `[0,10,1] → [26,30,.94] → [52,66,.76]`（手機最後縮放 .78）。基準比例 `min(W/262, H/154)`，高度小於 790px 再乘 .88；手機 `W/178`。平面是橢圓，y 為 x 的 .86 倍。
- **牆身輪廓：** 高度比例 v 處，半徑 `72 + 11*sin(π*.78*v)`，高 `27v`。底窄、中間外鼓、頂略收。
- **編織：** 牆分 60 格 × 9 層。每格兩條斜帶交叉，奇偶層輪流在上。畫三次：下帶紅 `w`；上帶白 `1.75w`；上帶紅 `w`，其中 `w = max(1.7, 1.12s)`。中間那道白邊讓交叉處斷開，才有一上一下的感覺。上下緣各描一圈 3 到 3.4px 紅線。
- **屋頂：** 半徑 79 的淺拱，高 `27 + 9*(1 - (r/79)²)`，48 條放射線加 8 圈同心線，紅 1.1px。`p` .5 到 .9 由中心往外開孔，孔緣 3px 紅線。
- **座位：** 正好 15,500 個黑點。44 排，半徑 31 到 64，每排數量與半徑成正比，最後一排補足餘數；第 22 排之後抬高 2.4 公尺成為上層；每圈分 24 區，區間留 14% 走道。每點為 `max(1.3, .3s)` px 的方塊（手機 1px）。
- **球場：** 紅色圓地板上，30 × 17 公尺的白線長方形、中線、中圈與兩端弧線。圓裡面一定要看到方。
- **影子：** 白底 45 度黑排線，往右後方偏。
- **畫的順序：** 影子、外圈、後牆、座位與球場、前牆、屋頂。
- **停點：** 外牆、屋頂、座位。

#### 5 美樂地：轉個不停的圓

- **鏡頭：** 俯角固定 36 度，yaw 由 -30 到 34 度線性轉。基準比例 `min(.55W/101, H/86)`，手機 `W/104`；設施再放大 1.2 倍。錨點 `(.478W, .5H)`，手機 `(.5W, .45H)`。
- **底盤：** 半徑 50 的白盤，黑色側厚 4 公尺，內有半徑 35.5 的紅盤。
- **外圈標記：** 在半徑 37 到 48 的環上，用黃金角 2.399963 弧度撒點，數量等於目前選到的數字。253 用紅色方塊（半徑 .95），108 用黑色八邊形（1.5），707 用紅色十四邊形（.52）。換數字就換數量與形狀。
- **設施（白與黑，立在紅盤上）：** 坡道遊戲塔（坡道、平台、金字塔頂、溜滑梯）、三座鞦韆、八片黑白相間的轉盤、10 × 4 格的攀爬半球、蹺蹺板、陽光公廁（黑門、紅色太陽、四片斜天窗）、外圍六棵樹。
- **動作：** 相位 `T = p*6π`。鞦韆擺 ±.6 弧度，轉盤轉 `T`，蹺蹺板擺 ±.22 弧度。**只有輪子動它們才動。**
- **排序：** 每件設施依位置深度由遠到近畫。
- 沒有停點鍵，改由右側三個數字鍵控制。

### 畫新主題的規則【推論】

1. 先替每個主題找一個「邊數」的理由。說不出理由就不要用這個風格。
2. 查到建築的真實尺寸，以公尺建模；查不到的部分在頁面上註明示意。
3. 找一個可以精確數出來的量（座位、攤位、遊具），一點代表一個，數量必須完全相等。
4. 選一個只有這座建築才有的構造當主角：網、柱、編織、跨距。其他全部簡化。
5. 每張圖要有一個會打開或變形的動作，而且動作要說明事實。

## Motion & Micro-interaction

幾乎所有動作都綁在捲動位置上，所以大多沒有毫秒數。捲動停，畫面就停；倒捲就倒放。

### 有時間的動作

| Token | 什麼在動 | 做法 |
|---|---|---|
| `hero-wheel-roll` | 開場輪子從畫面左外滾到起點 | 1700ms，`1-(1-t)³`；token 裡的 bezier 是它的近似值 |
| `hero-char-tumble` | 開場六個字依序翻正 | 800ms，由 -90 度轉到 0，軸心在左下角；30% 時已完全不透明；第 i 個字延遲 `150ms + i*110ms` |
| `camera-follow` | 建築追上捲動位置 | 每幀 `1 - exp(-dt/90)`，`dt` 上限 120ms；差距小於 .0006 就停。90ms 是走完 63% 的時間常數 |

載入動畫只在捲動版、停在頁首、網址沒有 `#` 時播放。使用者一捲過 10px，輪子立刻就位。

**輪子不平滑、建築平滑。** 輪子位置直接等於捲動位置，手感才準；只有建築的鏡頭有 90ms 的追隨。

### 綁捲動的動作

| 動作 | 範圍 | 曲線 |
|---|---|---|
| 輪子橫移 | 每章 190svh | 線性，轉角照懸鏈線算式 |
| 轉場 | 90svh | 半徑指數成長；圓角在前 70% 以 smoothstep 走完；多轉 90 度 |
| 建築鏡頭 | 整章，兩段 | 每段 smoothstep |
| 展館屋頂 | 進度 .22 到 .46 | smoothstep |
| 攤位變人潮 | 進度 .60 到 .90 | smoothstep |
| 剖面窗方變圓 | 進度 .35 到 .75 | smoothstep |
| 巨蛋開頂 | 進度 .50 到 .90 | smoothstep |

### 轉場做法

下一章已經釘在上面，只露出輪子形狀的洞。洞從輪子大小長到蓋滿畫面：

```js
// pr 是上一章，c 是下一章，t 是轉場進度 0 到 1
const far=Math.hypot(Math.max(pr.wx,c.W-pr.wx),Math.max(pr.axle,c.H-pr.axle))*1.02;
const R=pr.g.R*Math.pow(far/pr.g.R,t);          // 指數成長，看起來才是等速放大
const k=pr.n>=96?1:ss(t,0,.7);                  // 角慢慢磨圓
c.stage.style.clipPath='polygon('+wheelPts(pr.wx,pr.axle,R,pr.n,k,pr.rot+t*Math.PI/2)
  .map(q=>q[0].toFixed(1)+'px '+q[1].toFixed(1)+'px').join(',')+')';
```

`t = 0` 時下一章設 `visibility:hidden`，`t = 1` 時設 `clip-path:none`，上一章同時隱藏。導覽放在每個舞台裡面，所以會沿著輪廓一起換色。

### 進度計算

```js
// T 是 section 的 offsetTop；I 是轉場長度；end 是本章滾完的位置
c.I   = 前一章.T + 前一章.offsetHeight - 前一章.H - c.T;     // 開場為 0
c.end = 下一章 ? 下一章.T : c.T + c.offsetHeight - c.H;
c.raw  = clamp((scrollY - c.T - c.I)/(c.end - c.T - c.I));   // 本章進度
c.iris = clamp((scrollY - c.T)/c.I);                          // 進場轉場；開場固定 1
```

只有 `raw` 改變、拖曳或尺寸改變時才重畫 canvas。畫面外的章節不畫。沒有常駐的動畫迴圈。

### 手勢

| 手勢 | 觸發 | 結果 | 觸控 | 減少動態時 |
|---|---|---|---|---|
| 捲動 | 頁面 | 輪子滾、建築轉、章末轉場 | 直向滑動，相同 | 一般捲動，輪子不動 |
| 拖輪子 | 96px 圓形把手，游標 `ew-resize` | 輪子跟手，頁面捲到對應位置，即時 | 單指橫拖，把手設 `touch-action:none` | 仍可拖，直接改變該章進度 |
| 鍵盤滾輪子 | 焦點在輪子 | 方向鍵 ±5%、PageUp／PageDown ±20%、Home、End | 無 | 相同 |
| 拖建築 | canvas 上橫拖，游標 `grab` | 每像素轉 .0065 弧度（約 .37 度），放開停住，不回彈、無慣性 | 橫拖轉、直滑捲頁，靠 `touch-action:pan-y` | 相同 |
| 點停點鍵 | 路面下方三個字 | 平滑捲到該停點，目前停點有 3px 底線 | 點按 | 立即跳到 |
| 點園區數字 | 右側三個大數字 | 平滑捲到進度 0、.5、1，外圈標記換數量與形狀 | 點按 | 立即切換 |
| 點導覽、索引、回到方 | 連結 | 立即跳章，焦點移到該章輪子 | 點按 | 捲到該章 |
| 滑過連結 | 導覽、索引 | 導覽加 2px 底線、索引轉紅，無過渡 | 無 | 相同 |

平滑捲動用瀏覽器原生 `behavior:smooth`，沒有自訂時長。

目前停點取最近的一個（以相鄰停點的中點為界）。園區三段的界線是進度 .34 與 .67。

### 退場方案

- **`prefers-reduced-motion: reduce`：** 不釘住、不轉場、不播開場、不平滑。章節像一般頁面往下排，輪子變成純滑桿，所有視角仍然到得了。使用者中途切換設定要即時生效。
- **矮視窗或手機橫拿：** 同樣不釘住。
- **沒有 JavaScript：** 文字全部可讀，沒有圖和輪子。
- **縮放視窗：** 延遲 120ms 後重算，並回到原本的章節與進度。
- **字型載入完成後** 再重算一次尺寸。

## Voice & Content Strategy

- **語氣：** 熟門熟路的本地人，帶朋友看工程。句子短，講看得到的東西，偶爾冷冷地好玩。
- **標題：** 地名或建築名，2 到 4 個字，不加形容詞。可以用一個數字當標題（9.6 公里）。
- **內文：** 每章一段，50 到 70 字。順序是：它長什麼樣、為什麼、一個確定的日期或人名。
- **形狀要說出口：** 每章至少有一句把建築和方、圓、輪子、路連起來，但不說「象徵」。
- **數據：** 每章二或三個。標籤說明圖上怎麼數，例如「攤位，一格一攤」。
- **停點鍵：** 兩個字的名詞，說看到什麼，不說動作。
- **未完成的事：** 直接寫「預計」「目標」，並對應圖上的虛線。
- **示意要承認：** 圖面有推估就寫出來。
- **數字與日期：** 內文「2026 年 11 月 23 日」，大字列表「2026.11.23」；千分位用逗號；範圍用「–」。
- **標點：** 全形，不用驚嘆號，不用破折號。

例句，取自成品【實作】：

> 台中這幾年的五個建設，剛好從方排到圓。先是八個方盒，最後是孩子轉個不停的圓盤。

> 屋頂打開，圓裡面留著一塊方的球場。

> 路平了，繼續滾。

換主題時的寫法示範，內容為虛構句型【推論】：

> 月台是長方的，等車的人站成一圈。

> 橋還差兩百公尺，虛線的地方先用看的。

不要這樣寫：「打造城市新地標，開啟無限可能。」它沒有形狀、沒有數字，換到任何城市都成立。

成品裡的工程數據只屬於那五個建設。做新主題必須重新查證，不得沿用。

## Components

### 輪子（`wheel-handle`）

看得到的輪子畫在 SVG 裡，互動在一個疊在上面的透明 `div`：96×96px、圓形、`role="slider"`、`tabindex="0"`。

| 屬性 | 值 |
|---|---|
| `aria-label` | 「滾動輪子，瀏覽綠美圖」 |
| `aria-valuemin`／`max`／`now` | 0／100／目前百分比 |
| `aria-valuetext` | 目前停點名稱；沒有停點的章節不設 |

拖曳時記住按下點與輪心的距離，輪子才不會跳到指尖。使用 `setPointerCapture`。

### 導覽（`nav`）

高 64px（手機 54px），左邊回首頁，右邊五個「多邊形圖示加章名」，間距 28px，每項至少高 44px。每個舞台各放一份。開場左側文字是「台中五建設」，其他章是「由方入圓」。目前章節以 `aria-current="true"` 標示，圖示填滿。

### 停點鍵（`stop-button`）

放在路面裡，高 40px、距底 8px、字 15px 粗體，左右內距 4px。第一個靠左對齊起點，最後一個靠右對齊終點，中間的對準自己的進度。目前項目 `aria-current="true"` 加 3px 底線。內容隨主題命名，不可寫成通用詞。

### 數據（`fact`）

用 `dl`。每組頂端一條 2px 線（顏色同文字），上距 10px、下距 14px，標籤在上、數字在下。沒有框、沒有底色。會展的兩組會隨進度由黑轉紅，指出現在圖上在數哪一個。

### 園區數字鍵（`choice`、`choice-pressed`）

`<button type="button" aria-pressed>`，整列可點，頂端 2px 白線，上距 12px、下距 14px，靠左。按下後整塊反白：白底紅字，左側內縮 14px（手機 8px），沒有過渡。

這是三選一的檢視切換。鍵的數量與名稱由內容決定，**不可換成固定的是非二元決定鍵**。

### 索引

只在開場。頂線 2px，每列底線 1px、至少高 44px（手機 40px），左邊章名、右邊紅色多邊形。五列由方到圓，本身就是整頁的預告。

### 日期列（`date-row`、`date-row-done`）

尾頁的 `ol`。左欄大日期，右欄事件名，每列頂端 2px 白線，上下距 `var(--h)*.01`。已完成的列整條填紅並延伸到畫面兩側，未完成的列保持黑底。

### 焦點

`outline:3px solid currentColor; outline-offset:4px`。輪子的框在黑底章節為白色，其他為黑色。

已知缺口：綠美圖、巨蛋、美樂地的輪子焦點框是黑色，下半圈會和黑色路面混在一起，只剩上半圈看得到。【推論】建議加一圈 `box-shadow:0 0 0 10px #fff` 做成黑白雙框。

## Do's and Don'ts

**要**

- 先把輪子和路面做對，再畫任何建築。軸心必須走一條水平直線。
- 讓輪子的填色等於下一章底色。
- 用真實尺寸建模，用一點代表一個的方式畫數量。
- 每章換構圖，標題被建築遮住一點，但仍要認得出來。
- 數量、日期、完工狀態在圖、文、列表三處一致。
- 倒捲、拖曳、鍵盤、點按都走同一個進度值。

**不要**

- **不要跨風格沿用插畫素材。** 每一種風格、每一個主題都重新建模重新畫；把本作的建築搬到別的風格，或把別的風格的圖貼進來，都算不合格。這裡可以沿用的是畫法。
- **不要寫死是非二元決定鍵。** 互動來自輪子、停點與內容本身。
- 不要複製參考網站的標誌、文案、圖片或道具（剪刀、票券、視窗）。
- 不要用 `border-radius` 動畫冒充多邊形變圓；角會糊，邊數也不對。
- 不要讓多邊形輪子走平路，也不要只用等速旋轉。軸心會上下跳或打滑，一眼就假。
- 不要拿掉輪輻，圓輪會看起來像在平移。
- 不要加第四個顏色、灰色、漸層、透明度、柔邊陰影。
- 不要用圖庫圖示、照片、3D 函式庫的預設材質，或帶透視的鏡頭。
- 不要讓設施自己循環播放。沒有人推輪子，一切靜止。
- 不要用淡入上移的進場效果。內容是被輪子帶進來的。
- 不要把內文放進卡片，也不要把每章做成同一個左文右圖模板。
- 不要在紅底放黑色小字（3.83:1）。
- 不要用亂數撒點，每次重繪會閃。
- 不要在 `html` 或 `body` 設 `overflow:hidden`，釘住會失效。

### 重做順序

1. 寫出主題清單、邊數、每章配色，檢查輪色等於下一章底色。
2. 做靜態版：七個舞台、全部文字、構圖、手機版型。這也是退場方案。
3. 加路面與輪子，先用拖曳驗證滾動，再接捲動。
4. 加釘住與轉場。
5. 寫投影器，逐章畫建築，每章先確認三個停點的靜態畫面。
6. 加停點鍵、數字鍵、拖曳轉動、鍵盤。
7. 補減少動態、矮視窗、縮放視窗。
8. 走一次驗收清單。

### 驗收清單

數值以 1440×900 與 390×844 兩個視窗檢查。

**結構**

- [ ] 恰好 7 個 `section`：開場、5 章、尾頁。
- [ ] 輪子邊數依序為 4、4、6、8、12、圓、圓。
- [ ] 捲動版全頁總高為 1685svh，誤差 1% 內（視窗高 ≥620px 時）。
- [ ] 全頁只出現 `#CF1830`、`#FFFFFF`、`#000000`，反鋸齒的邊緣除外。
- [ ] 沒有外部圖檔。若內嵌字型，關閉網路重新載入，畫面不變。

**輪子**

- [ ] 任何進度下，軸心 y 不變（誤差 ≤.1px）。
- [ ] 輪子最低處與路面的縫隙或重疊 ≤1px，四邊形那章放大檢查。
- [ ] 1440px 寬時，綠美圖從頭到尾轉約 6.1 圈，美樂地約 4.8 圈。
- [ ] 每次轉場起點，洞的大小、位置、角度與輪子重合；終點沒有殘留邊角。

**數量**

- [ ] 攤位 2,360、人潮 12,600、座位 15,500，由程式計數，完全相等。
- [ ] 園區外圈標記切換時恰為 253、108、707。

**互動**

- [ ] 拖輪子、方向鍵、停點鍵、捲動四種方式都能到達每章的起點與終點。
- [ ] 拖建築 100px，建築轉約 37 度。東豐那章不會轉。
- [ ] 手機上在建築直滑可以捲頁，橫拖才會轉。
- [ ] 停止操作 1 秒後，沒有持續執行的 `requestAnimationFrame`。
- [ ] 開啟減少動態後，沒有釘住、沒有轉場，輪子仍可操作。
- [ ] Tab 能走到每個輪子、停點鍵、數字鍵與連結，焦點看得見。

**版面與可讀性**

- [ ] 寬 320、390、768、1024、1440px 都沒有橫向捲動：`document.documentElement.scrollWidth <= innerWidth`。
- [ ] 內文不壓到輪子、停點鍵或建築的主要構造。
- [ ] 24px 以下文字對比 ≥4.5:1；大標題 ≥3:1。
- [ ] 輪子把手 96px，導覽項目 ≥44px。停點鍵與手機索引列現為 40px，新作建議提高到 44px【推論】。
- [ ] 關閉 JavaScript 仍可讀到所有文字與數據。
- [ ] 介面上沒有固定的是非二元決定鍵。

### 實作與延伸對照

| 已在 HTML 做出 | 本文件延伸，尚未做出 |
|---|---|
| 三色配置、所有字級算式、版面、斷點 | 改用 Google Fonts 連結與 `opsz` 設定 |
| 輪子、路面、轉場、五座建築、尾頁 | 套用到其他主題的規則與示範句 |
| 捲動、拖曳、鍵盤、停點鍵、數字鍵 | 焦點雙框、觸控高度提高到 44px |
| 減少動態、矮視窗、無 JavaScript 的退場方案 | 其他可用邊數（3、16、24）只由公式推得，未試做 |
