---
version: alpha
name: 顏色瀑布 Color Waterfall
description: 暖白中性外殼配不等高影像牆。介面幾乎無色，色彩全由內容供給，顏色本身就是搜尋入口。
colors:
  primary: "#201D19"
  secondary: "#6F6961"
  neutral: "#F8F6F2"
  shell: "#E9E5DD"
  shell-hover: "#DBD5CA"
  content:
    red: "#D94A2B"
    teal: "#0F4650"
    blue: "#A5C0CE"
    yellow: "#EFB526"
    green: "#3E6B3C"
typography:
  body-md:
    fontFamily: '"Hanken Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.7
  body-sm:
    fontFamily: '"Hanken Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.65
  meta:
    fontFamily: '"Hanken Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.7
  label-md:
    fontFamily: '"Hanken Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.7
  label-tab:
    fontFamily: '"Hanken Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1
  sm:
    headline-lg:
      fontFamily: '"Hanken Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 34px
      fontWeight: 500
      lineHeight: 1.2
      letterSpacing: 0.01em
    title-tile:
      fontFamily: '"Hanken Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 15px
      fontWeight: 500
      lineHeight: 1.45
  xl:
    headline-lg:
      fontFamily: '"Hanken Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 56px
      fontWeight: 500
      lineHeight: 1.2
      letterSpacing: 0.01em
    title-tile:
      fontFamily: '"Hanken Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 16px
      fontWeight: 500
      lineHeight: 1.45
rounded:
  image: 5px
  full: 99px
spacing:
  finder-gap: 4px
  finder-padding: 5px
  action-gap: 6px
  caption-top: 12px
  caption-bottom: 20px
  action-height: 40px
  finder-item: 42px
  dot: 24px
  foot-gap: 48px
  section-bottom: 72px
  tab-height: 52px
  tab-padding: 19px
  header-max: 680px
  sm:
    page-margin: 14px
    page-top: 92px
    gutter: 10px
    header-bottom: 36px
    action-padding: 13px
    finder-all-padding: 14px
    columns: 2
  md:
    columns: 3
  lg:
    columns: 4
  xl:
    page-margin: 32px
    page-top: 120px
    gutter: 18px
    header-bottom: 60px
    action-padding: 16px
    finder-all-padding: 18px
    columns: 5
motion:
  image-enter:
    duration: 900ms
    delay: 0ms
    timingFunction: ease
  image-hover:
    duration: 1100ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0.7, 0.2, 1)
  color-filter:
    duration: 500ms
    delay: 0ms
    timingFunction: ease
  dot-hover:
    duration: 350ms
    delay: 0ms
    timingFunction: ease
  state-change:
    duration: 250ms
    delay: 0ms
    timingFunction: ease
components:
  page:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
    padding: "{spacing.xl.page-margin}"
  headline:
    textColor: "{colors.primary}"
    typography: "{typography.xl.headline-lg}"
    width: "{spacing.header-max}"
  tile-image:
    rounded: "{rounded.image}"
  tile-title:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.title-tile}"
  tile-description:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.secondary}"
    typography: "{typography.body-sm}"
  color-finder:
    backgroundColor: "{colors.shell}"
    textColor: "{colors.primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.finder-padding}"
  color-finder-all-selected:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    height: "{spacing.finder-item}"
    padding: "{spacing.xl.finder-all-padding}"
  color-dot-red:
    backgroundColor: "{colors.content.red}"
    rounded: "{rounded.full}"
    size: "{spacing.dot}"
  color-dot-teal:
    backgroundColor: "{colors.content.teal}"
    rounded: "{rounded.full}"
    size: "{spacing.dot}"
  color-dot-blue:
    backgroundColor: "{colors.content.blue}"
    rounded: "{rounded.full}"
    size: "{spacing.dot}"
  color-dot-yellow:
    backgroundColor: "{colors.content.yellow}"
    rounded: "{rounded.full}"
    size: "{spacing.dot}"
  color-dot-green:
    backgroundColor: "{colors.content.green}"
    rounded: "{rounded.full}"
    size: "{spacing.dot}"
  pill-control:
    backgroundColor: "{colors.shell}"
    textColor: "{colors.primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    height: "{spacing.action-height}"
    padding: "{spacing.xl.action-padding}"
  pill-control-hover:
    backgroundColor: "{colors.shell-hover}"
    textColor: "{colors.primary}"
  pill-control-selected:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
  tab:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    typography: "{typography.label-tab}"
    height: "{spacing.tab-height}"
    padding: "{spacing.tab-padding}"
  pagination:
    backgroundColor: "{colors.shell}"
    textColor: "{colors.primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    height: "{spacing.action-height}"
    padding: "{spacing.xl.action-padding}"
---

# 顏色瀑布 Color Waterfall

## Overview

一面掛滿圖的牆，外框幾乎看不見。介面退到只剩暖白和淺灰米色，畫面上每一個鮮豔的顏色都來自內容。使用者不必先想關鍵字，看到喜歡的顏色就能從那裡開始找。

**記憶點只有一個：顏色是搜尋入口。** 點一個色點，整面牆只剩那個顏色亮著。

適合靈感收集、公園與城市地景圖鑑、作品庫、影像或商品瀏覽。不適合以長文為主的內容，也不適合影像本身灰暗或風格一致到沒有色差的素材。

### 來源與狀態

- **狀態：** 視覺語言已確認；互動採風格原生原則，不寫死固定二元按鈕。
- **參考實作：** 本文件的 token 取自一份單檔 HTML 參考實作；兩者衝突時以本文件為準。
- **參考來源：** [cosmos.so](https://www.cosmos.so)。取用的觀念是以色碼找圖、不顯示按讚數、寬螢幕五欄影像瀑布。
- **來源限制：** 讀到的是該站官方的文字說明（llms.txt）和第三方拆解的搜尋摘要，沒有看過實際畫面。「中性外殼、內容供色」來自本案需求描述，下列色值是本專案自訂，不是 Cosmos 的品牌色。

## Colors

顏色分成兩層，**絕對不能混用**：外殼色屬於介面，內容色屬於圖片。

### 外殼色

| Token | 為什麼存在 | 何時用 | 何時不用 |
|---|---|---|---|
| `primary` #201D19 | 暖黑，讓文字與已選狀態同源 | 標題、項目名稱、已選膠囊的底色 | 不當頁面底色 |
| `secondary` #6F6961 | 說明文字要退後，但仍可讀 | 一句話說明、日期、篩選結果、頁尾 | 不用在 `shell` 底上的小字，也不用在按鈕文字 |
| `neutral` #F8F6F2 | 像畫廊牆面的暖白，不搶色 | 頁面背景、已選膠囊的文字 | 不改成純白，會讓圖片邊緣變硬 |
| `shell` #E9E5DD | 可以按的東西需要一個面 | 色點列的底、情境膠囊控制項的底 | 不拿來包內容或做卡片 |
| `shell-hover` #DBD5CA | 滑過時的回應 | 只在 `shell` 元件的滑過狀態 | 不當靜態底色 |

介面沒有品牌強調色。「已選」用暖黑反白表示，這樣任何顏色的圖片旁邊都成立。

### 內容色 `content.*`

紅 #D94A2B、藍綠 #0F4650、淺藍 #A5C0CE、黃 #EFB526、綠 #3E6B3C。它們代表圖片的主色，只出現在三處：

1. 色點
2. 圖片載入前的底色，載入失敗時版面也不會塌
3. 篩選結果顯示的色碼文字（文字本身仍用 `secondary`）

換了內容，就從新圖片重新取色，色點維持 4 到 6 個，並且彼此一眼可分。上限來自手機：375px 寬時可用 347px，六個色點加「全部」約需 342px，七個就會溢出。內容色不可拿來當按鈕、標題或連結顏色。

## Typography

Hanken Grotesk 配 Noto Sans TC，兩者都乾淨、中性，不與圖片競爭。只用 400 和 500 兩種字重。

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Hanken+Grotesk:wght@400;500&family=Noto+Sans+TC:wght@400;500&display=swap">
```

| Token | 實際 CSS | 用途 |
|---|---|---|
| `headline-lg` | `clamp(34px, 4vw, 56px)`、500 | 頁面標題，每頁一個，置中 |
| `title-tile` | 16px、500，≤460px 改 15px | 項目名稱與短標，同一列 |
| `body-md` | 16px | 開場，最寬 30em，用 `text-wrap: balance` |
| `meta` | 15px | 日期與來源 |
| `body-sm` | 14px／1.65 | 圖下說明 |
| `label-md` | 14px | 色點列「全部」、情境膠囊、篩選結果、頁尾 |
| `label-tab` | 13px | 頂部分頁 |

標題刻意不大。這個風格的主角是圖，標題超過 56px 就搶戲。

## Layout

**密度中高，但圖下文字很少。** 由上而下：置中標題區、色點列、影像牆、頁尾。

### 標題區

最寬 680px，全部置中：日期、標題、開場、色點列、篩選結果。與影像牆相距 `clamp(36px, 5vh, 60px)`。篩選結果預留一行高度（1.7em），文字改變時牆面不跳動。

### 影像牆

```css
.wall{columns:4;column-gap:clamp(10px,1.2vw,18px)}
.tile{break-inside:avoid;margin-bottom:clamp(10px,1.2vw,18px)}
```

| 視窗寬度 | 欄數 |
|---|---|
| ≥1560px | 5 |
| 1181–1559px | 4 |
| 861–1180px | 3 |
| ≤860px | 2 |

- 圖片保留各自比例，高低不齊是重點，不要裁成一致。
- 水平與垂直間距相同，牆面才像一個整體。
- 牆上有兩種圖磚交錯：**主圖**有圖下文字與依情境設計的輕量膠囊（如視角切換、配置平面展開）；**局部**是同一件東西的放大裁切或色塊節奏，沒有文字。
- 局部圖要設 `aria-hidden`；主圖要有替代文字。
- CSS columns 的閱讀順序是逐欄往下。若順序很重要，改用依高度分配的 JavaScript 瀑布，視覺規則不變。

### 手機版（≤860px）

- 固定兩欄，不改成單欄。375px 寬時每欄約 168px。
- 頁面邊距 14px，欄距 10px。
- ≤460px 時情境膠囊左右內距縮為 13px，「全部」縮為 14px，確保操作列在窄欄內仍整齊不溢出。
- 沒有滑過狀態可用，所以文字和必要控制必須一直可見。

## Elevation & Depth

沒有陰影，沒有浮起的卡片。圖片直接貼在牆上，文字直接寫在牆上。

- 層次來自圖片本身的明暗與色彩。
- 可操作的面用 `shell` 這一階底色區分，僅此一層。
- 已選色點的雙環（3px `shell` 加 5px `primary`）是用 `box-shadow` 畫的實線環，沒有模糊，不算陰影。
- 導覽底色不透明，與頁面同色。

圖片可疊一層細顆粒：180px 的雜訊圖磚，`mix-blend-mode: overlay`、不透明度 .5。它讓平塗插畫有印刷感；素材是照片時請關掉。

## Shapes

- **圖片 5px**（`rounded.image`）：剛好去掉銳利感，看起來仍是圖片，不是卡片。不要加大。
- **控制元件 99px**（`rounded.full`）：色點列、情境膠囊、翻頁都是膠囊。色點為正圓。
- 圖片與控制元件的圓角差距很大是刻意的：方的用來看，圓的用來按。不要出現 8 到 24px 的中間值。

## Motion & Micro-interaction

| Token | 什麼在動 | 做法 |
|---|---|---|
| `image-enter` | 圖片進入視窗 | 先看到底色，圖再浮現；只換 `opacity`，每張一次 |
| `image-hover` | 滑過圖磚 | 圖在框內放大到 1.035，框不動 |
| `color-filter` | 點色點篩選 | 不符合的圖磚原地降到 .08 |
| `dot-hover` | 滑過色點 | 放大到 1.14 |
| `state-change` | 膠囊底色與視角狀態 | 換 `background-color` 與 `color` |

篩選時圖磚**留在原位變淡**，不重新排列。使用者因此記得每張圖的位置，也看得出那個顏色在牆上的分佈。

`prefers-reduced-motion: reduce` 時所有轉換立即完成，圖片不放大。

## Voice & Content Strategy

- **語氣：** 簡短、友善、不解釋介面。圖已經說話了。
- **用詞：** 「全部」與依主題命名的色系或圖面詞彙（例如「高塔滑梯」「飛行跑道」「立面／配置圖」）。不出現「讚」「熱門」「瀏覽次數」這類社群指標，也不寫死二元決策語彙。
- **項目說明：** 一句話，20 到 28 字。兩欄手機版會折成 3 行左右，再長就太擠。
- **篩選提示：** 未選「選一個顏色來找」；已選「黃 #EFB526 · 主題公園，3 張」。固定保留顏色名、色碼與張數。
- **空狀態：** 沒有任何圖的顏色不應出現色點，所以不會有空的篩選結果。整面牆沒有內容時寫「今天牆上是空的。」並附前一日連結。
- **日期與數字：** 「2026 年 12 月 22 日」。

## Components

`padding` 在規格裡只能是單一數值，此處代表左右內距；上下由固定高度決定。`color-finder` 例外，四邊都是 5px。

### 風格原生互動原則

顏色瀑布的互動核心是**色點原位篩選（Color-Dot Filtering）與中性膠囊圖面檢視**：

1. **顏色即入口：** 色點列是全頁最重要的控制器。點選色點時，非同色圖磚原地淡至 `.08` 並加上 `inert`，整面牆瞬間顯出該色系／類型在瀑布中的分佈位置。
2. **主圖情境膠囊：** 個別主圖下方可配置 1 至 2 顆中性膠囊（`pill-control`），用於切換該作品的視角或細節（例如「遊具立面／公園平面」切換、或依色系連動聚焦同類設施），保持牆面輕盈。
3. **禁止每格重複固定是非按鈕：** 影像牆講求流暢探索與色彩節奏，不應在每張圖下強塞千篇一律的二元決定按鈕。

### 色點列

- 外層：`inline-flex`、`shell` 底、99px 圓角、內距 5px、間距 4px，`role="group"` 並標示篩選用途。
- 「全部」：高 42px，左右 18px，預設為已選。
- 色點：觸控範圍 42px 寬高，中間的圓 24px。

| 狀態 | 樣式 |
|---|---|
| 預設 | 24px 實心圓 |
| 滑過 | 放大到 1.14 |
| 已選 | `box-shadow: 0 0 0 3px #E9E5DD, 0 0 0 5px #201D19` |

單選。再點一次已選的顏色回到「全部」。每顆是 `<button aria-pressed>`，`aria-label` 寫顏色名與對應主題。變淡的圖磚要加 `inert`，避免鍵盤走進看不見的控制項。篩選結果加 `aria-live="polite"`。

### 情境膠囊控制項（視角／圖層切換）

高 40px、左右 16px（≤460px 縮為 13px）、相距 6px、圓角 99px，只出現在需要檢視切換的主圖下方。

| 狀態 | 樣式 | 對圖磚的影響 |
|---|---|---|
| 預設 | `shell` 底、`primary` 字 | 顯示待機視角或模式 |
| 滑過 | `shell-hover` 底 | 無 |
| 已啟用 | `primary` 底、`neutral` 字 | 切換該主圖的視角（如立面轉配置平面）或顯示空間標註 |
| 鍵盤焦點 | 2px 目前文字色外框，外距 4px | 無 |

使用 `<button type="button" aria-pressed>`，必要時以視覺隱藏文字補充項目名稱。

### 圖磚

順序固定：圖、名稱與短標同列、說明、情境膠囊（選配）。圖下內距 `12px 2px 20px`，沒有外框和底色。圖容器設 `overflow: hidden`，並以該圖主色當底。

### 分頁標籤

頂部切換用的純文字標籤，13px，導覽高 52px，連結 `padding: 19px 0`。未選 `opacity: .66`，目前項為 1，加 1px 底線、偏移 7px，並設 `aria-current`。不做成膠囊，膠囊留給色點列與情境控制。手機版平均分佈，最多 6 個、每個 2 字。

### 翻頁

牆面底部置中一顆「再看一些」膠囊，尺寸與狀態同 `pill-control`，按下後圖磚接在牆後以 `image-enter` 浮現。不用頁碼，也不預設無限捲動，讓使用者能看到頁尾。

## Do's and Don'ts

**要**

- 讓介面維持無色，把所有鮮豔的顏色留給圖片。
- 每張圖都設定主色當底色。
- 保留圖片原本的比例，讓牆面高低錯落。
- 用暖黑反白表示已選。
- 以色點原位篩選與輕量情境膠囊（如立面／平面切換）帶動探索。

**不要**

- 不要寫死固定的是非二元決策按鈕（yes/no 按鈕對）；互動方式應隨內容與情境設計。
- 不要紫藍漸層，也不要替外殼加任何品牌色。
- 不要玻璃擬態，不要在圖上放半透明模糊面板。
- 不要把圖和文字一起包進圓角卡片加陰影。
- 不要把圖片裁成等高格子；那會變回一般模板。
- 不要在滑過時蓋上黑色漸層和白字。
- 不要顯示按讚數、熱門排序或使用者頭像。
- 不要替每種分類配一個彩色標籤。
- 不要把圖片圓角加大到 12px 以上。
- 不要在篩選時讓整面牆重新洗牌。
