---
version: alpha
name: 微縮工程模型 Emons
description: 五個建設基地做成同一座即時運算的霧面白色模型。鏡頭在同一個世界裡飛行，模型上的攤位、座席、公園與路段都照真實數量擺放。
colors:
  primary: "#C1121C"
  primary-dark: "#970C15"
  ink: "#25272B"
  ink-muted: "#5A5D63"
  surface: "#FFFFFF"
  paper: "#F3F1EF"
  ground: "#E7E4E2"
  ground-deep: "#DAD7D5"
  canvas-fallback: "#E5E1DE"
  rule: "#CFCBC8"
  rule-strong: "#B9B4B0"
  link-rule: "#9A9591"
  model-charcoal: "#3B3D42"
  model-charcoal-deep: "#2A2C30"
  model-slab: "#D3D0CE"
  model-hill: "#D6D3D0"
  model-tree: "#1C9C84"
  model-tree-deep: "#178772"
  model-glass: "#8C9498"
  model-river: "#BFD6D0"
  model-ribbon-warm: "#E9E2D8"
  model-light: "#FFDCA6"
typography:
  body:
    fontFamily: '"Familjen Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.7
  lead:
    fontFamily: '"Familjen Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.7
  logo:
    fontFamily: '"Familjen Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.7
  tag-meta:
    fontFamily: '"Familjen Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.3
  item-title:
    fontFamily: '"Familjen Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.3
  table-number:
    fontFamily: '"Familjen Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 28px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.01em
  sm:
    chapter-title:
      fontFamily: '"Familjen Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 39.75px
      fontWeight: 500
      lineHeight: 1.02
      letterSpacing: -0.01em
    section-title:
      fontFamily: '"Familjen Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 30.4px
      fontWeight: 500
      lineHeight: 1.12
      letterSpacing: -0.01em
    panel-title:
      fontFamily: '"Familjen Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 24px
      fontWeight: 500
      lineHeight: 1.12
    readout:
      fontFamily: '"Familjen Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 32px
      fontWeight: 500
      lineHeight: 1
      letterSpacing: -0.02em
    timeline-date:
      fontFamily: '"Familjen Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 28px
      fontWeight: 500
      lineHeight: 1.15
      letterSpacing: -0.02em
  xl:
    chapter-title:
      fontFamily: '"Familjen Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 77.76px
      fontWeight: 500
      lineHeight: 1.02
      letterSpacing: -0.01em
    section-title:
      fontFamily: '"Familjen Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 53.28px
      fontWeight: 500
      lineHeight: 1.12
      letterSpacing: -0.01em
    panel-title:
      fontFamily: '"Familjen Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 28px
      fontWeight: 500
      lineHeight: 1.12
    readout:
      fontFamily: '"Familjen Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 40px
      fontWeight: 500
      lineHeight: 1
      letterSpacing: -0.02em
    timeline-date:
      fontFamily: '"Familjen Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 33.84px
      fontWeight: 500
      lineHeight: 1.15
      letterSpacing: -0.02em
rounded:
  none: 0px
  segment: 3px
  control: 4px
  panel: 8px
  full: 9999px
spacing:
  lever-gap: 2px
  cell-gap: 3px
  lever-padding: 3px
  rail-gap: 6px
  button-gap: 8px
  grid-gap: 24px
  rail-size: 44px
  lever-key: 40px
  card-width: 304px
  panel-width: 408px
  timeline-rule: 6px
  timeline-dot: 20px
  sm:
    page-margin: 16px
    nav-top: 10px
    nav-height: 48px
    panel-padding: 14.4px
    band-y: 64px
    figure-gap: 36px
    touch-target: 44px
    road-cell: 36px
  xl:
    page-margin: 24px
    nav-top: 16px
    nav-height: 52px
    title-top: 92px
    panel-padding: 18px
    band-y: 104px
    hotspot: 36px
    road-cell: 104px
motion:
  camera-chapter:
    duration: 1200ms
    delay: 0ms
    timingFunction: cubic-bezier(.3,0,.2,1)
  camera-view:
    duration: 1000ms
    delay: 0ms
    timingFunction: cubic-bezier(.3,0,.2,1)
  model-state:
    duration: 1000ms
    delay: 0ms
    timingFunction: cubic-bezier(.3,0,.2,1)
  night-shift:
    duration: 1200ms
    delay: 0ms
    timingFunction: cubic-bezier(.3,0,.2,1)
  title-invert:
    duration: 800ms
    delay: 0ms
    timingFunction: cubic-bezier(.3,0,.2,1)
  disclosure:
    duration: 500ms
    delay: 0ms
    timingFunction: cubic-bezier(.3,0,.2,1)
  nav-underline:
    duration: 350ms
    delay: 0ms
    timingFunction: cubic-bezier(.3,0,.2,1)
  hover-fill:
    duration: 300ms
    delay: 0ms
    timingFunction: cubic-bezier(.3,0,.2,1)
  rail-fade:
    duration: 300ms
    delay: 0ms
    timingFunction: ease
  traffic-highway:
    duration: 60606ms
    delay: 0ms
    timingFunction: linear
  traffic-street:
    duration: 35714ms
    delay: 0ms
    timingFunction: linear
components:
  page:
    backgroundColor: "{colors.ground}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
  world-canvas:
    backgroundColor: "{colors.canvas-fallback}"
  nav-bar:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    height: "{spacing.xl.nav-height}"
  nav-logo:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.surface}"
    typography: "{typography.logo}"
    rounded: "{rounded.control}"
  nav-schedule:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.surface}"
    rounded: "{rounded.control}"
  chapter-title:
    textColor: "{colors.ink}"
    typography: "{typography.xl.chapter-title}"
  chapter-rail-item:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    height: "{spacing.rail-size}"
  chapter-rail-item-active:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.surface}"
  glass-panel:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.panel}"
    padding: "{spacing.xl.panel-padding}"
    width: "{spacing.panel-width}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.surface}"
    rounded: "{rounded.control}"
  button-primary-hover:
    backgroundColor: "{colors.primary-dark}"
    textColor: "{colors.surface}"
  button-alt:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.surface}"
    rounded: "{rounded.control}"
  model-lever:
    backgroundColor: "{colors.ground}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    padding: "{spacing.lever-padding}"
  model-lever-active:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.surface}"
    rounded: "{rounded.segment}"
    height: "{spacing.lever-key}"
  readout:
    textColor: "{colors.ink}"
    typography: "{typography.xl.readout}"
  view-tab:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink-muted}"
  view-divider:
    backgroundColor: "{colors.rule}"
  hotspot-icon:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.surface}"
    size: "{spacing.xl.hotspot}"
  hotspot-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.panel}"
    width: "{spacing.card-width}"
  site-tag-meta:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.tag-meta}"
  band-white:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.lead}"
  band-grey:
    backgroundColor: "{colors.ground-deep}"
    textColor: "{colors.ink}"
  band-red:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.surface}"
    typography: "{typography.xl.section-title}"
  band-charcoal:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
  timeline-date:
    backgroundColor: "{colors.ground}"
    textColor: "{colors.ink}"
    typography: "{typography.xl.timeline-date}"
  timeline-dot:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.full}"
    size: "{spacing.timeline-dot}"
  table-status-open:
    backgroundColor: "{colors.ground}"
    textColor: "{colors.primary-dark}"
  table-rule:
    backgroundColor: "{colors.rule-strong}"
  table-link-underline:
    backgroundColor: "{colors.link-rule}"
  model-volume:
    backgroundColor: "{colors.paper}"
  model-roof:
    backgroundColor: "{colors.model-charcoal}"
  model-person:
    backgroundColor: "{colors.model-charcoal-deep}"
  model-floor:
    backgroundColor: "{colors.model-slab}"
  model-terrain:
    backgroundColor: "{colors.model-hill}"
  model-tree-a:
    backgroundColor: "{colors.model-tree}"
  model-tree-b:
    backgroundColor: "{colors.model-tree-deep}"
  model-curtain-wall:
    backgroundColor: "{colors.model-glass}"
  model-water:
    backgroundColor: "{colors.model-river}"
  model-weave:
    backgroundColor: "{colors.model-ribbon-warm}"
  model-lamp:
    backgroundColor: "{colors.model-light}"
---

# 微縮工程模型 Emons

## Overview

像俯身看一張大桌子上的建築模型。霧面白的量體、單一的紅、炭灰屋頂、多面體的青綠樹、黑色小人，和一道偏長的柔影。使用者往下捲，鏡頭就在同一座模型裡從一個基地飛到下一個。

**大膽全花在一件事上：模型上的數字是真的數量。** 2,360 個攤位就排 2,360 個，15,500 席就放 15,500 張椅子。數字不是裝飾文字，是看得見、數得到的東西。

介面因此刻意安靜：白色小塊、4px 圓角、字重最多 500，不和模型搶。

適合：3 到 7 個有實體的主題（建築、工程、設施、產品線），每個有可以擺出來的數量。不適合：純文字內容、沒有形體的主題、每天更新的資訊。

### 怎麼讀這份文件

| 標記 | 意思 |
|---|---|
| 【實作】 | 數值直接取自核准的 `index.html`。沒有標記的數值一律屬於這類 |
| 【推導】 | HTML 裡沒有，是依這套風格補上的規則或建議 |
| 【缺口】 | HTML 目前沒做好，重做時要補 |

文件衝突時的順序：`index.html` 的行為 > 本文件 > `spec.md`。`spec.md` 寫於動工前，有幾處已被實作改掉，見下表。

### 核定與來源

- **核定實作：** 同資料夾的 `index.html`，單檔、零外部請求、字型內嵌。
- **參考來源：** `emons.de/en`。借用的是觀念：同一個微縮世界裡移動的鏡頭、方形加號熱點、編號軌、毛玻璃框、以數字取代形容詞。
- **來源限制：** 參考站只讀過原始碼和影片縮圖，沒有看過動態中的真實畫面。模型、色票、版面和文案都是重做的，沒有使用參考站素材。
- **本文件的驗證限制：** 數值由程式碼讀出並用腳本核算。撰寫環境沒有瀏覽器，所以沒有截圖比對；涉及「看起來如何」的描述是由程式碼推得。

| 項目 | `spec.md` 寫的 | 實際 HTML（以此為準） |
|---|---|---|
| 章名字級 | `clamp(2.5rem,5vw,6rem)`／1.05 | `clamp(2.5rem,5.4vw,6.25rem)`／1.02 |
| 段落標 | `clamp(1.75rem,3vw,3rem)` | `clamp(1.9rem,3.7vw,3.9rem)`／1.12 |
| 編號軌 | `01`–`05` | `1`–`5`，不補零 |
| 無 WebGL2 | 改用內嵌靜態圖 | 圖片陣列是空字串，只剩底色和文字【缺口】 |

### 整頁結構

| 順序 | 區塊 | 類型 | 高度（桌機／手機） |
|---|---|---|---|
| 0 | 序：五基地同框 | 舞台 | 135vh／115svh |
| 1 | 綠美圖 | 舞台＋白色資料段 | 260vh／230svh＋內容高 |
| 2 | 國際會展中心 | 舞台＋淺灰資料段 | 同上 |
| 3 | 東豐快速道路 | 舞台＋紅色資料段 | 同上 |
| 4 | 巨蛋（夜景） | 舞台＋炭色資料段 | 同上 |
| 5 | 美樂地計畫 | 舞台＋白色資料段 | 同上 |
| 6 | 開放時程 | 時程軸＋一覽表 | 內容高 |
| 7 | 頁尾 | 炭色，寫明哪些是示意 | 內容高 |

舞台是透明的，露出後面固定的 3D 畫布；資料段是不透明色塊，蓋過畫布。「透明舞台 → 不透明色塊 → 透明舞台」這個交替是整頁的節奏。

## Colors

三個主色加中性色。**紅只給「已經有的、可以按的、正在作用的」**：已通車路段、入口、座椅、作用中的按鍵。

### 介面色

| Token | 為什麼存在 | 何時用 | 何時不用 |
|---|---|---|---|
| `primary` #C1121C | 工程紅，唯一的強調 | 商標塊、主按鈕、作用中狀態、熱點、第三章色塊、立面標高線 | 不當警告色；不放在 `ground-deep` 上當文字 |
| `primary-dark` #970C15 | 紅的按壓與小字版 | 主按鈕 hover、表格「開放中」 | 不做大面積底色 |
| `ink` #25272B | 炭，帶一點藍 | 內文、標題、次按鈕、第四章底、頁尾 | 不在夜景上當文字 |
| `ink-muted` #5A5D63 | 次要資訊讓位 | 未選視角、地點牌小字、表頭 | 不用在紅底或炭底 |
| `surface` #FFFFFF | 介面塊比模型更白，才浮得出來 | 導覽列、軌、熱點、卡片、框、白色資料段 | — |
| `paper` #F3F1EF | 模型白，也是炭底上的文字色 | 量體；第四章與頁尾文字 | 不當介面塊底色 |
| `ground` #E7E4E2 | 桌面 | 頁面底、模型底板、分段鈕軌道、時程段 | — |
| `ground-deep` #DAD7D5 | 比桌面深一階 | 第二章資料段、模型上的步道 | 上面不放紅色小字 |
| `canvas-fallback` #E5E1DE | 畫布還沒畫好時不閃白 | `#gl` 的 CSS 底色 | 其他地方 |
| `rule`／`rule-strong`／`link-rule` | 三種細線 | 框內分隔／表格列線／表格連結底線 | 不當文字色 |

次按鈕 hover 是 `#000`。毛玻璃是 `rgba(255,255,255,.9)`。

### 模型色

| Token | 程式代號 | 用在哪裡 |
|---|---|---|
| `paper` | `C.W` | 量體、橋墩、柱、外皮、大多數城市方塊 |
| `ground`／`ground-deep` | `C.G`／`C.G2` | 底板／步道、道路 |
| `primary` | `C.R` | 護欄、Tree Gate、座椅、遊具、卡車 |
| `model-charcoal` | `C.K` | 屋頂、路面、看台階面 |
| `model-charcoal-deep` | `C.K2` | 小人、樹幹、車窗、車輪、隧道口內側 |
| `model-tree`／`model-tree-deep` | `C.T`／`C.T2` | 樹冠，兩色各半隨機；屋頂花園、路堤 |
| `model-glass` | `C.GL` | 帷幕牆 |
| `model-light` | `C.L` | 門廊、天窗；只在 3D 裡 |
| `model-river` | `C.RV` | 河面 |
| `model-slab` | `C.S` | 樓板、鋪面 |
| `model-hill` | `HL` | 山體 |
| `model-ribbon-warm` | — | 巨蛋兩組斜帶中的另一組，讓交錯看得出來 |

畫面色彩比例【推導】：白與灰約八成，青綠一成，炭色不到一成，紅色 3% 到 5%。第三章資料段的整片紅是刻意的例外，全頁只有一次。

天空與背景：白天的畫布清除色約 `#E9E5E4`，夜景約 `#40424B`。兩者由「地面反照率 × 光照」算出（`BG_DAY`、`BG_NIGHT`），**背景必須等於受光地面的顏色**，遠處地面才會無縫溶掉、看不到地平線。

### 對比（WCAG 2.x，腳本計算）

| 前景／背景 | 比值 | 判定 |
|---|---|---|
| `ink`／`surface` | 14.96 | 可用 |
| `ink`／`ground` | 11.82 | 可用 |
| `ink`／`ground-deep` | 10.44 | 可用 |
| `ink`／毛玻璃（後方全黑的最壞情況 `#E6E6E6`） | 11.99 | 可用 |
| `ink-muted`／`surface` | 6.60 | 可用 |
| `ink-muted`／`ground` | 5.22 | 可用 |
| `ink-muted`／`ground-deep` | 4.61 | 剛好過，不再調淡 |
| `ink-muted`／毛玻璃（最壞情況） | 5.29 | 可用 |
| `surface`／`primary` | 6.23 | 可用 |
| `surface`／`primary-dark` | 8.83 | 可用 |
| `paper`／`ink` | 13.28 | 可用 |
| `primary`／`ground` | 4.92 | 可用 |
| `primary-dark`／`ground` | 6.97 | 可用 |
| 白字／夜景背景 `#40424B` | 10.01 | 可用 |

**低於 4.5:1，有使用限制：**

| 配對 | 比值 | 限制 |
|---|---|---|
| `primary`／`ground-deep` | 4.35 | 只能用在 24px 以上，或 18.7px 以上粗體；小字改 `primary-dark` |
| `model-tree`／`surface` | 3.42 | 不當文字色，白字也不放在青色上 |
| `model-tree`／`ground` | 2.70 | 只當模型材質 |
| `primary`／`ink` | 2.40 | 紅與炭不互為文字與底。頁尾的紅色焦點框也落在這裡【缺口】，請改成白色 |
| `ink`／夜景背景 | 1.50 | 入夜時章名必須轉白 |
| 白字／白天背景 | 1.25 | 天亮時章名必須轉回 `ink` |
| 白／`ground`（分段鈕軌道、未完成的時程線） | 1.27 | 只當裝飾；狀態要另外靠紅底、圓點外框或文字說明 |
| `rule-strong`／`ground`、`rule`／`surface` | 1.62、1.61 | 只當分隔線 |
| `link-rule`／`ground` | 2.34 | 底線是輔助，連結文字本身是 `ink` |
| 紅底上的空心格框 `#F0C4C6`／`primary` | 3.98 | 圖形可用（高於 3:1），不當文字 |

章名直接壓在 3D 畫面上。上表是對地面的比值；若壓到炭色屋頂，`ink` 會掉到 2:1 以下。構圖時要讓左上角保持空地（見 Layout 的留白規則）。

## Typography

一個字族的感覺，兩套字：拉丁與數字用 Familjen Grotesk，中文用 Noto Sans TC。**只有 400 和 500 兩種字重。** 大小本身就是層級，不靠加粗。

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Familjen+Grotesk:wght@400;500&family=Noto+Sans+TC:wght@400;500&display=swap">
```

核准版把兩套字做成字集子集，以 base64 woff2 內嵌，CSS 名稱是 `Familjen` 和 `NotoTC`，中文依 `unicode-range` 切成五段。**子集只含頁面上用到的字；改文案就要重新產生子集**，否則新字會落到系統字型。字型堆疊順序固定是拉丁在前、中文在後，數字才會用到 Familjen。

`sm` 是 375px 寬的換算值，`xl` 是 1440px。實作請用算式：

| Token | 桌機 CSS | 860px 以下 | 行高／字距 | 用途 |
|---|---|---|---|---|
| `chapter-title` | `clamp(2.5rem,5.4vw,6.25rem)` | `clamp(2.25rem,10.6vw,3.5rem)` | 1.02／-.01em | 舞台章名 h2 |
| 時程標題 | `clamp(2.5rem,5.4vw,6.25rem)` | 同左 | 1.02／0 | 「什麼時候去得了」 |
| `section-title` | `clamp(1.9rem,3.7vw,3.9rem)` | 同左 | 1.12／-.01em | 資料段 h3 |
| `panel-title` | 1.75rem | 1.5rem | 1.12 | 序章框內 h1 |
| `readout` | 2.5rem | 2rem | 1／-.02em | 框內讀數的數字 |
| 里程大字 | 2.25rem | 1.75rem | 1.15 | 「5.5 公里」 |
| `timeline-date` | `clamp(1.4rem,2.35vw,2.5rem)` | 1.75rem | 1.15／-.02em | 時程日期 |
| `table-number` | 1.75rem | 同左 | 1.2／-.01em | 表格數字 |
| `item-title` | 1.5rem | 同左 | 1.3（路段步驟 1.4） | 圖說標、表格基地名 |
| 標高標籤 | 1.25rem | 1rem | 1.2 | 立面圖紅字 |
| `logo` | 1.125rem | 同左 | 1.7 | 商標 |
| `lead` | 1.0625rem | 同左 | 1.7 | 資料段導言，最寬 33rem |
| `body` | 1rem | 同左 | 1.7 | 其他文字 |
| `tag-meta` | .875rem | 隱藏 | 1.3 | 地點牌小字 |

規則：

- 標題 `text-wrap: balance`，段落 `text-wrap: pretty`。
- `b`、`dt`、`th`、`time`、`h1`–`h3` 都是 500；`dd` 是 400。
- 序章的 h1 只有 28px，**比章名小得多**。畫面才是主角。
- 標題內不挑字變色，標題上方不放小標籤。
- 數字用阿拉伯數字與千分位，和中文單位之間空一格。

## Layout

### 層級

| z-index | 元素 | 定位 |
|---|---|---|
| 0 | `#gl` 3D 畫布 | `fixed; inset:0`，高 `100lvh` |
| 1 | `main`、`footer` | `relative`，本身 `pointer-events:none`，內容再開啟 |
| 5 | 打開的熱點 | 在舞台內 |
| 20 | 編號軌 | `fixed`，左下 |
| 30 | 手機版打開的熱點卡 | `fixed`，底部 |
| 40 | 導覽列 | `fixed`，頂部 |
| 60 | 跳過導覽連結 | 聚焦時才出現 |

### 舞台

```
┌ 24 ───────────────────────────────────────────── 24 ┐
│16 [紅 台中建設|綠美圖 會展 東豐 巨蛋 美樂地  |炭 開放時程] 高 52
│
│ 章名（top 92px，left 24px）
│
│                 3D 世界，主體置中偏左
│                        [+ 熱點]
│                                     ┌ 毛玻璃框 408px ┐
│                                     │ 說明（約兩行）   │
│                                     │ [狀態|狀態|狀態]│
│                                     │ 2,360 個攤位…   │
│ [1][2][3 東豐快速道路][4][5]           │ 視角 視角 視角   │
└ 24 ────────────────────────────────────── 24 ───────┘
```

- 外層 `.stage` 高 260vh，內層 `.pin` 是 `sticky; top:0; height:100svh`。多出的 160vh 分成三段，每段對應一個視角。
- 毛玻璃框寬 `min(25.5rem, 100vw − 2×邊距)`，右下，距底 1.5rem。1440px 寬時佔 28%。
- **留白規則：** 左上（章名）與右下（框）是兩個固定的安靜區。鏡頭用投影偏移把主體往左推 2% 到 6% 視窗寬，讓出右下。每個鏡位都要檢查章名後面是地面，不是深色屋頂。

### 資料段

`padding: 6.5rem 1.5rem`，欄間距 1.5rem。五段各用不同版型，**這是避免看起來像模板的關鍵**。圖板的底色等於該段底色，圖沒有外框，直接從色塊裡長出來。

| 段 | 底色 | 版型 |
|---|---|---|
| 1 綠美圖 | `surface` | 導言列 7fr:5fr 底對齊 → 出血全寬立面（比例 3.1，上距 1.5rem，紅色標高線壓在圖上）→ 三等欄：俯視圖、規格表、外皮特寫（比例 1.12，上距 3.5rem） |
| 2 會展 | `ground-deep` | 12 欄，頂部內距 0。出血俯視圖（2.05）→ 文字佔第 1–5 欄、跨兩列 → Tree Gate 圖佔第 6–12 欄並往上疊 7rem（1.75）→ 卸貨口佔第 8–12 欄（1.7） |
| 3 東豐 | `primary` | 導言列 → 96 格里程條（高 6.5rem，間距 3px，上距 4rem）→ 41fr:55fr 兩段說明 → 四欄步驟圖（比例 .95，上距 4.5rem，圖比欄寬 1rem，彼此連成一片） |
| 4 巨蛋 | `ink` | 12 欄，頂部內距 0，列距 4.5rem。編織特寫佔第 1–7 欄並出血到左緣（1.12）→ 文字佔第 8–12 欄、底對齊 → 座席俯視佔第 1–5 欄（1.1）→ 正立面佔第 6–12 欄、底對齊（2.1） |
| 5 美樂地 | `surface` | 導言列 → 6fr:3fr:3fr 底對齊，大圖 1.45、兩張小圖 .74，上距 3.5rem |
| 6 時程 | `ground` | 大標 → 五等欄時程軸（上距 4rem）→ 全寬表格（上距 5rem） |

文字欄寬：導言 33rem、段落 30rem、圖說 26rem、頁尾 36rem。頁尾是 3fr:5fr:4fr。

### 斷點

| 條件 | 改變 |
|---|---|
| `max-width:1100px` | 導覽連結左右內距 .9rem → .55rem |
| `max-width:860px` | 邊距 1rem；導覽列高 3rem、距頂 .625rem，連結收進選單，列上顯示目前章名；編號軌隱藏；舞台 230svh（序章 115svh） |
| 同上，毛玻璃框 | 滿寬、距底 .75rem、內距 .9rem，改成不透明白底並取消模糊 |
| 同上，熱點 | 文字隱藏，只剩 44×44 加號；打開後變成固定在底部的卡 |
| 同上，資料段 | 內距 4rem 1rem；全部單欄，圖距 2.25–2.5rem。里程條改每列 24 格、高 2.25rem；步驟圖兩欄；時程軸轉直，紅線移到左側；表格去掉表頭，逐列堆疊 |
| 同上，圖板比例 | 立面 1.5、會展俯視 1、編織 .95、正立面 1.5、小圖 1.3 |
| 860px 以下且高 ≤720px | 說明字級 .9375rem，取消最小高度 |
| 視窗寬高比 < .95（由 JS 判斷） | 鏡頭改用直式構圖，見 Components 的鏡位 |
| 視窗短邊 < 600px | 陰影貼圖 2048 → 1024 |

說明區保留最小高度（桌機 3.4em、手機 6.8em），讀數保留 3rem／2.4rem，切換視角時框的高度才不會跳。

## Elevation & Depth

深度來自真的三維場景。介面塊幾乎沒有陰影：導覽列只有 `0 1px 0 rgba(37,39,43,.1)`，毛玻璃靠 `blur(28px)`，其他全平。

### 簽名技法：怎麼做出這座模型

照這個順序做，每一步都有可以確認的結果。

1. **建立座標。** x 向東、y 向上、z 向南。底板頂面是 y=0。五個基地放在同一個世界裡（位置見 Components），基地之間填滿低矮的城市方塊。
2. **長焦鏡頭。** 垂直視角 24°，接近等角但保留一點透視。視角一旦超過 35°，模型就會變成遊戲畫面。
3. **全部幾何由程式生成。** 只用方塊、柱、梁、稜柱、參數曲面、環、帶狀路面和二十面體。面法線是平的，不做平滑。
4. **材質只有平塗反照率。** 沒有貼圖、沒有高光、沒有反射。擴張網、帷幕牆分格、鑲板接縫都在片段著色器裡用 UV 算出來。
5. **一盞太陽。** 方向正規化自 `[-.62, .74, .34]`，也就是從西南偏西、仰角約 46° 照下來。陰影貼圖用 8 點圓盤取樣，每像素隨機旋轉，邊緣柔和。
6. **十六片天空。** 從半球 16 個方向各算一次可見度，存進 4×4 圖集，得到量體相接處與底層架空處的接觸陰影。**少了這一步，模型會像塑膠。** 圖集只在形體改變時重算。
7. **霧收邊。** 以鏡頭目標為圓心，水平距離從霧半徑的 62% 到 100%，漸變成背景色。看單一基地時，鄰居會自然淡掉；看全區時，霧半徑拉到 230。
8. **夜景只改光。** 太陽與環境光降到約 5%，巨蛋內部加一個暖色光源（中心半徑 17，每單位衰減 .13），帷幕牆亮燈。幾何和材質不變。
9. **半透明外皮最後畫。** 先做深度預渲染，再畫不透明物，接著是車輛與它的平面投影，最後以 alpha 混合畫擴張網。

### 材質代號

| 代號 | 名稱 | 做法 |
|---|---|---|
| 0 `matte` | 霧面 | 平塗 |
| 1 `veil` | 擴張網 | 菱形網目：UV × (2.6, 4.4)，兩組斜線取最小距離；線上不透明度 .95、孔 .34；遠看時收斂成均勻的 .62，避免摩爾紋 |
| 2 `lit` | 發光面 | 白天自發光 .1，夜晚 .9 |
| 3 `panel` | 鑲板 | 每單位一道接縫，壓暗 16% |
| 4 `curtain` | 帷幕牆 | 每格 1.3×1 分割，灰階隨機；約兩成格子亮暖光，入夜後全亮 |
| 5 `dash` | 虛線 | 每 2 單位切一半；用在西館預定地外框 |
| 6 `glow` | 夜間發光 | 只在夜晚；核准版定義了但沒有使用 |

### 形體群組

每個頂點帶一個群組編號（0–11）。著色器對每組套用「位移 xyz＋y 縮放」和「染色 rgb＋強度」。掀屋頂、鋪路、蓋西館、篩選設施，全部只改這兩個向量，不換模型。**這是所有模型互動的基礎。**

數量大的內容（2,360 攤位、15,500 椅子）放在獨立緩衝區，屋頂升起超過 .01 才畫。

### 圖板

資料段的 16 張圖不是圖檔，是同一個模型用**正投影**重新渲染後複製到 2D 畫布。背景色取自該段的 CSS 底色，並關掉霧，所以圖和色塊之間沒有邊界。進入視窗前 500px 才渲染，寬度上限 2400px。

## Shapes

| 圓角 | 用在哪裡 |
|---|---|
| `control` 4px | 導覽列、編號軌、按鈕、熱點、分段鈕軌道 |
| `segment` 3px | 分段鈕內的單鍵（比軌道小 1px，看起來才同心） |
| `panel` 8px | 毛玻璃框、熱點卡 |
| `none` | 資料段、圖板、里程格、表格 |
| `full` | 只有時程軸圓點 |

- 圖示只有一種：兩條 .9rem × 2px 的白線組成的加號，放在 2.25rem 的紅方塊裡。打開時轉 135° 變成叉。
- 線條粗細：分隔 1px，指示 2px，焦點 3px，時程 6px。
- 模型裡的樹是二十面體樹冠：近景細分一次（80 面），遠景 20 面。頂點半徑抖動 .86 到 1.10，樹高 .9 到 1.4 倍。**一定要看得到切面**，不能是圓球或錐形。
- 小人是兩個方塊加一個五角柱頭，高約 .35 單位，一律炭色。只給尺度感，不給表情。

## Motion & Micro-interaction

所有補間共用一條曲線 `cubic-bezier(.3,0,.2,1)`。慢起、快走、長收尾，像有重量的攝影機。JS 端用二分法解同一條貝茲，確保 CSS 與 3D 同步。

### Token

| Token | 什麼在動 | 做法 |
|---|---|---|
| `camera-chapter` | 換章飛行 | 方位、仰角、距離、目標、偏移、霧一起補間；中途距離多加 `sin(π·e) × 水平位移 × .9`，先拉高再落下 |
| `camera-view` | 同章換視角 | 同上 |
| `model-state` | 外皮、屋頂、路面、西館、設施 | 補間群組的位移、縮放與染色 |
| `night-shift` | 日夜 | 光照 0 ↔ 1，內部燈光同步 |
| `title-invert` | 章名變色 | `ink` ↔ 白 |
| `disclosure` | 熱點卡、編號軌文字 | `grid-template-rows` 或 `columns` 由 `0fr` 到 `1fr`；加號同步轉 135° |
| `nav-underline` | 導覽底線 | `scaleX(0 → 1)`，由左長出 |
| `hover-fill` | 底色變化 | 只換顏色，不位移、不浮起 |
| `rail-fade` | 編號軌出沒 | 舞台佔畫面不到 40% 時淡出 |
| `traffic-highway`／`traffic-street` | 車流 | 時長是走完一趟；2029 狀態路更長，速度 ×.62，約 97.8 秒 |

沒有任何錯開延遲。所有東西同時起、同時到，才像一台機器。

### 手勢對照

| 手勢 | 觸發 | 狀態改變 | 時間 | 觸控 | 減少動態時 |
|---|---|---|---|---|---|
| 捲到新章 | 新舞台成為可見面積最大者 | 鏡頭飛到該章目前的視角；日夜、導覽、軌同步 | 1200ms | 相同 | 直接到位 |
| 由資料段捲回舞台 | 舞台露出超過視窗高 30% | 先把鏡頭放在預備位（距離 ×1.45、仰角 +12°、方位 −22°），再飛進來 | 1200ms | 相同 | 直接到位 |
| 章內捲動 | 通過 1/3、2/3 | 換到第 2、3 個視角，說明文字同步 | 1000ms | 相同 | 直接到位 |
| 點視角 | 按下 | 捲動位置瞬間跳到該段中央，鏡頭補間過去 | 1000ms | 同，鍵高 44px | 直接到位 |
| 點模型狀態 | 按下 | 形體改變、讀數換字；鏡位不變 | 1000ms，日夜 1200ms | 同，鍵高 44px | 直接到位 |
| 拖曳 | 水平移動超過 5px | 方位每 px 轉 .28°，方向與手相反，像撥動模型；滑鼠垂直每 px .12°，偏移限 −20° 到 +30° | 即時，無慣性 | 只有水平旋轉；`touch-action: pan-y` 讓垂直滑動維持捲頁 | 保留 |
| 點熱點 | 按下加號 | 加號轉 135°，卡片展開；同時只開一張 | 500ms | 卡片改為底部固定 | 立即 |
| 關熱點 | 再按、點外面、Esc、換視角或換章 | 收合；Esc 會把焦點還給按鈕 | 500ms | 再按或點外面 | 立即 |
| 點地點牌（序章） | 按下 | 平滑捲到該章 | 瀏覽器決定 | 相同 | 瞬間跳到 |
| hover | 滑入 | 見各元件 | 300–350ms | 無，不放只有 hover 才看得到的資訊 | 立即 |

細節：

- 仰角最後一律限制在 4° 到 86°。拖曳偏移在換視角或換章時歸零。
- 方位補間走最短弧。
- 新補間從目前的值開始，連點不會跳。
- 視角按鈕跳捲後，會鎖定目標視角直到捲動位置吻合，避免被捲動判定搶走。
- 熱點位置每次重畫都用鏡頭矩陣投影到螢幕。超出邊界、被毛玻璃框擋住或壓到章名高度以上時隱藏；靠右 340px 內向左展開，靠下 330px 內向上展開。

### 減少動態、慢裝置、無 WebGL2

| 情況 | 行為 |
|---|---|
| `prefers-reduced-motion: reduce` | CSS 過渡 .01ms；鏡頭、形體、日夜時長 0；車流定格在固定時刻；內容與操作不減 |
| 慢裝置（多次單格超過 75ms） | 移動中解析度降到 .4，停下後補一張全解析度；車流停止 |
| 軟體渲染 | 陰影與天空取樣減半，所有補間直接到位 |
| 無 WebGL2 | 隱藏操作列、熱點與圖板，舞台縮成 100vh，保留文字、規格與表格。【缺口】HTML 的靜態圖是空的；重做時每章至少準備一張第一視角的 1600px 圖 |

解析度上限：`devicePixelRatio` 取到 2，總像素不超過 340 萬。畫面沒變就不重畫。

**不做：** 段落淡入上滑、卡片 hover 浮起、滾動視差、數字跳動計數、慣性旋轉、自動環繞。

## Voice & Content Strategy

- **語氣：** 站在模型旁邊的導覽員。指著東西說，不說形容詞。
- **句型：** 「看得到的事實」加「一個數字或一個因果」。每句不超過 40 字。
- **章名：** 只寫名字，不加副標。
- **資料段標題：** 一個可以查證的事實，不是口號。
- **狀態鈕：** 2 到 4 字的名詞、年份或動作，直接描述模型會變成什麼。
- **讀數：** `<b>數字</b>` 加一句補充。數字一定對得上模型。
- **不確定就說明：** 「目標」「預計」「約」不可省略；示意的部分寫在頁尾。
- **日期：** 內文「2026 年 11 月 23 日」，時程軸「2026.11.23」。

【實作】範例：

- 「2,360 個攤位，一格都沒少」
- 「量體抬離地面，站在細柱上。底下是開放的，從公園任何一側都能穿過去。」
- 「四處已經用得到，巨蛋還在蓋。模型上的攤位、座席、公園和路段，都照實際數量擺。」

【推導】套到別的主題：

- 「480 個車位，滿的塗紅」
- 「把屋頂拿掉，往下看就是 32 間教室。」

不要寫：「打造世界級地標」「引領城市未來」「震撼登場」。

| 章 | 資料段標題 | 這一章用數量證明什麼 |
|---|---|---|
| 1 | 最矮 12 公尺，最高 48 公尺 | 8 座量體，標高線對得上 |
| 2 | 2,360 個攤位，一格都沒少 | 59 × 40 格 |
| 3 | 9.6 公里，先走 5.5 公里 | 96 格中 55 格填滿 |
| 4 | 一上一下，像編藺草那樣 | 15,500 席、104 條斜帶 |
| 5 | 輪椅、推車和小孩，走同一條坡道上去 | 253 座公園、108 座公廁、707 件遊具 |

【推導】圖板沒畫出來時，保留 `aria-label` 與圖說，不放載入動畫。

## Components

### 風格原生互動原則

互動來自**操作一座實體模型**：掀開、覆上、推到某一年、只留下某一類、繞著看。

1. **狀態由內容決定。** 每章 2 到 4 個，名稱描述形體。不使用制式的是／否、喜歡／跳過按鈕對。
2. **按了一定要有東西在模型上動。** 只換文字的按鈕不要做。
3. **狀態與視角分開。** 上排改模型，下排改鏡頭，互不影響。
4. **每次操作都更新讀數**，說明現在看到的是多少。

### 導覽列

白底、4px 圓角、高 52px。左端紅色商標塊，中段五個章節連結，右端炭色「開放時程」。

| 狀態 | 樣式 |
|---|---|
| 連結 hover／目前章節 | 距底 .75rem、2px 紅線由左長出，350ms |
| 開放時程 hover | 炭 → 紅，300ms |
| 鍵盤焦點 | 3px `primary` 外框，外距 2px；夜景時舞台與編號軌改白框 |
| 手機 | 右側兩條橫線，打開時收成一條；選單連結高 3rem，目前章節文字轉紅 |

使用 `aria-expanded`、`aria-controls`、`aria-current`。

### 編號軌

五個 44×44 白塊，間距 6px，內含數字。目前章節變紅底白字，並向右展開章名。

```css
.rail{position:fixed;z-index:20;left:var(--pad);bottom:1.5rem;display:flex;gap:.375rem;transition:opacity .3s,visibility .3s}
.rail.off{opacity:0;visibility:hidden}
.rail a{display:flex;height:2.75rem;text-decoration:none;background:#fff;border-radius:4px;overflow:hidden}
.rail b{width:2.75rem;display:grid;place-items:center;transition:background .5s var(--e),color .5s var(--e)}
.rail span{display:grid;grid-template-columns:0fr;transition:grid-template-columns .5s var(--e)}
.rail em{font-style:normal;overflow:hidden;white-space:nowrap;display:flex;align-items:center;min-width:0}
.rail em::before,.rail em::after{content:"";flex:none;width:.85rem}
.rail a:hover b,.rail a[aria-current] b{background:var(--r);color:#fff}.rail a[aria-current] span{grid-template-columns:1fr}
```

### 毛玻璃框

由上而下固定四列：說明 → 狀態鈕 → 讀數 → 視角。序章則是標題 → 一句話 → 兩顆按鈕。

| 元件 | 預設 | hover | 作用中 |
|---|---|---|---|
| 狀態鈕 | `ground` 軌道，內距 3px，等寬分欄、間距 2px，鍵高 40px（手機 44px） | 白底 | 紅底白字、3px 圓角 |
| 視角 | `ink-muted`，左右間距 1.1rem，上方 1px `rule` | `ink` | `ink` 加 2px 紅底線 |
| 按鈕 | 紅或炭底白字，內距 .6rem 1rem | `primary-dark` 或 `#000` | — |

用 `<button type="button" aria-pressed>`，外層 `role="group"` 加 `aria-label`；讀數是 `aria-live="polite"`。

### 熱點與規格卡

```css
.tags{position:absolute;inset:0;pointer-events:none}
.spot{position:absolute;left:0;top:0;pointer-events:auto;will-change:transform}
.spot>button{display:flex;height:2.25rem;background:#fff;border-radius:4px;overflow:hidden;align-items:center;transform:translate(-1.125rem,-50%);transition:box-shadow .5s var(--e)}
.spot i{width:2.25rem;height:2.25rem;background:var(--r);position:relative;flex:none;transition:background .3s}.spot button:hover i{background:var(--rd)}
.spot i::before,.spot i::after{content:"";position:absolute;left:50%;top:50%;width:.9rem;height:2px;margin:-1px 0 0 -.45rem;background:#fff;transition:transform .5s var(--e)}.spot i::after{transform:rotate(90deg)}
.spot [aria-expanded=true] i::before{transform:rotate(135deg)}.spot [aria-expanded=true] i::after{transform:rotate(225deg)}
.spot button span{padding:0 .75rem;white-space:nowrap}
.spot.open{z-index:5}
.card{position:absolute;left:-1.125rem;top:1.375rem;width:19rem;display:grid;grid-template-rows:0fr;transition:grid-template-rows .5s var(--e),visibility .5s;visibility:hidden}
.card>div{overflow:hidden;min-height:0;background:#fff;border-radius:8px}.card>div>div{padding:.9rem 1rem 1rem}
.open .card{grid-template-rows:1fr;visibility:visible}
.spot.flipx .card{left:auto;right:calc(100% * -1 + 1.125rem)}.spot.flipy .card{top:auto;bottom:1.375rem}
.card dl{margin-top:.6rem}
.spot .pinline{display:none}
.hero .spot>button{height:auto;background:#fff;text-align:left;transform:translate(-50%,-100%)}
.hero .spot>button span{padding:.35rem .8rem .4rem;line-height:1.3;display:block}.hero .spot b{display:block}.hero .spot small{font-size:.875rem;color:var(--k2)}
.hero .spot>button::before{content:"";width:.375rem;align-self:stretch;background:var(--r);transition:width .3s var(--e)}.hero .spot>button:hover::before{width:.75rem}
.hero .spot .pinline{display:block;position:absolute;left:-1px;top:0;width:2px;height:2.25rem;background:var(--r)}
```

手機上打開的卡片（`max-width:860px`）：

```css
.spot.open{transform:none!important;position:fixed;inset:auto var(--pad) .75rem;left:var(--pad);z-index:30}.spot.open>button{transform:none;position:absolute;right:0;top:0;z-index:2;border-radius:0 8px 0 4px}.spot.open .card{position:static;width:auto}.spot.open .card>div>div{padding:1.1rem 1rem 1.3rem}.spot.open .card b{padding-right:3rem;display:block}
```

序章的地點牌是同一個元件的變體：左側 6px 紅條（hover 變 12px），兩行文字，下方一條 2px × 2.25rem 的紅色引線指到基地。

### 里程條

96 個 `<i>`，每格 100 公尺。預設是 75% 白的 1px 空心框；第 42 格起實心白，共 55 格。外層 `role="img"` 加完整 `aria-label`。

### 時程軸與一覽表

每欄上緣 6px 線：已完成 `primary`，未完成白。圓點 20px、白心、6px 外框：已完成紅，未完成 `ink`。一覽表四欄是基地、規模、特徵、現在；基地名連回章節。

### 五個基地的位置

| 基地 | 中心 x, z | 底板寬×深 | 陰影半徑 | 亂數種子 |
|---|---|---|---|---|
| muse 綠美圖 | −66, 34 | 64×56 | 44 | 11 |
| expo 會展 | 16, 38 | 88×64 | 55 | 23 |
| road 東豐 | −28, −42 | 148×64 | 80 | 37 |
| dome 巨蛋 | 100, 38 | 68×64 | 48 | 53 |
| park 美樂地 | 90, −42 | 76×64 | 50 | 71 |
| city 城市 | 0, 0 | 840×840 | 175 | 5 |

底板厚 .6，頂面 y=0。各基地比例尺不同：綠美圖 1 單位約 4 公尺，東豐是示意壓縮。使用固定種子的亂數（mulberry32），每次載入都一樣。以下座標都是基地內座標。

### 每個主題怎麼畫

**城市。** 每 13 單位一個街廓，內含 3×3 格、間距 3.5。離基地 3 單位內留空。中央密、外圍稀：密度隨距離 70 到 150 降到 0。方塊底 2.2–3.1，高 `(1.1 + 亂數² × 6.2) × (.4 + .6 × 密度)`。13% 換成兩棵樹，4.5% 炭色屋頂，四成有小屋突。城市永遠比主角矮、比主角素。

**綠美圖。** 八座量體，欄位是 x, z, 寬, 深, 底高, 頂高：

| 座 | x | z | 寬 | 深 | 底高 | 頂高 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | -11 | 3 | 12 | 11 | 1.5 | 7.5 |
| 2 | -1 | -5 | 11 | 10 | 2.5 | 12 |
| 3 | 10 | 1 | 12 | 11 | 1.5 | 8.5 |
| 4 | 0.5 | 7 | 11 | 9 | 1.1 | 3 |
| 5 | -18 | -6 | 9 | 9 | 2 | 5.5 |
| 6 | 19 | -7 | 9 | 8 | 2 | 10 |
| 7 | -8 | 11.5 | 8 | 7 | 1.5 | 4.5 |
| 8 | 14 | 10 | 9 | 8 | 1.5 | 6.5 |

每座：四周 12 根白色細柱（半徑 .075）→ 每約 1.55 單位一層樓板 → 核心筒 → 單數編號放書架（白與 45% 紅），偶數編號放展牆（炭與 30% 紅）→ 外層罩一個比樓板大 .9 的擴張網盒（群組 1）→ 上下收邊條。第 1、3、5、8 座的屋頂種 7 棵低面數樹，其他放機房。地面有一圈半徑 25 的環形步道、62 棵樹、34 個小人。掀開外皮＝群組 1 上升 13。

**會展中心。** 東館中心 (14, −5)，46×24，高 6。

- 攤位 59×40，奇偶列微錯位；34% 紅、16% 炭、50% 白，8% 加高。
- 南、西面帷幕牆，東、北面鑲板；南面 11 片白色立鰭；背面 7 個卸貨口，停 5 台卡車。
- 屋頂 5 跨波浪，炭色，每跨中央一條白色天窗（群組 2）；掀開＝上升 17。
- 西館中心 (−28, −5)，24 寬、3 跨（群組 3）。2026 狀態縮到地下，只留紅色虛線外框。
- Tree Gate 中心 (−9, 15.5)，26×13，頂高 9。紅色柱 4×2，間距 6.4×6.6，幹高 3.6。每柱 6 根主枝伸到半徑 1.5、高 6，各分兩叉（±.38 弧度）到半徑 3.1、高 9。頂棚是間距 1.7 的斜交格子梁，外框較粗。

```js
function hallRoof(m,cx,cz,w,d,h,g,bays){const N=bays*8,f=(u,v)=>{const a=(u*bays)%1,e=Math.sin(v*Math.PI);return[cx-w/2-1+u*(w+2),h+.9+Math.abs(Math.sin(u*bays*Math.PI))*1.5+e*.9,cz+d/2+1.6-v*(d+3.2)]};
m.surf(f,N,8,{c:C.K,g,cf:(i,j)=>i%8===3||i%8===4?(j>0&&j<7?C.W:C.K):C.K});
for(const v of[0,1])for(let i=0;i<N;i++){const a=f(i/N,v),b=f((i+1)/N,v);m.quad([a[0],a[1]-.55,a[2]],[b[0],b[1]-.55,b[2]],b,a,{c:C.W,g})}
for(const u of[0,1])for(let j=0;j<8;j++){const a=f(u-(u?1e-6:0),j/8),b=f(u-(u?1e-6:0),(j+1)/8);m.quad([a[0],h-.1,a[2]],[b[0],h-.1,b[2]],b,a,{c:C.W,g})}
for(let i=0;i<=bays;i++)m.box(cx-w/2-1+i/bays*(w+2),h+.75,cz,.35,.32,d+3.2,{c:C.W,g})}
```

**東豐快速道路。** 一條弧長參數化的中心線切成 96 段。

- 橋面半寬 1.55、厚 .42，炭色路面，白色中線；兩側紅護欄從 −.5 到 +.34。
- 第 1–13 段在山裡不畫；隧道口在 15.2 段，三層方框（炭、白、深炭）。
- 每兩段一座橋墩；第 36–45 段是路堤，青色斜坡。
- 前 41 段的橋面是群組 4。2026 狀態藏在 −9，只留橋墩和地面兩條紅線；2029 升到 0。
- 河寬半徑 `4.2 + 1.1 sin(.31x)`；兩片山體用橢圓丘相加，低於 .05 不畫面。城鎮方塊對齊 2.1 格線。
- 車輛行駛在已通車段：2026 狀態 26 台，2029 狀態 44 台。每五台一台卡車，兩端淡入淡出用縮放。會展前街另有 8 台。

```js
const SEG=96,OPEN0=41,rz=x=>5.5*Math.sin(x/21+.9)-1,riv=x=>-15+33*sstep(4,38,x);
const PATH=(()=>{const L=[0],N=2000,x=t=>-68+t*138;let l=0;for(let i=1;i<=N;i++){const a=x((i-1)/N),b=x(i/N);l+=Math.hypot(b-a,rz(b)-rz(a));L.push(l)}return s=>{const t=clamp(s,0,1)*l;let a=0,b=N;while(b-a>1){const c=a+b>>1;L[c]<t?a=c:b=c}const X=x((a+(t-L[a])/((L[b]-L[a])||1))/N),d=.05,g=(rz(X+d)-rz(X-d))/(2*d),n=Math.hypot(1,g);return{x:X,z:rz(X),tx:1/n,tz:g/n}}})();
const deckY=s=>{const k=s*SEG;return .5+2.9*sstep(15,24,k)-1.7*sstep(33,40,k)+2.2*sstep(44,53,k)-1.2*sstep(68,76,k)-2.1*sstep(86,95,k)};
const HL=hex('#D6D3D0');
function hillH(x,z){const e=(a,b,rx,rz_,h)=>{const d=Math.hypot((x-a)/rx,(z-b)/rz_);return h*Math.max(0,1-d*d)};const n=Math.sin(x*.9+z*.6)*.55+Math.sin(x*.37-z*.8)*.8;const h=Math.max(e(-52,1,15,24,10.5),e(-42,-12,14,16,7.5),e(-61,-16,14,15,8),e(-46,17,13,12,6.5));return h>.05?Math.max(0,h+n*Math.min(1,h/3)):0}
function hillN(x,z){const e=(a,b,rx,rz_,h)=>{const d=Math.hypot((x-a)/rx,(z-b)/rz_);return h*Math.max(0,1-d*d)};const n=Math.sin(x*.7+z*.5)*.6;const h=Math.max(e(48,-29,24,9,6.5),e(18,-30,20,8,5),e(68,-27,12,9,7),e(-14,-30,14,6,3.5));return h>.05?Math.max(0,h+n*Math.min(1,h/2)):0}
```

**巨蛋。** 平面是超橢圓（指數 2.5，半軸 21×17.5）。外殼由 `shell(角度, 高度比, 外推)` 定義。

- 兩組斜帶各 52 條，左旋右旋各一組，由底到頂扭轉 .95 弧度，44 段；往頂端收窄 25%。
- 上下交錯：徑向位移 `±.2 × cos(π × 交叉序號)`，兩組相反。**這是真的幾何，不是貼圖。** 兩組顏色差一點（`paper` 與 `model-ribbon-warm`）。
- 看台 34 排，第 19 排起是上層，抬高 .75、外移。座椅依各排周長分配到剛好 15,500，每排 16 區、區間留走道。每席是椅面加椅背兩片。
- 外殼、內襯、上下箍、頂蓋是群組 5；掀開＝上升 19。
- 入口在南側中軸：五階白階梯、紅色門框 7×3.2、內側暖光。72 棵樹、60 個小人。

```js
const SE=(t,a,b,n=2.5)=>{const c=Math.cos(t),s=Math.sin(t),k=(Math.abs(c)**n+Math.abs(s)**n)**(-1/n);return[c*k*a,s*k*b]};
const DA=21,DB=17.5;
function shell(t,v,off=0){const p=v*1.18-.16,r=Math.cos(Math.max(p,-.16))**.62,y=1.6+10.2*(Math.sin(Math.max(0,p))**.86)+(p<0?p*7:0),q=SE(t,DA*r,DB*r),nx=Math.cos(t)*Math.cos(p),nz=Math.sin(t)*Math.cos(p);return[q[0]+nx*off,y+Math.sin(Math.max(0,p))*off,q[1]+nz*off]}
```

```js
const N=52,TW=.95,nv=44;COUNTS.ribbons=N*2;
for(const dir of[1,-1])for(let k=0;k<N;k++){const t0=k/N*6.28318,wd=.052,dl=6.28318/N,pt=(v,s,extra)=>{const cr=2*TW*v/dl;return shell(t0+dir*TW*v+s*wd*dir*(1-.25*v),v,.2*dir*Math.cos(Math.PI*cr)+extra)};
for(let j=0;j<nv;j++){const a=j/nv,b=(j+1)/nv,A=pt(a,-.5,.05),B=pt(a,.5,.05),D=pt(b,.5,.05),E=pt(b,-.5,.05);m.quad(A,B,D,E,{c:dir>0?C.W:hex('#E9E2D8'),g:5});if(j%1==0){const F=pt(a,.5,-.05),G=pt(b,.5,-.05);m.quad(B,F,G,D,{c:C.S,g:5})}}}
for(const v of[0,.995])for(let i=0;i<96;i++)m.beam(shell(i/96*6.28318,v,.05),shell((i+1)/96*6.28318,v,.05),.17,4,{c:C.W,g:5});
```

**美樂地。** 後方 23×11 個公園格，間距 3.05×2.62，每格一到兩棵樹。

- 遊具 707 件：每格放 `round(剩餘件數 ÷ 剩餘格數)`，四種簡化造型輪流（滑梯、鞦韆、攀爬錐、翹翹板），群組 7。
- 公廁 108 座：`floor((i+1)×108/253) > floor(i×108/253)` 的格子才放，群組 8。公園底座與樹是群組 6。
- 篩選不是隱藏：把其他類染白，選中的那類染色並拉高（公園升 1.1、公廁高 2.2 倍、遊具高 1.5 倍）。
- 前景是放大的共融公園，超橢圓底板 34×12.4。內含紅色攀爬網罩（中心 −18, 17，半徑 5.4）、坡道塔、鞦韆架、大型公廁（24.5, 11.5）。
- 坡道塔中心 (2, 14.5)：四柱、兩層平台、紅色錐頂。坡道 40 段，從半徑 5.4 收到 3.5，升到 3.08，寬 1.2，兩側紅扶手。一座紅色螺旋管滑梯、一座白色直滑梯。

### 換成別的主題【推導】

1. 為每個主題選一個**可以數的東西**，算出精確數量，並用程式斷言。
2. 為每個主題選一個**別章沒有的形體動作**：掀、升、長出、染色、日夜。
3. 只用上述基本形重新建模。先做白色量體，再加一處紅、一處炭、一群青樹。
4. 每章訂三個視角：俯角 27–33° 的全貌、7–17° 的近景、第三個留給這章最特別的角度。
5. 不搬用這裡的八個白盒、編織巨蛋或 Tree Gate。它們屬於這五個主題。

### 鏡位

`az` 0° 是從南往北看，正值往東繞。`w` 是目標位置的可見寬度。`shift` 是投影偏移，單位是半個視窗，負 x 把主體往左推、正 y 往上推。換算距離：`d = w ÷ (2 × tan(12°) × max(寬高比, 1.3))`。

| 章 | 視角 | az | el | w | 目標 xyz | shift | 說明文字 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 序 | 全區 | 16 | 29 | 196 | [14,0,8] | [0,-0.02] | — |
| 序 | 全區（直式） | 14 | 46 | 172 | [14,0,6] | [0,0.26] | — |
| 綠美圖 | 鳥瞰 | 32 | 31 | 62 | [2,3,2] | [-0.04,0] | 八座白色量體高低錯開，最矮 12 公尺，最高 48 公尺。美術館和圖書館共用這一組建築，角落相接。 |
| 綠美圖 | 走進底層 | -24 | 11 | 36 | [2,4.2,5] | [-0.1,0.02] | 量體抬離地面，站在細柱上。底下是開放的，從公園任何一側都能穿過去。 |
| 綠美圖 | 看屋頂 | 58 | 58 | 56 | [1,4,1] | [-0.08,0] | 從上面看，幾座屋頂種了樹。白盒子之間留著空隙，光和風從那裡下來。 |
| 會展 | 鳥瞰 | -26 | 30 | 92 | [-4,2,2] | [-0.05,0.02] | 東館在 2026 年 3 月 23 日啟用。紅色頂棚是 Tree Gate，左邊紅虛線圍起來的是西館預定地。 |
| 會展 | Tree Gate | -34 | 10 | 42 | [-7,5,14] | [-0.12,0.02] | Tree Gate 是整座會展中心的門面。柱子像樹一樣往上分枝，撐起一大片格狀頂棚。 |
| 會展 | 卸貨側 | 152 | 27 | 72 | [8,2,-8] | [-0.05,0] | 模型把卸貨口放在背面：攤位的東西從這裡進，觀眾從另一面進。 |
| 東豐 | 全線 | 8 | 33 | 132 | [4,0,0] | [0,0] | 紅色護欄是已經能開的 5.5 公里，從東勢到石岡。左邊只有橋墩的 4.1 公里還在施工。 |
| 東豐 | 跨大甲溪 | 40 | 15 | 50 | [22,2,2] | [-0.08,0] | 路從溪的南岸轉向東南，越過大甲溪，再沿著河岸往東勢走。 |
| 東豐 | 隧道口 | 68 | 17 | 46 | [-40,3,2] | [-0.08,-0.02] | 西段先穿過山區隧道，出來後接高架。這一段打通，東勢就能直接接上國道四號。 |
| 巨蛋 | 鳥瞰 | -30 | 27 | 68 | [2,3,2] | [-0.05,0.02] | 隈研吾設計的扁圓外殼，用編藺草的手法做成格柵。入夜後，光從每個縫裡透出來。 |
| 巨蛋 | 入口 | 14 | 7 | 44 | [3,5,8] | [-0.12,0.03] | 走近看，斜帶一上一下穿插。入口壓低在中軸，紅色門框是整片白色編織裡唯一的重色。 |
| 巨蛋 | 俯看全場 | -14 | 60 | 62 | [2,3,0] | [-0.08,0] | 把外殼掀開，15,500 席圍著中央場地。上下兩層看臺，中間留一圈走道。 |
| 美樂地 | 鳥瞰 | -24 | 33 | 80 | [-1,0,3] | [-0.02,0] | 前面這座是放大的共融公園，後面 253 個小方格是全市的美樂地公園，一格一座。 |
| 美樂地 | 一起玩 | -22 | 17 | 36 | [2,3,16] | [-0.12,0.02] | 環形坡道一路繞上平台，輪椅和推車不用停在下面等。上去之後，兩座滑梯隨你選。 |
| 美樂地 | 陽光公廁 | 30 | 20 | 30 | [21,1.6,14] | [-0.12,0.02] | 陽光公廁讓自然光進到室內。模型用四扇天窗和大片高窗表現，門口與路面齊平。 |

直式畫面（寬高比 < .95）：`w × .66`，除以實際寬高比，水平偏移 0，垂直偏移 +.24，把主體推到框的上方。序章有獨立的直式鏡位。霧半徑是底板半寬 ×1.42（東豐 1.05、巨蛋 1.6），序章 230。

### 模型狀態

第一個是預設。`群組: [y 位移, y 縮放, 染色, 強度]`。

| 章 | 按鈕 | 群組設定 | 讀數 |
| --- | --- | --- | --- |
| 綠美圖 | 罩上外皮 | `1:[0,1]` | 8座量體罩著鋁擴張網 |
| 綠美圖 | 掀開外皮 | `1:[13,1]` | 58,000平方公尺，樓板和書架都露出來 |
| 會展 | 2026 年 | `2:[0,1]; 3:[-0.4,0]` | 2,360個攤位，容納 12,600 人 |
| 會展 | 2031 年 | `2:[0,1]; 3:[0,1]` | ＋西館預計 2031 年加入 |
| 會展 | 掀開屋頂 | `2:[17,1]; 3:[-0.4,0]` | 2,360個攤位全部擺在裡面 |
| 東豐 | 2026 年 | `4:[-9,1]` | 5.5 公里已通車，東勢至石岡 |
| 東豐 | 2029 年 | `4:[0,1]` | 9.6 公里全線通車目標 |
| 巨蛋 | 入夜 | `5:[0,1]; night:1` | 15,500席，目標 2030 年完工 |
| 巨蛋 | 白天 | `5:[0,1]; night:0` | 104條斜帶在模型上交錯 |
| 巨蛋 | 掀開外殼 | `5:[19,1]; night:0` | 15,500席，每一席都在 |
| 美樂地 | 全部 | `全部還原 [0,1]` | 253座公園、108 座公廁、707 件遊具 |
| 美樂地 | 公園 | `6:[1.1,1,#1C9C84,0.85]; 7:[0,1,#F3F1EF,1]; 8:[0,1,#F3F1EF,1]` | 253座共融公園 |
| 美樂地 | 公廁 | `6:[0,1,#F3F1EF,0.85]; 7:[0,1,#F3F1EF,1]; 8:[0.4,2.2,#C1121C,1]` | 108座陽光公廁 |
| 美樂地 | 遊具 | `6:[0,1,#F3F1EF,0.85]; 7:[0.9,1.5,#C1121C,1]; 8:[0,1,#F3F1EF,1]` | 707件共融遊具 |

### 熱點內容

| 章 | 位置 xyz | 名稱 | 說明 | 規格 |
| --- | --- | --- | --- | --- |
| 序 | [-66,13,34] | 綠美圖 | 約 58,000 平方公尺 | — |
| 序 | [24,11,34] | 國際會展中心 | 2,360 個攤位 | — |
| 序 | [-34,8,-40] | 東豐快速道路 | 9.6 公里 | — |
| 序 | [100,14,38] | 巨蛋 | 15,500 席 | — |
| 序 | [90,8,-42] | 美樂地計畫 | 253 座公園 | — |
| 綠美圖 | [-1,12.4,-5] | 最高的一座 | 量體高度從 12 公尺到 48 公尺，錯落排開。 | 量體：8 座；最高：48 公尺；最低：12 公尺 |
| 綠美圖 | [14,1,14.4] | 底層架空 | 細柱把量體抬起來，留出有遮蔭的半戶外空間。 | 柱：白色細柱；進出：四面皆可 |
| 綠美圖 | [-17,5,8.4] | 鋁擴張網 | 金屬板切口後拉開成菱形網目，遮陽，也讓建築看起來輕。 | 材料：鋁擴張網；效果：半透明 |
| 會展 | [24,8.6,-2] | 東館 | 2026 年 3 月 23 日啟用。 | 攤位：2,360 個；容納：12,600 人 |
| 會展 | [-9,9.4,20] | Tree Gate | 進場前的大頂棚，由樹狀柱撐起。 | 位置：展館前廣場；構造：分枝柱與格狀頂棚 |
| 會展 | [-28,1,-4] | 西館 | 東館隔壁的第二期。按「2031 年」可以先看它蓋好的樣子。 | 預計：2031 年 |
| 東豐 | [42,4,-3] | 東勢至石岡 | 2026 年 11 月 23 日通車。 | 長度：5.5 公里；現況：已通車 |
| 東豐 | [-44,5,3] | 隧道 | 豐原端由隧道穿過公老坪山區。 | 現況：目標 2029 年 |
| 東豐 | [-22,4,1] | 高架 | 出隧道後改走高架，跨過台 3 線。 | 現況：目標 2029 年 |
| 巨蛋 | [-16,8,9] | 藺編格柵 | 兩組斜帶交叉編織，靈感來自藺草編。 | 設計：隈研吾；構成：上下交錯的斜帶 |
| 巨蛋 | [0,3.4,20.6] | 主入口 | 大階梯接到低矮的門廊，再走進挑高的場館。 | 座席：15,500 席；目標完工：2030 年 |
| 美樂地 | [2,8,14.5] | 坡道遊戲塔 | 坡道、平台、滑梯連成一圈，不同能力的孩子一起上去。 | 全市遊具：707 件 |
| 美樂地 | [24.5,4.4,11.5] | 陽光公廁 | 讓自然光進到室內的公廁，是美樂地的固定項目。 | 全市公廁：108 座 |
| 美樂地 | [0,1,-14] | 全市公園 | 每一格代表一座共融公園。 | 公園：253 座 |

### 圖板設定

正投影，`w` 是可見寬度，`mw` 是手機用的寬度，高度依畫布比例換算。所有圖板先重設群組與染色，再套用這裡的設定。

| 圖板 | 基地 | az | el | 目標 xyz | w | mw | 群組 | 夜 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `museElev` | muse | 0 | 0 | [0,6.6,0] | 64 | 46 | — | — |
| `musePlan` | muse | 0 | 89.9 | [0.5,0,1] | 54 | — | — | — |
| `museSkin` | muse | -28 | 9 | [-13,3.8,7] | 21 | — | — | — |
| `expoPlan` | expo | 0 | 89.9 | [14,0,-5] | 53 | 27 | `2:[0,0]; 3:[-0.4,0]` | — |
| `expoGate` | expo | -38 | 12 | [-9,5,15.5] | 33 | — | — | — |
| `expoDock` | expo | 158 | 30 | [14,1.5,-17] | 40 | — | — | — |
| `roadPortal` | road | 74 | 18 | [-43.5,2.6,1] | 19 | — | `4:[0,1]` | — |
| `roadVia` | road | 28 | 24 | [-29,1.5,-0.5] | 22 | — | `4:[0,1]` | — |
| `roadRiver` | road | -32 | 26 | [21,1,1] | 26 | — | — | — |
| `roadEast` | road | 32 | 30 | [52,1,-4] | 26 | — | — | — |
| `domeWeave` | dome | -24 | 16 | [-7,6.4,14] | 21 | — | — | 是 |
| `domeBowl` | dome | 0 | 89.9 | [0,0,0] | 41 | — | `5:[0,0]` | — |
| `domeFace` | dome | 0 | 0 | [0,6,0] | 58 | — | — | 是 |
| `parkTower` | park | -20 | 22 | [2,3.2,15.5] | 26 | — | — | — |
| `parkToilet` | park | 26 | 24 | [24.5,2,12.5] | 12.5 | — | — | — |
| `parkField` | park | 30 | 42 | [3,0,-15] | 27 | — | — | — |

立面圖的標高線位置：`top = 50% − (y + .4 − 6.6) ÷ 可見高 × 100%`，地面線不加 .4。12 與 3 單位分別對應 48 與 12 公尺。

### 引擎參考實作

以下由核准的 HTML 原樣取出，可以直接使用。引擎是中性工具；造型仍要依主題重畫。

數學、頂點格式與基本形（每頂點 32 bytes：位置、法線、顏色、材質與群組、UV）：

```js
const V={sub:(a,b)=>[a[0]-b[0],a[1]-b[1],a[2]-b[2]],add:(a,b)=>[a[0]+b[0],a[1]+b[1],a[2]+b[2]],mul:(a,s)=>[a[0]*s,a[1]*s,a[2]*s],
cross:(a,b)=>[a[1]*b[2]-a[2]*b[1],a[2]*b[0]-a[0]*b[2],a[0]*b[1]-a[1]*b[0]],dot:(a,b)=>a[0]*b[0]+a[1]*b[1]+a[2]*b[2],
norm(a){const l=Math.hypot(a[0],a[1],a[2])||1;return[a[0]/l,a[1]/l,a[2]/l]}};
const mix=(a,b,t)=>a+(b-a)*t,clamp=(x,a,b)=>Math.min(b,Math.max(a,x)),sstep=(a,b,x)=>{x=clamp((x-a)/(b-a),0,1);return x*x*(3-2*x)};
function mulM(a,b){const o=new Float32Array(16);for(let c=0;c<4;c++)for(let r=0;r<4;r++){let s=0;for(let k=0;k<4;k++)s+=a[k*4+r]*b[c*4+k];o[c*4+r]=s}return o}
function look(eye,at,up){const z=V.norm(V.sub(eye,at)),x=V.norm(V.cross(up,z)),y=V.cross(z,x);
return new Float32Array([x[0],y[0],z[0],0,x[1],y[1],z[1],0,x[2],y[2],z[2],0,-V.dot(x,eye),-V.dot(y,eye),-V.dot(z,eye),1])}
function persp(f,as,n,fr,sx,sy){const t=1/Math.tan(f/2),o=new Float32Array(16);o[0]=t/as;o[5]=t;o[8]=-sx;o[9]=-sy;o[10]=(fr+n)/(n-fr);o[11]=-1;o[14]=2*fr*n/(n-fr);return o}
function ortho(hw,hh,n,f,sx=0,sy=0){const o=new Float32Array(16);o[0]=1/hw;o[5]=1/hh;o[10]=-2/(f-n);o[12]=sx;o[13]=sy;o[14]=-(f+n)/(f-n);o[15]=1;return o}
function trs(x,y,z,ry=0,s=1){const c=Math.cos(ry)*s,n=Math.sin(ry)*s;return new Float32Array([c,0,-n,0,0,s,0,0,n,0,c,0,x,y,z,1])}
function rng(s){return()=>{s|=0;s=s+0x6D2B79F5|0;let t=Math.imul(s^s>>>15,1|s);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296}}
const hex=h=>[parseInt(h.slice(1,3),16),parseInt(h.slice(3,5),16),parseInt(h.slice(5,7),16)];
const C={W:hex('#F3F1EF'),G:hex('#E7E4E2'),G2:hex('#DAD7D5'),R:hex('#C1121C'),R2:hex('#A50E17'),K:hex('#3B3D42'),K2:hex('#2A2C30'),T:hex('#1C9C84'),T2:hex('#178772'),
GL:hex('#8C9498'),L:hex('#FFDCA6'),RV:hex('#BFD6D0'),S:hex('#D3D0CE')};
const M={matte:0,veil:1,lit:2,panel:3,curtain:4,dash:5,glow:6};
class Pack{constructor(){this.n=0;this.cap=4096;this.view(new ArrayBuffer(4096*32))}view(b){this.b=b;this.f32=new Float32Array(b);this.i8=new Int8Array(b);this.u8=new Uint8Array(b)}grow(){this.cap*=2;const o=this.u8;this.view(new ArrayBuffer(this.cap*32));this.u8.set(o)}}
class Mesh{
constructor(){this.f=new Pack;this.tv=new Pack;this.h=new Pack}
v(a,p,n,c,m,g,u,w){if(a.n===a.cap)a.grow();const o=a.n++*8,k=o*4,f=a.f32,i=a.i8,b=a.u8;f[o]=p[0];f[o+1]=p[1];f[o+2]=p[2];i[k+12]=n[0]*127;i[k+13]=n[1]*127;i[k+14]=n[2]*127;b[k+16]=c[0];b[k+17]=c[1];b[k+18]=c[2];b[k+20]=m;b[k+21]=g;f[o+6]=u;f[o+7]=w}
tri(a,b,c,o,ua=[0,0],ub=[0,0],uc=[0,0],n){n=n||V.norm(V.cross(V.sub(b,a),V.sub(c,a)));const t=o.m===M.veil?this.tv:o.h?this.h:this.f,m=o.m||0,g=o.g||0;
this.v(t,a,n,o.c,m,g,ua[0],ua[1]);this.v(t,b,n,o.c,m,g,ub[0],ub[1]);this.v(t,c,n,o.c,m,g,uc[0],uc[1])}
quad(a,b,c,d,o,U=1,W=1){const n=V.norm(V.cross(V.sub(b,a),V.sub(d,a)));this.tri(a,b,c,o,[0,0],[U,0],[U,W],n);this.tri(a,c,d,o,[0,0],[U,W],[0,W],n)}
box(x,y,z,w,h,d,o){const r=o.ry||0,c=Math.cos(r),s=Math.sin(r),P=(i,j,k)=>{const X=i*w/2,Z=k*d/2;return[x+X*c+Z*s,y+j*h,z-X*s+Z*c]};
const a=P(-1,0,1),b=P(1,0,1),e=P(1,0,-1),f=P(-1,0,-1),A=P(-1,1,1),B=P(1,1,1),E=P(1,1,-1),F=P(-1,1,-1);
this.quad(a,b,B,A,o,w,h);this.quad(b,e,E,B,o,d,h);this.quad(e,f,F,E,o,w,h);this.quad(f,a,A,F,o,d,h);
if(!o.open)this.quad(A,B,E,F,{...o,c:o.t||o.c,m:o.m===M.veil?M.veil:0},w,d);if(o.b)this.quad(f,e,b,a,{...o,m:0},w,d)}
cyl(x,y,z,r,h,n,o,r2=r){for(let i=0;i<n;i++){const a=i/n*6.2832,b=(i+1)/n*6.2832,p=[x+Math.cos(a)*r,y,z+Math.sin(a)*r],q=[x+Math.cos(b)*r,y,z+Math.sin(b)*r],P=[x+Math.cos(a)*r2,y+h,z+Math.sin(a)*r2],Q=[x+Math.cos(b)*r2,y+h,z+Math.sin(b)*r2];
this.quad(q,p,P,Q,o);if(!o.open)this.tri(Q,P,[x,y+h,z],{...o,c:o.t||o.c})}}
beam(p,q,r,n,o){const d=V.norm(V.sub(q,p)),u=V.norm(V.cross(d,Math.abs(d[1])>.9?[1,0,0]:[0,1,0])),w=V.cross(d,u),R=(c,a)=>V.add(c,V.add(V.mul(u,Math.cos(a)*r),V.mul(w,Math.sin(a)*r)));
for(let i=0;i<n;i++){const a=(i+.5)/n*6.2832,b=(i+1.5)/n*6.2832;this.quad(R(p,a),R(p,b),R(q,b),R(q,a),o)}}
poly(pts,y,o){let cx=0,cz=0;for(const p of pts){cx+=p[0];cz+=p[1]}cx/=pts.length;cz/=pts.length;for(let i=0;i<pts.length;i++){const a=pts[i],b=pts[(i+1)%pts.length];this.tri([a[0],y,a[1]],[b[0],y,b[1]],[cx,y,cz],o,undefined,undefined,undefined,[0,1,0])}}
prism(pts,y,h,o){for(let i=0;i<pts.length;i++){const a=pts[i],b=pts[(i+1)%pts.length];this.quad([a[0],y,a[1]],[b[0],y,b[1]],[b[0],y+h,b[1]],[a[0],y+h,a[1]],o,Math.hypot(a[0]-b[0],a[1]-b[1]),h)}this.poly(pts,y+h,{...o,m:0,c:o.t||o.c})}
surf(f,nu,nv,o,us=1,vs=1){for(let i=0;i<nu;i++)for(let j=0;j<nv;j++){const c=typeof o.cf==='function'?{...o,c:o.cf(i,j)}:o;this.quad(f(i/nu,j/nv),f((i+1)/nu,j/nv),f((i+1)/nu,(j+1)/nv),f(i/nu,(j+1)/nv),c,us,vs)}}
ring(x,y,z,r0,r1,a0,a1,n,o){for(let i=0;i<n;i++){const a=mix(a0,a1,i/n),b=mix(a0,a1,(i+1)/n),P=(r,t)=>[x+Math.cos(t)*r,y,z+Math.sin(t)*r];this.quad(P(r0,a),P(r0,b),P(r1,b),P(r1,a),o)}}
strip(pts,w,y,o){for(let i=0;i<pts.length-1;i++){const N=k=>{const a=pts[Math.max(0,k-1)],b=pts[Math.min(pts.length-1,k+1)],l=Math.hypot(b[0]-a[0],b[1]-a[1]);return[-(b[1]-a[1])/l*w/2,(b[0]-a[0])/l*w/2]},p=pts[i],q=pts[i+1],n=N(i),m=N(i+1);
this.quad([p[0]+n[0],y,p[1]+n[1]],[q[0]+m[0],y,q[1]+m[1]],[q[0]-m[0],y,q[1]-m[1]],[p[0]-n[0],y,p[1]-n[1]],o)}}
tree(x,y,z,s,R,o={}){const g=o.g||0,h=s*(.9+R()*.5),c=R()<.5?C.T:C.T2,sx=s*(.42+R()*.12),sd=R()*99;this.cyl(x,y,z,s*.045,s*.5,4,{c:C.K2,g,open:1},s*.03);
const F=o.low?ICO0:ICO1;for(const t of F){const P=t.map(p=>{const k=.86+.24*Math.abs(Math.sin(p[0]*5.1+sd)*Math.cos(p[2]*4.3+p[1]*3+sd));return[x+p[0]*sx*k,y+s*.38+h*.5+p[1]*h*.5*k,z+p[2]*sx*k]});this.tri(P[0],P[1],P[2],{c,g})}}
person(x,z,R,y=0,c=C.K2){const h=.34+R()*.05,a=R()*3;this.box(x,y,z,.07,h*.5,.1,{c,ry:a});this.box(x,y+h*.45,z,.1,h*.4,.14,{c,ry:a});this.cyl(x,y+h*.86,z,.045,.09,5,{c})}
truck(x,y,z,ry,s=1,c=C.R){const q=(dx,dy,dz,w,h,d,col)=>{const cs=Math.cos(ry),sn=Math.sin(ry);this.box(x+(dx*cs+dz*sn)*s,y+dy*s,z+(-dx*sn+dz*cs)*s,w*s,h*s,d*s,{c:col,ry})};
q(-.45,.2,0,2.1,.85,.72,c);q(.95,.14,0,.5,.72,.68,c);q(1.12,.42,0,.2,.3,.6,C.K2);q(-.2,.06,0,2.6,.14,.6,C.K2);for(const w of[-1.2,-.85,.9])q(w,0,0,.26,.24,.74,C.K2)}
car(x,y,z,ry,s=1,c=C.W){const cs=Math.cos(ry),sn=Math.sin(ry),q=(dx,dy,w,h,d,col)=>this.box(x+dx*cs*s,y+dy*s,z-dx*sn*s,w*s,h*s,d*s,{c:col,ry});q(0,.08,.95,.2,.44,c);q(-.05,.28,.5,.16,.38,C.K2);q(0,0,.7,.1,.46,C.K2)}
}
const ICO=(()=>{const t=(1+Math.sqrt(5))/2,v=[[-1,t,0],[1,t,0],[-1,-t,0],[1,-t,0],[0,-1,t],[0,1,t],[0,-1,-t],[0,1,-t],[t,0,-1],[t,0,1],[-t,0,-1],[-t,0,1]].map(V.norm);
const f=[[0,11,5],[0,5,1],[0,1,7],[0,7,10],[0,10,11],[1,5,9],[5,11,4],[11,10,2],[10,7,6],[7,1,8],[3,9,4],[3,4,2],[3,2,6],[3,6,8],[3,8,9],[4,9,5],[2,4,11],[6,2,10],[8,6,7],[9,8,1]].map(q=>q.map(i=>v[i]));
const s=[];for(const[a,b,c]of f){const m=(p,q)=>V.norm(V.add(p,q)),x=m(a,b),y=m(b,c),z=m(c,a);s.push([a,x,z],[x,b,y],[z,y,c],[x,y,z])}return[f,s]})(),ICO0=ICO[0],ICO1=ICO[1];
```

著色器與光照常數：

```js
const VS=`#version 300 es
precision highp float;layout(location=0)in vec3 aP;layout(location=1)in vec3 aN;layout(location=2)in vec3 aC;layout(location=3)in vec2 aX;layout(location=4)in vec2 aU;
uniform mat4 uVP,uM;uniform vec4 uG[12];uniform vec4 uT[12];out vec3 vW,vN,vC;out vec2 vU;flat out int vM;invariant gl_Position;
void main(){int g=int(aX.y+.5);vec3 p=aP;p.y*=uG[g].w;p+=uG[g].xyz;vec4 w=uM*vec4(p,1.);vW=w.xyz;vN=mat3(uM)*aN;vec3 c=aC;c=mix(c,uT[g].rgb,uT[g].a);vC=c*c*(c*.305306+.682171)+c*.012523;vU=aU;vM=int(aX.x+.5);gl_Position=uVP*w;}`;
const FS=`#version 300 es
precision highp float;precision highp sampler2DShadow;in vec3 vW,vN,vC;in vec2 vU;flat in int vM;out vec4 o;
uniform mat4 uSunM,uSky[16];uniform vec3 uSkyD[16];uniform sampler2DShadow tSun,tSky;uniform vec3 uL,uEye,uBg,uAt;uniform float uNight,uSM,uOff,uFog,uFlat;uniform vec4 uGlow;uniform vec4 uSh;
float h1(vec2 p){return fract(sin(dot(p,vec2(12.9898,78.233)))*43758.5453);}
void main(){
if(uSh.a>0.){o=vec4(uSh.rgb,1.);return;}
vec3 N=normalize(vN),Vd=normalize(uEye-vW);if(uFlat>.5)Vd=normalize(uEye);if(dot(N,Vd)<0.)N=-N;
vec3 P=vW+N*uOff;float nl=max(dot(N,uL),0.),sh=1.;
vec4 q=uSunM*vec4(P,1.);vec3 s=q.xyz*.5+.5;
if(uSM>0.&&all(greaterThan(s,vec3(0.)))&&all(lessThan(s,vec3(1.)))){float a=h1(gl_FragCoord.xy)*6.283;mat2 r=mat2(cos(a),sin(a),-sin(a),cos(a));sh=0.;
for(int i=0;i<8;i++){float t=(float(i)+.5)/8.;vec2 d=r*(sqrt(t)*vec2(cos(float(i)*2.4),sin(float(i)*2.4)));sh+=texture(tSun,vec3(s.xy+d*uSM,s.z-.0006));}sh*=.125;}
float ao=0.,wt=0.;
if(uSM>0.){for(int i=0;i<16;i++){float w=max(dot(N,uSkyD[i]),0.);if(w<.01)continue;vec3 k=(uSky[i]*vec4(P,1.)).xyz;float vis=1.;
if(abs(k.x)<.985&&abs(k.y)<.985&&abs(k.z)<1.){vec2 uv=(k.xy*.5+.5+vec2(i&3,i>>2))*.25;vis=texture(tSky,vec3(uv,k.z*.5+.5-.002));}ao+=vis*w;wt+=w;}ao/=max(wt,.001);}else ao=1.;
vec3 al=vC;float A=1.,em=0.;vec2 fw=fwidth(vU);
if(vM==1){vec2 p=vU*vec2(2.6,4.4);float f=max(fwidth(p.x),fwidth(p.y));float d=min(abs(fract(p.x+p.y)-.5),abs(fract(p.x-p.y)-.5));float l=1.-smoothstep(.1,.1+f*1.5+.02,d);A=mix(mix(.34,.95,l),.62,smoothstep(.25,.7,f));}
else if(vM==3){float d=abs(fract(vU.x)-.5);al*=1.-.16*(1.-smoothstep(.02,.02+fw.x*1.5,.5-d))*(1.-smoothstep(.3,.9,fw.x));}
else if(vM==4){vec2 p=vU*vec2(1.3,1.);vec2 c=floor(p),d=.5-abs(fract(p)-.5),f=fwidth(p);float l=1.-min(smoothstep(.05,.05+f.x*1.5,d.x),smoothstep(.05,.05+f.y*1.5,d.y));float r=h1(c+3.);al=mix(mix(vC*.62,vC,r),vec3(.86),l);if(r>.8){al=mix(vec3(1.,.72,.38),al,l);em=.12;}em+=uNight*(.45+r*.5)*(1.-l);if(uNight>0.)al=mix(al,vec3(1.,.62,.30),uNight*(1.-l));}
else if(vM==5){if(fract(vU.x*.5)>.5)discard;}
else if(vM==2){em=.1+uNight*.8;}
else if(vM==6){em=uNight*1.1;}
float up=N.y*.5+.5;
vec3 sunC=mix(vec3(.50,.475,.45)*1.12,vec3(.024,.028,.040),uNight),amb=mix(vec3(.60,.612,.64),vec3(.046,.050,.062),uNight);
vec3 col=al*(sunC*nl*sh*1.05+amb*mix(.18,1.,ao)*mix(.70,1.,up));
if(uGlow.w>0.){vec2 d=vW.xz-uGlow.xy;float r=length(d);float f=exp(-max(r-uGlow.z,0.)*.13)*uGlow.w;vec3 td=normalize(vec3(uGlow.x-vW.x,3.,uGlow.y-vW.z));col+=al*vec3(1.,.52,.34)*f*.62*(.35+.65*max(dot(N,td),0.))*mix(.4,1.,ao);}
col+=al*em;
float fg=smoothstep(uFog*.62,uFog,length(vW.xz-uAt.xz));col=mix(col,uBg,fg);
col=clamp(col,0.,1.);o=vec4(mix(col*12.92,1.055*pow(col,vec3(1./2.4))-.055,step(.0031308,col)),A);}`;
const DV=`#version 300 es
precision highp float;layout(location=0)in vec3 aP;layout(location=3)in vec2 aX;uniform mat4 uVP,uM;uniform vec4 uG[12];invariant gl_Position;void main(){int g=int(aX.y+.5);vec3 p=aP;p.y*=uG[g].w;p+=uG[g].xyz;vec4 w=uM*vec4(p,1.);gl_Position=uVP*w;}`;
const DF=`#version 300 es
precision lowp float;void main(){}`;
const SUN=V.norm([-.62,.74,.34]),SKYD=(()=>{const a=[];for(let i=0;i<16;i++){const u=(i+.5)/16,r=Math.sqrt(u*.97),t=i*2.399963+.4;a.push(V.norm([r*Math.cos(t),Math.sqrt(1-r*r)+.04,r*Math.sin(t)]))}return a})();
const LIN=C.G.map(c=>{c/=255;return c*(c*(c*.305306+.682171)+.012523)}),BG_DAY=[.60+.56*SUN[1]*1.05,.612+.532*SUN[1]*1.05,.64+.504*SUN[1]*1.05].map((k,i)=>k*LIN[i]),BG_NIGHT=[.046+.024*SUN[1]*1.05,.05+.028*SUN[1]*1.05,.062+.04*SUN[1]*1.05].map((k,i)=>k*LIN[i]);
```

渲染器：

```js
class Renderer{
constructor(cv,small){this.cv=cv;const g=this.g=cv.getContext('webgl2',{antialias:true,alpha:false,preserveDrawingBuffer:true,powerPreference:'high-performance'});if(!g)throw Error('no webgl2');
this.small=small;const di=g.getExtension('WEBGL_debug_renderer_info');this.soft=/swiftshader|llvmpipe|software/i.test(di?g.getParameter(di.UNMASKED_RENDERER_WEBGL):'');this.p=this.prog(VS,this.soft?FS.replace('int i=0;i<8;i++','int i=0;i<8;i+=2').replace('sh*=.125','sh*=.25').replace('int i=0;i<16;i++','int i=0;i<16;i+=2'):FS);this.d=this.prog(DV,DF);this.plots=[];this.night=0;g.enable(g.DEPTH_TEST);g.depthFunc(g.LEQUAL)}
prog(v,f){const g=this.g,p=g.createProgram();for(const[t,s]of[[g.VERTEX_SHADER,v],[g.FRAGMENT_SHADER,f]]){const h=g.createShader(t);g.shaderSource(h,s);g.compileShader(h);if(!g.getShaderParameter(h,g.COMPILE_STATUS))throw Error(g.getShaderInfoLog(h));g.attachShader(p,h)}
g.linkProgram(p);if(!g.getProgramParameter(p,g.LINK_STATUS))throw Error(g.getProgramInfoLog(p));const u={};for(let i=0,n=g.getProgramParameter(p,g.ACTIVE_UNIFORMS);i<n;i++){const a=g.getActiveUniform(p,i).name;u[a.replace('[0]','')]=g.getUniformLocation(p,a)}return{p,u}}
buf(a){const g=this.g,n=a.n,b=new Uint8Array(a.b,0,n*32);
const vao=g.createVertexArray();g.bindVertexArray(vao);g.bindBuffer(g.ARRAY_BUFFER,g.createBuffer());g.bufferData(g.ARRAY_BUFFER,b,g.STATIC_DRAW);
const at=(l,s,t,nm,o)=>{g.enableVertexAttribArray(l);g.vertexAttribPointer(l,s,t,nm,32,o)};at(0,3,g.FLOAT,false,0);at(1,3,g.BYTE,true,12);at(2,3,g.UNSIGNED_BYTE,true,16);at(3,2,g.UNSIGNED_BYTE,false,20);at(4,2,g.FLOAT,false,24);g.bindVertexArray(null);return{vao,n}}
depth(size){const g=this.g,t=g.createTexture();g.bindTexture(g.TEXTURE_2D,t);g.texStorage2D(g.TEXTURE_2D,1,g.DEPTH_COMPONENT16,size,size);for(const[k,v]of[[g.TEXTURE_MIN_FILTER,g.LINEAR],[g.TEXTURE_MAG_FILTER,g.LINEAR],[g.TEXTURE_WRAP_S,g.CLAMP_TO_EDGE],[g.TEXTURE_WRAP_T,g.CLAMP_TO_EDGE],[g.TEXTURE_COMPARE_MODE,g.COMPARE_REF_TO_TEXTURE],[g.TEXTURE_COMPARE_FUNC,g.LEQUAL]])g.texParameteri(g.TEXTURE_2D,k,v);
const f=g.createFramebuffer();g.bindFramebuffer(g.FRAMEBUFFER,f);g.framebufferTexture2D(g.FRAMEBUFFER,g.DEPTH_ATTACHMENT,g.TEXTURE_2D,t,0);g.drawBuffers([g.NONE]);g.readBuffer(g.NONE);g.bindFramebuffer(g.FRAMEBUFFER,null);return{t,f,size}}
add(mesh,x,z,R,cy=3){const k=this.small?.5:1,q={x,z,R,m:trs(x,0,z),o:this.buf(mesh.f),h:mesh.h.n?this.buf(mesh.h):null,hg:mesh.hg||0,v:mesh.tv.n?this.buf(mesh.tv):null,G:new Float32Array(48),T:new Float32Array(48),sun:this.depth(2048*k),sky:this.depth(2048*k),dirty:true};
for(let i=0;i<12;i++)q.G[i*4+3]=1;const c=[x,cy,z],mk=d=>mulM(ortho(R,R,0,R*4),look(V.add(c,V.mul(d,R*2)),c,Math.abs(d[1])>.98?[0,0,1]:[0,1,0]));q.sm=mk(SUN);q.sk=new Float32Array(256);SKYD.forEach((d,i)=>q.sk.set(mk(d),i*16));this.plots.push(q);return q}
geo(q,u,dep){const g=this.g;g.uniformMatrix4fv(u.uM,false,q.m);g.uniform4fv(u.uG,q.G);if(!dep)g.uniform4fv(u.uT,q.T)}
shadows(q){const g=this.g,{p,u}=this.d;g.useProgram(p);this.geo(q,u,true);g.enable(g.POLYGON_OFFSET_FILL);g.polygonOffset(2,3);
const dr=m=>{g.uniformMatrix4fv(u.uVP,false,m);for(const b of[q.o,q.v,this.open(q)&&q.h])if(b){g.bindVertexArray(b.vao);g.drawArrays(g.TRIANGLES,0,b.n)}};
g.bindFramebuffer(g.FRAMEBUFFER,q.sun.f);g.viewport(0,0,q.sun.size,q.sun.size);g.clear(g.DEPTH_BUFFER_BIT);dr(q.sm);
g.bindFramebuffer(g.FRAMEBUFFER,q.sky.f);g.viewport(0,0,q.sky.size,q.sky.size);g.clear(g.DEPTH_BUFFER_BIT);const t=q.sky.size/4;for(let i=0;i<16;i++){g.viewport((i&3)*t,(i>>2)*t,t,t);dr(q.sk.subarray(i*16,i*16+16))}
g.disable(g.POLYGON_OFFSET_FILL);g.bindFramebuffer(g.FRAMEBUFFER,null);q.dirty=false}
sees(m,q){const y=3,w=m[3]*q.x+m[7]*y+m[11]*q.z+m[15],r=q.R/w;return w>-q.R&&Math.abs(m[0]*q.x+m[4]*y+m[8]*q.z+m[12])/w<1+r*Math.hypot(m[0],m[8],m[4])&&Math.abs(m[1]*q.x+m[5]*y+m[9]*q.z+m[13])/w<1+r*Math.hypot(m[1],m[5],m[9])}
open(q){return q.h&&(q.G[q.hg*4+1]>.01||q.G[q.hg*4+3]<.5)}
draw(cam,opt={}){const g=this.g,m=cam.vp,list=opt.only?[opt.only]:this.plots.filter(q=>q.R>150||this.sees(m,q)),ni=this.night;for(const q of list)if(q.dirty)this.shadows(q);
const w=opt.w||this.cv.width,h=opt.h||this.cv.height,bg=opt.bg||BG_DAY.map((a,i)=>mix(a,BG_NIGHT[i],ni)),s=x=>x<=.0031308?x*12.92:1.055*x**(1/2.4)-.055;
g.viewport(0,0,w,h);g.clearColor(s(bg[0]),s(bg[1]),s(bg[2]),1);g.clear(g.COLOR_BUFFER_BIT|g.DEPTH_BUFFER_BIT);
{const{p,u}=this.d;g.useProgram(p);g.colorMask(false,false,false,false);g.uniformMatrix4fv(u.uVP,false,cam.vp);for(const q of list){this.geo(q,u,true);for(const b of[q.o,this.open(q)&&q.h])if(b){g.bindVertexArray(b.vao);g.drawArrays(g.TRIANGLES,0,b.n)}}g.colorMask(true,true,true,true)}
const{p,u}=this.p;g.useProgram(p);g.uniformMatrix4fv(u.uVP,false,cam.vp);g.uniform3fv(u.uEye,cam.eye);g.uniform3fv(u.uAt,cam.at);g.uniform1f(u.uFog,cam.fog);g.uniform1f(u.uFlat,cam.flat?1:0);g.uniform3fv(u.uL,SUN);g.uniform3fv(u.uBg,bg);g.uniform1f(u.uNight,ni);g.uniform4fv(u.uGlow,[...(this.glow||[0,0,0]),ni]);g.uniform4f(u.uSh,0,0,0,0);
g.uniform3fv(u.uSkyD,SKYD.flat());g.uniform1i(u.tSun,0);g.uniform1i(u.tSky,1);
const bind=q=>{g.activeTexture(g.TEXTURE0);g.bindTexture(g.TEXTURE_2D,q.sun.t);g.activeTexture(g.TEXTURE1);g.bindTexture(g.TEXTURE_2D,q.sky.t);g.uniformMatrix4fv(u.uSunM,false,q.sm);g.uniformMatrix4fv(u.uSky,false,q.sk);g.uniform1f(u.uSM,.10/q.R);g.uniform1f(u.uOff,Math.max(.06,q.R*.0022));this.geo(q,u)};
for(const q of list){bind(q);for(const b of[q.o,this.open(q)&&q.h])if(b){g.bindVertexArray(b.vao);g.drawArrays(g.TRIANGLES,0,b.n)}}
if(opt.movers)for(const mv of opt.movers){bind(mv.plot);g.uniform4fv(u.uG,this.id||(this.id=new Float32Array(48).map((_,i)=>i%4==3?1:0)));g.uniform4fv(u.uT,this.z0||(this.z0=new Float32Array(48)));
g.bindVertexArray(mv.b.vao);g.uniformMatrix4fv(u.uM,false,mv.m);g.drawArrays(g.TRIANGLES,0,mv.b.n);
const y=mv.y+.03,a=SUN[0]/SUN[1],b=SUN[2]/SUN[1],S=new Float32Array([1,0,0,0,-a,0,-b,0,0,0,1,0,a*y,y,b*y,1]);g.uniformMatrix4fv(u.uM,false,mulM(S,mv.m));const c=mv.sh,k=mix(1,.12,ni);g.uniform4f(u.uSh,c[0]*k,c[1]*k,c[2]*k,1);g.drawArrays(g.TRIANGLES,0,mv.b.n);g.uniform4f(u.uSh,0,0,0,0)}
g.enable(g.BLEND);g.blendFunc(g.SRC_ALPHA,g.ONE_MINUS_SRC_ALPHA);for(const q of list)if(q.v){bind(q);g.bindVertexArray(q.v.vao);g.drawArrays(g.TRIANGLES,0,q.v.n)}g.disable(g.BLEND);g.bindVertexArray(null)}
}
```

緩動曲線：

```js
const ease=(()=>{const X=t=>3*(1-t)*(1-t)*t*.3+3*(1-t)*t*t*.2+t*t*t,Y=t=>3*(1-t)*t*t+t*t*t;return x=>{if(x<=0)return 0;if(x>=1)return 1;let a=0,b=1;for(let i=0;i<22;i++){const m=(a+b)/2;X(m)<x?a=m:b=m}return Y((a+b)/2)}})();
```

鏡頭、狀態補間、熱點投影與捲動判定。`ui`、`plots`、`drag`、`still()`、`now()`、`portrait()` 是頁面狀態；`cur` 陣列依序是方位、仰角、距離、目標 xyz、偏移 xy、霧半徑：

```js
function pose(S,k){let v=S.views[k];const pt=portrait(),o=S.plot?SITE[S.plot]:{x:0,z:0};if(pt&&v.m)v=v.m;const as=innerWidth/innerHeight,w=pt?v.w*(v.m||S.views[k].m?1:.66):v.w,d=w/(2*Math.tan(FOV/2)*Math.max(as,pt?0:1.3));
return[v.az,v.el,d,v.t[0]+o.x,v.t[1],v.t[2]+o.z,pt?0:v.s[0],pt?(S.plot?.24:v.s[1]):v.s[1],S.plot?SITE[S.plot].hw*(S.plot==='road'?1.05:S.plot==='dome'?1.6:1.42):230]}
function fly(p,ms){if(still()||!cur)ms=0;from=cur||p;to=p;let d=((to[0]-from[0])%360+540)%360-180;from=from.slice();to=to.slice();to[0]=from[0]+d;t0=now();dur=ms;arc=Math.hypot(to[3]-from[3],to[5]-from[5])*.9;if(!ms){cur=to;from=null}kick()}
function setView(o,k){if(o.view!==k){o.view=k;drag.az=drag.el=0;closeSpots();paint(o);if(ui[active]===o)fly(pose(o.S,k),1000)}}
function setState(o,k){o.state=k;paint(o);applyState(o,1000)}
function applyState(o,ms){const l=o.S.lever&&o.S.lever.find(l=>l[0]===o.state);if(!l||!RD||!plots[o.S.plot])return;const q=plots[o.S.plot],g=l[2];
for(let i=1;i<9;i++){const a=g[i]||[0,1],T=[a[0],a[1],...(a[2]?hex(a[2]).map(c=>(c/255)):[q.T[i*4],q.T[i*4+1],q.T[i*4+2]]),a[3]||0],F=[q.G[i*4+1],q.G[i*4+3],q.T[i*4],q.T[i*4+1],q.T[i*4+2],q.T[i*4+3]];if(T.every((v,j)=>Math.abs(v-F[j])<1e-4))continue;if(!F[5])F.splice(2,3,T[2],T[3],T[4]);
const e=gt.findIndex(x=>x.q===q&&x.i===i);if(e>=0)gt.splice(e,1);gt.push({q,i,F,T,t:now(),ms:still()?0:ms})}
if(ui[active]===o)setNight(g.night||0,ms);kick()}
function setNight(n,ms){if(n===nTo)return;nFrom=night;nTo=n;nT=now();nDur=still()?0:ms*1.2;document.body.classList.toggle('dark-ui',!!n);kick()}let nDur=0;
function kick(){dirty=true}
function stepTweens(t){let mv=false;
if(from){const k=dur?clamp((t-t0)/dur,0,1):1,e=ease(k);cur=to.map((b,i)=>mix(from[i],b,e));cur[2]+=Math.sin(e*Math.PI)*arc;mv=true;if(k>=1){cur=to;from=null}}
for(let j=gt.length;j--;){const x=gt[j],k=x.ms?clamp((t-x.t)/x.ms,0,1):1,e=ease(k),v=x.F.map((a,i)=>mix(a,x.T[i],e));x.q.G[x.i*4+1]=v[0];x.q.G[x.i*4+3]=v[1];x.q.T.set(v.slice(2),x.i*4);x.q.dirty=true;mv=true;if(k>=1)gt.splice(j,1)}
if(night!==nTo){const k=nDur?clamp((t-nT)/nDur,0,1):1;night=k>=1?nTo:mix(nFrom,nTo,ease(k));mv=true}return mv}
function camOf(c,as){const az=(c[0]+drag.az)*Math.PI/180,el=clamp(c[1]+drag.el,4,86)*Math.PI/180,d=c[2],at=[c[3],c[4],c[5]],eye=[at[0]+d*Math.sin(az)*Math.cos(el),at[1]+d*Math.sin(el),at[2]+d*Math.cos(az)*Math.cos(el)];
return{vp:mulM(persp(FOV,as,d*.08,d*4,c[6],c[7]),look(eye,at,[0,1,0])),eye,at,fog:c[8]}}
```

```js
function placeSpots(cam){const o=ui[active],W=cv.clientWidth,H=cv.clientHeight,O=o.S.plot?SITE[o.S.plot]:{x:0,z:0},m=cam.vp,mob=innerWidth<=860;const box=mob?null:$('.glass',o.el).getBoundingClientRect(),pr=o.pin.getBoundingClientRect();
for(const s of o.spots){const x=s.p[0]+O.x,y=s.p[1],z=s.p[2]+O.z,w=m[3]*x+m[7]*y+m[11]*z+m[15],X=((m[0]*x+m[4]*y+m[8]*z+m[12])/w*.5+.5)*W,Y=(.5-(m[1]*x+m[5]*y+m[9]*z+m[13])/w*.5)*H-pr.top;
const bw=active?130:60,ok=X>(mob?20:24)&&X<W-(mob?20:active?bw:60)&&Y>(active?(mob?130:170):90)&&Y<H-60&&!(box&&X+bw>box.left&&Y+24>box.top-pr.top)&&!(mob&&Y>$('.glass',o.el).offsetTop-24);
s.d.style.visibility=ok||(mob&&s.d.classList.contains('open'))?'visible':'hidden';s.d.style.transform=`translate(${X.toFixed(1)}px,${Y.toFixed(1)}px)`;s.d.classList.toggle('flipx',X>W-340);s.d.classList.toggle('flipy',Y>H-330)}}
function track(){const H=innerHeight;let best=-1,area=0,near=0,nd=1e9;els.forEach((e,i)=>{const r=e.getBoundingClientRect(),v=Math.min(r.bottom,H)-Math.max(r.top,0);if(v>area){area=v;best=i}const d=Math.min(Math.abs(r.top-H),Math.abs(r.bottom));if(d<nd){nd=d;near=i}});
const vis=best>=0&&area>1,i=vis?best:near,o=ui[i];$('.rail').classList.toggle('off',!vis||area<H*.4);
if(o.S.plot){const r=o.el.getBoundingClientRect(),k=clamp(Math.floor(-r.top/((r.height-H)||1)*3),0,2);if(o.want!=null){if(o.want===k)o.want=null}else if(k!==o.view)setView(o,k)}
if(i!==active){const prev=active;active=i;drag.az=drag.el=0;closeSpots();const p=pose(o.S,o.view);
if(!vis||prev<0){const a=p.slice();if(prev>=0){a[2]*=1.45;a[1]=Math.min(80,a[1]+12);a[0]-=22}cur=a;from=null;armed=prev>=0;kick()}else{armed=false;fly(p,1200)}
const l=o.S.lever&&o.S.lever.find(l=>l[0]===o.state);setNight(l&&l[2].night||0,vis?1000:0);if(!vis&&RD){night=nTo}
const id=o.el.id;$$('.rail a,.nav nav a').forEach(a=>a.getAttribute('href')==='#'+id?a.setAttribute('aria-current','true'):a.removeAttribute('aria-current'));$('.now').textContent=i?$('h2',o.el).textContent:'全區'}
if(armed&&vis&&area>H*.3){armed=false;fly(pose(o.S,o.view),1200)}
return vis}let armed=false,last=0,lastDrawn=0;
function draw(t,scale){size(scale);RD.night=night;const d=SITE.dome;RD.glow=[d.x,d.z,17];const cam=camOf(cur,cv.width/cv.height);RD.draw(cam,{movers:movers(t)});placeSpots(cam)}
```

圖板渲染：

```js
const LINC=c=>c.map(v=>{v/=255;return v*(v*(v*.305306+.682171)+.012523)});
function plate2(c){const P=PLATES[c.dataset.plate],q=plots[P.p],dpr=Math.min(devicePixelRatio||1,2),W=Math.min(2400,Math.round(c.clientWidth*dpr)),H=Math.round(W*c.clientHeight/c.clientWidth);if(!W||!H||c.width===W&&c.dataset.done)return;
const mob=innerWidth<=860,w=mob&&P.mw||P.w,h=w*H/W,G=q.G.slice(),T=q.T.slice(),n0=RD.night;q.T.fill(0);for(let i=0;i<12;i++){q.G[i*4+1]=0;q.G[i*4+3]=1}if(P.p==='expo')q.G.set([0,-.4,0,0],12);if(P.p==='road')q.G.set([0,-9,0,1],16);
for(const k in P.g||{})q.G.set([0,P.g[k][0]-(P.hideRoof&&P.g[k][1]===0?.5:0),0,P.g[k][1]],k*4);
RD.night=P.night||0;RD.glow=[SITE.dome.x,SITE.dome.z,17];q.dirty=true;const az=P.az*Math.PI/180,el=P.el*Math.PI/180,at=[P.t[0]+q.x,P.t[1],P.t[2]+q.z],dir=[Math.sin(az)*Math.cos(el),Math.sin(el),Math.cos(az)*Math.cos(el)],eye=V.add(at,V.mul(dir,200));
const pw=cv.width,ph=cv.height;cv.width=W;cv.height=H;const b=getComputedStyle(c.closest('.band')).backgroundColor.match(/[\d.]+/g).slice(0,3).map(Number);
RD.draw({vp:mulM(ortho(w/2,h/2,20,400),look(eye,at,P.el>89?[0,0,-1]:[0,1,0])),eye:dir,at,fog:1e5,flat:true},{only:q,bg:LINC(b),w:W,h:H});c.width=W;c.height=H;c.getContext('2d').drawImage(cv,0,0);c.dataset.done=1;
q.G.set(G);q.T.set(T);q.dirty=true;RD.night=n0;cv.width=pw;cv.height=ph;kick();
if(P.rule)$$('[data-y]',c.parentNode).forEach(i=>i.style.top=(50-(+i.dataset.y+(+i.dataset.y>3?.4:+i.dataset.y?.4:0)-P.t[1])/h*100)+'%')}
```

載入順序：城市 → 綠美圖 → 會展 → 東豐 → 美樂地 → 巨蛋，每座之間讓出一次主執行緒，畫面會先出現再補齊。全部完成才開始畫圖板。

## Do's and Don'ts

**要**

- 讓每個數字都能在模型上數出來，並用程式計數核對。
- 維持 24° 長焦、單一太陽、十六方向天空遮蔽。三者缺一就不像。
- 讓背景色等於受光地面色，遠處自然溶掉。
- 五個資料段用五種版型與四種底色。
- 讓圖板底色等於色塊底色，不加框。
- 每章換一種形體動作，狀態名稱依內容命名。
- 把示意與簡化寫在頁尾。

**不要**

- 不要跨風格沿用插畫或模型素材。換一種風格就依該風格重畫，也不要把這座模型截圖貼到別的設計裡。
- 不要寫死制式的二元決定按鈕（是／否、喜歡／跳過）。
- 不要用網路模型、圖庫圖示或表情符號混進來，材質一混就露餡。
- 不要第二個強調色，不要漸層底、霓虹光或彩色陰影。
- 不要高光、反射、金屬或玻璃材質球，會變成塑膠玩具。
- 不要平滑法線的圓樹，也不要針葉錐形樹。
- 不要 600 以上字重，不要標題變色字。
- 不要讓毛玻璃更透明；低於 .9，夜景和紅色頂棚會干擾小字。
- 不要讓模型自己旋轉。使用者沒動，鏡頭就不動，只有車在走。
- 不要劫持捲動。捲動永遠是原生的，鏡頭只是回應位置。
- 不要在模型沒擺滿時寫出數字，也不要用重複貼圖假裝數量。
- 不要讓標題壓在炭色屋頂上。

**看起來廉價時，先檢查：**

| 症狀 | 原因 | 修法 |
|---|---|---|
| 像積木浮在地上 | 少了天空遮蔽，或陰影偏移太大 | 補 16 方向圖集；偏移用 `max(.06, 半徑 × .0022)` |
| 像遊戲畫面 | 視角太廣 | 回到 24°，用距離控制大小 |
| 看得到地平線 | 霧色與背景不同 | 背景改用 `BG_DAY`／`BG_NIGHT` |
| 外皮閃爍 | 網目沒有隨距離收斂 | 用 `fwidth` 漸變到均勻 .62 |
| 紅色太吵 | 紅用在裝飾 | 只留給已完成、入口、座席與作用中 |
| 像模板 | 每段都是三欄卡片 | 照資料段版型表重排 |

### 已知缺口（重做時一併修）

| 缺口 | 現況 | 建議【推導】 |
|---|---|---|
| 無 WebGL2 的靜態圖 | 六張都是空字串 | 補上六張第一視角圖 |
| 頁尾焦點框 | 紅對炭 2.40:1 | 改白色外框 |
| 觸控無法改仰角 | 只有水平旋轉 | 維持現狀，以視角按鈕代替；不要搶走垂直捲動 |
| 鍵盤無法拖曳旋轉 | 只有視角按鈕 | 可加左右鍵，每次 15° |
| 桌機熱點 36px | 小於 44px | 可用透明外擴補足點擊範圍 |
| 日夜轉場 | 章名 800ms、光照 1200ms，中途對比會短暫下降 | 可接受；若要更穩，兩者同時長 |

### 驗收清單

另一個 AI 可以逐項自測。核准版在頁面上提供 `window.__counts`（數量）與 `window.__dbg`（`active`、`cur`、`tweening`、`slow`）。

**結構**

- [ ] 6 個舞台、6 個資料段（含時程）、1 個頁尾；中間 5 章。
- [ ] 16 張圖板畫布，加 1 張主畫布。
- [ ] 狀態鈕共 14 顆（2、3、2、3、4），視角鈕 15 顆，熱點 19 個（5、3、3、3、2、3）。
- [ ] 里程條 96 格，其中 55 格實心。時程 5 項，表格 5 列。

**數量**

- [ ] `window.__counts` 等於 `{volumes:8, booths:2360, open:55, seg:96, seats:15500, ribbons:104, parks:253, toilets:108, play:707}`。

**版面**

- [ ] 在 375、768、1024、1440px 寬，`document.documentElement.scrollWidth <= innerWidth`。
- [ ] 1440px 時章名 77.76px、資料段標題 53.28px、毛玻璃框 408px；375px 時章名 39.75px。
- [ ] 860px 以下所有狀態鈕、視角鈕與熱點高度 ≥ 44px。
- [ ] 切換三個視角時，毛玻璃框高度變化不超過一行文字。
- [ ] 熱點不蓋住毛玻璃框與導覽列。

**對比**

- [ ] 所有文字 ≥ 4.5:1，例外只限對比表列出的項目。
- [ ] 入夜後章名是白色，離開後回到 `#25272B`。
- [ ] 15 個鏡位逐一截圖，章名後方沒有炭色屋頂。

**互動**

- [ ] 按任一狀態鈕，1000ms 後 `__dbg.tweening` 為 `false`（巨蛋日夜 1200ms），畫面形體確實不同，讀數已更新。
- [ ] 按第三個視角，捲動位置落在該章可捲範圍的 5/6 處，`aria-pressed` 正確。
- [ ] 水平拖曳 100px，方位改變 28°；拖曳 4px 不觸發。
- [ ] 觸控垂直滑動會捲頁，不會旋轉。
- [ ] 同時最多一張熱點卡；Esc 關閉並把焦點還給按鈕。
- [ ] 連續快按狀態鈕，形體不跳格。

**降級**

- [ ] 減少動態時，換章與換狀態在下一格到位，車不動，文字與按鈕數量不變。
- [ ] 停用 WebGL2 時，沒有錯誤，章名、說明、規格與表格都讀得到。
- [ ] 離線開啟時沒有外部請求，字型正常。

**風格**

- [ ] 計算後的字重只有 400 與 500。
- [ ] 圓角只有 0、3、4、8px 與時程圓點。
- [ ] 沒有制式的二元決定按鈕，每個按鈕都會改變模型、鏡頭或位置。
- [ ] 沒有任何外部圖片或 3D 素材。
