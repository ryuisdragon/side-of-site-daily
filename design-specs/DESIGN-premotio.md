---
version: alpha
name: 一鏡到底的燈 One-Take Lamp
description: 一張固定畫布演完整支短片。每一件物品的形狀邊界就是下一景的底色，捲動推鏡頭，倒捲就倒帶。
colors:
  primary: "#F3B72F"
  pine: "#123A33"
  pine-mid: "#184840"
  pine-light: "#1F574C"
  lamp-pale: "#FBE29A"
  beam: "#F9E3A0"
  beam-deep: "#EFCB66"
  red: "#C43C24"
  red-deep: "#8F2817"
  coral: "#DE6A45"
  ink: "#16231F"
  cream: "#F7F0DC"
  cream-shade: "#DDD0AE"
  on-red: "#FFF6E4"
  night: "#16314A"
  night-deep: "#0D2036"
  night-light: "#24486A"
  rain: "#BCD4CE"
  rain-deep: "#8DB3AA"
  brass: "#DFA22E"
  brass-deep: "#AE7420"
  brass-light: "#F3C865"
  wood: "#6B2E1C"
  moss: "#234A2E"
  moss-deep: "#19361F"
  water: "#D9F0E4"
typography:
  body-note:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 15.8px
    fontWeight: 500
    lineHeight: 1.7
  label-action:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 17px
    fontWeight: 700
    lineHeight: 1
  sm:
    display:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans TC", "PingFang TC", sans-serif'
      fontSize: 87px
      fontWeight: 400
      lineHeight: 1
    title:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans TC", "PingFang TC", sans-serif'
      fontSize: 69.8px
      fontWeight: 400
      lineHeight: 1
    score:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans TC", "PingFang TC", sans-serif'
      fontSize: 37.5px
      fontWeight: 400
      lineHeight: 1
    line:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 16px
      fontWeight: 500
      lineHeight: 1.7
  xl:
    display:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans TC", "PingFang TC", sans-serif'
      fontSize: 247.7px
      fontWeight: 400
      lineHeight: 1
    title:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans TC", "PingFang TC", sans-serif'
      fontSize: 158.4px
      fontWeight: 400
      lineHeight: 1
    title-tower:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans TC", "PingFang TC", sans-serif'
      fontSize: 135.4px
      fontWeight: 400
      lineHeight: 1
    title-end:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans TC", "PingFang TC", sans-serif'
      fontSize: 103.7px
      fontWeight: 400
      lineHeight: 1.08
    score:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans TC", "PingFang TC", sans-serif'
      fontSize: 63.4px
      fontWeight: 400
      lineHeight: 1
    line:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 20.9px
      fontWeight: 500
      lineHeight: 1.7
rounded:
  none: 0px
  action: 26px
spacing:
  action-height: 52px
  action-padding: 26px
  action-padding-dot: 46px
  action-border: 2px
  action-gap: 12px
  dot-size: 12px
  dot-left: 20px
  link-min-height: 48px
  sm:
    page-margin: 20px
    ruler-width: 44px
  xl:
    page-margin: 66.2px
    ruler-width: 64px
    ruler-height: 560px
motion:
  title-enter:
    duration: 1500ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 1.3, 0.4, 1)
  action-dot:
    duration: 500ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 1.25, 0.4, 1)
  action-ground:
    duration: 150ms
    delay: 0ms
    timingFunction: ease
  text-color:
    duration: 200ms
    delay: 0ms
    timingFunction: ease
  ruler-mark:
    duration: 450ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 1.6, 0.5, 1)
  ruler-jump-max:
    duration: 2600ms
    delay: 0ms
    timingFunction: cubic-bezier(0.65, 0, 0.35, 1)
components:
  scene-opening:
    backgroundColor: "{colors.pine}"
    textColor: "{colors.cream}"
    typography: "{typography.xl.display}"
    padding: "{spacing.xl.page-margin}"
  scene-gyro:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.ink}"
    typography: "{typography.xl.title}"
  scene-tower:
    backgroundColor: "{colors.beam}"
    textColor: "{colors.ink}"
    typography: "{typography.xl.title-tower}"
  scene-tower-mobile:
    backgroundColor: "{colors.night-deep}"
    textColor: "{colors.cream}"
    typography: "{typography.sm.title}"
  scene-rain:
    backgroundColor: "{colors.rain}"
    textColor: "{colors.ink}"
  scene-clock:
    backgroundColor: "{colors.red}"
    textColor: "{colors.on-red}"
  scene-moss:
    backgroundColor: "{colors.moss}"
    textColor: "{colors.cream}"
  scene-end:
    backgroundColor: "{colors.pine}"
    textColor: "{colors.cream}"
    typography: "{typography.xl.title-end}"
  item-line:
    typography: "{typography.xl.line}"
  item-score:
    typography: "{typography.xl.score}"
  item-note:
    typography: "{typography.body-note}"
  action:
    typography: "{typography.label-action}"
    rounded: "{rounded.action}"
    height: "{spacing.action-height}"
    padding: "{spacing.action-padding}"
  action-selected-on-light:
    backgroundColor: "{colors.red}"
    textColor: "{colors.on-red}"
  action-selected-on-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.ink}"
  action-dot:
    size: "{spacing.dot-size}"
  ruler:
    width: "{spacing.xl.ruler-width}"
    height: "{spacing.xl.ruler-height}"
  replay-link:
    textColor: "{colors.cream}"
    height: "{spacing.link-min-height}"
  art-pine-mid:
    backgroundColor: "{colors.pine-mid}"
  art-pine-light:
    backgroundColor: "{colors.pine-light}"
  art-lamp-pale:
    backgroundColor: "{colors.lamp-pale}"
  art-beam-deep:
    backgroundColor: "{colors.beam-deep}"
  art-red-deep:
    backgroundColor: "{colors.red-deep}"
  art-coral:
    backgroundColor: "{colors.coral}"
  art-cream-shade:
    backgroundColor: "{colors.cream-shade}"
  art-night:
    backgroundColor: "{colors.night}"
  art-night-light:
    backgroundColor: "{colors.night-light}"
  art-rain-deep:
    backgroundColor: "{colors.rain-deep}"
  art-brass:
    backgroundColor: "{colors.brass}"
  art-brass-deep:
    backgroundColor: "{colors.brass-deep}"
  art-brass-light:
    backgroundColor: "{colors.brass-light}"
  art-wood:
    backgroundColor: "{colors.wood}"
  art-moss-deep:
    backgroundColor: "{colors.moss-deep}"
  art-water:
    backgroundColor: "{colors.water}"
---

# 一鏡到底的燈 One-Take Lamp

## Overview

像一支沒有剪接的動畫短片。畫面從一盞提燈開始，鏡頭推進燈火，燈火的黃就成了下一景的牆。各景物件接連登場，最後鏡頭拉遠，回到同一盞燈。

**唯一的大膽是轉場：換景只能靠物品本身的形狀長大、翻面、掃過或落下。** 文字、互動控制和版面因此都保持平靜。

適合 3 到 7 件、有先後順序、每件都值得獨佔一個畫面的內容，例如每日精選、產品故事、年度回顧。不適合需要快速比較、搜尋，或內容每小時更新的場合，因為每一景和每個銜接都要單獨繪製。

### 來源與狀態

- **狀態：** 視覺語言已確認；互動採風格原生原則，不寫死固定二元按鈕。
- **參考實作：** 本文件的 token 取自一份單檔 HTML 參考實作；兩者衝突時以本文件為準。
- **參考來源：** Veora Day 41，[Premotio](https://app.premotio.com/?from=site)（UI 9.8／UX 9.5），官網本體 [premotio.com](https://premotio.com/)。
- **取用的觀念：** 一張固定畫布承載全部場景，捲動位置決定播放進度，標題以垂直拉伸進場。
- **來源限制：** 讀過原站的程式，沒有看過實際畫面。場景、插畫、銜接方式與彈簧參數都是本作自訂。

## Colors

每一景只有一個底色，底色必須來自前一景某件物品的顏色。

### 場景配色

| 場景 | 底 | 字 | 啟用觸發鍵底／字 |
|---|---|---|---|
| 開場 | `pine` | `cream` | `primary`／`ink` |
| 第一景 | `primary` | `ink` | `red`／`on-red` |
| 第二景（桌面） | `beam` | `ink` | `red`／`on-red` |
| 第二景（手機） | `night-deep` | `cream` | `primary`／`ink` |
| 第三景 | `rain` | `ink` | `red`／`on-red` |
| 第四景 | `red` | `on-red` | `primary`／`ink` |
| 第五景 | `moss` | `cream` | `primary`／`ink` |
| 結尾 | `pine` | `cream` | 無 |

### Token 用途

| Token | 為什麼存在 | 何時用 | 何時不用 |
|---|---|---|---|
| `primary` #F3B72F | 燈火，全片的線索 | 提燈、第一景底色、深底上的啟用觸發鍵 | 不當深底上的長段文字色 |
| `pine` #123A33 | 夜最長的一天，燈才顯得亮 | 開場與結尾底色 | 不用在中間景 |
| `beam` #F9E3A0 | 光束掃過後留下的牆 | 光束景桌面底色 | 不和 `primary` 並排當兩個底色 |
| `red` #C43C24 | 唯一的暖重色 | 第四景底色、淺底上的啟用觸發鍵 | 不用來表示錯誤 |
| `rain` #BCD4CE | 冷下來，讓聲波推開 | 第三景底色 | 不當文字色 |
| `moss` #234A2E | 地板下的暗處 | 第五景底色 | 不和 `pine` 相鄰出現 |
| `ink` #16231F | 淺底上的字 | 淺底標題、內文、框線 | 不放在 `pine`、`moss` 上 |
| `cream` #F7F0DC | 深底上的字 | 深底標題、內文、框線 | 不放在 `primary`、`beam` 上 |
| `on-red` #FFF6E4 | 紅底上比 `cream` 更亮 | 第四景的字、紅色觸發鍵的字 | 不用在綠底 |

名稱帶 `mid`、`deep`、`light`、`pale`、`shade` 的 token，以及 `coral`、`night`、`brass`、`wood`、`water`，都是插畫的明暗面，不進介面。

## Typography

WDXL Lubrifont TC 負責標題和關鍵數值，筆畫窄而高，拉伸進場時仍然清楚。Noto Sans TC 負責其餘文字。

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@500;700&family=WDXL+Lubrifont+TC&display=swap">
```

`sm` 是 375 × 812 的換算值，`xl` 是 1440 × 900。實作請用算式。

| Token | 桌面 CSS | 直式畫面 CSS | 用途 |
|---|---|---|---|
| `display` | `min(17.2vw, 31vh)` | `min(23.2vw, 17vh)` | 開場標題，每頁一個 |
| `title` | `min(11vw, 19.5vh)` | `min(18.6vw, 9.6vh)` | 單景主標 |
| `title-tower` | `min(9.4vw, 16.5vh)` | 同 `title` | 讓出斜向光束的主標 |
| `title-end` | `min(7.2vw, 13vh)`，行高 1.08 | `min(13vw, 8vh)` | 結尾標題 |
| `score` | `min(4.4vw, 7.6vh)` | `min(10vw, 5.4vh)` | 關鍵數值 |
| `line` | `clamp(17px, min(1.45vw, 2.6vh), 23px)` | `clamp(16px, 2.6vw, 24px)` | 一句話說明，最寬 21em |
| `body-note` | `clamp(15px, 1.1vw, 17px)` | 同左 | 註記與狀態句 |
| `label-action` | 17px | 同左 | 景內互動觸發鍵 |

標題同時受寬度和高度限制，所以矮視窗也不會壓到互動鍵。`title` 以五個中文字為上限。

## Layout

一層畫布，一層文字。畫布 `position: sticky` 釘住整個視窗，頁面總長 17.2 個視窗高。

```text
|<- 66 ->| 標題（一到兩行）              [ 物品 ]        | 標尺 |
|        | 一句話                                        |  64  |
|        | 關鍵數值                                      |      |
|        | [ 景內互動觸發鍵 ]                            |      |
```

### 停留點與標尺

七個停留點以視窗高為單位：0、2.75、5.75、8.45、11.15、14.15、17.2。停留點之間全是銜接，沒有空白段落。右側標尺寬 64px、高 `min(66vh, 560px)`，37 條刻度；點刻度直接推鏡跳轉到該景。

### 直式畫面（`max-aspect-ratio: 9/10`）

- 左右邊距 `clamp(20px, 4.6vw, 72px)`，375px 寬時為 20px。
- 文字在上、物品在下，標尺縮到 44px 寬。
- 光束景改用 `night-deep` 底，光束不再當文字的牆。
- 不得出現橫向捲動。

## Elevation & Depth

沒有陰影 token。深度由插畫自己的亮面和暗面畫出來，例如 `red` 對 `red-deep`、`brass-light` 對 `brass-deep`。

文字永遠在畫布上層，不加底板。全畫面疊一層顆粒：140px 圖磚，不透明度 .1，避免大色塊顯得像向量素材。

## Shapes

- 物品由圓、弧和直線組成，輪廓要能在縮成 80px 時認出來。
- 景內觸發鍵是高 52px、圓角 26px 的長圓形，內有 12px 圓點。
- 畫面本身沒有框，也沒有圓角（`rounded.none`）。
- 換景的邊界必須是物品輪廓：燈火的圓、器物的面、光束的斜邊、聲波的環、地板的水平線。

## Motion & Micro-interaction

### Token

| Token | 什麼在動 | 做法 |
|---|---|---|
| `title-enter` | 開場標題 | 逐字 `translateY(50%)` → 0、`scaleY(1.4)` → 1 |
| `action-dot` | 觸發鍵圓點 | 啟用時 `scale` 1 → 24 填滿按鈕，滑過時到 1.5 |
| `action-ground` | 觸發鍵底色 | 圓點填滿後接手 |
| `text-color` | 觸發鍵文字 | 跟著底色換成可讀的顏色 |
| `ruler-mark` | 標尺目前刻度 | 跳到新位置並略微過頭 |
| `ruler-jump-max` | 點標尺跳轉 | 時長是 `min(2600, 800 + 70 × 距離視窗高數)` ms，token 記上限 |

`title-enter` 的實作是衰減彈簧（k 5.4、ω 8.6）。各景標題由捲動帶動，逐字錯開 .09 的進度。

### 捲動、銜接與反應

- 追隨：臨界阻尼彈簧，ω = 18。所有場景狀態只由捲動位置算出，倒捲必須完整倒帶。
- 點按景內互動觸發鍵時，物品以彈簧反應（週期 600ms、阻尼比 .3）切換動作、光線或視角，或直接觸發推進下一景的形狀轉場。
- 每組相鄰場景使用獨立的形狀銜接（推進燈火、翻面、光束掃掠、聲波推開、擺錘穿過地板），絕不重複同一種轉場。

`prefers-reduced-motion: reduce` 或沒有腳本時，改成七個直向區塊，各配一張靜態畫面，順序和文字不變。

## Voice & Content Strategy

- **語氣：** 睡前說故事的人，句子短，不解釋笑點。
- **項目說明：** 一句話，25 字以內，說它做了什麼，不說它有多好。
- **互動語彙：** 依該景物件特性寫成短動詞或狀態詞（例如「點亮燈火」「翻面檢視」「推開下一景」「再巡一圈」），不寫「立即體驗」，也不寫死固定二元詞彙。
- **物品註記：** 可以有一個具體細節，例如「停在第 4,000 圈」。
- **結尾：** 「明天開始／夜會短一點」。
- **日期與數字：** 「2026 年 12 月 22 日」。
- **空狀態：** 沒有內容時只留提燈和一句「今天沒有新東西。」

## Components

### 風格原生互動原則

一鏡到底的燈的互動核心是**提燈導覽、形狀轉場與圓點展開式觸發**：

1. **捲動與標尺連續穿梭：** 捲動推演整支短片，右側 37 格標尺可即時跳轉任何一景且全程保留形狀過渡。
2. **圓點展開式景內觸發鍵：** 每個場景配置 1 至多個依該景故事客製的長圓形觸發鍵——點按時左側 12px 圓點如燈火般放大填滿鍵面，喚醒畫布上的物品動作、切換光影或視角，或主動推進到下一景的形狀邊界。
3. **以敘事動線取代制式評分：** 每一景的操作都是短片演出的一部分，絕不在每景下方制式貼上二元決策按鈕。

### 場景

每景是一個 `<article>`，內含名稱、說明、關鍵數值與景內互動觸發鍵。文字是真正的 HTML，不畫進畫布。

### 景內互動觸發鍵（圓點展開式控制）

`padding: 0 26px 0 46px`，左側 20px 處放 12px 圓點，2px 目前文字色外框，相鄰鍵相距 12px。

| 狀態 | 樣式 | 對物品與場景的影響 |
|---|---|---|
| 預設 | 透明底、場景文字色 | 等待觸發 |
| 滑過 | 圓點放大到 1.5 | 無 |
| 按下 | 整顆 `scale(.96)` | 無 |
| 已啟用 | 圓點填滿，使用該景已選配色 | 物品做一次彈簧反應、切換視角或推進轉場；結尾架同步呈現狀態 |
| 鍵盤焦點 | 目前文字色外框 | 無 |

使用 `<button type="button" aria-pressed>`，狀態變化摘要放在 `aria-live="polite"`。

### 標尺

37 條刻度，停留點的刻度較長，目前位置加圓點。每個停留點是可聚焦的連結。

### 結尾架

各景物件縮小排成一列，呈現互動後的姿態。下方是摘要和高度至少 48px 的「再巡一圈」。

## Do's and Don'ts

**要**

- 每次換底色都指得出是哪個物品的哪條邊。
- 倒捲檢查一次，確定每個銜接都能倒帶。
- 標題同時用 `vw` 和 `vh` 限制，矮視窗也要看得到互動鍵。
- 讓景內觸發鍵直接驅動該景物品演出、視角變化或燈火轉場。
- 新增場景時先決定銜接，再畫物品。

**不要**

- 不要寫死固定的是非二元決策按鈕（yes/no 按鈕對）；互動方式應隨內容與情境設計。
- 不要用淡入淡出、交叉溶接或漸層換景。
- 不要讓場景自己播放；畫面只回應捲動和互動觸發。
- 不要把文字放進底板、卡片或模糊面板。
- 不要在同一景用兩個底色。
- 不要讓所有元素淡入上移；標題只用垂直拉伸。
- 不要重複使用同一種銜接。
