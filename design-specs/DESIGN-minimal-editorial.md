---
version: alpha
name: 極簡編輯 Minimal Editorial
description: 紙色底、直排巨型標題、細線與大量留白。全頁只有一個鋼筆藍，留給讀者落筆聚焦與手劃標記的那一筆。
colors:
  primary: "#1E1C18"
  tertiary: "#2438A6"
  neutral: "#F6F2E8"
  line: "#D3CCBC"
typography:
  label-action:
    fontFamily: '"Libre Caslon Text", "Cactus Classical Serif", "Noto Serif TC", "Songti TC", PMingLiU, serif'
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.7
  label-tab:
    fontFamily: '"Hanken Grotesk", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1
  body-sm:
    fontFamily: '"Libre Caslon Text", "Cactus Classical Serif", "Noto Serif TC", "Songti TC", PMingLiU, serif'
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.7
  note:
    fontFamily: '"Libre Caslon Text", "Cactus Classical Serif", "Noto Serif TC", "Songti TC", PMingLiU, serif'
    fontSize: 14.5px
    fontWeight: 400
    lineHeight: 1.95
  sm:
    display-vertical:
      fontFamily: '"Libre Caslon Text", "Cactus Classical Serif", "Noto Serif TC", "Songti TC", PMingLiU, serif'
      fontSize: 82.5px
      fontWeight: 400
      lineHeight: 1
    headline-item:
      fontFamily: '"Libre Caslon Text", "Cactus Classical Serif", "Noto Serif TC", "Songti TC", PMingLiU, serif'
      fontSize: 29px
      fontWeight: 400
      lineHeight: 1.25
    rating:
      fontFamily: '"Libre Caslon Text", "Cactus Classical Serif", "Noto Serif TC", "Songti TC", PMingLiU, serif'
      fontSize: 22px
      fontWeight: 400
      lineHeight: 1.9
    lead:
      fontFamily: '"Libre Caslon Text", "Cactus Classical Serif", "Noto Serif TC", "Songti TC", PMingLiU, serif'
      fontSize: 16px
      fontWeight: 400
      lineHeight: 1.95
    body-md:
      fontFamily: '"Libre Caslon Text", "Cactus Classical Serif", "Noto Serif TC", "Songti TC", PMingLiU, serif'
      fontSize: 16px
      fontWeight: 400
      lineHeight: 1.95
  xl:
    display-vertical:
      fontFamily: '"Libre Caslon Text", "Cactus Classical Serif", "Noto Serif TC", "Songti TC", PMingLiU, serif'
      fontSize: 175.5px
      fontWeight: 400
      lineHeight: 1
    headline-item:
      fontFamily: '"Libre Caslon Text", "Cactus Classical Serif", "Noto Serif TC", "Songti TC", PMingLiU, serif'
      fontSize: 50px
      fontWeight: 400
      lineHeight: 1.25
    rating:
      fontFamily: '"Libre Caslon Text", "Cactus Classical Serif", "Noto Serif TC", "Songti TC", PMingLiU, serif'
      fontSize: 30px
      fontWeight: 400
      lineHeight: 1.9
    lead:
      fontFamily: '"Libre Caslon Text", "Cactus Classical Serif", "Noto Serif TC", "Songti TC", PMingLiU, serif'
      fontSize: 22px
      fontWeight: 400
      lineHeight: 2
    body-md:
      fontFamily: '"Libre Caslon Text", "Cactus Classical Serif", "Noto Serif TC", "Songti TC", PMingLiU, serif'
      fontSize: 17px
      fontWeight: 400
      lineHeight: 1.95
rounded:
  none: 0px
spacing:
  hairline: 1px
  mark: 1.5px
  underline-offset: 6px
  action-padding: 10px
  item-row-gap: 14px
  action-gap: 22px
  foot-gap: 36px
  section-bottom: 72px
  tab-height: 52px
  tab-padding: 19px
  figure: 300px
  sm:
    page-margin: 20px
    hero-top: 84px
    hero-bottom: 24px
    hero-column-gap: 24px
    hero-row-gap: 44px
    intro-gap: 32px
    body-top: 40px
    item-padding: 36px
    item-column-gap: 16px
  xl:
    page-margin: 96px
    hero-top: 96px
    hero-bottom: 56px
    hero-column-gap: 88px
    intro-gap: 48px
    body-top: 140px
    body-column-gap: 140px
    item-padding: 60px
    item-column-gap: 32px
motion:
  drawing-enter:
    duration: 2600ms
    delay: 0ms
    timingFunction: cubic-bezier(0.4, 0, 0.2, 1)
  ink-mark:
    duration: 600ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0.7, 0.2, 1)
  figure-swap:
    duration: 600ms
    delay: 0ms
    timingFunction: ease
  text-recede:
    duration: 400ms
    delay: 0ms
    timingFunction: ease
  hover-underline:
    duration: 250ms
    delay: 0ms
    timingFunction: ease
components:
  page:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.body-md}"
    rounded: "{rounded.none}"
    padding: "{spacing.xl.page-margin}"
  title-vertical:
    textColor: "{colors.primary}"
    typography: "{typography.xl.display-vertical}"
  item:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.headline-item}"
    padding: "{spacing.xl.item-padding}"
  item-rule:
    backgroundColor: "{colors.line}"
    height: "{spacing.hairline}"
  figure:
    textColor: "{colors.primary}"
    size: "{spacing.figure}"
  action-ink:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.tertiary}"
    typography: "{typography.label-action}"
    rounded: "{rounded.none}"
    padding: "{spacing.action-padding}"
  action-muted:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    typography: "{typography.label-action}"
    rounded: "{rounded.none}"
    padding: "{spacing.action-padding}"
  ink-mark:
    backgroundColor: "{colors.tertiary}"
    height: "{spacing.mark}"
  ink-rule-secondary:
    backgroundColor: "{colors.primary}"
    height: "{spacing.mark}"
  tab:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    typography: "{typography.label-tab}"
    rounded: "{rounded.none}"
    height: "{spacing.tab-height}"
    padding: "{spacing.tab-padding}"
  pagination:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    typography: "{typography.label-action}"
    rounded: "{rounded.none}"
    padding: "{spacing.action-padding}"
---

# 極簡編輯 Minimal Editorial

## Overview

像一本安靜的文學刊物，不像網站模板。讀者打開後先看到一個直排的巨型中文標題和一張墨線插圖，然後才慢慢往下讀。整頁幾乎沒有介面：沒有卡片、沒有圖示、沒有色塊，層級完全由字級差距和留白建立。

**記憶點只有一個：直排大標。** 其他元素都要替它安靜下來。

適合日報、選文、建築與設計評論、個人刊物、每次 3 到 10 則的精選。不適合大量資料、需要快速掃描比較的列表，或以照片為主的內容。

### 來源與狀態

- **狀態：** 視覺語言已確認；互動採風格原生原則，不寫死固定二元按鈕。
- **參考實作：** 本文件的 token 取自一份單檔 HTML 參考實作；兩者衝突時以本文件為準。
- **參考來源：** [siiimple.com](https://siiimple.com/about/)。取用的觀念是字體乾淨、留白大方、色彩節制，每件作品只配一張大圖和一小段簡介。
- **來源限制：** 製作時打不開該站，依據是搜尋結果對其 About 頁的摘要，沒有看過實際畫面。直排標題、鋼筆藍和線稿是本規格自己的決定，不是該站的特徵。

## Colors

整頁是「墨印在紙上」，再加一支鋼筆。介面只有三個主色，外加一條線的顏色。

| Token | 為什麼存在 | 何時用 | 何時不用 |
|---|---|---|---|
| `primary` #1E1C18 | 帶暖調的墨色，比純黑更像印刷 | 所有文字、線稿、次要文內動作與細線劃記 | 不當大面積底色 |
| `neutral` #F6F2E8 | 紙。暖底讓襯線字不刺眼 | 整頁背景、線稿中需要遮住後方線條的填色 | 不拿來做「比背景亮一點的卡片」 |
| `tertiary` #2438A6 | 教授的鋼筆藍，代表讀者的落筆與焦點 | 目前啟動的主導互動文字、標題或圖說下的 1.5px 手劃線 | 標題、一般連結、圖示、裝飾、數值一律不用 |
| `line` #D3CCBC | 讓列表有節奏但不成為框 | 列表項目之間的 1px 橫線 | 不圍成方框，不用在文字上 |

一般連結沿用文字色加底線，不用藍色。藍色一旦出現在別處，讀者的手劃記號就失去重量。

需要退讓或非焦點的條目不另設灰色，直接把標題、內文、數值降到 `opacity: .42`；互動文字保持全彩，隨時可再切換。

## Typography

一個家族貫穿全頁，只用 400 字重。層級靠大小，不靠粗細。

- **Libre Caslon Text** 負責拉丁字與數字，數值與尺度因此有古典數字的樣子。
- **Cactus Classical Serif** 負責中文，筆畫帶舊鉛字的個性。這是本風格的靈魂。
- **Noto Serif TC** 補罕用字，之後才是系統字體。

拉丁字體必須排在前面，否則數字會被中文字體接走。

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Cactus+Classical+Serif&family=Hanken+Grotesk:wght@400&family=Libre+Caslon+Text&family=Noto+Sans+TC:wght@400&family=Noto+Serif+TC:wght@400&display=swap">
```

規格的尺寸只收單一數值，所以流動字級拆成 `sm` 和 `xl` 兩端。實作請用下表的算式：

| Token | 實際 CSS | 用途 |
|---|---|---|
| `display-vertical` | `min(19.5svh, 15vw)`，≤860px 改 `min(22vw, 150px)` | 每頁唯一的直排標題，2 到 4 個中文字 |
| `headline-item` | `clamp(29px, 3.3vw, 50px)` | 項目名稱 |
| `rating` | `clamp(22px, 2vw, 30px)` | 右側關鍵數字或尺度 |
| `lead` | `clamp(18px, 1.45vw, 22px)`／行高 2，≤860px 改 16px／1.95 | 開場段落，每頁一段 |
| `body-md` | 17px，≤860px 改 16px | 項目說明 |
| `body-sm` | 15px | 數據句、手機版日期 |
| `note` | 14.5px | 頁尾註解、圖說 |
| `label-action` | 16px | 文內互動文字、視角切換、翻頁 |
| `label-tab` | 13px Hanken Grotesk | 頂部分頁。唯一的無襯線字，讓導覽退到內容之外 |

`display-vertical` 的兩個數值是換算結果：375px 寬時為 82.5px，1440×900 時為 175.5px。它同時受高度限制，四個字約佔 78svh，剛好留在第一屏內；五個字就會超出，請改短標題。桌面版的地點與日期為 17px、行高 1.75。

行長限制：開場 `19em`、項目說明 `25em`、註解 `36em`。中文行高不得低於 1.7，標題除外。

## Layout

**密度極低。** 第一屏只放標題、日期、開場、數據和一張圖。

### 第一屏（桌面）

三欄格線，高度至少 `100svh`：

```text
| 日期與地點          |                  |  每  |
|                     |                  |  日  |
|                     |      線稿        |  巡  |
| 開場段落            |    （貼底）      |  邏  |
| 數據句              |                  |      |
```

```css
.hero{min-height:100svh;padding:96px 0 56px;display:grid;
  grid-template-columns:minmax(0,1fr) minmax(0,1.15fr) auto;column-gap:clamp(24px,5vw,88px)}
.hero h1{grid-column:3;writing-mode:vertical-rl;line-height:1;margin-right:-.06em}
.hero .intro{display:flex;flex-direction:column;justify-content:space-between;gap:48px}
.hero figure{align-self:end;justify-self:center;width:min(100%,56vh)}
```

左欄把日期推到頂、開場推到底，中間的空白是刻意的，不要補東西。

### 內文

- 左側 1fr 放置頂圖，右側 1.9fr 放列表，欄距 `clamp(32px, 8vw, 140px)`，與第一屏相隔 `clamp(64px, 12vh, 140px)`。
- 左圖 300px，`position: sticky`，停在視窗垂直中央。隨閱讀位置或讀者點選切換線稿視角，同時只顯示一張。sticky 的祖先不可設 `overflow: hidden`。
- 每則是兩欄格線：第一列「名稱／關鍵數值」，第二列「說明／情境文字動作」。間距 14px × 32px，上下內距 `clamp(36px, 5.4vh, 60px)`。
- 頁面左右邊距 `clamp(20px, 5.5vw, 96px)`。

### 手機版（≤860px）

- 標題仍然直排，靠右；日期與開場排在左邊；線稿移到下方，寬 `min(78vw, 420px)`。
- 置頂圖改為內嵌或改由上方主線稿承擔多視角切換；列表改單欄，說明和文字動作各佔一整列。
- 375px 寬時左邊文字欄約剩 229px，日期每行不要超過 15 個字。
- 不得出現橫向捲動。

## Elevation & Depth

完全平面。沒有陰影、沒有模糊、沒有浮層，也沒有深淺底色疊出的層次。

先後順序只用三種方式表達：字級差距、留白、1px 橫線。導覽固定在頂部，底色與紙相同且不透明，不加陰影或底線。

## Shapes

所有元素都是直角（`rounded.none`），而且大多沒有外框，所以看不見「形狀」。畫面裡的曲線只來自插圖。

插圖規格：

- 單一墨色線稿，畫布 400×400，線寬約 1.1（縮到 300px 時改 1.4），圓頭端點。
- 不填色；需要遮擋時填紙色。
- 用密度製造明暗，例如溝槽、刻度、放射線、網紋，不用灰階或漸層。
- 每則內容一張或一組多視角線稿，畫的是那個東西本身，不是象徵圖示。

## Motion & Micro-interaction

全頁只有一次非使用者觸發的動態：第一屏的線稿自己把自己畫完。其餘都是對閱讀捲動與手勢的回應。

| Token | 什麼在動 | 做法 |
|---|---|---|
| `drawing-enter` | 第一屏線稿 | 路徑設 `pathLength="1"`，`stroke-dashoffset` 由 1 到 0，載入後一次 |
| `ink-mark` | 鋼筆手劃線 | `background-size` 寬度 0 到 100%，如鋼筆劃過字底 |
| `figure-swap` | 線稿視角與置頂圖切換 | 只換 `opacity` |
| `text-recede` | 退讓的對照文字 | `opacity` 到 .42 |
| `hover-underline` | 文內互動底線 | `text-decoration-color` 由透明到目前文字色 |

文字區塊不做淡入上滑，讀者不該等文字出現。`prefers-reduced-motion: reduce` 時關閉平滑捲動，線稿直接完整顯示，狀態變化立即完成。

## Voice & Content Strategy

- **語氣：** 安靜、具體、帶一點節制的觀察。像一位建築師或老教授的手札，不像產品公告。不用驚嘆號，不用行銷形容詞。
- **標題：** 2 到 4 個中文字的名詞，例如「綠美圖」「每日清單」。不加副標、不加英文小標。
- **項目說明：** 一句話，說它做什麼與它的空間氣質，25 至 40 字上下。
- **互動語彙：** 依內容情境命名（例如「正立面」「軸測」「剖面」「掀開薄紗」「對照館圖」），保持 2 到 4 字的安靜動詞或名詞，絕不寫死通用二元詞彙。
- **數據：** 寫成句子：「量體高 12 至 48 公尺，總樓地板約 58,000 平方公尺。」不拆成大數字卡片。
- **狀態回饋：** 放在圖說或列表結尾的單行細字，加 `aria-live="polite"`，直接陳述目前的視角、圖層或閱讀狀態。
- **空狀態：** 說明事實並給下一步，例如「今天沒有新札記。昨天的還在。」附上前一日連結。
- **數字與日期：** 「2026 年 12 月 22 日」，數字與中文間留半形空格。

## Components

`padding` 在規格裡只能是單一數值，下表是完整寫法。

| 元件 | 完整 CSS 尺寸 | 說明 |
|---|---|---|
| `action-ink` / `action-muted` | `padding: 10px 0`，相鄰距 22px | 純文字動作，沒有框和底色 |
| `item` | `padding: clamp(36px, 5.4vh, 60px) 0` | 上方 1px `line`，最後一則再加下線 |
| `tab` | 導覽高 52px，連結 `padding: 19px 0` | 間距 `clamp(18px, 2.4vw, 34px)` |
| `pagination` | `padding: 10px 0`，間距 22px | 見下方說明 |

### 風格原生互動原則

極簡編輯的互動不是按鈕，而是**手寫批註與翻頁檢視**：

1. **排印劃記手勢（Typographic Mark Gesture）：** 所有可互動項目維持純文字形態，無外框、無底色；滑過時以 `hover-underline` 浮出 1px 底線，啟動後以 1.5px `ink-mark` 鋼筆藍底線從左至右劃出狀態。
2. **線稿連動檢視：** 捲動條目、點選標題或輕觸視角字詞，直接切換線稿的立面、軸測、剖面或圖層（例如調光、顯示結構線、切換功能分區），不打斷閱讀節奏。
3. **情境自訂，禁止固定二元對：** 每份刊物應根據主題設計有意義的互動（例如多視角建築線稿、光影／材質薄紗拖曳、閱讀筆記劃線），而非在每則項目下重複貼上固定的二元評判按鈕。

### 文內互動動作與手劃線

- 使用 `<button type="button" aria-pressed="false">`（單一開關或同組多選一視角切換），必要時以視覺隱藏文字補充語意。
- 同一組互動只讓當前焦點使用鋼筆藍 `tertiary`，其餘維持墨色 `primary`。

| 狀態 | 鋼筆藍主導動作（`action-ink`） | 墨色次要動作（`action-muted`） |
|---|---|---|
| 預設 | 鋼筆藍文字，無底線 | 墨色文字，無底線 |
| 滑過 | 底線浮現，偏移 6px | 同左 |
| 已啟用 | 底線常駐；對應標題或條目下方劃出 1.5px 鋼筆藍線（`96%` 處） | 底線常駐；可搭配 1.5px 墨線標註或讓對照條目退至 `.42` |
| 鍵盤焦點 | 2px 目前文字色外框，外距 4px | 同左 |

```css
.item h3 span{background:linear-gradient(var(--mark),var(--mark)) no-repeat 0 var(--y)/0 1.5px;
  transition:background-size .6s cubic-bezier(.2,.7,.2,1)}
.item.is-marked{--mark:#2438A6;--y:96%}
.item.is-marked h3 span{background-size:100% 1.5px}
.item.is-receded :is(h3,p,.metric){opacity:.42}
```

這裡的 `linear-gradient` 兩端同色，只是用來畫一條可動的線，不是漸層效果。

### 分頁標籤

頂部切換分類或頁面用。文字標籤，未選 `opacity: .66`，滑過與目前項為 1；目前項加 1px 底線、偏移 7px，並設 `aria-current`。不用膠囊、不用底色。手機版隱藏站名，標籤平均分佈，最多 6 個、每個 2 字。

### 翻頁

沿用文內互動動作的純文字樣式，左「前一日」、右「後一日」，墨色，滑過出現底線。沒有前後頁時直接不顯示。不放頁碼方塊，不用鋼筆藍。

## Do's and Don'ts

**要**

- 每頁只有一個直排標題，讓它是最大的東西。
- 讓空白維持空白，尤其是第一屏左欄中段。
- 新增元素前，先試著只用字級和間距解決。
- 鋼筆藍只留給當下唯一的主導互動與手劃線。
- 依內容設計排印底線、線稿視角或圖層檢視等風格原生互動。

**不要**

- 不要寫死固定的是非二元決策按鈕（yes/no 按鈕對）；互動方式應隨內容與情境設計。
- 不要紫藍漸層，也不要任何漸層背景。
- 不要玻璃擬態、背景模糊、半透明面板。
- 不要圓角卡片加陰影，不要把每則內容包進框裡。
- 不要三欄圖示特色區、統計磚、膠囊徽章這類模板零件。
- 不要把強調色換成赤陶或橘褐色；奶油底配赤陶是常見的自動生成樣貌。
- 不要用粗體、斜體或變色強調標題裡的某個詞。
- 不要在標題上方加小標籤，不要加 01、02、03 編號。
- 不要讓每個區塊都淡入上滑。
- 不要用照片取代線稿，也不要混用兩種插圖風格。
