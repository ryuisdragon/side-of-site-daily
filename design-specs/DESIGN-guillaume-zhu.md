---
version: alpha
name: 台中五景 One Ball, Five Sites
description: 一屏只有一句巨字、一個 3D 鏡頭、一段說明。往下捲是換鏡頭，一顆橘球貫穿五個現場，每章換一個身分，抓住它就能改變畫面。
colors:
  primary: "#1F1D1D"
  cream: "#F5E7DF"
  sun: "#FF6B1A"
  art:
    model-white: "#FFF9F4"
    shade-tint: "#B3A29C"
    river: "#CCB8AD"
    glass: "#9E8F8A"
    lamp: "#FFE6D4"
typography:
  caption:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.65
  tag:
    fontFamily: '"Bricolage Grotesque", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 15px
    fontWeight: 800
    lineHeight: 1
  nav-label:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1
  note:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 15.1px
    fontWeight: 500
    lineHeight: 1.6
  xl:
    hero-title:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 345px
      fontWeight: 800
      lineHeight: 1.02
      letterSpacing: -0.04em
    chapter-title:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 450px
      fontWeight: 800
      lineHeight: 1.02
      letterSpacing: -0.04em
    number:
      fontFamily: '"Bricolage Grotesque", "Noto Sans TC", sans-serif'
      fontSize: 324px
      fontWeight: 700
      lineHeight: 1.02
      letterSpacing: -0.04em
    manifesto:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 172.8px
      fontWeight: 800
      lineHeight: 1
      letterSpacing: -0.03em
    index-link:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 111.6px
      fontWeight: 800
      lineHeight: 1.12
      letterSpacing: -0.04em
  sm:
    hero-title:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 87.9px
      fontWeight: 800
      lineHeight: 1.02
      letterSpacing: -0.04em
    chapter-title:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 117.2px
      fontWeight: 800
      lineHeight: 1.02
      letterSpacing: -0.04em
    caption:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 16px
      fontWeight: 500
      lineHeight: 1.65
    manifesto:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 64px
      fontWeight: 800
      lineHeight: 1
      letterSpacing: -0.03em
    index-link:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 58.1px
      fontWeight: 800
      lineHeight: 1.12
      letterSpacing: -0.04em
rounded:
  none: 0px
  hero-frame: 18px
  caption: 18px
  exit-frame: 32px
  full: 9999px
spacing:
  hero-inset: 12px
  hero-inset-sm: 8px
  ball-dot: 30px
  ball-hit: 64px
  ball-edge: 46px
  ball-edge-sm: 34px
  tag-offset: 54px
  tag-ring: 2px
  nav-row: 20px
  nav-far: 12px
  nav-near: 28px
  nav-current: 48px
  nav-line: 2px
  focus-ring: 3px
  focus-offset: 5px
motion:
  nav-line:
    duration: 450ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
  nav-label:
    duration: 250ms
    delay: 0ms
    timingFunction: ease
  ball-scale:
    duration: 500ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 2.2, 0.5, 1)
  letter-hop:
    duration: 360ms
    delay: 30ms
    timingFunction: ease-out
  camera-follow:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  ball-follow:
    duration: 96ms
    delay: 0ms
    timingFunction: ease-out
components:
  scene-cream:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.chapter-title}"
  scene-ink:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.cream}"
    typography: "{typography.xl.chapter-title}"
  scene-hero:
    backgroundColor: "{colors.sun}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.hero-title}"
    rounded: "{rounded.hero-frame}"
  caption-cream:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.caption}"
  caption-ink:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.cream}"
    typography: "{typography.caption}"
    rounded: "{rounded.caption}"
  ball:
    backgroundColor: "{colors.sun}"
    size: "{spacing.ball-dot}"
    rounded: "{rounded.full}"
  ball-hero:
    backgroundColor: "{colors.cream}"
    size: "{spacing.ball-dot}"
    rounded: "{rounded.full}"
  ball-tag:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.cream}"
    typography: "{typography.tag}"
    rounded: "{rounded.full}"
  index-sheet:
    backgroundColor: "{colors.sun}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.index-link}"
  nav-current:
    backgroundColor: "{colors.primary}"
    width: "{spacing.nav-current}"
    height: "{spacing.nav-line}"
---

# 台中五景 One Ball, Five Sites

## Overview

像看一支只有定場鏡頭的短片。每一屏只說一句話，字大到撐滿畫面，白色建築模型站在字的前層，每章至少有一鏡把字擋掉一截，其餘全部留白。往下捲不是往下讀，是換下一個鏡頭。

**大膽只花在三件事：撐滿畫面的字、真的 3D 模型擋在字前、一顆能抓的橘球。** 其餘保持安靜：三個色、一段說明、七條短線。

### 一句話檢驗

隨機停在任何一屏，都只能數出「一句大字、一個主體、一段說明、一顆球」。多一樣就是做錯。

### 適合與不適合

適合 4 到 6 個主題、每個主題有實體形狀和一兩個可信數字的介紹頁。不適合長文、比價、表單、即時資料，或沒有形體可以建模的主題。

### 標記方式

- 沒有標記的內容：**已實作**，數值取自 HTML 原始碼。
- **【推定】**：HTML 裡沒有，是修正建議或延伸規則。
- 衝突時的順序：HTML 實際行為 → 本文件 → `spec.md`。`spec.md` 寫於動工前，差異見文末。

### 來源與限制

- **本文件的依據：** `sandbox/batch5/guillaume-zhu/` 內的 `src/index.src.html`（可讀原始碼）、`spec.md`、`src/test.mjs` 與 `shots/` 截圖。
- **參考站：** `guillaumezhu.com`。只讀過 HTML、CSS、JS 與 OG 圖，沒看過實機動態。取用的是節奏、明暗翻面、字母位移和圓點，沒有取用任何圖、字型檔或模型。
- **示意範圍：** 建築依公開描述重新建模，不是測繪。東豐的地形、彎道、隧道位置為示意，頁面上必須寫明。

### 整頁結構

VH 是視窗高。整頁捲動長度 39.9 VH，1440×900 時為 35,910px。

| 順序 | 區塊 id | 底色 | 鏡次 | 區塊高 | 球的身分 |
|---|---|---|---|---|---|
| 0 | `hero` | 橘，內縮圓角框 | 1 | 1.9 VH | 光（米色球） |
| 1 | `manifesto` | 米 | 橫移一句 | 3.4 VH | 無 |
| 2 | `museumbrary` 綠美圖 | 米 | 4 | 5.8 VH | 太陽 |
| 3 | `expo` 會展中心 | 墨 | 5 | 7 VH | 領隊 |
| 4 | `road` 東豐快速道路 | 米 | 4 | 5.8 VH | 車 |
| 5 | `arena` 台中巨蛋 | 墨 | 4 | 5.8 VH | 編織的梭 |
| 6 | `parks` 美樂地 | 米 | 4 | 5.8 VH | 皮球 |
| 7 | `end` | 墨 → 橘 | 曲線字與索引 | 4.4 VH | 沿線走，再放大成滿版橘 |

五個主題章節米墨交替，首尾用橘包起來。

## Colors

介面只有三個色。模型另有五個調和色，只存在於 3D 著色器，不得進入介面。

| Token | CSS 變數 | 何時用 | 何時不用 |
|---|---|---|---|
| `primary` #1F1D1D | `--ink` | 米底與橘底上的字、墨色場景底、球標籤 | 不用純黑代替 |
| `cream` #F5E7DF | `--cream` | 日間場景底、墨底上的字、首屏的球 | 不用純白代替，也不放在橘底上當字 |
| `sun` #FF6B1A | `--sun` | 球、首屏底、結尾滿版 | 不當文字色、不當按鈕色、不出現在模型上 |

每章用三個動態變數換色：`--bg`、`--fg`、`--orb`。切章時直接換，不做顏色漸變；交接由章末收框負責。

**橘色規則：** 五個主題章節裡，整個畫面只有球是橘色。第二個橘色物件出現，就沒人知道該抓哪裡。

### 模型調和色

| Token | RGB（0–1） | 用途 |
|---|---|---|
| `model-white` #FFF9F4 | 1, .976, .957 | tone=1 的受光面 |
| `shade-tint` #B3A29C | .70, .635, .61 | 日間背光面的乘色，偏暖，不是灰 |
| `river` #CCB8AD | .80, .72, .68 | 日間河面 |
| `glass` #9E8F8A | .62, .56, .54 | 玻璃，alpha .34 |
| `lamp` #FFE6D4 | 1, .90, .83 | 夜景牆面透出的光 |

模型每個頂點帶一個 `tone`（0 到 1），底色為 `mix(ink, model-white, tone)`。常用值：主體 .9 到 1、側牆 .8、樹 .26 到 .42、開口 .24、人 .1（夜景 .95）。

### 對比

依 WCAG 2.x 相對亮度手算。

| 組合 | 比值 | 結論 |
|---|---|---|
| 米／墨 | 13.88 | 任何字級可用 |
| 墨／橘 | 5.89 | 任何字級可用 |
| 米／橘 | 2.36 | **不得承載文字。** 只允許首屏的球，旁邊必須有墨色標籤 |
| 導覽遠端短線，墨 45% 疊米 | 2.72 | 低於 3，見下方缺口 |
| 導覽遠端短線，米 45% 疊墨 | 3.87 | 圖形可用 |
| 導覽遠端短線，墨 45% 疊橘 | 2.22 | 低於 3，見下方缺口 |

**已知缺口：** 導覽遠端短線在米底與橘底不足 3:1，經過模型時更難看見。**【推定】修正：** 遠端 opacity 由 .45 改 .65，再實測一次。

## Typography

兩套字各有工作。中文與內文用 Noto Sans TC，數字用 Bricolage Grotesque。

```css
--han:"TC","Noto Sans TC","PingFang TC","Microsoft JhengHei",sans-serif;
--num:"Num","TC","Noto Sans TC","PingFang TC","Microsoft JhengHei",sans-serif;
```

大字用 `--num`：`Num` 只含 `0123456789,.%:`，其餘字元自動落到 `TC`，所以「還差 4.1」不必拆標籤。

### 載入

三個字重：Noto Sans TC 500、800，Bricolage Grotesque 700。子集化成 woff2 後以 base64 內嵌，`font-display:block`，每段設 `unicode-range`。`Num` 宣告為 `font-weight:500 800`，讓 CSS 寫 800 時直接用 700 字檔，不產生假粗體。

改用線上字型時：

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@700&family=Noto+Sans+TC:wght@500;800&display=block">
```

此時把字族名稱改成 `"Bricolage Grotesque"`，並用 `unicode-range:U+30-39,U+2C,U+2E,U+25,U+3A` 限定數字與四個符號。換文案後必須重做子集，否則缺字會悄悄換字體。

### 巨字的字級算法

不要用固定 `vw`。先估整句的寬度權重，再同時受寬與高限制：

```js
weight = 每字加總：數字 .6、逗號或句點 .28、空格 .24、其他 .96
桌機 fs = min(.92 * VW / weight, z * VH)            // z：章名 .5，其餘 .42，可逐句指定
手機 fs = min(.90 * VW / 最長行 weight, .3 * VH / 行數 * (行數>1 ? 1.5 : 1))
```

`|` 只在手機斷行：`東豐|快速道路` 在桌機是一行，在手機是兩行。

| 用途 | 1440×900 | 375×812 | 行高 | 字距 |
|---|---|---|---|---|
| 首屏「台中五景」 | 345px | 87.9px | 1.02 | -.04em |
| 三字章名「綠美圖」 | 450px | 117.2px | 1.02 | -.04em |
| 指定 z=.36 的數字「253」 | 324px | 187.5px | 1.02 | -.04em |
| 宣言 | `max(12vw, 64px)` = 172.8px | 64px | 1 | -.03em |
| 結尾曲線字 | 200 單位 × k，得 164px | 約 112px | 單行 | -.02em |
| 結尾索引 | `min(10vw, 12.4vh)` = 111.6px | `min(15.5vw, 10vh)` = 58.1px | 1.12 | -.04em |
| 說明 | `clamp(16px, 1.25vw, 21px)` = 18px | 16px | 1.65 | 0 |
| 頁尾註記 | `clamp(14px, 1.05vw, 17px)` = 15.1px | 14px | 1.6 | 0 |
| 球標籤 | 15px | 14px | 1 | 0 |
| 導覽文字 | 14px | 不顯示 | 1 | 0 |

宣言在減少動態時改為 `min(9vw, 13vh)`、行高 1.2、可換行。

### 排字規則

- 巨字 2 到 6 個字。超過 6 個字就拆成兩屏，不縮小。
- 每字包一個 `inline-block` 的 `span`，整層 `aria-hidden`；朗讀用的文字留在原本的 `section`。
- 說明用 `word-break:keep-all; text-wrap:balance`，最寬 23em。JS 量出實際行寬後把底板縮到剛好包住字。
- 說明一段一到兩句，桌機最多兩行，手機最多三行。
- 數字用千分位，標籤裡的數字用 `tabular-nums`。

## Layout

### 一屏的構圖

```
+------------------------------------------+
|              上方留白 約 15%              |
|        綠   美   圖      ← 巨字在後       |
|   ●[9:20 拖太陽]                          |
|       ___[]___[ ]___    ← 模型在前       |
| ‾‾‾  |__| |__| |__|                      |
| ‾‾                        說明，靠右下    |
+------------------------------------------+
```

| 元素 | 桌機 | 手機（寬 < 700px） |
|---|---|---|
| 巨字中線 | 章名 36% 高，其餘 27%，可逐句指定 | 章名 25%，其餘 20% |
| 說明 | 右下，右與下各約 2.4vw，靠右對齊 | 左 8px、下 12px，靠左對齊 |
| 導覽短線 | 左 `clamp(26px,2.4vw,38px)`，下 `clamp(28px,4vh,44px)` | 隱藏 |
| 球標籤 | 球右側 54px；球超過 60% 寬時翻到左側 | 固定停在說明上方，左緣 8px |
| 主體位置 | 畫面下半部；高的主體與巨字底部重疊，扁長的主體（會展、東豐、巨蛋的第一鏡）留約 30 到 50px 空隙 | 同，鏡頭拉遠並轉斜角 |

逐句設定，寫在 HTML 的 `data-t`（中線）與 `data-s`（字高上限）：

| 句子 | 中線 | 字高上限 z |
|---|---|---|
| 底下是空的 | 74% | .2 |
| 大樹之門、還差 4.1 | 21% | .34 |
| 2,360、12,600、15,500、253 | 20% | .36 |
| 9.6 公里 | 20% | .32 |

`底下是空的` 是唯一放在下方的句子，因為主角是上方懸空的樓板。手機只接受大於 50 的指定中線，其餘用預設。

### 留白規則

- 說明以外沒有第二欄、沒有卡片、沒有分隔線、沒有地平線。地面只留影子。
- 模型可以出血到畫面外，巨字不可以。
- 巨字被模型遮住的面積以不影響辨識為準，**【推定】** 上限約 25%，且只遮下半部。

### 疊放順序

所有內容放在一個 `position:fixed; inset:0` 的 `#frame` 裡，由後到前：

1. `--bg` 純色。
2. `#back`：巨字。
3. `#still`：沒有 WebGL2 時的靜態圖。
4. `#gl`：**背景透明**的 WebGL 畫布。這是模型能擋住字的關鍵。
5. `#front`：說明。
6. `#man`、`#fin`：宣言與結尾。
7. `#orb`：球，`z-index:3`。
8. `#nav`：在 `#frame` 外，`z-index:5`。

捲動長度由 `main > section` 的高度提供。啟用 JS 後，section 內文字改成視覺隱藏但可朗讀；沒有 JS 時照一般文件流顯示，內距 `12vh 8vw`。

### 斷點

| 條件 | 改變 |
|---|---|
| 寬 < 700px（JS）／≤ 700px（CSS） | 上表的手機欄；像素密度上限由 1.5 改 2；陰影貼圖由 2560 改 1536 |
| 寬高比 < 1.6，且沒有手機專用距離 | 鏡頭距離乘 `(1.6/寬高比)^p`；d<100 時 p=.45，d<200 時 .6，其餘 .82 |

**已知缺口：** 寬度正好 700px 時，CSS 是手機版而 JS 是桌機版。**【推定】修正：** JS 改用 `matchMedia('(max-width:700px)')`。

## Elevation & Depth

深度只來自真實幾何、一盞方向光和陰影貼圖。介面沒有模糊陰影、玻璃或光暈。標籤唯一的 `box-shadow` 是 2px 硬描邊。

### 鏡頭透視

垂直視角固定 **28°**，偏長焦，建築不變形，像在拍模型。鏡頭以目標點為中心，用方位角 `az`、仰角 `el`、距離 `d` 描述：

```js
eye = [x + d*cos(el)*sin(az), max(.6, y + d*sin(el)), z + d*cos(el)*cos(az)]
near = max(.5, d*.03);  far = d*3 + 700
投影矩陣第 3 欄前兩項 = [-ox, -oy]     // 平移畫面，不改變透視；oy 為負，主體往下移
```

用 `oy` 把主體推到畫面下方，不要去抬高目標點，否則透視會跟著變。

### 光與陰影

| 場景 | 光線方向 | 陰影範圍 `sr` | 淡出半徑 `fr` | 夜景 |
|---|---|---|---|---|
| hero | `[mix(-1.5,1.5,u), .95, .62]` | 125 | 240 | 否 |
| museumbrary | 等於太陽的位置 | 135 | 215 | 否 |
| expo | `[-.42, 1, .5]` | 155 | 250 | 是 |
| road | `[-.75, .8, .5]` | 200 | 235 | 否 |
| arena | `[-.6, .95, .7]` | 88 | 150 | 是 |
| parks | `[-.7, .95, .45]` | 165 | 260 | 否 |

- 陰影：正交投影深度貼圖加 3×3 PCF，偏移 `.0012 + .0022*(1-N·L)`。
- 日間地面**只畫影子**：墨色、alpha .34。夜間相反，**只畫被照亮的地方**：米色、alpha .13，形成一池光。
- 所有物件在 `fr*.62` 到 `fr` 之間淡出，因此沒有地平線，也沒有切邊。
- 陰影貼圖只在光線、進度或屋頂狀態改變時重算。

## Shapes

- 介面形狀只有圓（球）、膠囊（標籤）、短線（導覽）和 18px 圓角底板（說明）。
- 首屏框：`inset(12px round 18px)`，手機內縮 8px。
- 章末收框：下緣兩角由 0 變 32px，上緣保持直角。
- 建築一律是素模：沒有貼圖、沒有外框線、沒有反光。質感靠幾何本身，例如網、編條、格柵、階梯狀山體。
- **還沒完成的東西一律用 45 度斜線**，在螢幕空間計算，30% 線、70% 空：`fract((x+y)/(7*dpr)) > .3` 就捨棄像素。斜線物件不投影。

### 簽名技法：施工順序

#### A. 建立頂點格式

每個頂點 9 個浮點數：位置 3、法線 3、`tone`、`material`、`reveal`。`reveal` 是 0 到 1 的出現順序，-1 代表永遠顯示。全部用三角形，不用索引，不用 3D 函式庫。

需要的圖元：`quad`、`box`、`tube`（兩端半徑不同的圓管）、`disc`、`drum`、`blob`（低面數橢球）、`strip`（沿曲線的扁帶）、`pts`（點）。亂數一律用固定種子，每次載入構圖相同。

共用配件：

- **樹：** 高 h。樹幹到 .5h、半徑 .022h；主樹冠在 .66h、半徑 .27h × .36h；副樹冠偏移 (.13h, .08h)、在 .52h。
- **人：** 五邊錐台高 1.25、下半徑 .16、上半徑 .27，加一顆在 1.52 高的頭。沒有五官與四肢。

#### B. 著色器

材質編號：0 素面、1 網、2 玻璃、3 地面、5 燈牆、6 可掀屋頂、7 斜線、8 點、9 水。

```glsl
#version 300 es
// vertex。X = 平移 xyz + 縮放 w，R = 進度，lift = 掀屋頂，ps = 點大小
layout(location=0)in vec3 p;layout(location=1)in vec3 n;layout(location=2)in vec3 k;
uniform mat4 V,L;uniform vec4 X;uniform float R,lift,ps;uniform int grow;
out vec3 w,nn,lp;out vec3 kk;out vec4 sp;
void main(){vec3 q=p;lp=p;
 if(k.y>5.5&&k.y<6.5)q.y+=lift*34.;
 if(grow==1&&k.z>=0.)q.y*=clamp((R-k.z)*26.,0.,1.);
 w=q*X.w+X.xyz;nn=n;kk=k;sp=L*vec4(w,1.);sp.xyz=sp.xyz*.5+.5;
 gl_Position=V*vec4(w,1.);gl_PointSize=clamp(ps*X.w/gl_Position.w,1.6,9.);}
```

```glsl
#version 300 es
// fragment。TS 換成陰影貼圖邊長，N = 夜景，Fr = 淡出半徑，px = 像素密度
precision highp float;precision highp int;precision highp sampler2DShadow;
in vec3 w,nn,lp;in vec3 kk;in vec4 sp;out vec4 o;
uniform vec3 S,eye;uniform float N,R,lift,Fr,px;uniform sampler2DShadow sh;uniform int pass;
float hash(vec2 p){return fract(sin(dot(floor(p),vec2(12.9898,78.233)))*43758.5453);}
void main(){int m=int(kk.y+.5);
if(kk.z>=0.&&kk.z>R)discard;                                   // 依進度出現
if(m==6&&(pass==1?lift>.35:hash(gl_FragCoord.xy)<lift*1.6))discard; // 屋頂溶解
if(m==7&&pass==0&&fract((gl_FragCoord.x+gl_FragCoord.y)/(7.*px))>.3)discard;
if(pass==1){if(m==1){float d=fract(lp.y*.8+(lp.x+lp.z)*.4);if(d<.45)discard;}
 if(m==7||m==2)discard;o=vec4(1);return;}
vec3 ink=vec3(.122,.114,.114),white=vec3(1.,.976,.957);
vec3 n=normalize(nn);if(dot(n,eye-w)<0.)n=-n;
float s=1.;vec3 c=sp.xyz;float nl=dot(n,S);
if(c.x>0.&&c.x<1.&&c.y>0.&&c.y<1.&&c.z<1.){float b=.0012+.0022*(1.-max(nl,0.));s=0.;
 for(int i=-1;i<=1;i++)for(int j=-1;j<=1;j++)s+=texture(sh,vec3(c.xy+vec2(i,j)*1.1/TS,c.z-b));s/=9.;}
float fade=1.-smoothstep(Fr*.62,Fr,length(w.xz));
if(m==3){float a=N>.5?s*.13*(1.-smoothstep(Fr*.2,Fr*.9,length(w.xz))):(1.-s)*.34*fade;
 o=vec4((N>.5?vec3(.96,.906,.875):ink)*a,a);return;}
float l=s*smoothstep(0.,.5,nl);
vec3 base=mix(ink,white,kk.x);float a=1.;
vec3 shade=vec3(.70,.635,.61)*(.9+.16*n.y+.09*n.x+.03*n.z);
vec3 day=base*mix(shade,vec3(1.015),l);
vec3 night=base*(vec3(.27,.25,.245)*(.9+.35*n.y+.2*n.x)+vec3(.86,.79,.75)*l);
vec3 col=mix(day,night,N);
if(m==5){float e=1.-.75*fract((lp.y-3.4)/8.7);col=mix(day*vec3(.95),vec3(1.,.90,.83)*(.62+.38*e),N);}
if(m==8){if(length(gl_PointCoord-.5)>.5)discard;col=base*mix(.72,1.,l);}
if(m==9)col=mix(vec3(.80,.72,.68),vec3(.3),N)*mix(.86,1.,s);
if(m==7){col=N>.5?vec3(.96,.906,.875)*(.55+.4*max(n.y,0.)):mix(ink,vec3(.45),.25);}
if(m==2){a=.34;col=mix(day,vec3(.62,.56,.54),.6);}
if(m==1){vec2 u=abs(n.x)>.5?lp.zy:lp.xy;
 vec2 g=vec2(u.x/1.5+u.y/.72,u.x/1.5-u.y/.72);vec2 f=abs(fract(g)-.5);vec2 fw=fwidth(g);
 vec2 q=1.-smoothstep(vec2(.13)-fw*.6,vec2(.13)+fw*.6,f);float t=max(q.x,q.y);
 float far=smoothstep(.25,.75,max(fw.x,fw.y));a=mix(t,.52,far);
 vec2 e=abs(fract(u/vec2(4.5,6.)+.5)-.5)*vec2(4.5,6.);
 float seam=1.-smoothstep(.05,.05+fwidth(u.x)*1.2,min(e.x,e.y));
 a=max(a,seam*mix(.9,.62,far));col*=mix(.97,1.,far);}
a*=fade;o=vec4(col*a,a);}
```

`#version 300 es` 必須是字串的第一行。輸出是預乘 alpha，混色用 `blendFunc(ONE, ONE_MINUS_SRC_ALPHA)`，畫布開 `alpha:true, antialias:true, premultipliedAlpha:true`。

每格繪製順序：陰影（需要時）→ 清成全透明 → 地面（不寫深度）→ 實體 → 斜線 → 點 → 半透明的網與玻璃（不寫深度）。

`far` 是網的遠近切換：貼近看得到菱形孔，退遠時改成 52% 的均勻薄霧。少了它，遠景會出現摩爾紋。

#### C. 五個模型

1 單位約 1 公尺，y 向上。以下是本作配置；換主題時沿用做法，形體重新建。

**1. 綠美圖**

八個量體，欄位為 `x, z, 寬, 深, 底面高, 頂面高`：

```js
[-54,8,31,35,6,27] [-29,-15,37,31,8,38] [-7,9,31,33,6,21] [15,-17,37,35,9,48]
[41,5,34,37,6.5,31] [65,-17,29,29,8,41] [-24,34,30,21,5,16] [24,33,28,22,4.4,12]
```

1. 內牆每邊比量體縮 1.5，tone .93，側面 .8。
2. 每面每 7 高一排深色長條開口，每排 1 到 2 個，寬為該面的 16% 到 58%。
3. 外掛一層網，材質 1，只有四個側面，並超出屋頂與底面。上下框與四角用細管收邊。
4. 底下用半徑 .2 的細柱，間距約 6.2。
5. 高度低於 30 或高於 45 的量體，屋頂種 9 棵小樹。
6. 地面加 90 個人，外圍最多 64 棵樹，避開建築與前景。

**2. 會展中心**

1. 入口 12 棵樹狀柱，位置 x 為 -15.5、0、15.5，z 為 -31、-10.5、10.5、31。主幹高 8.5、半徑 1.25 到 .8，頂端分 4 枝，再分兩代，每次 4 枝，半徑乘 .6。
2. 枝端必須落在屋頂曲面上：`y = 25 + 2.6 sin(.13x+.6) + 2.2 cos(.095z) + .0016x²`。屋頂是網格，不是實板，範圍 x ±24.5、z ±43。
3. 東館在 x 30 到 126、z ±43、牆高 17，正面有 49 片直向格柵。屋頂為六個波，材質 6，可掀。
4. 西館是東館的 x 鏡射，全部改材質 7。
5. 攤位 59 × 40，共 **2,360** 個，背對背成排，每 20 欄留一條走道。
6. 人是 **12,600** 個點，每 8 個有 1 個在廣場，其餘在走道。依「到入口的距離加 0 到 26 的亂數」排序，序號 ÷ 12,600 就是 `reveal`。

**3. 東豐快速道路**

1. 路線用 Catmull-Rom 串起 11 個控制點，再換算成等弧長 `road(u)`，u 為 0 到 1：

```js
[-190,0][-150,16][-108,4][-66,-20][-22,-8][14,22][54,20][92,-10][130,-16][172,8][210,12]
路面高 y = 12 + 3.5*sin(7u+.4) + 2*sin(3u)
```

2. 首尾兩點只當切線，曲線不經過。
3. 橋面切 460 段，半寬 3.6，含護欄、底部箱梁。u ≤ 5.5/9.6 用實體，之後改材質 7。
4. 橋墩 61 個位置，T 形：圓柱加上寬下窄的帽梁。隧道洞口在 u .735 與 .845，其間 .745 到 .835 不放橋墩。
5. 山是一層層疊起來的等高線板，每層高 2.6，半徑隨高度以 `sqrt(1-f)` 收，輪廓加四個正弦擾動。隧道山半徑 29、高 24，兩端有拱形洞口。
6. 河是一條寬 8 到 16 的彎帶，兩端各有白色小屋聚落，路上 34 台車只放在已通車段。

**4. 台中巨蛋**

```js
TIER = [[3.4,11.5,1,1.13],[12.2,11,1,1.1],[20.6,10,.95,1]]   // 底高, 高, 底徑, 頂徑
shell(k,a,v,off): r = mix(r0,r1,v^1.5)
  y = 底高 + 高*v + v*(1.7 sin(3a+1.9k) + .9 sin(5a-k))        // 起伏的簷口
  x = cos(a)*(47r+off);  z = sin(a)*(39r+off)
```

1. 每層兩組斜條，各 72 條，寬 1.02，tone 1 與 .84。第 i 條角度 `i/72*2π ± v*tw`，`tw = 2π*8/2/72`。
2. 斜條沿法線前後起伏：`off = ±.17*cos(8πv)`。`tw` 與 8 個交點對齊，才是真的一上一下；只調傾角就會變成穿模。
3. 每層 8 條細橫條放在 `off = -.26`，tone .62。上下緣用半徑 .4 的圓管收邊。
4. 編紋後方有一圈燈牆，材質 5，夜景時從縫裡透光。
5. 屋頂用同樣兩組斜條各 64 條，加 11 圈橫條，中央留洞。整層材質 6，可掀。
6. 碗形看台 34 排，座位點依每排周長分配，最後一排吃掉餘數，總數**剛好 15,500**。
7. `reveal` 由低到高：三層各佔 1/3.5，屋頂 .86 到 1。

**5. 美樂地**

1. 中央公園半徑 25，全部細作：輪椅可上的折返坡道與溜滑梯、鳥巢鞦韆、半球攀爬網、有天窗的公廁、坐輪椅的人。
2. 另外 252 座小公園用葉序排列：`r = 9.2*sqrt(n+10.5)`、`角度 = 2.399963*n`。圓盤半徑 5.9。
3. 五種小遊具：溜滑梯、鳥巢鞦韆、攀爬架、蹺蹺板、旋轉盤。第 1 到 200 座各放 3 個，其餘各放 2 個。
4. 公廁用 `floor(n*107/252)` 遞增的地方放一座，分布均勻。
5. 加上中央公園的 1 座公廁和 3 座遊戲場，總數為 **253、108、707**。
6. `reveal = n/253`，並啟用 `grow`，讓公園從地面長高。

**首屏群像：** 五個模型同場，以 `x, z, 縮放` 擺放：綠美圖 -76,-4,.29；會展 -41,10,.16；東豐 2,-16,.15；巨蛋 42,6,.34；美樂地 79,4,.62。略過攤位、人群、座位和 252 座小公園。

#### D. 鏡頭表

角度單位是弧度。`ox` 全部為 0。手機欄只列要覆寫的值。

| 場景／句子 | az | el | d | 目標 x,y,z | oy | 其他 | 手機覆寫 |
|---|---|---|---|---|---|---|---|
| 台中五景 | -.06 | .2 | 250 | 0,12,0 | -.22 | | d 590, oy -.1, az -1, el .46 |
| 綠美圖 | .12 | .1 | 292 | 4,20,0 | -.42 | | oy -.2 |
| 八個量體 | -.62 | .62 | 330 | 4,14,4 | -.2 | | oy -.02 |
| 一層鋁網 | .35 | .07 | 64 | 12,43,0 | -.3 | | oy -.06 |
| 底下是空的 | .16 | .05 | 34 | -19,2.9,44 | .16 | | oy .2, d 52 |
| 會展中心 | 0 | .11 | 330 | 0,14,0 | -.42 | | oy -.06, az -.95, el .42, d 830 |
| 大樹之門 | .2 | .03 | 84 | 0,15,30 | -.36 | | oy -.1 |
| 2,360 | .22 | .8 | 250 | 72,0,0 | -.4 | lift 1 | oy -.02 |
| 12,600 | -.55 | .6 | 235 | 58,0,4 | -.4 | lift 1 | oy -.02 |
| 2031 | -.5 | .3 | 300 | -34,8,0 | -.36 | | oy -.04, az -1.05, el .5, d 760 |
| 東豐快速道路 | .12 | .24 | 400 | 0,10,0 | -.42 | | oy -.12, az -1, el .45, d 820 |
| 5.5 公里 | .72 | .13 | 118 | 跟車 | -.4 | follow 1 | oy -.1 |
| 還差 4.1 | -.55 | .34 | 158 | 跟車 | -.46 | follow 1 | oy -.14 |
| 9.6 公里 | 0 | .85 | 455 | 10,0,-6 | -.3 | | oy 0, az -1.12, el .8, d 880 |
| 台中巨蛋 | .2 | .13 | 205 | 0,17,0 | -.4 | | oy -.2 |
| 一上一下 | -.4 | .08 | 58 | -15,22,32 | -.34 | | oy -.1 |
| 15,500 | .35 | 1.0 | 248 | 0,8,0 | -.36 | lift 1 | oy -.02 |
| 2030 | -.45 | .3 | 215 | 0,14,0 | -.36 | | oy -.08 |
| 美樂地 | .1 | .16 | 92 | -1,3,0 | -.4 | | oy -.08, el .42, d 222 |
| 108 | -1 | .15 | 27 | 14.5,2.4,-3.4 | -.4 | | oy -.08 |
| 707 | -.2 | .27 | 52 | -1,2.5,2 | -.34 | | oy 0, d 128, el .4 |
| 253 | .25 | .9 | 700 | 0,0,4 | -.18 | | oy .02, el 1.25, d 1400 |

每章的鏡頭要在「遠、近、俯、低」之間跳，不要連續兩屏同一種距離。手機的細長主體要轉成約 -1 弧度的斜向，讓它沿對角線退遠，而不是縮成一條線。

跟車時，目標點改成 `球位置 - [0,4,0]`。

#### E. 球的路徑

| 章 | 位置（u 為 0 到 1） | 標籤文字 | 提示 |
|---|---|---|---|
| 首屏 | `[mix(-104,104,u), 2, 32]` | 早上（<.4）、中午（<.6）、下午 | 拖我 |
| 綠美圖 | `a=π(.13+.74u)`，`[-108cos a, 16+66 sin a, 62]` | 6:30 到 17:30，每 10 分一格 | 拖太陽，影子會動 |
| 會展 | 七個點 `(x,z)`：-6,92／0,52／4,20／22,2／38,.8／78,.8／118,.8，y=2.6 | `u*12600` 人 | 拖著領隊進場 |
| 東豐 | `road(u)`，路面上 1.9 | `9.6u` 公里，已通車／未通車 | 拖車子往前開 |
| 巨蛋 | `k=3.5u`，角度 `.9+4πu`，沿編織面往上繞兩圈 | 這張圖編好 N% | 拖著梭子往上編 |
| 美樂地 | `a=1.25-1.9u`，`r=mix(12,150,√u)`，y=2.2 | `253u` 座公園，至少 1 | 拖球，公園一座座長出來 |

球是 DOM 元素，用同一個投影矩陣把 3D 位置換成螢幕座標，所以可以被鍵盤聚焦。它永遠在最上層，不會被模型擋住。

巨蛋的 `reveal` 進度是 `mix(.06, 1.02, u)`，避免起點全空、終點缺最後一條。美樂地用 `u + .004`，u 小於 .004 時只留中央公園。

### 換主題時怎麼套【推定】

1. 每個主題找一個具體形體，和一個可以逐個畫出來的數量。
2. 決定球在那個現場**是什麼**。它必須是現場裡本來就會移動的東西。
3. 每章寫 4 到 5 句，每句配一個不同距離的鏡頭。沒有新鏡頭可以配的句子就刪掉。
4. 重新建模。不得把本作的建築、樹或人搬到別的風格。

## Motion & Micro-interaction

捲動就是時間軸。除了追隨緩動，靜置時畫面完全不動。不要加自動旋轉或漂浮。

### 一個鏡次的時間表

一個鏡次等於 **1.2 VH** 的捲動。`f` 是鏡次內的進度 0 到 1。

| f | 捲動量 | 發生什麼 |
|---|---|---|
| 0 → .30 | 36vh | 巨字逐字從下方進場；鏡頭完成後半段移動 |
| .20 → .34 | 17vh | 說明淡入 |
| .34 → .70 | 43vh | **停格。** 字與鏡頭都不動，只有球可能還在走 |
| .70 → 1 | 36vh | 鏡頭開始往下一個位置移動 |
| .74 → .86 | 14vh | 說明淡出 |
| .76 → 1 | 29vh | 巨字逐字往上離場 |

停格是整個風格的核心。把它縮短，頁面就會變成一直在動的特效展示。

```js
q  = clamp(章內捲動 / (len*VH), 0, .9999) * 鏡次數;  f = q - floor(q)
out3 = t => 1-(1-t)**3;  in3 = t => t**3;  io3 = t => t<.5 ? 4*t**3 : 1-(2-2*t)**3/2
// 第 k 個字，共 N 個；e._k = .55 到 1.30 的固定亂數
a = out3(clamp(f/.3*1.25 - k*.25/N))
b = in3(clamp((f-.76)/.24*1.25 - k*.25/N))
translateY = (1-a)*e._k*.95*VH - b*.85*VH
```

進場位移為 52% 到 124% VH，每個字不同，所以像各自落定。出場距離統一。只移動，不淡入、不旋轉、不縮放。章內最後一句不出場，由收框帶走。首屏的字一開始就在定位。

### 鏡頭

```js
f > .7 且有下一鏡：t = io3((f-.7)/.6)，由本鏡往下一鏡
f < .3 且有上一鏡：t = io3((f+.3)/.6)，由上一鏡往本鏡
```

`az、el、d、目標、oy、lift、follow` 全部一起內插。之後每格再補 13% 的差距，在 60Hz 約 120ms 走完 63%。球的進度每格補 16%，約 96ms。

每章開頭，模型在前 42vh 的捲動內從畫面下方升上來：`oy -= 1.5*(1-out3(章內捲動/(.42VH)))`。

### 球的自動進度

- 首屏、綠美圖、東豐、巨蛋：`u = mix(起點, 終點, clamp(q/(鏡次數-.25)))`，範圍依序為 .3–.7、.16–.86、.04–1、.42–1。
- 會展：每鏡停在 .1、.32、.46、1、1。美樂地：0、0、.1、1。用 `smoothstep(0,.6,f)` 走到該鏡的值；最後一鏡用 `smoothstep(0,.62,f)`。

這樣「12,600」那一屏的人剛好在字落定後填滿。

### 章節交接

每章最後 1 VH 是交接，`e` 為 0 到 1：

1. 整個 `#frame` 上移 `e × VH`。
2. 水平縮到 95%，在 e=.625 到底，原點在上緣中央。
3. 下緣圓角在 e=.25 達到 32px。
4. 露出 `body` 的底色，也就是下一章的底色。
5. 導覽在 e 0 到 .1 淡出，下一章恢復。

### 宣言

「這裡的數字，都照數量一個一個畫出來。」（含標點 18 字）由右往左橫移：x 從 1.02 VW 到 -1.02 倍句寬，走 3.1 VH。每字先帶著 ±230px 的垂直位移和 ±35° 的旋轉，進入畫面後彈回：

```js
elastic = t => t<=0?0 : t>=1?1 : 1 + 2**(-9*t)*sin((t*5-.75)*TAU/3)*1.05
k = elastic(clamp(1-(x+字的左緣)/(.98*VW))*1.25)
transform = translateY((1-k)*字的位移) rotate((1-k)*字的角度)
```

### 結尾

1. 文字「下次來台中，挑一個現場走進去。」沿 SVG 曲線排列，隨捲動逐字出現。viewBox 為 `0 0 4200 900`，曲線：

```
M60 640C420 180 880 120 1240 420S1980 860 2420 560S3180 60 3620 300S4300 760 4900 620S5900 200 6600 420
```

2. 縮放 `k = VH/900 × .82`，手機 .62。球走在曲線上方 26 單位，水平最遠停在 62% VW，之後改由整條線左移。前段走 2.2 VH。
3. 從 2.35 VH 起的 .75 VH 內，以球心為圓心的 `clip-path: circle()` 放大到滿版橘，緩動 `io3`。
4. 滿版橘上是五個章節的大字連結與示意圖聲明。

### 手勢表

| 對象 | 滑鼠 | 觸控 | 鍵盤 | 結果 |
|---|---|---|---|---|
| 球（一般） | 按住沿路徑拖 | 同，`touch-action:none` | 方向鍵 ±4%，PageUp/Down ±20%，Home/End 到底 | 陰影、人數、公里或公園即時改變 |
| 球（跟車時） | 左右拖，90% VW 走完全程 | 同 | 同上 | 鏡頭跟著車 |
| 球（巨蛋） | 往上拖，50% VH 走完；往右 130% VW 走完 | 同 | 同上 | 編條由下往上出現 |
| 畫面空白處 | 左右拖轉方位，整個畫面寬等於 2.6 弧度；上下拖改仰角，整個高等於 1.3 弧度 | 只有左右，上下仍是捲頁（`pan-y`） | 見缺口 | 自己找角度，仰角限制 .01 到 1.5 |
| 導覽短線 | 懸停看名稱，點擊跳章 | 不顯示 | Tab、Enter | 直接跳到第一句落定處，章首加 .6 VH |
| 結尾連結 | 懸停時逐字跳 | 點擊 | Tab、Enter | 跳章，並寫入網址 hash |

拖曳距離換算：取 `u±.02` 兩點的螢幕投影當作切線，把指標位移投影到切線，再除以 `max(切線長, 45% VW)`。下限保證短路徑不會一碰就到底。

**放開後的規則：** 球和鏡頭停在使用者放的位置，不彈回。再次捲動時，偏移量以 `exp(-捲動量/(.45VH))` 衰減，平順交還給時間軸。換章時歸零。

**使用過就收起提示：** 第一次拖動或按鍵後，標籤只留數值，提示字消失，以章為單位記錄。

### 微互動

| 對象 | 變化 | 時間 |
|---|---|---|
| 球懸停／按住 | 圓點放大到 1.25／1.6 倍，容器不變 | 500ms，會過衝 |
| 導覽短線 | 目前 48px、相鄰 28px、其餘 12px | 寬度 450ms，透明度 350ms |
| 導覽文字 | 淡入並右移 4px | 250ms |
| 結尾連結的字 | `translateY` 0 → -14% → 5% → 0，節點 33%、62% | 360ms，每字延遲 30ms |

**已知缺口與【推定】修正：**

- 13% 與 16% 是每格係數，120Hz 螢幕會快一倍。改為 `1-Math.pow(.87, dt/16.7)` 與 `1-Math.pow(.84, dt/16.7)`。
- 轉鏡頭沒有鍵盤操作。可讓畫布能聚焦，方向鍵每次轉 .15 弧度。
- 手機沒有章節導覽，只能靠捲動或結尾索引。可在邊緣加縮小版短線，點擊範圍至少 24px。

### 減少動態

`prefers-reduced-motion: reduce` 時：

| 項目 | 改成 |
|---|---|
| 巨字與說明 | 不位移、不淡入，逐句直接切換 |
| 鏡頭 | 逐鏡跳切，沒有追隨 |
| 模型升場、收框縮放 | 不播，頁面仍正常上捲 |
| 宣言 | 靜態換行段落，區塊縮為 1.8 VH |
| 結尾 | 曲線字一次出現，超過 .9 VH 後直接顯示索引 |
| 球與轉鏡頭 | 保留，拖曳仍可用 |

此時整頁長 38.3 VH。

### 效能與載入

- 先排文字，再於每個模型之間讓出 10ms，全部建好才開始畫 3D，所以標題先出現。
- 只有鏡頭、進度或視窗改變時才重畫。
- 每格時間的平滑值超過 48ms，就把畫布解析度乘 .75，可重複到比例不高於 .45 為止。
- 視窗改變時保留章內相對位置。手機高度變化小於 140px 且寬度不變時忽略，避免網址列收合造成跳動。

## Voice & Content Strategy

像現場導覽的人，站在旁邊指給你看。句子短，不喊口號，不下評價。

- **巨字：** 名稱、一個觀察或一個數字，2 到 6 字。例：「八個量體」「底下是空的」「還差 4.1」。
- **說明：** 解釋巨字，再補一個事實。15 到 40 字。例：「細柱把房子抬離地面，人從下面走過去。總面積約 58,000 平方公尺。」
- **畫法說明：** 數字真的照數量畫時就說出來。例：「拿掉屋頂往下看，15,500 個座位，一席一點。」
- **標籤：** 前面是目前數值，後面是動作。例：「1.8 公里，已通車　拖車子往前開」。
- **未完成：** 寫「預計」或「目標」加年份，畫面同時用斜線或未編滿。
- **標籤的數值若只屬於畫面，要講清楚。** 巨蛋寫「這張圖編好 66%」，不可寫成工程進度。

### 不可更動的事實

| 主題 | 內容 |
|---|---|
| 綠美圖 | SANAA、八個量體、12 到 48 公尺、擴張鋁網、約 58,000 平方公尺 |
| 會展中心 | 東館 2,360 攤、12,600 人、2026-03-23 啟用；西館預計 2031 年 |
| 東豐 | 全長 9.6 公里；東勢到石岡 5.5 公里 2026-11-23 通車；全線目標 2029 年 |
| 巨蛋 | 隈研吾、藺草編織、15,500 席、目標 2030 年 |
| 美樂地 | 253 座共融公園、108 座陽光公廁、707 座遊戲場 |

「還差 4.1」由 9.6 − 5.5 算出，不是獨立來源。

### 換主題的例句【推定】

- 圖書館：巨字「300,000」，說明「一格是一本，書架轉過去還有一面。」
- 捷運：巨字「還差三站」，說明「列車開到這裡，軌道變成斜線。」

## Components

### 球 `#orb`

- 觸控範圍 64px，可見圓點 30px。`role="slider"`、`tabindex="0"`，`aria-valuemin` 0、`aria-valuemax` 100。
- `aria-label` 隨章更換（太陽的位置、進場人數、行車位置、編織進度、公園數），`aria-valuetext` 與標籤數值相同。
- 位置限制在離邊緣 46px 內，手機 34px。會撞到說明時，y 往上推到說明上方 36px，手機 84px。

| 狀態 | 樣式 |
|---|---|
| 預設 | 30px 橘點，`cursor:grab` |
| 懸停 | 1.25 倍 |
| 按住 | 1.6 倍，`cursor:grabbing`，使用 `setPointerCapture` |
| 鍵盤焦點 | 3px 目前文字色外框，offset -8px |
| 無 WebGL2 | 隱藏 |

### 標籤 `#tag`

墨米反轉的膠囊，內距 9×13px，外圍 2px `--bg` 硬描邊。數值粗體，提示字左距 .7em。`pointer-events:none`。描邊不能省：標籤與巨字同色，少了它就會融進筆畫裡。

### 說明 `.cap`

底板用 `--bg`、圓角 18px、內距 `.7em 1em`。底板與場景同色，沒碰到模型時看不出來，碰到時才像切了一塊。桌機外距 `clamp(16px,2.4vw,40px)`。

### 導覽 `#nav`

七個連結，每列高 20px、寬 56px，左下角直排。短線 2px 高。目前章用 `aria-current="true"`。宣言段落算在「開場」。

**已知缺口：** 列高 20px，低於 24px 的最小點擊尺寸。**【推定】** 改為 24px。

### 結尾索引 `.sheet`

滿版橘、墨字、置中直排，間距 `clamp(4px,1.2vh,14px)`。沒有編號、箭頭或框線。每個連結有 `aria-label`，逐字的 `span` 設 `aria-hidden`。

### 備援狀態

| 情況 | 行為 |
|---|---|
| 沒有 WebGL2、初始化失敗或環境遺失 | 根元素加 `.nogl`，隱藏畫布與球，每個場景改用一張由同一套模型輸出的透明靜態圖，貼底置中 |
| 沒有 JS | 顯示完整文字文件 |
| 字型未載入 | `font-display:block`，載入後重新排版一次 |

### 互動原則

1. 互動就是球在現場的身分，不另外做控制面板。
2. 所有操作連續、可逆、可停在中間。
3. 不放固定的二元決策按鈕，也不放成對的表態按鈕。本頁沒有任何 `<button>`。

## Do's and Don'ts

**要**

- 讓字撐到畫面寬的 92%，或指定的高度上限。
- 用透明畫布讓模型真的擋在字前。
- 每鏡保留 .34 到 .70 的停格。
- 寫「一點是一個人」就畫足 12,600 點，並用計數驗證。
- 每章至少一個貼近材質的鏡頭，和一個看全貌的鏡頭。
- 手機換鏡頭角度，不是只拉遠。

**不要（失敗樣子 → 原因 → 修法）**

| 看起來像 | 原因 | 修法 |
|---|---|---|
| 一般的 3D 產品頁 | 字放在模型旁邊或前面 | 字在後層，畫布透明；每章至少一鏡兩者重疊 |
| 一直動、很累 | 沒有停格，或模型自轉 | 恢復時間表，靜置時零動態 |
| 灰、像未完成的模型 | 陰影用中性灰，光只有環境光 | 背光面乘暖色，陰影要有明確方向 |
| 廉價 3D | 廣角變形、貼圖、反光、霧化背景 | 視角 28°，素模，純色底 |
| 房子漂浮 | 地面沒有影子，或整片灰地 | 只畫影子 |
| 遠景網面閃爍 | 菱形網沒有遠近切換 | 用 `fwidth` 漸變成均勻透明 |
| 編紋互相穿插 | 起伏週期與交點不對齊 | 用 `tw` 公式讓取樣點落在交點 |
| 屋頂像突然消失 | 直接切換顯示 | 上升 34 並以雜點溶解 |
| 手機主體變成細線 | 沿用桌機正面鏡頭 | 用鏡頭表的手機覆寫 |
| 標籤融進大字 | 少了 2px 描邊 | 保留 `box-shadow:0 0 0 2px var(--bg)` |
| 近看人群變成大圓塊 | 點沒有大小上限 | 限制在 1.6 到 9 像素 |
| 到處都是橘 | 拿橘色當強調色 | 主題章節只有球是橘 |
| 複製感 | 使用別批的插圖、圖庫模型或參考站素材 | 每個風格的建築、樹、人都重新建模 |

另外：不要鎖捲或攔截滾輪；不要用紫藍漸層；不要加卡片、眉標、章節編號或進度百分比；不要在放開球後把它彈回去。

## Acceptance Checklist

以 1440×900、1024×768、375×812 檢查。停格位置：四鏡章在章內 `.14/.39/.64/.89`，五鏡章在 `.11/.31/.51/.71/.91`，比例的分母是區塊高減 1 VH。

### 結構與內容

- [ ] 8 個 `section`，順序與高度符合〈整頁結構〉，1440×900 時總高 35,910px，誤差 8px 內。
- [ ] 主題鏡次為 4、5、4、4、4，加首屏共 22 個鏡頭。
- [ ] 任何捲動位置，同時可見的 `.big` 不超過 1 個。
- [ ] 〈不可更動的事實〉每一項都在 HTML 文字中找得到，且沒有 `undefined` 或 `NaN`。
- [ ] 頁面有示意圖聲明；`<button>` 數量為 0。

### 真實數量（由建模程式計數）

- [ ] 量體 8 個，最低 12、最高 48。
- [ ] 攤位 2,360、人 12,600、座位 15,500。
- [ ] 公園 253、公廁 108、遊戲場 707。
- [ ] 實體路段占比為 5.5/9.6，誤差小於 1e-9。

### 版面與顏色

- [ ] 三個尺寸下 `document.documentElement.scrollWidth <= innerWidth`。
- [ ] 停格時，每個巨字與說明的左右邊界都在視窗內，誤差 4px。
- [ ] 桌機上，每個主題章節至少有一鏡的模型遮到巨字下半部，而文字仍讀得出來。參考畫面為「綠美圖」「12,600」「還差 4.1」「2030」「美樂地」「253」。
- [ ] 球與標籤不蓋住說明。
- [ ] 米對墨 ≥ 13.8，墨對橘 ≥ 5.8；沒有米色字放在橘底上。
- [ ] 主題章節截圖中，橘色只出現在一個圓點。
- [ ] 介面沒有 `blur(`、`backdrop-filter` 或漸層。

### 手勢

- [ ] 綠美圖、東豐、美樂地在第一鏡，會展在第二鏡（.31）：把球往右拖 100px，`aria-valuenow` 增加，`scrollY` 不變。
- [ ] 巨蛋：往上拖 60px，`aria-valuenow` 增加。
- [ ] End 後值為 100，Home 後為 0，方向鍵每次改變約 4。
- [ ] 在空白處橫拖 10% 畫面寬，方位角改變約 .26 弧度。
- [ ] 放開後 1 秒，球仍在原處；繼續捲動 1 VH 後，偏移剩下約 11%。
- [ ] 拖過一次後，同章不再顯示提示字。
- [ ] 手機在畫布上垂直滑動可以捲頁。
- [ ] 結尾連結可到達對應章節，上一頁可返回。

### 動態與備援

- [ ] f 由 .36 到 .70 時（章首升場在 .35 結束），巨字沒有 `transform`，鏡頭目標不變（跟車鏡頭除外）。
- [ ] 停止捲動 2 秒後，兩張截圖完全相同。
- [ ] 減少動態時沒有逐字位移、沒有追隨，總高 34,470px（1440×900），拖曳仍可用。
- [ ] 關閉 WebGL2 後，每個場景都有靜態圖；關閉 JS 後文字完整可讀。
- [ ] 由 1000×600 改為 375×700 後，仍停在同一章。
- [ ] 沒有主控台錯誤，也沒有任何外部網路請求。

### 必須補上的缺口（參考 HTML 目前不通過）

- [ ] 導覽短線對背景 ≥ 3:1，每列高 ≥ 24px。
- [ ] 60Hz 與 120Hz 的追隨時間相差小於 10%。
- [ ] 手機可以不靠長捲動切換章節。
- [ ] 轉鏡頭有鍵盤替代操作。

## 實作與推定對照

### `spec.md` 與 HTML 不同之處（以 HTML 為準）

| 項目 | `spec.md` | HTML 實際 |
|---|---|---|
| 每章長度 | 460–560vh | 580vh，會展 700vh |
| 巨字行高 | 1 | 1.02 |
| 句子出場 | 78–100%，-70vh | 76–100%，-85vh |
| 進場位移 | 50–80vh | 52–124vh，逐字不同 |
| 鏡頭追隨 | 每格 .11 | 每格 .13，球為 .16 |
| 章末收框 | 最後 60vh，四邊內縮到 16px | 最後 100vh，水平縮到 95%，只有下緣圓角 |
| 說明字級 | 17–20px，22em | 16–21px，23em |
| 結尾字母受擊 | stagger .02 | .03 秒 |
| 球放開 | 位置回彈 | 位置不回彈，只有圓點大小回彈 |

### 【推定】項目

所有標記【推定】的修正、25% 遮擋上限、換主題步驟與例句。Token 中的 `camera-follow`、`ball-follow` 由每格係數換算成 60Hz 時長，不是原始碼字面值；`fontSize` 由公式換算，實作請用公式。

### 尚未驗證

- 本文件由原始碼讀出，並對照 sandbox 內的既有截圖。撰寫時沒有重新開啟瀏覽器，也沒有執行測試腳本。
- `design-html/batch5/` 內的正式版無法讀取，未確認它與 sandbox 副本是否相同。
- 製作紀錄 `claude.json` 因額度用盡而中斷，沒有最終測試結果。截圖中也沒有標示為減少動態的畫面。
- 對比值為手算，未經工具複核。
