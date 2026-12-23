---
version: alpha
name: 印刷機報紙 The Press
description: 一卷紙穿過四色滾筒，捲動就是送紙。每一則是一整版直排報紙，墨色由紙走到哪個滾筒決定。
colors:
  primary: "#211F1D"
  ink-soft: "#4D4944"
  paper: "#E4E2D8"
  paper-ground: "#CFCDC2"
  room: "#17211D"
  frame: "#3C5047"
  cyan: "#1785A8"
  cyan-ink: "#0D5A74"
  magenta: "#CF3F74"
  magenta-ink: "#A3204F"
  yellow: "#EDC52F"
typography:
  body:
    fontFamily: '"Cactus Classical Serif", "Noto Serif CJK TC", "Songti TC", "PMingLiU", serif'
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.75
  meta:
    fontFamily: '"WDXL Lubrifont TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
  dateline:
    fontFamily: '"WDXL Lubrifont TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.6
  score:
    fontFamily: '"WDXL Lubrifont TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 52px
    fontWeight: 400
    lineHeight: 1.1
  label-action:
    fontFamily: '"Noto Serif TC", "Noto Serif CJK TC", "Songti TC", "PMingLiU", serif'
    fontSize: 21px
    fontWeight: 900
    lineHeight: 1
  sm:
    masthead:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 76.9px
      fontWeight: 400
      lineHeight: 1
    headline:
      fontFamily: '"Noto Serif TC", "Noto Serif CJK TC", "Songti TC", "PMingLiU", serif'
      fontSize: 46px
      fontWeight: 900
      lineHeight: 1.08
    lead:
      fontFamily: '"Cactus Classical Serif", "Noto Serif CJK TC", "Songti TC", "PMingLiU", serif'
      fontSize: 20px
      fontWeight: 400
      lineHeight: 1.75
    end-title:
      fontFamily: '"Noto Serif TC", "Noto Serif CJK TC", "Songti TC", "PMingLiU", serif'
      fontSize: 35.3px
      fontWeight: 900
      lineHeight: 1.18
      letterSpacing: 0.01em
    cue:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 18px
      fontWeight: 400
      lineHeight: 1.5
      letterSpacing: 0.06em
  xl:
    masthead:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 250px
      fontWeight: 400
      lineHeight: 1
    headline:
      fontFamily: '"Noto Serif TC", "Noto Serif CJK TC", "Songti TC", "PMingLiU", serif'
      fontSize: 104px
      fontWeight: 900
      lineHeight: 1.08
    lead:
      fontFamily: '"Cactus Classical Serif", "Noto Serif CJK TC", "Songti TC", "PMingLiU", serif'
      fontSize: 27px
      fontWeight: 400
      lineHeight: 1.75
    end-title:
      fontFamily: '"Noto Serif TC", "Noto Serif CJK TC", "Songti TC", "PMingLiU", serif'
      fontSize: 59px
      fontWeight: 900
      lineHeight: 1.18
      letterSpacing: 0.01em
    stat:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 25.2px
      fontWeight: 400
      lineHeight: 1.6
      letterSpacing: 0.03em
    cue:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 20px
      fontWeight: 400
      lineHeight: 1.5
      letterSpacing: 0.06em
rounded:
  none: 0px
spacing:
  rule-heavy: 4px
  rule-double: 3px
  strip-dash: 2px
  action-border: 2px
  action-gap: 12px
  strip-padding: 14px
  action-height: 52px
  strip-max: 420px
  page-max: 1180px
  sm:
    page-margin: 18px
    end-margin: 24px
  xl:
    page-margin: 38px
    end-max: 440px
    plate-margin: 34px
motion:
  scroll-follow:
    duration: 111ms
    delay: 0ms
    timingFunction: ease-out
  tilt-follow:
    duration: 143ms
    delay: 0ms
    timingFunction: ease-out
  stamp:
    duration: 182ms
    delay: 0ms
    timingFunction: linear
  press-jolt:
    duration: 385ms
    delay: 150ms
    timingFunction: linear
  cyan-pencil:
    duration: 455ms
    delay: 0ms
    timingFunction: linear
  mark-remove:
    duration: 167ms
    delay: 0ms
    timingFunction: linear
  plate-ink-in:
    duration: 333ms
    delay: 0ms
    timingFunction: linear
components:
  page-press:
    backgroundColor: "{colors.room}"
    textColor: "{colors.paper}"
    typography: "{typography.xl.cue}"
  machine-frame:
    backgroundColor: "{colors.frame}"
  newspaper:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.primary}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    width: "{spacing.page-max}"
    padding: "{spacing.xl.page-margin}"
  newspaper-ground:
    backgroundColor: "{colors.paper-ground}"
    textColor: "{colors.primary}"
  masthead:
    textColor: "{colors.primary}"
    typography: "{typography.xl.masthead}"
  headline:
    textColor: "{colors.primary}"
    typography: "{typography.xl.headline}"
  lead:
    textColor: "{colors.primary}"
    typography: "{typography.xl.lead}"
  meta:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink-soft}"
    typography: "{typography.meta}"
  score:
    textColor: "{colors.primary}"
    typography: "{typography.score}"
  press-strip:
    backgroundColor: "{colors.paper}"
    width: "{spacing.strip-max}"
    padding: "{spacing.strip-padding}"
    rounded: "{rounded.none}"
  action:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.primary}"
    typography: "{typography.label-action}"
    rounded: "{rounded.none}"
    height: "{spacing.action-height}"
  action-magenta-active:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.magenta-ink}"
  action-cyan-active:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.cyan-ink}"
  plate-cyan:
    backgroundColor: "{colors.cyan}"
  plate-magenta:
    backgroundColor: "{colors.magenta}"
  plate-yellow:
    backgroundColor: "{colors.yellow}"
  plate-key:
    backgroundColor: "{colors.primary}"
  end-panel:
    backgroundColor: "{colors.room}"
    textColor: "{colors.paper}"
    typography: "{typography.xl.end-title}"
    width: "{spacing.xl.end-max}"
  end-stat:
    typography: "{typography.xl.stat}"
---

# 印刷機報紙 The Press

## Overview

像站在輪轉印刷機前面。一條紙從紙卷拉出來，依序經過青、洋紅、黃、黑四組滾筒，抵達時已經是一整版報紙。使用者的捲動就是送紙，倒捲時墨會退回滾筒。

**大膽全花在機器和版面上：真的在印，不是報紙風格的網頁。** 顏色只有四種墨和紙。

適合每期 3 到 7 則、每則有名稱、一句話、短文和工程／紀實插畫的出版內容。不適合需要即時更新、長篇閱讀或單則直達的場合；長文請另開閱讀頁。

### 來源與狀態

- **狀態：** 視覺語言已確認；互動採風格原生原則，不寫死固定二元按鈕。
- **參考實作：** 本文件的 token 取自一份單檔 HTML 參考實作；兩者衝突時以本文件為準。
- **參考來源：** Veora Day 42，[The Fold](https://thefold.news/)（UI 9.8／UX 9.6），以及它的[製作說明頁](https://thefold.news/colophon/)。
- **取用的觀念：** 報紙從印刷、裁切、對摺到交到讀者手上的完整過程。
- **來源限制：** 讀過原站的程式和製作說明，沒有看過實際畫面。機器結構、鏡位、版面和插畫都是本作自訂。

## Colors

紙是底，四種墨用相乘疊在紙上。畫面上其他顏色都由網點混出來。

| Token | 為什麼存在 | 何時用 | 何時不用 |
|---|---|---|---|
| `primary` #211F1D | 黑版的墨，不是純黑 | 標題、內文、框線、黑色滾筒 | 不當機房背景 |
| `paper` #E4E2D8 | 新聞紙的灰白 | 紙面、機房裡的介面文字 | 不改成米黃或做舊 |
| `paper-ground` #CFCDC2 | 靜態版要讓紙浮出來 | 靜態版的頁面外底 | 不用在印刷模式 |
| `room` #17211D | 暗下來，紙才是主角 | 機房背景、結尾欄 | 不用在紙面 |
| `frame` #3C5047 | 老機器的綠漆 | 機架 | 不用在介面 |
| `ink-soft` #4D4944 | 次要資訊讓位 | 類別、時段、圖說 | 不用在標題 |
| `cyan` #1785A8 | 青版 | 青色滾筒、網點、製圖鉛筆軌跡 | 不當文字色，請改用 `cyan-ink` |
| `cyan-ink` #0D5A74 | 小字也看得清的青 | 青色檢視狀態、製圖筆標記文字 | 不做大面積底色 |
| `magenta` #CF3F74 | 洋紅版 | 洋紅滾筒、網點、落版印章 | 不當文字色，請改用 `magenta-ink` |
| `magenta-ink` #A3204F | 小字也看得清的洋紅 | 洋紅印戳、里程碑啟動文字 | 不做大面積底色 |
| `yellow` #EDC52F | 黃版 | 黃色滾筒、網點 | 不當文字色，不當強調底色 |

`primary` 是黑墨，因為它是紙面上的主要前景色。

## Typography

三種字各有工作：WDXL Lubrifont TC 是報頭與機器標示，Noto Serif TC 900 是標題，Cactus Classical Serif 是內文。

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Cactus+Classical+Serif&family=Noto+Serif+TC:wght@900&family=WDXL+Lubrifont+TC&display=swap">
```

### 介面與靜態版

`sm` 是 375px 寬的換算值，`xl` 是 1440px。實作請用算式。

| Token | 實際 CSS | 用途 |
|---|---|---|
| `masthead` | `clamp(76px, 20.5vw, 250px)` | 報頭，每頁一個 |
| `headline` | `clamp(46px, 8.6vw, 104px)`，直排 | 版面主標 |
| `lead` | `clamp(20px, 2.2vw, 27px)` | 開場引言 |
| `body` | 17px | 報導內文 |
| `meta` | 18px | 版別與時段 |
| `score` | 52px | 關鍵數據或年份 |
| `label-action` | 21px | 版面壓印鍵、視角與年份操作 |
| `end-title` | `clamp(38px, 4.1vw, 64px)`，直式畫面 `clamp(32px, 9.4vw, 52px)` | 結尾標題 |
| `stat` | `clamp(20px, 1.75vw, 26px)` | 統計與版況 |
| `cue` | 20px，直式畫面 18px | 開場提示 |

結尾標題在靜態版是 `clamp(36px, 6vw, 68px)`、行高 1.2。

### 印在紙上的版面

紙寬以 1180 個單位計，字級跟著紙縮放。

| 元素 | 字級 | 行列距 |
|---|---|---|
| 直排標題 | 112 到 136 | 字距 1.075 到 1.09 |
| 橫排標題 | 142 到 172 | 不換行 |
| 直排導言 | 27 到 30 | 欄距 1.5 |
| 直排內文 | 17.5 到 19 | 欄距 1.66 到 1.85 |
| 數據大字 | 92 到 122 | 單行 |
| 圖說 | 15 | 1.5 |

直排時標點不得落在欄首。中文字距不加寬。

## Layout

### 印刷模式

紙寬是 `min(82vw, (視窗高 − 130) ÷ .6, 1500px)`，一版的高是寬的 .6 倍。直式畫面改成 351 單位寬，高寬比 1.5 到 1.95。

每一版的配置不同，標題位置和插畫大小輪流換（例如右側直排配左上橫幅、上方橫排配右下圖版、左側直排配右側圖版）。版邊距 34 單位，頂部是頁眉和一粗一細兩條線，底部是套準十字與色塊。

### 結尾欄

報紙交到手上後，版況與進度放在左 61% 處，寬 `min(33%, 440px)`。直式畫面改到下方，左右各留 24px。

### 靜態版

最寬 1180px，內距 `clamp(18px, 3vw, 38px)`。每則以 4px 粗線開頭，欄距 28px、列距 14px。視窗 820px 以上才分欄。

### 直式畫面（`max-aspect-ratio: 4/5`）

- 紙寬 `100vw − 24px`，並受視窗高度限制。
- 標題保留直排，版面操作列固定在版面下緣。
- 不得出現橫向捲動。

## Elevation & Depth

深度來自真的三維機器：紙繞過滾筒，近處遮住遠處。介面本身不用陰影 token。

- 插畫不用灰階漸層，用網點。青 15 度、洋紅 75 度、黃 0 度。
- 裁下來的報紙最多疊五層，層距是紙寬的 .0042 倍。
- 交報時機房亮度降到 .34，視線自然落在報紙上。

## Shapes

全部直角（`rounded.none`）。紙沒有圓角，操作鍵也沒有。

- 版面操作欄是 2px 虛線框，操作鍵是 2px 實線矩形。
- 日期列上下是 3px 雙線。
- 圓形只屬於滾筒、齒輪、套準十字和落版印章。

## Motion & Micro-interaction

### Token

| Token | 什麼在動 | 做法 |
|---|---|---|
| `scroll-follow` | 紙追上捲動位置 | 每秒速率 9 的指數追隨，111ms 是時間常數 |
| `tilt-follow` | 手上的報紙跟著指標傾斜 | 每秒速率 7，143ms 是時間常數 |
| `stamp` | 洋紅落版印章 | 由大到小蓋下，`scale` 1.75 → 1 |
| `press-jolt` | 落印或換版後機器震一下 | 位移為紙寬的 .010 倍，衰減到 0 |
| `cyan-pencil` | 青色製圖鉛筆 | 沿著筆跡描繪路線、剖面或標記插畫 |
| `mark-remove` | 取消標記或收回印戳 | 照原路退回 |
| `plate-ink-in` | 新的版製好 | 墨量 0 → 1 |

前兩項沒有終點，時長記的是走完 63% 所需的時間。

### 送紙與印刷

- 一拍是 150svh。一個點有沒有墨，由它在紙路上是否通過該色滾筒決定，不是由時間決定；倒捲時四色依序退回。
- 紙走得快時墨會有輕微拖影和套不準。
- `prefers-reduced-motion: reduce`、不支援 WebGL2 或橫向矮視窗時，直接顯示靜態版報紙，內容和互動完全相同。

## Voice & Content Strategy

- **語氣：** 地方報社的資深記者，認真紀實每一條工程、時間軸與現場細節。
- **標題：** 簡短有力的事件或地點名詞，不加浮誇評語。
- **導言：** 一句話，25 至 40 字以內。
- **內文：** 約 60 字，寫發生了什麼，至少一個具體數字或物件。
- **版別：** 「第一版 · 沿革紀實」。
- **提示：** 「往下捲，滾筒就跟著轉。」
- **交報：** 「拿好，墨還沒乾。」
- **互動語彙：** 以印刷、編採與時間軸為本（例如「撥動年份」「檢視分色」「側視高架」「大橋近景」「路線平面」），絕不預設二元詞彙。
- **日期與數字：** 「2026 年 12 月 22 日，星期二，冬至」。
- **空狀態：** 當期沒有內容時印一張只有報頭的白報紙。

## Components

### 風格原生互動原則

印刷機報紙的互動源自**送紙、分色、落印與編採校對**：

1. **滾筒與時間軸連動（Press & Timeline Scrub）：** 捲動直接驅動四色滾筒旋轉與網點套印；版內可配置報業尺規式的時間軸滑桿或年份刻格，讓讀者親手把工程或事件從過去推印到未來，每次落到關鍵里程碑即觸發 `stamp` 與輕微 `press-jolt`。
2. **四色分版與多視角換版（Plate & Angle Switch）：** 操作鍵可切換不同報導圖版視角（例如路線側視、橋梁特寫、全線平面）或單獨檢視 C/M/Y/K 分色層，像在印刷廠核對印版。
3. **洋紅戳記與青筆校對：** 印章與青色製圖筆只用在符合內容語境的標記動作，絕不硬套成固定的二元決定按鈕。

### 版面

每則是一個 `<article>`。印刷模式的字畫在紙上，同一份文字仍以 HTML 存在，供輔助科技讀取。

### 版面操作列（壓印／分版／視角切換）

2px 虛線框（`press-strip`），內距 14px，最寬 420px（全寬時間軸可延展至版寬）。操作鍵高 52px、2px 黑框、間距 12px。

| 狀態 | 樣式 | 對版面的影響 |
|---|---|---|
| 預設 | 紙底、黑框、黑字 | 顯示待機印版或視角 |
| 洋紅啟用（`action-magenta-active`） | 文字與框轉 `magenta-ink`，可帶 `rotate(-2deg)` | 插畫加蓋洋紅里程碑印戳，紙版輕微震動 |
| 青色啟用（`action-cyan-active`） | 文字與框轉 `cyan-ink` | 插畫以青色製圖筆描繪重點路徑或切換圖層 |
| 鍵盤焦點 | 3px `cyan` 外框；外距印刷模式 4px、靜態版 3px | 無 |

使用 `<button type="button" aria-pressed>` 或原生 `<input type="range">` 搭配年份刻格，鍵數與操作目的依內容設計。

### 結尾欄

標題、提示與版況摘要，沿 `clip-path` 由上往下揭開。動態摘要設 `aria-live="polite"`。

## Do's and Don'ts

**要**

- 每次改版面都重新檢查直排標點和欄首。
- 每一則換一種版面配置。
- 讓墨色跟著紙路或互動進度走，倒捲與回拉也要成立。
- 保留靜態版，內容與互動必須和印刷模式一致。
- 善用滾筒送紙、時間軸推印、分色檢視與多視角印版作為互動。

**不要**

- 不要寫死固定的是非二元決策按鈕（yes/no 按鈕對）；互動方式應隨內容與情境設計。
- 不要淡入上移；字是印出來的。
- 不要加紙張污漬、破邊或泛黃濾鏡。
- 不要用第五種顏色；混色請用網點。
- 不要圓角、卡片、陰影或模糊面板。
- 不要把長文印在紙上，小字會糊。
- 不要讓機器在使用者沒捲動時自己運轉。
