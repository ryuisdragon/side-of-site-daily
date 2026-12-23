---
version: alpha
name: 走不完的長畫 Endless Scroll Painting
description: 整頁是一張手繪長畫，角色從頭走到尾。每個段落漏出來的東西，圍巾、路、光、水、苔、電線，都變成下一段的地面。
colors:
  primary: "#4B2142"
  ink: "#2B1630"
  paper: "#FFF3DC"
  tomato: "#E4472D"
  tomato-deep: "#C23720"
  marigold: "#F5AE2D"
  marigold-deep: "#D98A12"
  navy: "#1D3768"
  butter: "#FBE39B"
  water: "#8CCBE0"
  pink: "#F5A99D"
  moss: "#1D4A38"
  moss-ground: "#2C6446"
  sky: "#9BD6EA"
  teal: "#2F8F8B"
  peach: "#FF9A7D"
  hair-pink: "#F9C3BE"
  moon: "#FFDF94"
typography:
  sm:
    display:
      fontFamily: '"Noto Sans TC", "LXGW Marker Gothic", "PingFang TC", "Microsoft JhengHei", "Noto Sans CJK TC", sans-serif'
      fontSize: 128px
      fontWeight: 800
      lineHeight: 0.95
      letterSpacing: -0.03em
    name:
      fontFamily: '"Noto Sans TC", "LXGW Marker Gothic", "PingFang TC", "Microsoft JhengHei", "Noto Sans CJK TC", sans-serif'
      fontSize: 88px
      fontWeight: 800
      lineHeight: 0.95
      letterSpacing: -0.03em
    title-end:
      fontFamily: '"Noto Sans TC", "LXGW Marker Gothic", "PingFang TC", "Microsoft JhengHei", "Noto Sans CJK TC", sans-serif'
      fontSize: 52px
      fontWeight: 800
      lineHeight: 0.95
      letterSpacing: -0.03em
    score:
      fontFamily: '"Noto Sans TC", "LXGW Marker Gothic", "PingFang TC", "Microsoft JhengHei", "Noto Sans CJK TC", sans-serif'
      fontSize: 52px
      fontWeight: 400
      lineHeight: 1
      letterSpacing: -0.03em
    body:
      fontFamily: '"Noto Sans TC", "LXGW Marker Gothic", "PingFang TC", "Microsoft JhengHei", "Noto Sans CJK TC", sans-serif'
      fontSize: 17.5px
      fontWeight: 400
      lineHeight: 1.7
    small:
      fontFamily: '"Noto Sans TC", "LXGW Marker Gothic", "PingFang TC", "Microsoft JhengHei", "Noto Sans CJK TC", sans-serif'
      fontSize: 15px
      fontWeight: 400
      lineHeight: 1.6
  xl:
    display:
      fontFamily: '"Noto Sans TC", "LXGW Marker Gothic", "PingFang TC", "Microsoft JhengHei", "Noto Sans CJK TC", sans-serif'
      fontSize: 202px
      fontWeight: 800
      lineHeight: 0.95
      letterSpacing: -0.03em
    name:
      fontFamily: '"Noto Sans TC", "LXGW Marker Gothic", "PingFang TC", "Microsoft JhengHei", "Noto Sans CJK TC", sans-serif'
      fontSize: 180px
      fontWeight: 800
      lineHeight: 0.95
      letterSpacing: -0.03em
    title-end:
      fontFamily: '"Noto Sans TC", "LXGW Marker Gothic", "PingFang TC", "Microsoft JhengHei", "Noto Sans CJK TC", sans-serif'
      fontSize: 118px
      fontWeight: 800
      lineHeight: 0.95
      letterSpacing: -0.03em
    score:
      fontFamily: '"Noto Sans TC", "LXGW Marker Gothic", "PingFang TC", "Microsoft JhengHei", "Noto Sans CJK TC", sans-serif'
      fontSize: 88px
      fontWeight: 400
      lineHeight: 1
      letterSpacing: -0.03em
    body:
      fontFamily: '"Noto Sans TC", "LXGW Marker Gothic", "PingFang TC", "Microsoft JhengHei", "Noto Sans CJK TC", sans-serif'
      fontSize: 26px
      fontWeight: 400
      lineHeight: 1.7
    small:
      fontFamily: '"Noto Sans TC", "LXGW Marker Gothic", "PingFang TC", "Microsoft JhengHei", "Noto Sans CJK TC", sans-serif'
      fontSize: 21px
      fontWeight: 400
      lineHeight: 1.6
rounded:
  none: 0px
  focus: 14px
spacing:
  ink-ground: 7px
  ink-object: 5px
  ink-seam: 12px
  sm:
    page-margin: 28px
    text-width: 292px
    plaque-height: 50px
    plaque-min-width: 88px
  xl:
    page-margin: 112px
    text-width: 500px
    plaque-height: 66px
    plaque-min-width: 150px
motion:
  camera-follow:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  turn-around:
    duration: 71ms
    delay: 0ms
    timingFunction: ease-out
  ink-boil:
    duration: 200ms
    delay: 0ms
    timingFunction: linear
  wake-hop:
    duration: 850ms
    delay: 0ms
    timingFunction: linear
  wake-burst:
    duration: 500ms
    delay: 0ms
    timingFunction: cubic-bezier(0.24, 1, 0.36, 1)
  sheet-drop:
    duration: 700ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 1.35, 0.5, 1)
  sheet-sink:
    duration: 600ms
    delay: 0ms
    timingFunction: cubic-bezier(0.24, 1, 0.36, 1)
  plaque-tilt:
    duration: 500ms
    delay: 0ms
    timingFunction: cubic-bezier(0.24, 1, 0.36, 1)
  plaque-fill:
    duration: 200ms
    delay: 0ms
    timingFunction: ease
components:
  land-opening:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.paper}"
    typography: "{typography.xl.display}"
    padding: "{spacing.xl.page-margin}"
  land-gyro:
    backgroundColor: "{colors.marigold}"
    textColor: "{colors.ink}"
    typography: "{typography.xl.name}"
    width: "{spacing.xl.text-width}"
  land-tower:
    backgroundColor: "{colors.navy}"
    textColor: "{colors.paper}"
  land-rain:
    backgroundColor: "{colors.butter}"
    textColor: "{colors.ink}"
  land-clock:
    backgroundColor: "{colors.water}"
    textColor: "{colors.ink}"
  land-clock-ground:
    backgroundColor: "{colors.pink}"
    textColor: "{colors.ink}"
  land-moss:
    backgroundColor: "{colors.moss}"
    textColor: "{colors.paper}"
  land-end:
    typography: "{typography.xl.title-end}"
  item-line:
    typography: "{typography.xl.body}"
  item-score:
    typography: "{typography.xl.score}"
  item-meta:
    typography: "{typography.xl.small}"
  hand-drawn-plaque:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    typography: "{typography.xl.body}"
    height: "{spacing.xl.plaque-height}"
    width: "{spacing.xl.plaque-min-width}"
    rounded: "{rounded.none}"
  plaque-lit-gyro:
    backgroundColor: "{colors.sky}"
    textColor: "{colors.ink}"
  plaque-lit-rain:
    backgroundColor: "{colors.peach}"
    textColor: "{colors.ink}"
  plaque-lit-default:
    backgroundColor: "{colors.marigold}"
    textColor: "{colors.ink}"
  hill:
    backgroundColor: "{colors.tomato}"
  art-tomato-deep:
    backgroundColor: "{colors.tomato-deep}"
  art-marigold-deep:
    backgroundColor: "{colors.marigold-deep}"
  art-moss-ground:
    backgroundColor: "{colors.moss-ground}"
  art-teal:
    backgroundColor: "{colors.teal}"
  art-hair:
    backgroundColor: "{colors.hair-pink}"
  art-moon:
    backgroundColor: "{colors.moon}"
---

# 走不完的長畫 Endless Scroll Painting

## Overview

像攤開一本沒有頁碼的繪本。一位提燈的教授從夜裡的山丘出發，一路走到天亮。每件東西都有漏洞，漏出來的部分就鋪成他接下來要走的路。

**唯一的大膽是接縫：段落之間沒有分隔，只有上一件東西的流淌。** 字放得很大，直接寫在畫裡，沒有任何一塊底板。

適合有主角、有路程、能容忍一點荒唐的內容，例如服務流程、品牌故事、兒童內容、寵物與旅行。不適合資料密集或需要中途跳著讀的內容，因為樂趣在一路走完。

### 來源與狀態

- **狀態：** 視覺語言已確認；互動採風格原生原則，不寫死固定二元按鈕。
- **參考實作：** 本文件的 token 取自一份單檔 HTML 參考實作；兩者衝突時以本文件為準。
- **與實作的差異：** 參考版由一組固定按鈕讓發明醒來或蓋上防塵布。本文件保留兩種演出，改由直接觸碰畫中物件帶動，見 Components。
- **參考來源：** Veora Day 19，[Don't Board Me](https://dontboardme.com/)（UI 96／UX 95）。
- **取用的觀念：** 角色插畫、超大緊排標題、同色疊同色的大色塊接段、標題由下方旋轉 30 度升起。
- **來源限制：** 讀過原站的程式和樣式，沒有看過實際畫面，角色動畫檔的內容也不確定。角色、長畫、接縫和配色都是本作自訂。

## Colors

顏色屬於地形。一段的底色必須是上一段流下來的東西的顏色。

| 段落 | 底／字 | 這個顏色從哪裡來 |
|---|---|---|
| 開場 | `primary`／`paper` | 夜空，山丘是 `tomato` |
| 第一段 | `marigold`／`ink` | 圍巾把人帶進山腹 |
| 第二段 | `navy`／`paper` | 刻出來的路通進夜裡 |
| 第三段 | `butter`／`ink` | 燈塔照下來的光 |
| 第四段 | `water`，地面 `pink`／`ink` | 流出來的雨水 |
| 第五段 | `moss`／`paper` | 蝸牛走過長出的苔 |
| 結尾 | 同心圓日出，山丘 `tomato` | 電線接著太陽 |

| Token | 為什麼存在 | 何時用 | 何時不用 |
|---|---|---|---|
| `primary` #4B2142 | 比黑色溫暖的夜 | 開場夜空、頁面底 | 不放 `ink` 字 |
| `ink` #2B1630 | 所有墨線的顏色 | 描線、淺底上的字 | 不當大面積底色 |
| `paper` #FFF3DC | 紙白 | 深底上的字、手繪牌 | 不放在 `tomato`、`marigold` 上寫字 |
| `tomato` #E4472D | 首尾相接的山丘 | 山丘、圍巾紅線、屋頂 | 不放小字：`ink` 只有 4.16:1，`paper` 只有 3.65:1 |
| `marigold` #F5AE2D | 泥土與亮光 | 第一段、點亮的手繪牌 | 不放 `paper` 字 |
| `sky`、`peach` | 同色牌子會沉進背景 | 特定段落點亮的手繪牌 | 不當地形色 |
| `*-deep`、`teal`、`hair-pink`、`moon`、`moss-ground` | 明暗與配件 | 插畫 | 不進介面 |

## Typography

全頁只用 LXGW Marker Gothic，像麥克筆直接寫在畫上。它的逗號和句號容易混淆，所以標點另從 Noto Sans TC 取，並把它排在字體清單最前面。

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=LXGW+Marker+Gothic&display=swap">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@500&text=%EF%BC%8C%E3%80%82&display=swap">
```

`--u` 是畫布單位：桌面 `min(寬 ÷ 1440, 高 ÷ 790)`，直式 `min(寬 ÷ 750, 高 ÷ 1290)`。`sm` 是 375 × 812（`--u` 為 .5px），`xl` 是 1440 × 900（`--u` 為 1px）。

| Token | 桌面 | 直式畫面 | 用途 |
|---|---|---|---|
| `display` | 202 單位 | 256 單位 | 開場標題，直式拆兩行 |
| `name` | 180 單位 | 176 單位 | 名稱，拆兩行 |
| `title-end` | 118 單位 | 104 單位 | 結尾標題 |
| `score` | 88 單位 | 104 單位 | 關鍵數值 |
| `body` | 26 單位，至少 15px | 35 單位 | 說明、旁白、手繪牌（至少 17px） |
| `small` | 21 單位，至少 14px | 30 單位 | 日期、類別 |

粗體不由瀏覽器合成（`font-synthesis: none`）。每個字固定歪 -2 到 2.5 度，像手寫。

## Layout

一張連續的長畫，鏡頭黏在視窗上，捲動決定看到哪裡。桌面畫布寬 1440 單位、長約 9,100 單位；直式另畫一張 750 單位寬、長約 13,300 單位的構圖，不是縮放。

```text
|  夜空  月亮        教授      |
|~~~~~~ 圍巾滑下 ~~~~~~~~~~~~~|
| 名稱                [ 物件 ] |
| 一句話                       |
|~~~~~~ 刻出來的路 ~~~~~~~~~~~|
| [ 物件 ]              名稱   |
```

- 文字左右交替，左側起點 112 單位，右側起點 880 單位，寬 500 單位。
- 直式畫面字在上、畫在下，左邊 56 單位，寬 584 單位。

### 快慢節奏

以視窗高為單位：開場停 .45，每件物件前走 1.15，每個接縫走 1.25，結尾停 .45。物件前鏡頭幾乎停住，接縫時加速，所以教授看起來在趕路。

不得出現橫向捲動。

## Elevation & Depth

沒有投影。深度靠三件事：

- 色塊與墨線錯位 2.5 單位，像套印沒對準。
- 物件暗側用同色系深色排線，不用漸層。
- 前景地形蓋住後景，教授走在地形之上。

全畫面疊一層 300px 圖磚的紙紋。

## Shapes

- 所有輪廓都是過點曲線，墨線粗細隨方向變化。物件線寬 5，地面 7，接縫 12。
- 接縫的形狀取自材質：布繩、路、光束、水流、苔的毛邊、電線。每種只用一次。
- 手繪牌是略歪的四邊形，沒有圓角。只有焦點框圓角 14px。
- 沒有卡片。

## Motion & Micro-interaction

### Token

| Token | 什麼在動 | 做法 |
|---|---|---|
| `camera-follow` | 鏡頭追捲動 | 每秒速率 10 的指數追隨 |
| `turn-around` | 教授轉身 | 每秒速率 14 |
| `ink-boil` | 墨線抖動 | 每 200ms 換一張，共三張，不補間 |
| `wake-hop` | 物件睜眼跳起 | 壓扁、跳 92 單位、落地、小跳 30 單位 |
| `wake-burst` | 頭頂的驚醒線 | `scale` .6 → 1 |
| `sheet-drop` | 防塵布落下 | 從上方 240 單位、歪 -7 度落到定位 |
| `sheet-sink` | 被布壓一下 | 壓到 `scale(1.06, .9)` 再回來 |
| `plaque-tilt` | 手繪牌 | 滑過轉 2 度並放大到 1.04，按下轉 4 度沉 3px |
| `plaque-fill` | 手繪牌點亮 | 底色換成該段的亮色 |

`camera-follow` 與 `turn-around` 記的是走完 63% 的時間。

### 由捲動決定的動作

- 標題逐字從下方升起，同時由 30 度轉正，字與字錯開 .018 的進度。緩動是 `1 − (1 − t)^4`。
- 教授的位置與姿勢只由捲動算出：滑下圍巾、沿路走、掛在傘緣、坐著滑下光、划船、走過蝸牛的痕跡、抓著電線。倒捲時他會走回去。
- 接縫材質跟著他往前長，到達下一段時剛好鋪滿。

`prefers-reduced-motion: reduce` 時，同一張長畫直接當一般長頁，不黏住，墨線不抖，每段放一個定格的教授。

## Voice & Content Strategy

- **語氣：** 繪本旁白，正經地敘述荒唐的事。
- **項目說明：** 一句話，25 字以內。
- **接縫旁白：** 每個接縫一句，說明漏出來的是什麼，例如「昨夜的雨，今天下午才流完。」「蝸牛走過的地方，會先長苔。」
- **互動語彙：** 寫成對畫中角色做的小事，例如「戳戳它」「掀開布看看」「幫它蓋好」「拉一下圍巾」。每件用自己的說法，不共用一套詞。
- **結尾：** 「天亮了」「夜最長的一天，也走完了。」
- **狀態回饋：** 用故事講，例如「有兩件被你吵醒了，其他的還在睡。」
- **日期與數字：** 「2026 年 12 月 22 日」。
- **空狀態：** 教授坐在山丘上和「今天哪裡都不用去。」這是延伸，未經確認。

## Components

### 風格原生互動原則

走不完的長畫的互動核心是**戳畫裡的東西，它就活過來，而且會影響路上的人**：

1. **物件自己就是開關：** 每件東西一開始都在打瞌睡。戳它，它睜眼跳起來，教授回頭看一眼。再戳一次，防塵布從上方落下替它蓋好；捏住布角往上掀，它又醒了。醒、睡、蓋好是同一件東西的三個樣子，由觸碰依序帶出。
2. **接縫可以玩：** 每種接縫材質都對手勢有反應，而且反應符合材質。布會繃緊彈回，路會揚起沙，光會晃，水會盪開，苔會癢得縮起來，電線會讓太陽閃一下。
3. **山丘記得一切：** 結尾那排小物件保持被留下的樣子。在山丘上戳它，和在原處戳它是同一件事。

### 互動清單

| 觸碰對象 | 手勢 | 反應 | 狀態 |
|---|---|---|---|
| 打瞌睡的物件 | 點 | `wake-hop` 加 `wake-burst`，眼睛睜開 | 動態已有，直接點物件是延伸 |
| 醒著的物件 | 點 | `sheet-drop` 蓋上布，物件 `sheet-sink` | 動態已有，直接點物件是延伸 |
| 防塵布 | 往上拖 | 布跟手掀起，過半就飛走，物件醒來 | 延伸 |
| 圍巾 | 按住拉 | 繃緊，放手彈回，教授晃一下 | 延伸 |
| 水面、苔、光 | 滑過或點 | 該處盪開、縮起或晃動 | 延伸 |
| 結尾小物件 | 點 | 和原處同步切換 | 同步已有，直接點是延伸 |

延伸項目沿用上表已確認的動態 token，不另加新的曲線。

### 畫中物件

整件物件是一個 `<button>`，名稱寫「戳戳午睡陀螺」這類動作。

| 狀態 | 樣式 | 對畫面的影響 |
|---|---|---|
| 打瞌睡 | 閉眼，墨線照常抖動 | 無 |
| 滑過 | 睜開一隻眼 | 無 |
| 醒著 | 睜眼，頭頂有驚醒線 | 山丘上的分身也醒著 |
| 蓋好 | 防塵布罩住，露出腳 | 山丘上的分身也蓋著 |
| 鍵盤焦點 | 4px 目前文字色外框，外距 5px，圓角 14px | 鏡頭移到該段 |

目前狀態寫進 `aria-label` 或相鄰文字，不能只靠畫面。

### 手繪牌

插在地上的小木牌，用來替不容易發現的手勢寫一句提示，或放該段特有的動作。紙白底、墨線框，高 66 單位、至少 50px。一段最多一塊；物件自己會說明時就不放。

### 結尾山丘

五件物件排在山丘上，教授揮手。摘要放在 `aria-live="polite"`。

## Do's and Don'ts

**要**

- 新增一段時，先決定上一件漏出什麼材質。
- 讓教授在每段做不同的事。
- 直式畫面重畫構圖與路徑。
- 每個可以戳的東西都要有滑過或靜止時的小動作當暗示。
- 倒捲檢查一次，教授要能走回起點。

**不要**

- 不要寫死固定的是非二元決策按鈕（yes/no 按鈕對）；互動方式應隨內容與情境設計。
- 不要用分隔線、留白或漸層隔開段落。
- 不要重複使用同一種接縫材質。
- 不要把文字放進卡片或對話框。
- 不要用等寬向量線，也不要讓所有線條完全靜止。
- 不要讓教授長時間擋住文字。
