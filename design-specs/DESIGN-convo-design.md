---
version: alpha
name: 會回話的展間 Talking Gallery
description: 一座只有藍與白的互動展覽。展品是能親手撥、拉、搖、拖、按的立體物件，牆的顏色邊界掃過時，藍與白逐像素對調。
colors:
  primary: "#0060DF"
  white: "#FFFFFF"
typography:
  body-label:
    fontFamily: '"Chiron Hei HK", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.3
  sm:
    display:
      fontFamily: '"Chiron Hei HK", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 172.5px
      fontWeight: 900
      lineHeight: 0.98
      letterSpacing: -0.02em
    name:
      fontFamily: '"Chiron Hei HK", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 112.5px
      fontWeight: 900
      lineHeight: 0.99
      letterSpacing: -0.03em
    tally:
      fontFamily: '"Chiron Hei HK", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 40.1px
      fontWeight: 900
      lineHeight: 1.14
      letterSpacing: -0.02em
    score:
      fontFamily: '"Gabarito", "Chiron Hei HK", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 46px
      fontWeight: 800
      lineHeight: 0.86
      letterSpacing: -0.03em
    line:
      fontFamily: '"Chiron Hei HK", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 17px
      fontWeight: 500
      lineHeight: 1.6
    reply:
      fontFamily: '"Chiron Hei HK", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 14px
      fontWeight: 700
      lineHeight: 1.5
    label-key:
      fontFamily: '"Chiron Hei HK", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 17px
      fontWeight: 800
      lineHeight: 1
  xl:
    display:
      fontFamily: '"Chiron Hei HK", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 348.5px
      fontWeight: 900
      lineHeight: 1
      letterSpacing: -0.02em
    name:
      fontFamily: '"Chiron Hei HK", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 265px
      fontWeight: 900
      lineHeight: 0.99
      letterSpacing: -0.03em
    tally:
      fontFamily: '"Chiron Hei HK", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 109.4px
      fontWeight: 900
      lineHeight: 1.14
      letterSpacing: -0.02em
    score:
      fontFamily: '"Gabarito", "Chiron Hei HK", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 72px
      fontWeight: 800
      lineHeight: 0.86
      letterSpacing: -0.03em
    line:
      fontFamily: '"Chiron Hei HK", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 22px
      fontWeight: 500
      lineHeight: 1.65
    lead:
      fontFamily: '"Chiron Hei HK", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 20px
      fontWeight: 500
      lineHeight: 1.7
    reply:
      fontFamily: '"Chiron Hei HK", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 17px
      fontWeight: 700
      lineHeight: 1.5
    label-key:
      fontFamily: '"Chiron Hei HK", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 19px
      fontWeight: 800
      lineHeight: 1
rounded:
  none: 0px
  key: 8px
spacing:
  key-border: 3px
  key-press: 3px
  focus-width: 4px
  spot-min-width: 48px
  sm:
    page-margin: 20px
    key-height: 50px
  xl:
    page-margin: 43.2px
    text-left-offset: 626.4px
    key-height: 54px
    key-padding: 24px
motion:
  scroll-follow:
    duration: 91ms
    delay: 0ms
    timingFunction: ease-out
  pointer-follow:
    duration: 143ms
    delay: 0ms
    timingFunction: ease-out
  invert-wave:
    duration: 790ms
    delay: 0ms
    timingFunction: ease-out
  plaster-fade:
    duration: 638ms
    delay: 0ms
    timingFunction: ease-out
  exhibit-hop:
    duration: 704ms
    delay: 0ms
    timingFunction: cubic-bezier(0.34, 1.56, 0.64, 1)
  canopy-snap:
    duration: 598ms
    delay: 0ms
    timingFunction: cubic-bezier(0.34, 1.56, 0.64, 1)
  gyro-rise:
    duration: 692ms
    delay: 0ms
    timingFunction: cubic-bezier(0.34, 1.56, 0.64, 1)
  gyro-fall:
    duration: 1560ms
    delay: 0ms
    timingFunction: cubic-bezier(0.34, 1.56, 0.64, 1)
  moss-swell:
    duration: 761ms
    delay: 0ms
    timingFunction: cubic-bezier(0.34, 1.56, 0.64, 1)
  crank-coast:
    duration: 625ms
    delay: 0ms
    timingFunction: ease-out
  clock-echo:
    duration: 0ms
    delay: 7000ms
    timingFunction: linear
components:
  room-blue:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.white}"
    typography: "{typography.xl.display}"
    padding: "{spacing.xl.page-margin}"
  room-white:
    backgroundColor: "{colors.white}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.name}"
    padding: "{spacing.xl.page-margin}"
  exhibit-line:
    typography: "{typography.xl.line}"
  exhibit-score:
    typography: "{typography.xl.score}"
  exhibit-label:
    typography: "{typography.body-label}"
  exhibit-reply:
    typography: "{typography.xl.reply}"
  opening-lead:
    typography: "{typography.xl.lead}"
  closing-tally:
    typography: "{typography.xl.tally}"
  wall-key:
    backgroundColor: "{colors.white}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.label-key}"
    rounded: "{rounded.key}"
    height: "{spacing.xl.key-height}"
    padding: "{spacing.xl.key-padding}"
  wall-key-inverted:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.white}"
  exhibit-spot:
    width: "{spacing.spot-min-width}"
    rounded: "{rounded.none}"
---

# 會回話的展間 Talking Gallery

## Overview

像走進一座只刷了兩種顏色的美術館。白牆藍字、藍牆白字，每間只放一件立體展品，名稱大到幾乎是建築的一部分。展品旁沒有解說員，伸手去玩，它就用一句話回你。

**唯一的大膽是藍白互換：顏色邊界掃過展品時，邊界兩側逐像素對調。** 其他一律克制，沒有第三種顏色，沒有卡片，也沒有過渡字級。

適合 3 到 7 件、每件都有一個能親手做的動作的內容，例如線上展覽、產品機構展示、教學概念。不適合只有文字可讀、需要大量照片，或物件之間沒有差別的內容。

### 來源與狀態

- **狀態：** 視覺語言已確認；互動採風格原生原則，不寫死固定二元按鈕。
- **參考實作：** 本文件的 token 取自一份單檔 HTML 參考實作；兩者衝突時以本文件為準。
- **與實作的差異：** 參考版的翻色與石膏化由一組固定按鈕帶動。本文件保留效果，改由展品操作帶動，見 Components。
- **參考來源：** Veora Day 31，[Conversation Design](https://convodesign101.xyz/)（UI 9.7／UX 9.5）。
- **取用的觀念：** 留白、超大字、單色立體物件，以及釘住展位、可拖曳、彈一下就停的手感。
- **來源限制：** 讀過原站的程式和一張社群預覽圖，沒有看過實際捲動畫面。原站的立體圖是預先算好的圖片，即時立體、藍白互換和五種操作都是本作自訂。

## Colors

整頁只有兩色，對比 5.62:1。陰影是同一個藍的深淺，不用灰或黑。

| 展間 | 牆 | 字 |
|---|---|---|
| 開場 | `primary` | `white` |
| 每間展品 | `white` | `primary` |
| 展品回應完成後 | `primary`，由圓形擴散而成 | `white` |
| 結尾 | `white` | `primary` |

| Token | 為什麼存在 | 何時用 | 何時不用 |
|---|---|---|---|
| `primary` #0060DF | 參考站的青藍配白讀不清楚，改用較深的正藍 | 牆、字、展品受光後的暗部 | 不往紫色偏，不做漸層背景 |
| `white` #FFFFFF | 另一面牆 | 牆、字、展品亮部 | 不換成米白或淺灰 |

白色展品放在白牆上時，邊緣往藍色收，輪廓才不會消失。

## Typography

Chiron Hei HK 900 負責大字，500 到 800 負責說明。Gabarito 800 只寫數字。大小差距很大，中間刻意不設過渡級距。

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Chiron+Hei+HK:wght@400..900&family=Gabarito:wght@800&display=swap">
```

`sm` 是 375 × 812 的換算值，`xl` 是 1440 × 900。實作請用算式。

| Token | 桌面 CSS | 手機 CSS | 用途 |
|---|---|---|---|
| `display` | `min(24.2vw, 47svh)` | `min(46vw, 23svh)`，行高 .98 | 開場標題，桌面橫貫全寬，手機兩行兩字 |
| `name` | `min(18.4vw, 33svh)` | `min(30vw, 17svh)` | 展品名稱，拆成兩行 |
| `tally` | `min(7.6vw, 14svh)` | `min(10.7vw, 8svh)` | 結尾摘要 |
| `score` | 72px | 46px | 關鍵數值 |
| `line` | 22px | 17px | 一句話說明，最寬 27em |
| `lead` | 20px | 16px | 開場內文，最寬 31em |
| `reply` | 17px | 14px | 展品的回話 |
| `label-key` | 19px | 17px | 牆面按鍵 |
| `body-label` | 15px | 13px | 欄位名稱 |

## Layout

每間展間釘住整個畫面，展品左右交錯，文字永遠在另一側。

```text
| 午睡                              |
| 陀螺            [ 展品 ]           |
|                                   |
| 一句話           展品的回話         |
| 數值  領域  時段                   |
```

- 左右邊距 3vw。展品在左時，文字從 43.5vw 開始。
- 展品中心在畫面寬的 .70 或 .265，地面線在畫面高的 .825。
- 名稱上緣 6.5svh，說明下緣 6svh。

### 停留點

以視窗高為單位：開場停 .35，每件展品停 .65，結尾停 .25，換展間一律走 .95。

### 手機版（<760px）

- 名稱在上，展品居中，說明在下，左右邊距 20px。
- 地面線改在畫面高的 .685。
- 開場與結尾的展品排成前三後二。
- 拖曳區使用 `touch-action: pan-y`，直向手勢仍是捲動頁面。

## Elevation & Depth

平面全平，立體全給展品。

- 展品是即時算圖的模型，主光來自側上方，影子落在牆與地面的交界，顏色是 `primary` 的深淺。
- 牆、字、按鍵都沒有陰影。
- 展品永遠在牆上的字之前。

## Shapes

- 牆面按鍵圓角 8px，框線 3px。除此之外沒有圓角容器。
- 翻色的輪廓只有兩種：換展間時的垂直直線，以及從展品中心擴散的圓。
- 展品細節要經得起放大：傘骨、喇叭花瓣、蠟筒刻紋、錶針的影子都要做出來。

## Motion & Micro-interaction

### Token

| Token | 什麼在動 | 做法 |
|---|---|---|
| `scroll-follow` | 展間追捲動 | 每秒速率 11 的指數追隨 |
| `pointer-follow` | 展品朝游標微轉 | 每秒速率 7 |
| `invert-wave` | 藍白互換的圓 | 剛性 46、阻尼 13，半徑擴到畫面對角線的 1.02 倍 |
| `plaster-fade` | 展品褪成白石膏並轉身 | 剛性 70、阻尼 16，轉 2.6 弧度 |
| `exhibit-hop` | 展品彈跳 | 剛性 240、阻尼 11，初速 6.5 |
| `canopy-snap` | 傘面彈到開或合 | 剛性 190、阻尼 13 |
| `gyro-rise` | 陀螺站起 | 剛性 70、阻尼 9 |
| `gyro-fall` | 陀螺倒下睡著 | 剛性 26、阻尼 5.2 |
| `moss-swell` | 苔蘚膨起 | 剛性 60、阻尼 9 |
| `crank-coast` | 放手後搖把滑行 | 每秒速率 1.6 的衰減 |
| `clock-echo` | 秒針重演訪客的動作 | 整整晚七秒，動作本身照原速重播 |

追隨與衰減記的是走完 63% 的時間。彈簧記的是停進 2% 誤差的時間，由剛性與阻尼以質量 1 計算；帶回彈的曲線是 CSS 近似，實作請用彈簧。

### 換展間

牆先動，展品晚 .24 的進度才跟上，所以顏色邊界會從展品身上切過去。舊展品往左離開，新展品邊轉邊從右側進場。名稱以 .22 到 .28 的速率差移動。

畫面靜止時停止算圖。像素比上限 1.75，機器吃力時動態降為一半，停下後補一張完整的。

`prefers-reduced-motion: reduce` 時取消釘住，七間展間直向排列，每間一張算好的靜態圖，操作仍然可用。沒有 WebGL 時只留文字與導覽。

## Voice & Content Strategy

- **語氣：** 展品自己在說話，平靜，帶一點冷面笑匠。
- **項目說明：** 一句話，25 字以內。
- **互動語彙：** 動作詞取自物件的構造，例如「往旁邊撥，叫醒它。」「左右拖，替它搖把手。」「按住不放，餵它一點霧。」不使用套在每件展品上都成立的通用詞。
- **展品回話：** 分三段：操作前給提示，操作中描述現況，操作後說結果。例如「往右拉撐開，往左拉收起。」→「再拉一點。」→「撐開了，三條巷子都亮著。」能帶數字就帶數字，例如「放出昨夜的 38 滴雨。」
- **結尾：** 「燈熄了以後，它們可以繼續假裝自己是發明。」
- **日期與數字：** 「2026 年 12 月 22 日」。
- **空狀態：** 一面藍牆和「今天沒有展品。」這是延伸，未經確認。

## Components

### 風格原生互動原則

會回話的展間的互動核心是**動手、回話、翻牆**，三步是同一件事：

1. **操作就是展品那句話：** 每件只有一種手勢，而且手勢要能從外形看出來。圓的撥、折的拉、有把手的搖、會慢的拖了要等、活的要按住養。
2. **做完了，牆才翻色：** 展品的動作走到底時，藍白互換從它身上擴散成圓，整間展間翻面。把動作倒著做回去，牆也退回原色。顏色因此是操作的結果，不是一個選項。
3. **沒碰過的還是石膏：** 結尾列隊時，玩過的展品上前一步、恢復立體明暗；沒碰過的留在後排，是背對觀眾的白石膏。摘要說的是訪客做過什麼，不要求任何人表態。

### 五種手勢

| 展品構造 | 手勢 | 過程 | 走到底的時刻（牆翻色） |
|---|---|---|---|
| 旋轉體 | 往旁邊撥 | 站起來轉，每次撥動累加轉速 | 慢下來倒向北方、睡著 |
| 折疊結構 | 左右拉 | 傘面撐開、塔身伸長 | 放手後彈到全開，燈亮 |
| 曲柄 | 左右拖 | 蠟筒轉動，雨滴從喇叭口落下 | 落滿 100 滴 |
| 時鐘 | 沿外圈拖小球 | 指針沒有反應 | 七秒後秒針照走一遍 |
| 生物 | 按住 | 霧落下，苔蘚膨起 | 燈泡全亮 |

手勢與過程都在參考實作裡。由「走到底」帶動翻色、由「沒碰過」決定石膏狀態是延伸，尚未實作；翻色圓與石膏的動態本身沿用參考版數值。

### 拖曳區

透明區塊蓋住展品，寬 `min(94vw, 展品寬)`。游標是 `grab`，按下變 `grabbing`。

| 狀態 | 樣式 | 對展間的影響 |
|---|---|---|
| 靜止 | 回話顯示提示句 | 展品朝游標微轉 |
| 拖曳中 | 游標 `grabbing` | 展品即時跟手，回話更新 |
| 放手 | 回話顯示結果 | 物理接手，滑行或彈回定位 |
| 走到底 | 名稱與牆反白 | `invert-wave` 擴散，展品以 `exhibit-hop` 彈一下 |
| 鍵盤焦點 | 4px 外框，外距 4px | 左右鍵等於拖一段，苔蘚用空白鍵按住 |

使用 `role="slider"`，`aria-label` 寫手勢，`aria-valuetext` 同步回話內容。

### 展品定位點

開場與結尾的展品都是連結，名稱標在腳邊，點了直接走到那間。最小寬 48px，滑過時名稱反白。

### 牆面按鍵

只給沒有展品可以代勞的事，例如「再巡一次」。白底藍字，3px 框，滑過整顆反白，按下沉 3px。一間展間最多一顆。

### 結尾摘要

超大字，放在 `aria-live="polite"`，例如「叫醒 3 件，還有 2 件背對著你。」

## Do's and Don'ts

**要**

- 新增展品時先決定手勢，再畫物件。
- 每個手勢都有鍵盤等價操作。
- 讓翻色的圓從展品中心開始，不從按鍵或畫面角落開始。
- 回話跟著狀態改寫，不只換一個字。
- 確認白展品在白牆上看得見輪廓。

**不要**

- 不要寫死固定的是非二元決策按鈕（yes/no 按鈕對）；互動方式應隨內容與情境設計。
- 不要加第三種顏色，包括灰色陰影。
- 不要讓兩件展品用同一種手勢。
- 不要用卡片或底板裝資訊。
- 不要用淡入淡出換展間。
- 不要讓拖曳擋住手機的直向捲動。
