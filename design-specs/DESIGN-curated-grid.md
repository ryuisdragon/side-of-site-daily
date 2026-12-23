---
version: alpha
name: 精選大圖 Curated Grid
description: 純黑底、低密度大圖、特粗大標與兩條可交叉篩選的標籤軸。介面只有黑白灰，圖捲到眼前才開始動。
colors:
  primary: "#FFFFFF"
  secondary: "#A3A3A3"
  neutral: "#000000"
  outline: "#555555"
typography:
  body-lg:
    fontFamily: 'Archivo, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.7
  body-md:
    fontFamily: 'Archivo, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.7
  note:
    fontFamily: 'Archivo, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.7
  label-axis:
    fontFamily: 'Archivo, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.7
  label-action:
    fontFamily: 'Archivo, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.7
  label-tab:
    fontFamily: '"Hanken Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1
  sm:
    display:
      fontFamily: 'Archivo, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 82.5px
      fontWeight: 900
      lineHeight: 1
      letterSpacing: -0.05em
    title-plate:
      fontFamily: 'Archivo, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 22px
      fontWeight: 500
      lineHeight: 1.35
  xl:
    display:
      fontFamily: 'Archivo, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 214px
      fontWeight: 900
      lineHeight: 1
      letterSpacing: -0.05em
    title-plate:
      fontFamily: 'Archivo, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 30px
      fontWeight: 500
      lineHeight: 1.35
rounded:
  none: 0px
spacing:
  outline: 1px
  axis-mark: 2px
  axis-padding: 9px
  caption-top: 18px
  axis-gap: 20px
  caption-column-gap: 24px
  action-height: 42px
  action-padding: 18px
  tab-height: 52px
  tab-padding: 19px
  section-bottom: 80px
  foot-gap: 88px
  sm:
    page-margin: 20px
    page-top: 88px
    column-gap: 20px
    row-gap: 48px
    axes-top: 48px
    plate-min: 320px
  xl:
    page-margin: 48px
    page-top: 112px
    column-gap: 40px
    row-gap: 88px
    axes-top: 96px
    plate-max: 760px
    columns: 12
motion:
  plate-enter:
    duration: 1200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.7, 0, 0.15, 1)
  image-hover:
    duration: 1400ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0.7, 0.2, 1)
  image-loop:
    duration: 5000ms
    delay: 0ms
    timingFunction: ease-in-out
  plate-dim:
    duration: 600ms
    delay: 0ms
    timingFunction: ease
  state-change:
    duration: 200ms
    delay: 0ms
    timingFunction: ease
components:
  page:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    typography: "{typography.body-lg}"
    padding: "{spacing.xl.page-margin}"
  display-title:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.display}"
  plate-image:
    rounded: "{rounded.none}"
    height: "{spacing.xl.plate-max}"
  plate-title:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.title-plate}"
  plate-description:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.secondary}"
    typography: "{typography.body-md}"
  axis-tag:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.secondary}"
    typography: "{typography.label-axis}"
    rounded: "{rounded.none}"
    padding: "{spacing.axis-padding}"
  axis-tag-selected:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
  axis-tag-mark:
    backgroundColor: "{colors.primary}"
    height: "{spacing.axis-mark}"
  control-switch:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    typography: "{typography.label-action}"
    rounded: "{rounded.none}"
    height: "{spacing.action-height}"
    padding: "{spacing.action-padding}"
  control-switch-outline:
    backgroundColor: "{colors.outline}"
    width: "{spacing.outline}"
  control-switch-active:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
  tab:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    typography: "{typography.label-tab}"
    height: "{spacing.tab-height}"
    padding: "{spacing.tab-padding}"
  pagination:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    typography: "{typography.label-action}"
    rounded: "{rounded.none}"
    height: "{spacing.action-height}"
    padding: "{spacing.action-padding}"
---

# 精選大圖 Curated Grid

## Overview

像熄了燈的放映室。黑底上一次只出現一兩張很大的圖，圖下只有名稱、關鍵數值、一句話與依情境設計的極簡黑白切換鍵。圖捲到眼前才開始動，離開就停。

氣質是自信、直接、高對比。**大膽全花在圖的尺寸和標題的重量上，** 其餘介面只有黑、白、灰和 1px 線。

適合每次 3 到 12 件的精選、建築圖版、作品集、案例展示。圖要經得起放大。不適合縮圖品質參差、一頁數十件，或需要密集比較數據的場合。

### 來源與狀態

- **狀態：** 視覺語言已確認；互動採風格原生原則，不寫死固定二元按鈕。
- **參考實作：** 本文件的 token 取自一份單檔 HTML 參考實作；兩者衝突時以本文件為準。
- **參考來源：** [recent.design](https://recent.design)，前身是 Godly。取用的觀念是預覽會動，使用者點進去之前就看得到作品的動態。
- **來源限制：** 製作時打不開該站，依據是第三方文章的搜尋摘要，沒有看過實際畫面。「低密度大圖、標籤軸拆解」來自本案需求描述。純黑底是本專案的決定，沒有證據顯示該站使用深色介面。

## Colors

介面沒有任何彩色。所有顏色來自圖。

| Token | 為什麼存在 | 何時用 | 何時不用 |
|---|---|---|---|
| `neutral` #000000 | 純黑讓圖的邊緣消失、色彩最飽和 | 頁面背景、啟動切換鍵的文字 | 不改成偏藍或偏灰的近黑色 |
| `primary` #FFFFFF | 最高對比，給重要的字和已選狀態 | 標題、名稱、數值、已選標籤與啟動切換鍵 | 不用在長段說明，會刺眼 |
| `secondary` #A3A3A3 | 圖說要讓位給圖 | 說明、日期、未選標籤、頁尾 | 不用在儀器切換鍵的文字 |
| `outline` #555555 | 控制項需要可見的邊界，但不能比圖亮 | 儀器切換鍵的 1px 內框 | 不用在文字（對比不足），不用來框住圖 |

`primary` 在這份文件是白色，因為它是深色介面的主要前景色。

已選或啟動狀態不使用強調色，以整顆反白表示。需要新增狀態時，先在黑、白、灰和線之間解決。

圖片載入前要有底色，取該圖的主色；它屬於內容，不是介面 token。

## Typography

Archivo 負責拉丁字與數字，Noto Sans TC 負責中文。層級靠極端的重量差：標題 900，其餘 400 和 500。

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Archivo:wght@400;500;800&family=Hanken+Grotesk:wght@400&family=Noto+Sans+TC:wght@400;500;900&display=swap">
```

這組連結載入的 Archivo 最重是 800，所以標題若含拉丁字，會以 800 呈現，中文才是 900。參考版標題全為中文。若標題會出現英文，請加載 Archivo 900。

| Token | 實際 CSS | 用途 |
|---|---|---|
| `display` | `clamp(64px, 12.4vw, 214px)`，≤860px 改 `22vw` | 頁面標題，每頁一個 |
| `title-plate` | `clamp(22px, 2vw, 30px)` | 圖版名稱與關鍵數值 |
| `body-lg` | 17px | 開場，最寬 26em |
| `body-md` | 16px | 圖說，最寬 26em |
| `label-axis` | 16px | 標籤軸 |
| `label-action` | 15px | 儀器切換鍵、視角與時期控制、翻頁 |
| `note` | 15px | 頁尾，最寬 42em |
| `label-tab` | 13px Hanken Grotesk | 頂部分頁 |

`display` 在 `sm` 的 82.5px 是 375px 寬時 22vw 的換算值；`xl` 的 214px 是算式上限。標題不換行，以左側負邊距 `-.05em` 讓字的視覺邊緣對齊格線。這組算式以四個中文字為上限；五個字在手機約需 104vw，會溢出，必須縮短標題或重算 vw。

## Layout

**密度低，留白是黑色的。** 所有內容靠左，跟著同一組 7:5 分欄走。

### 頁首與標籤軸

```text
| 策展標題（7）                       | 日期、開場（5，貼底）   |
| 軸一 選項 選項 選項（7）            | 軸二 選項 選項 選項（5）|
```

兩列共用 `grid-template-columns: minmax(0,7fr) minmax(0,5fr)`，欄距 `clamp(20px, 2.4vw, 40px)`。標籤軸上方留 `clamp(48px, 8vh, 96px)`，下方只留 20px，讓它屬於圖而不是屬於標題。

### 大圖格線

12 欄，欄距同上，列距 `clamp(48px, 8vh, 88px)`。

| 順序 | 跨欄 | 高度 |
|---|---|---|
| 第 1 件 | 12 | `min(82vh, 56vw)` |
| 第 2 件 | 7 | `clamp(320px, 44vw, 760px)` |
| 第 3 件 | 5 | 同上 |
| 第 4 件 | 5 | 同上 |
| 第 5 件 | 7 | 同上 |

超過五件時，從第 6 件起重複 7、5、5、7 的節奏；若最後單獨剩一件，讓它跨 12 欄。

篩選後改變規則：剩一件時跨 12 欄並用第一件的高度；剩兩件以上時各跨 6 欄。

### 圖的取景

主體永遠完整入鏡，背景向外延伸填滿框。插畫用 `preserveAspectRatio="xMidYMid meet"` 加 `overflow: visible`，並把底色畫得比畫布大。照片或影片無法延伸背景時，用 `object-fit: cover` 並逐張設定 `object-position`，確認桌面橫幅與手機直幅都沒切到主體。

### 手機版（≤860px）

- 頁首、標籤軸、大圖全部單欄。
- 大圖改 4:5 直幅，最高 80vh。
- 圖說與儀器切換鍵各佔一整列。
- 左右邊距 20px，不得出現橫向捲動。

## Elevation & Depth

沒有陰影、沒有光暈、沒有疊層。黑底上的陰影本來就看不見，光暈則會立刻變成廉價的科技感。

前後關係只靠尺寸和明度：大的先看，白的先看，灰的後看。文字永遠在圖的下方，不壓在圖上。導覽是不透明的純黑，沒有底線。

插畫可疊一層細顆粒：180px 雜訊圖磚，`mix-blend-mode: overlay`、不透明度 .5。素材是照片或影片時關掉。

## Shapes

全部直角（`rounded.none`），包括圖、控制鍵、標籤。

- 儀器切換鍵是相連的矩形，共用中間 1px 框線，像暗房或測量儀器上的機械切換鍵。
- 已選標籤是 2px 底線，不是膠囊。
- 圖沒有外框，邊緣直接接黑底。

## Motion & Micro-interaction

| Token | 什麼在動 | 做法 |
|---|---|---|
| `plate-enter` | 圖第一次進入視窗 | `clip-path` 由上往下揭開，像拉起布幕，每張一次 |
| `image-loop` | 圖的內容 | 至少 30% 進入視窗才播放，離開就暫停 |
| `image-hover` | 滑過作品 | 圖在框內放大到 1.025 |
| `plate-dim` | 非焦點或對照層圖版 | 圖轉灰階並降到 .28 |
| `state-change` | 標籤、儀器切換鍵 | 換顏色與底色 |

`image-loop` 的 5 秒是參考版插畫的循環長度。動的是作品裡的一個細節，例如光束、氣流、尺度掃描，不是整張圖漂浮。若素材是影片，用 `muted loop playsinline` 並套用同樣的播放條件。

正式產品若使用影片或持續超過 5 秒的動態，應補上暫停鍵。

切換標籤時若瀏覽器支援 View Transitions，就用它交叉淡化；不支援就直接切換。`prefers-reduced-motion: reduce` 時停止所有循環，圖直接完整顯示。

## Voice & Content Strategy

- **語氣：** 簡潔、篤定。圖說是策展人的一句話，不是銷售文案。
- **項目說明：** 一句話，25 至 35 字以內，不重複圖上已經看得到的事。
- **標籤：** 每個 1 到 3 字的名詞。每條軸回答一個具體維度（例如「期別」「視角」「面向」）。
- **互動語彙：** 依展品特性設計具體切換詞（例如「正立面」「等角」「剖面」「2026 東側」「2031 全館」），標籤旁不寫數量，不寫「篩選」「分類」這類介面術語，也不預設固定二元詞彙。
- **狀態回饋：** 頁尾以單行 `secondary` 文字搭配 `aria-live="polite"` 反映目前檢視條件或跨期比較結果。
- **空狀態：** 透過停用無交集的標籤來避免。若整期沒有內容，寫「這一期還沒有精選。」並附上一期連結。
- **日期與數字：** 「2026 年 12 月 22 日」，關鍵數值用等寬數字對齊。

## Components

`padding` 在規格裡只能是單一數值，完整寫法如下。框線不在規格的元件屬性內，所以另立 `control-switch-outline` 和 `axis-tag-mark` 記錄線的顏色與粗細。

### 風格原生互動原則

精選大圖的互動核心是**雙軸策展與儀器式檢視切換**：

1. **交叉標籤軸（Cross-Filtering Axes）：** 最多兩條軸、軸內單選、軸間取交集，無交集的標籤自動停用，格線跨欄比例隨篩選結果動態重排（1 件跨 12 欄、多件跨 6 欄）。
2. **儀器式相連切換鍵（Instrument Switch Strip）：** 圖版下方的直角相連鍵用於切換內容本身的狀態——例如多視角圖面（正立面／等角／剖面）、年份比較（2026 vs 2031）、或內部配置分層探索。鍵數隨情境決定（2 至 4 鍵皆可），反白即表示目前檢視狀態。
3. **不預設固定二元評分按鈕：** 黑底大圖邀請的是放大觀察與條件交叉檢閱，互動應直接改變圖版畫面與數據，而非反覆詢問使用者是非題。

### 標籤軸

- 每條軸是一個 `role="group"`：先放灰色軸名，再放標籤，間距 20px，可換行。
- 標籤 `padding: 9px 0`，用 `<button aria-pressed>`。
- 軸內單選，軸間取交集。再按一次取消。

| 狀態 | 樣式 |
|---|---|
| 未選 | `secondary` 文字 |
| 滑過 | `primary` 文字 |
| 已選 | `primary` 文字，2px 白色底線（`box-shadow: inset 0 -2px #fff`） |
| 停用 | `disabled`，不透明度 .4。用於與另一軸沒有交集的標籤 |

最多兩條軸，每條最多約 6 個標籤。需要更多時，先檢查分類是否該合併。

### 儀器切換鍵（視角／年期／配置切換）

相連的等高直角矩形，高 42px、左右 18px，相鄰鍵以 `margin-left: -1px` 讓 1px 框線重疊。框用 `box-shadow: inset 0 0 0 1px`，避免改變尺寸。

| 狀態 | 樣式 | 對圖版的影響 |
|---|---|---|
| 預設 | 黑底、白字、`outline` 內框 | 顯示對應狀態待切換 |
| 滑過 | 內框轉白，並提到上層 | 無 |
| 已啟用 | 白底黑字 | 立即切換圖版視角、年份、分層配置或數據讀數 |
| 鍵盤焦點 | 2px 目前文字色外框，外距 4px | 無 |

使用 `<button type="button" aria-pressed>`，鍵數與選項名稱完全由該圖版的內容結構決定。

### 圖版

圖在上，圖說距圖 18px。圖說是兩欄格線（`1fr auto`，間距 4px × 24px）：名稱對關鍵數值，說明對儀器切換鍵。沒有外框和底色。整塊用 `<article>`。

### 分頁標籤

頂部切換用的純文字標籤，13px，導覽高 52px，連結 `padding: 19px 0`。未選 `opacity: .66`，目前項為 1，加 1px 底線、偏移 7px，並設 `aria-current`。手機版平均分佈，最多 6 個、每個 2 字。

### 翻頁

最後一件作品下方放「上一期」「下一期」兩顆相連的矩形，樣式與儀器切換鍵的預設和滑過狀態相同，靠左。沒有前後期時只顯示存在的那顆。不用頁碼和圓點。

## Do's and Don'ts

**要**

- 一個畫面最多出現兩張圖，讓圖夠大。
- 用 7:5 錯位製造節奏，不要全部等寬。
- 確認每張圖在橫幅和直幅都保有完整主體。
- 停用沒有結果的標籤，不讓使用者走進空頁。
- 讓標籤軸與儀器切換鍵直接驅動圖版的視角、年期或分層變化。

**不要**

- 不要寫死固定的是非二元決策按鈕（yes/no 按鈕對）；互動方式應隨內容與情境設計。
- 不要紫藍漸層、霓虹光暈或任何發光邊緣。
- 不要玻璃擬態，不要在圖上疊模糊面板。
- 不要圓角卡片加陰影，不要替作品加灰底容器。
- 不要加螢光綠、朱紅這類單點強調色；黑底配一個亮色是常見的自動生成樣貌。
- 不要把文字壓在圖上，不要用黑色漸層墊字。
- 不要做成等大的三欄或四欄縮圖格。
- 不要把標籤做成膠囊或加上彩色圓點。
- 不要讓所有圖同時播放。
- 不要在標題上方加全大寫小標籤。
