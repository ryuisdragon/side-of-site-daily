---
version: alpha
name: 研究檔案 Research Archive
description: 素白底、細框方格、系統字體。圖、文字、頻道地位平等，意義來自彼此的連結，適合慢慢累積的研究。
colors:
  primary: "#222222"
  secondary: "#707070"
  tertiary: "#15740F"
  neutral: "#FFFFFF"
  line: "#D9D9D9"
typography:
  body-md:
    fontFamily: 'Arial, Helvetica, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.6
  body-lead:
    fontFamily: 'Arial, Helvetica, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.75
  channel-count:
    fontFamily: 'Arial, Helvetica, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
  label-tab:
    fontFamily: '"Hanken Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1
  sm:
    headline-path:
      fontFamily: 'Arial, Helvetica, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 23px
      fontWeight: 400
      lineHeight: 1.35
    channel-name:
      fontFamily: 'Arial, Helvetica, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 17px
      fontWeight: 400
      lineHeight: 1.4
    block-text:
      fontFamily: 'Arial, Helvetica, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 13px
      fontWeight: 400
      lineHeight: 1.65
  xl:
    headline-path:
      fontFamily: 'Arial, Helvetica, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 32px
      fontWeight: 400
      lineHeight: 1.35
    channel-name:
      fontFamily: 'Arial, Helvetica, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 23px
      fontWeight: 400
      lineHeight: 1.4
    block-text:
      fontFamily: 'Arial, Helvetica, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 14px
      fontWeight: 400
      lineHeight: 1.75
rounded:
  none: 0px
spacing:
  hairline: 1px
  link-padding: 3px
  action-padding: 9px
  caption-top: 10px
  index-row: 8px
  action-gap: 18px
  index-column-gap: 28px
  meta-bottom: 40px
  section-bottom: 72px
  page-top: 96px
  tab-height: 52px
  tab-padding: 19px
  meta-max: 1120px
  sm:
    page-margin: 16px
    column-gap: 12px
    row-gap: 30px
    block-padding: 11px
    meta-top: 32px
    columns: 2
  md:
    columns: 3
  lg:
    columns: 4
  xl:
    page-margin: 36px
    column-gap: 20px
    row-gap: 40px
    block-padding: 16px
    meta-top: 64px
    columns: 6
motion:
  frame-link:
    duration: 200ms
    delay: 0ms
    timingFunction: ease
  channel-open:
    duration: 250ms
    delay: 0ms
    timingFunction: ease
  channel-isolate:
    duration: 350ms
    delay: 0ms
    timingFunction: ease
components:
  page:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
    padding: "{spacing.xl.page-margin}"
  path-parent:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.secondary}"
    typography: "{typography.xl.headline-path}"
  path-current:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.tertiary}"
    typography: "{typography.xl.headline-path}"
  block:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.block-text}"
    rounded: "{rounded.none}"
    padding: "{spacing.xl.block-padding}"
  block-frame:
    backgroundColor: "{colors.line}"
    height: "{spacing.hairline}"
  block-frame-linked:
    backgroundColor: "{colors.primary}"
    height: "{spacing.hairline}"
  block-caption:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.secondary}"
    typography: "{typography.body-md}"
    padding: "{spacing.caption-top}"
  channel:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.tertiary}"
    typography: "{typography.xl.channel-name}"
    rounded: "{rounded.none}"
    padding: "{spacing.xl.block-padding}"
  channel-open:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.neutral}"
  channel-link:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.tertiary}"
    typography: "{typography.body-md}"
    padding: "{spacing.link-padding}"
  block-action:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.secondary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: "{spacing.action-padding}"
  block-action-active:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
  view-switch:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.secondary}"
    typography: "{typography.body-md}"
    padding: "{spacing.action-padding}"
  view-switch-selected:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
  tab:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    typography: "{typography.label-tab}"
    height: "{spacing.tab-height}"
    padding: "{spacing.tab-padding}"
  pagination:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.secondary}"
    typography: "{typography.body-md}"
    padding: "{spacing.action-padding}"
---

# 研究檔案 Research Archive

## Overview

一個還在進行中的研究，攤開在白紙上。圖、旁註、清單、頻道都是同樣大小的細框方格，沒有誰被設計成比較重要。介面刻意沒有表情，好讓人看見內容之間的關係。

**記憶點只有一個：頻道把方格串起來。** 停在一則上，同頻道的框線一起變深；點開頻道，不相關的都退到背景。

「無個性」是一種精確的選擇，不是還沒設計。它成立的條件是：對齊嚴格、間距一致、沒有任何多餘的樣式。

適合研究筆記、參考資料庫、長期收集、知識整理。不適合需要第一眼震撼、強力引導行動或品牌曝光的頁面。

### 來源與狀態

- **狀態：** 視覺語言已確認；互動採風格原生原則，不寫死固定二元按鈕。
- **參考實作：** 本文件的 token 取自一份單檔 HTML 參考實作；兩者衝突時以本文件為準。
- **參考來源：** [are.na](https://www.are.na)。取用的觀念是以 block 和 channel 為基本單位、一個 block 可同時屬於多個 channel、手機兩欄的慢節奏。
- **來源限制：** 製作時打不開該站，依據是對其[說明文件](https://help.are.na/docs/getting-started/blocks)與第三方評論的搜尋摘要，沒有看過實際畫面。白底、細框、Arial 來自本案需求描述與製作者既有認識，未經查證；有一篇評論提到其 iOS App 是深色介面。

## Colors

白紙、灰線、黑字，加一個只屬於頻道的綠。

| Token | 為什麼存在 | 何時用 | 何時不用 |
|---|---|---|---|
| `neutral` #FFFFFF | 純白，不替內容定調 | 整頁與所有方格的底 | 不換成米白或淺灰 |
| `primary` #222222 | 內文與「現在相關」的狀態 | 名稱、旁註、已啟用文字操作、連結中的框線 | 不用在未選的操作文字 |
| `secondary` #707070 | 大量輔助資訊需要一起退後 | 說明、路徑前段、欄位名、未選操作 | 不再調淺，白底上會低於 AA 對比 |
| `tertiary` #15740F | 綠色等於「頻道」，讓人一眼分辨容器與內容 | 頻道方格的框和字、頻道連結、路徑中的目前頻道 | 一般按鈕、成功訊息、一般連結、標記動作都不用 |
| `line` #D9D9D9 | 框要存在，但不能比內容先被看到 | 方格 1px 框、索引的分隔線 | 不用在文字 |

一般外部連結沿用文字色加底線。綠色若被當成通用強調色，頻道就失去辨識度。

## Typography

Arial 與 Helvetica 是刻意的：到處都有、不需下載、沒有性格。中文用 Noto Sans TC。只用 400 字重，全頁沒有粗體。

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Hanken+Grotesk:wght@400&family=Noto+Sans+TC:wght@400&display=swap">
```

| Token | 實際 CSS | 用途 |
|---|---|---|
| `headline-path` | `clamp(23px, 2.3vw, 32px)` | 路徑式標題，每頁一個 |
| `channel-name` | `clamp(17px, 1.6vw, 23px)` | 頻道方格內的名稱 |
| `body-lead` | 15px／1.75 | 開場，最寬 34em |
| `body-md` | 14px／1.6 | 名稱、說明、欄位、文內操作 |
| `block-text` | 14px／1.75，≤860px 改 13px／1.65 | 文字方格的內文 |
| `channel-count` | 13px | 頻道內的數量 |
| `label-tab` | 13px Hanken Grotesk | 頂部分頁 |

名稱和說明同樣是 14px，只靠黑與灰區分。不要替名稱加粗或放大。

## Layout

**密度中等，但完全均勻。** 沒有主打項目，也沒有跨欄方格。

### 頁首

1. 路徑標題：「研究庫 / **目前檔案**」，前段灰、後段綠，字重相同。
2. 三欄資訊列（`2fr 1.2fr 1fr`，最寬 1120px，欄距 `clamp(20px, 4vw, 64px)`）：開場、欄位表、檢視切換。
3. 欄位表用 `<dl>`，兩欄 `auto 1fr`，間距 2px × 18px，列出日期、檔案數、頻道數、目前檢視狀態。

資訊列上方留 `clamp(32px, 6vh, 64px)`，下方 40px。

### 方格檢視

```css
.blocks{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:40px 20px}
.box{aspect-ratio:1;width:100%;border:1px solid #D9D9D9;overflow:auto}
```

| 視窗寬度 | 欄數 | 間距（列 × 欄） |
|---|---|---|
| ≥1560px | 6 | 40px × 20px |
| 1181–1559px | 4 | 40px × 20px |
| 861–1180px | 3 | 40px × 20px |
| ≤860px | 2 | 30px × 12px |

- 框內永遠是正方形；圖說在框外下方，距離 10px。
- 圖在框內留 11% 內距，完整顯示，不裁切。
- 文字超過方格時在框內捲動，不撐高方格。可捲動的方格要能用鍵盤聚焦。
- 不同類型的方格交錯排列，不分區。

### 索引檢視

同一批方格變成目錄：框和圖消失，每則成為一列，下方 1px 線。桌面四欄 `1.1fr 2.2fr 1.3fr auto`（名稱與編號、說明、所屬頻道、關聯檢視），欄距 28px，上下各 8px。頻道方格變成一行綠字。檢視切換不改變順序，也不遺失目前的頻道隔離狀態。

### 手機版（≤860px）

- 維持兩欄。375px 寬時每格約 165px，文字方格內距 11px。
- 資訊列改單欄。索引每則改單欄堆疊。
- 不得出現橫向捲動。

## Elevation & Depth

完全平面，只有一層。沒有陰影、底色層次或浮出面板。

「靠近」用框線深淺表示：灰線是靜止，黑線是與目前項目相關，虛線是已折疊或次要對照。隔離頻道時，不相關的方格降到不透明度 .16，仍留在原位。

## Shapes

全部直角，框線固定 1px，不隨狀態變粗。

方格是唯一的形狀。框線的樣式帶有意義：

| 框線 | 意義 |
|---|---|
| 1px 實線 `line` | 一般方格 |
| 1px 實線 `primary` | 滑過，或與滑過的方格同頻道 |
| 1px 實線 `tertiary` | 頻道 |
| 1px 虛線 `line` | 次要參考或已收合比對 |

插圖是單一墨色線稿，畫布 400×400，線寬 1.8，讓它縮到 165px 仍看得清楚。內容若是照片，直接放原圖，不加濾鏡。

## Motion & Micro-interaction

這是所有風格裡動得最少的。**沒有任何進場動畫**，內容一開始就在那裡。

| Token | 什麼在動 | 做法 |
|---|---|---|
| `frame-link` | 滑過方格 | 它和同頻道方格的 `border-color` 一起變深 |
| `channel-open` | 點開頻道 | 頻道方格換成綠底白字 |
| `channel-isolate` | 不屬於該頻道的方格 | `opacity` 降到 .16 |

圖片不放大，方格不位移。`prefers-reduced-motion: reduce` 時所有變化立即完成。

## Voice & Content Strategy

- **語氣：** 平實、好奇、不下結論。旁註像研究者寫給自己的話。
- **旁註：** 一到兩句，提出觀察，不總結。
- **頻道名：** 3 到 6 字的描述，像隨手寫下的分類：「慢的東西」「夜裡還亮著」。不用制式分類詞，不加井號。
- **互動語彙：** 容器叫「頻道」，關係寫「見於 慢的東西、會出聲的」；檢視切換叫「方格」「索引」；方格內情境動作以研究工作命名（如「展開附註」「換視角」「比對原圖」），絕不寫死二元評分詞彙。
- **沒選上的也留下：** 列出未入選的參考項目名稱，因為檔案的價值在於完整。
- **狀態顯示：** 放在欄位表裡，直接陳述目前檢視模式或開啟中的頻道，並設 `aria-live="polite"`。
- **空狀態：** 空頻道寫「這個頻道還沒有東西。」不加插圖，不催促。
- **日期與數字：** 「2026 年 12 月 22 日」，數量寫「3 則檔案」。

## Components

`padding` 在規格裡只能是單一數值，完整寫法如下。框線不在規格的元件屬性內，所以另立 `block-frame` 與 `block-frame-linked` 記錄顏色與粗細。

| 元件 | 完整 CSS 尺寸 |
|---|---|
| `block`（文字） | `padding: 16px`，≤860px 改 11px |
| `block-caption` | `padding: 10px 0 0` |
| `block-action` | `padding: 9px 0`，相鄰距 18px |
| `view-switch` | `padding: 9px 0`，兩項相距 18px |
| `channel-link` | `padding: 3px 0` |

### 風格原生互動原則

研究檔案的互動核心是**索引切換（Index Toggle）、多對多頻道隔離與框線關聯連動**：

1. **方格 ↔ 索引無損切換：** 一鍵在空間方格與目錄索引間切換，保留相同資料與關聯狀態，讓讀者自由切換「看圖面」或「查目錄」。
2. **頻道隔離與同頻高亮：** 滑過任一方格，所有同頻道方格的 1px 框線同步加深；點開頻道方格或圖說頻道名，原地隔離該頻道內容，不相關方格淡至 `.16`。
3. **方格內輕量研究操作：** 若單一檔案需要互動（如切換圖面視角、展開來源註解或折疊對照），一律以低調的純文字動作處理，從不寫死二元決策按鈕。

### 方格與圖說

圖說順序固定：名稱與編號同列（名稱靠左、編號靠右）、說明、所屬頻道、情境操作（選配）。

### 頻道

頻道本身也是方格，混在內容之間。綠框，名稱在上、數量在下。

| 狀態 | 樣式 |
|---|---|
| 預設 | 白底、綠字、綠框 |
| 開啟 | 綠底白字；不屬於它的方格降到 .16 |
| 索引檢視中開啟 | 不填色，改為底線，偏移 4px |

用 `<button aria-pressed>`。一次只開一個，再按一次關閉。圖說裡的頻道名也能開啟同一個頻道，滑過出現底線。方格可同時屬於多個頻道，關聯必須是多對多。

### 方格文字操作（檢視／附註／比對）

純文字，與圖說同字級，刻意低調。

| 狀態 | 樣式 | 對方格的影響 |
|---|---|---|
| 預設 | `secondary` 文字 | 無 |
| 滑過 | `primary` 文字 | 無 |
| 已啟用 | `primary` 文字加底線，偏移 4px | 展開附註、切換圖面視角或轉為虛線框對照狀態 |
| 鍵盤焦點 | 2px 目前文字色外框，外距 4px | 無 |

使用 `<button type="button" aria-pressed>`，以視覺隱藏文字補充檔案名稱。

### 檢視切換

「方格」「索引」兩個文字按鈕，未選灰色，已選黑色加底線（偏移 5px）。不用圖示。

### 分頁標籤

頂部切換用的純文字標籤，13px，導覽高 52px，連結 `padding: 19px 0`。未選 `opacity: .66`，目前項為 1，加 1px 底線、偏移 7px，並設 `aria-current`。手機版平均分佈，最多 6 個、每個 2 字。

### 翻頁

這是所有風格中最自然使用頁碼的一種：檔案需要能回到確切位置。格線下方靠左放一列純文字「前一頁 1 2 3 後一頁」，間距 18px，`padding: 9px 0`。未選 `secondary`，目前頁 `primary` 加底線並設 `aria-current="page"`。不加框，不用綠色。

## Do's and Don'ts

**要**

- 讓每種內容都住在同樣大小的方格裡。
- 保持框線 1px、直角、間距一致；這個風格的質感全在精確。
- 綠色只給頻道。
- 讓使用者透過頻道隔離、框線高亮與方格／索引切換看見關聯。

**不要**

- 不要寫死固定的是非二元決策按鈕（yes/no 按鈕對）；互動方式應隨內容與情境設計。
- 不要紫藍漸層，也不要任何漸層。
- 不要玻璃擬態、模糊或半透明面板。
- 不要替方格加圓角、陰影或灰色底；那會立刻變回卡片模板。
- 不要放大某一格當主打，不要做跨欄的便當式排版。
- 不要換上有個性的字體，不要加粗標題。
- 不要替每種類型加圖示或彩色標籤。
- 不要用綠色表示成功、確認或一般互動按鈕。
- 不要加進場動畫、滑過放大或位移。
- 不要把旁註寫成說明文件或行銷標語。
