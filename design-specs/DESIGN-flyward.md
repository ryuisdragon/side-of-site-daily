---
version: alpha
name: 紅土遠行 Flyward Outback
description: 象牙色的紙被撕開，後面是低日照的紅土大地。五座建築是真的立體模型，印成三色石版畫；紙頁從地景上滑過，換景藏在紙後。旅程管家的口吻，最後由使用者親手撕掉行程。
colors:
  primary: "#3D2D20"
  ivory: "#FBF8F3"
  iron: "#A9482A"
  rim-ivory: "#DCCDBF"
  rim-umber: "#6B4A36"
  rim-iron: "#7C3A26"
  rim-hole: "#D9C4B2"
  sheet: "#EFE8DF"
  sand: "#D8B9A4"
typography:
  body:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.9
  title-caption:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.7
  action:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  tab:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 15.2px
    fontWeight: 400
    lineHeight: 1.75
  caption:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.6
  brand:
    fontFamily: '"Cactus Classical Serif", "Noto Serif TC", "Songti TC", serif'
    fontSize: 19.2px
    fontWeight: 400
    lineHeight: 1.75
    letterSpacing: 0.12em
  live:
    fontFamily: '"Cactus Classical Serif", "Noto Serif TC", "Songti TC", serif'
    fontSize: 21.6px
    fontWeight: 400
    lineHeight: 1.6
  sm:
    hero-title:
      fontFamily: '"Cactus Classical Serif", "Noto Serif TC", "Songti TC", serif'
      fontSize: 33.6px
      fontWeight: 400
      lineHeight: 1.16
      letterSpacing: 0.04em
    title:
      fontFamily: '"Cactus Classical Serif", "Noto Serif TC", "Songti TC", serif'
      fontSize: 40px
      fontWeight: 400
      lineHeight: 1.16
      letterSpacing: 0.04em
    subtitle:
      fontFamily: '"Cactus Classical Serif", "Noto Serif TC", "Songti TC", serif'
      fontSize: 27.2px
      fontWeight: 400
      lineHeight: 1.3
      letterSpacing: 0.04em
    figure:
      fontFamily: '"Cactus Classical Serif", "Noto Serif TC", "Songti TC", serif'
      fontSize: 48px
      fontWeight: 400
      lineHeight: 1.1
  xl:
    hero-title:
      fontFamily: '"Cactus Classical Serif", "Noto Serif TC", "Songti TC", serif'
      fontSize: 82.1px
      fontWeight: 400
      lineHeight: 1.16
      letterSpacing: 0.04em
    title:
      fontFamily: '"Cactus Classical Serif", "Noto Serif TC", "Songti TC", serif'
      fontSize: 92.2px
      fontWeight: 400
      lineHeight: 1.16
      letterSpacing: 0.04em
    subtitle:
      fontFamily: '"Cactus Classical Serif", "Noto Serif TC", "Songti TC", serif'
      fontSize: 41.6px
      fontWeight: 400
      lineHeight: 1.3
      letterSpacing: 0.04em
    figure:
      fontFamily: '"Cactus Classical Serif", "Noto Serif TC", "Songti TC", serif'
      fontSize: 86.4px
      fontWeight: 400
      lineHeight: 1.1
rounded:
  none: 0px
  pill: 99px
spacing:
  tab-height: 44px
  action-height: 46px
  star-hit: 56px
  handle-hit: 60px
  paper-edge: 64px
  note-width: 400px
  ticket-max: 1056px
  sm:
    page-pad: 20px
  xl:
    page-pad: 64.8px
motion:
  camera-follow:
    duration: 158ms
    delay: 0ms
    timingFunction: ease-out
  offset-follow:
    duration: 131ms
    delay: 0ms
    timingFunction: ease-out
  note-move:
    duration: 600ms
    delay: 120ms
    timingFunction: cubic-bezier(.2,.7,.2,1)
  note-fade:
    duration: 350ms
    delay: 120ms
    timingFunction: ease
  title-fade:
    duration: 500ms
    delay: 0ms
    timingFunction: ease
  count-bump:
    duration: 500ms
    delay: 0ms
    timingFunction: cubic-bezier(.2,.7,.2,1)
  star-hover:
    duration: 400ms
    delay: 0ms
    timingFunction: cubic-bezier(.2,.7,.2,1)
  tear-fall:
    duration: 900ms
    delay: 0ms
    timingFunction: cubic-bezier(.5,0,.8,.4)
  tear-fade:
    duration: 300ms
    delay: 600ms
    timingFunction: ease
  tear-return:
    duration: 84ms
    delay: 0ms
    timingFunction: ease-out
components:
  page:
    backgroundColor: "{colors.iron}"
    textColor: "{colors.ivory}"
    typography: "{typography.body}"
  paper-ivory:
    backgroundColor: "{colors.ivory}"
    textColor: "{colors.primary}"
    padding: "{spacing.xl.page-pad}"
  paper-umber:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.ivory}"
    padding: "{spacing.xl.page-pad}"
  paper-iron:
    backgroundColor: "{colors.iron}"
    textColor: "{colors.ivory}"
    padding: "{spacing.xl.page-pad}"
  paper-edge-ivory:
    backgroundColor: "{colors.rim-ivory}"
    height: "{spacing.paper-edge}"
  paper-edge-umber:
    backgroundColor: "{colors.rim-umber}"
    height: "{spacing.paper-edge}"
  paper-edge-iron:
    backgroundColor: "{colors.rim-iron}"
    height: "{spacing.paper-edge}"
  hole-edge:
    backgroundColor: "{colors.rim-hole}"
  tab:
    backgroundColor: "{colors.ivory}"
    textColor: "{colors.primary}"
    typography: "{typography.tab}"
    rounded: "{rounded.none}"
    height: "{spacing.tab-height}"
  tab-hover:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.ivory}"
  brand:
    backgroundColor: "{colors.ivory}"
    textColor: "{colors.primary}"
    typography: "{typography.brand}"
  hero-title:
    typography: "{typography.xl.hero-title}"
  title:
    typography: "{typography.xl.title}"
  title-caption:
    backgroundColor: "{colors.ivory}"
    textColor: "{colors.primary}"
    typography: "{typography.title-caption}"
  subtitle:
    typography: "{typography.xl.subtitle}"
  figure:
    typography: "{typography.xl.figure}"
  live:
    typography: "{typography.live}"
  caption:
    typography: "{typography.caption}"
  note:
    backgroundColor: "{colors.ivory}"
    textColor: "{colors.primary}"
    typography: "{typography.body}"
    width: "{spacing.note-width}"
  pill:
    backgroundColor: "{colors.ivory}"
    textColor: "{colors.primary}"
    rounded: "{rounded.pill}"
    height: "{spacing.action-height}"
  keep-action:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.ivory}"
    typography: "{typography.action}"
    height: "{spacing.action-height}"
  keep-action-hover:
    backgroundColor: "{colors.iron}"
    textColor: "{colors.ivory}"
  sun-star:
    backgroundColor: "{colors.ivory}"
    size: "{spacing.star-hit}"
  drag-star:
    backgroundColor: "{colors.iron}"
    size: "{spacing.handle-hit}"
  mesh-sheet:
    backgroundColor: "{colors.sheet}"
  crowd-dot:
    backgroundColor: "{colors.sand}"
  ticket:
    backgroundColor: "{colors.ivory}"
    textColor: "{colors.primary}"
    width: "{spacing.ticket-max}"
---

# 紅土遠行 Flyward Outback

## Overview

一張象牙色的紙被手撕開，洞後是黃昏的紅土大地。洞越撕越大，直到大地滿版。接著五座建築一座一座出現，每座都站在風蝕臺地前，能繞著看、能移動太陽。每看完一座，就有一張紙從地景上滑過；紙滑走時，後面已經換成下一個地方。

**整個作品只押一件事：把真的立體模型即時印成三色石版畫。** 紙、撕邊、星星、行程夾都為它服務。畫面看起來像插畫，但每個角度都轉得出來，影子也是真的。

適合 3 到 7 個有實體、有數字的地點或建築。不適合長文、即時資訊，也不適合沒有形體的抽象題目。

### 本文件怎麼讀

| 標記 | 意思 |
|---|---|
| 【實作】 | 值取自原始碼，照做即可。沒標記的數值都屬於這一類 |
| 【推導】 | 原始碼裡沒有，是依同一套規則延伸的建議 |
| 【已知缺陷】 | 原始碼確實有的問題。新作品要修掉，不要照抄 |

程式碼區塊是原樣節錄，只調整換行；標「偽碼」的除外。3D 長度單位是公尺，角度是度。畫面座標 NDC 以 ±1 表示半個畫面。

### 來源與可信度

- **基準：** `sandbox/batch5/flyward/src/`（`engine.js`、`scenes.js`、`page.js`、`style.css`、`body.html`）。
- **同目錄的 `index.html` 比 `src/` 舊。** 最後一輪修正（座席區改成兩欄、果園頁統計列、撕線兩端半圓缺口）只寫進 `src/`，還沒重建。兩者衝突時採 `src/`。
- **未讀到：** `design-html/batch5/flyward.html` 與 `flyward-spec.md`，寫本文件時沒有讀取權限。如果那兩份後來改過，本文件不含那些改動。
- **看過的畫面：** 1440 寬的桌機截圖，涵蓋開場、路線、五個章節和多數紙頁。**手機、減少動態、無 WebGL 三種狀態沒有任何截圖**，本文件對它們的描述來自讀程式。
- **原站：** Flyward（https://www.flyward.com/）。前一位實作者只讀過原站的程式，沒看過畫面。原站時區是 Asia/Dubai，沒有澳洲字樣；「澳洲內陸」是任務指定的方向。

早期計畫 `spec.md` 與實作不同的地方，一律採實作：

| 項目 | `spec.md` | 實作（採用） |
|---|---|---|
| 星形 | 八芒星 | **六個尖角** |
| 章節高度 | 400vh | 480vh，巨蛋 520vh |
| 開場高度 | 200vh 是原站的值 | 300vh |
| 破洞放大區間 | 0 → 55% | 0 → 50% |
| 行長 | ≤ 34 字 | `max-width:34em` |
| 減少動態時撕行程 | 淡出 | 沒有淡出，直接消失 |

### 最小重建順序

1. 做三張紙和撕邊。只靠紙、宋體標題和三個顏色，靜態就要成立。
2. 做 3D 引擎：先出幾何和陰影，再加三色上色，最後加描邊、刻線、紙粒。用一個方盒加一塊紅土地調到像印刷品，再往下做。
3. 建一座建築，四個機位都好看，才建下一座。
4. 接捲動機位、便箋、太陽、環視。
5. 做五張紙上的平面圖與互動。
6. 做開場破洞、行程夾、結尾。
7. 跑完文末驗收清單。

## Colors

只有三個主色，其餘都由三者線性混合。

| Token | 為什麼存在 | 何時用 | 何時不用 |
|---|---|---|---|
| `primary` 赭褐 #3D2D20 | 墨。全作最深的顏色，沒有純黑 | 字、描邊、陰影、夜空、深色紙 | 不當白天的天空 |
| `ivory` 象牙 #FBF8F3 | 紙，也是受光面。沒有純白 | 紙頁、便箋、建築受光面、深底上的字 | 不當 3D 天空的整片底色 |
| `iron` 紅土 #A9482A | 大地。它是主體，要佔滿畫面 | 地面、整張紅土紙、可拖的星、章節序號 | **不縮成小面積點綴色** |
| `rim-ivory` / `rim-umber` / `rim-iron` | 紙被撕開後露出的纖維 | 三種紙各自的撕邊外層 | 不當底色 |
| `rim-hole` #D9C4B2 | 開場破洞的纖維，比一般撕邊厚 | 只用在開場破洞 | 其他撕邊 |
| `sheet` #EFE8DF | 鋁板比紙略暗，才分得出來 | 拉鋁網的鋁片 | 紙頁 |
| `sand` #D8B9A4 | 深底上的淡點 | 人群點、鋁網場景的地板 | 文字 |

### 混色規則

著色器裡每個顏色都寫成 `tri(u, o, i)`，也就是赭褐、紅土、象牙的權重，合計約為 1。**新增材質時只能調權重，不准寫 hex。**

```glsl
const vec3 U=vec3(61.,45.,32.)/255., O=vec3(169.,72.,42.)/255., I=vec3(251.,248.,243.)/255.;
vec3 tri(float u,float o,float i){return U*u+O*o+I*i;}
```

直接在 sRGB 數值上混，不轉線性空間。轉了顏色就會偏亮、偏粉。

### 對比

依 WCAG 公式計算，天空與地面取未加紙粒的理論色。

| 組合 | 對比 | 可用於 |
|---|---|---|
| 赭褐 ↔ 象牙 | 12.4 | 所有文字 |
| 紅土 ↔ 象牙 | 5.4 | 所有文字 |
| 赭褐 ↔ 紅土 | **2.3** | **只能當圖形，不可當文字** |
| `sand` 在赭褐上 | 7.1 | 人群點 |
| 赭褐在白天地平線天空 #F5ECE5 | 11.3 | 標題 |
| 赭褐在白天高空 #D9B9AC | 7.2 | 標題 |
| 赭褐在受光地面 #B46146 | **3.0（2.97）** | **不足**，大字也未達 3:1 |
| 象牙在低日照高空 #773C25 | 8.1 | 標題 |
| 象牙在低日照地平線 #D2A08F | **2.2** | **不足**，標題不可壓在這裡 |
| 象牙在受光地面 #B46146 | 4.2 | 只限 24px 以上大字 |
| 象牙在夜間地平線 #713A25 | 8.5 | 標題 |

使用限制：

- 壓在地景上的標題只能是大字，而且要落在天空或遠山，不能落在受光的紅土上。小字一律墊象牙紙片。
- 【已知缺陷】美樂地的標題第二行「計畫」壓到地面與樹，實際對比在 3:1 上下。
- 【已知缺陷】「留下這個角度」是赭褐底，夜景時和背景幾乎同色，按鈕形狀會消失，只剩文字看得見。【推導】`data-ink="i"` 時改成象牙底、赭褐字。

## Typography

宋體負責說話，黑體負責交代事情。兩者都只用 400，靠大小拉開層級，不靠粗細。

- **標題與數字：** Cactus Classical Serif。繁體古典宋體，橫細豎粗，撇捺長。
- **內文與介面：** Noto Sans TC。

| 用途 | 實際 CSS | 1440 寬 | 375 寬 |
|---|---|---|---|
| 開場標題 h1 | `clamp(2.3rem,5.7vw,5.4rem)`；≤ 800px 為 `2.1rem` | 82.1px | 33.6px |
| 章節與紙頁標題 h2 | `clamp(2.5rem,6.4vw,6rem)` | 92.2px | 40px |
| 攤位頁 h2 | `clamp(2.3rem,4.3vw,4.2rem)` | 61.9px | 36.8px |
| 小標 h3 | `clamp(1.7rem,3vw,2.6rem)` | 41.6px | 27.2px |
| 計數大字 | `clamp(3rem,6vw,5.4rem)`，行高 1.1 | 86.4px | 48px |
| 座席數字 | `clamp(2.4rem,5vw,4.6rem)`，行高 1.1 | 72px | 38.4px |
| 路線地名 | `clamp(1.5rem,2.3vw,2.1rem)`，行高 1.35 | 33.1px | 24px |
| 即時回應 | `1.35rem`；公里帶 `clamp(1.2rem,2vw,1.6rem)` | 21.6／25.6px | 21.6／19.2px |
| 結尾巨字「臺中」 | `min(38vw,56vh)`，行高 1，字距 .06em | 504px（高 900） | 142.5px |
| 內文 | `1.0625rem`，行高 1.9 | 17px | 17px |
| 圖說、法律小字 | `.875rem` | 14px | 14px |

排版規則：

- h1、h2、h3 字距 `.04em`，h1 與 h2 行高 1.16，都加 `text-wrap:balance`。
- 內文 `max-width:34em`、`text-wrap:pretty`、`line-break:strict`。
- 大標用 `<br>` 斷成兩行，斷在語意處，例如「高低，／是八個決定」。
- 結尾巨字右側補 `margin-right:-.06em`，抵銷最後一字的字距，才會真的置中。

**字型內嵌。** 只取頁面用到的字，每 110 字切一個 woff2，以 base64 內嵌並寫好 `unicode-range`。改過文案就要重新取子集，否則新字會掉回系統字型。

## Layout

### 兩層結構

```
z 0   <canvas id="gl">  position:fixed，滿版，100lvh。全站只有這一張 3D 畫布
z 1   <main>
        .win   透明的窗景段，內有 sticky 舞台，看得到後面的畫布
        .paper 不透明的紙，從畫布上面滑過去
z 20  .top    固定頁首，三片象牙小紙片
```

**換景藏在紙後面。** 畫布一次只畫一個場景：露出面積最大的那個 `.win`。所以紙必須高到能完全遮住螢幕，加上上下各 64px 的撕邊。

- 【實作】`.paper{min-height:115vh}`。
- 【推導】改用 `max(115vh, calc(100vh + 140px))`。視窗高度小於 853px 時，115vh 不足以保證遮滿兩道撕邊。

### 頁面順序

| # | 區段 | 類型 | 高度 | 紙色 |
|---|---|---|---|---|
| 1 | `#hero` 開場 | 窗景 `all` | 300vh | — |
| 2 | `#route` 路線圖 | 紙 | 內容 | 象牙 |
| 3 | `#museum` 綠美圖 | 窗景 | 480vh | — |
| 4 | `#p-museum` 立面與拉網 | 紙 | 內容 | 象牙 |
| 5 | `#expo` 會展中心 | 窗景 | 480vh | — |
| 6 | `#p-expo` 攤位平面 | 紙 | 內容 | **赭褐** |
| 7 | `#road` 東豐 | 窗景 | 480vh | — |
| 8 | `#p-road` 公里帶 | 紙 | 內容 | 象牙 |
| 9 | `#arena` 巨蛋 | 窗景 | 520vh | — |
| 10 | `#p-arena` 座席 | 紙 | 內容 | **紅土** |
| 11 | `#park` 美樂地 | 窗景 | 480vh | — |
| 12 | `#p-park` 計數果園 | 紙 | 內容 | 象牙 |
| 13 | `#keep` 行程夾 | 紙 | 內容 | **赭褐** |
| 14 | `#end` 結尾 | 窗景 `all` | 200vh | — |

紙色不能全用象牙。深色紙和紅土紙穿插，節奏才會起伏。

### 間距

- 頁邊 `--pad: clamp(1.25rem, 4.5vw, 4.5rem)`，1440 寬時 64.8px。
- 紙的上內距 `clamp(6rem,15vh,10rem)`，下內距 `clamp(7rem,17vh,11rem)`。
- 紙內元素相隔 2.5 到 8rem，刻意不等距。

### 窗景章節（舞台 100svh，sticky）

| 元素 | 位置 |
|---|---|
| 太陽軌道 `.arc` | 左右各 `--pad`，top 4.6rem，高 13vh |
| 標題 `.title` | left `--pad`，top `clamp(6.5rem,19vh,11rem)`；下方一片象牙紙副標 |
| 便箋 `.note` | 寬 `min(25rem, 100vw − 2×--pad)`，bottom `clamp(5.5rem,13vh,9rem)`，內距 1.7／1.9／1.8rem，靠左或靠右 |
| 「留下這個角度」 | 水平置中，bottom `clamp(1.2rem,3.6vh,2.4rem)` |

便箋永遠放在主體的另一側。每個機位用 `sx` 把主體推到便箋的對面。

### 開場版面

- 標題區 left 21%、top 25%、寬 `min(46rem,62%)`，完整落在破洞裡。
- 第二段標題三行分別靠左、置中、靠右，像跨過整條地平線；說明紙片從畫面中線開始。

### 五張紙，五種構圖

| 紙 | 桌機格線 | 做法 |
|---|---|---|
| 路線 | 標題列 1.4fr／1fr；地圖高 `clamp(36rem,54vw,47rem)` | 五個地點用百分比定位：綠美圖 (31,69)、會展 (19,43)、東豐 (73,15)、巨蛋 (50,41)、公園 (67,73) |
| 綠美圖 | 標題列 7fr／5fr；立面出血滿版，高 `min(48vw,34rem)`；拉網 4fr／8fr | 48 與 12 公尺兩條虛線直接畫在立面上 |
| 會展 | 12 欄；文字 1–5、攤位圖 6–12、仰視圖 1–7 出血左緣、俯視圖 8–12 下移 4rem | 攤位圖比例 1.18 |
| 東豐 | 標題置中；公里帶滿版高 19rem；12 欄，墩圖 1–7 高 34rem，文字 8–12，隧道圖 7–12 上提 23rem | 兩張圖階梯交疊 |
| 巨蛋 | `22rem 1fr`；左欄文字在上、立面圖在下，右欄座席圖跨兩列，比例 1.22 | 數字放在座席圖正中央的空場 |
| 公園 | 標題列 7fr／5fr；計數圖滿版；底列 1fr／1fr 放統計與公廁圖 | 計數圖左右出血 |
| 行程夾 | 標題列 7fr／5fr；票券最寬 66rem 置中 | 上下兩聯，中間一道撕線 |

**不用卡片格。** 新主題要重新想一種構圖，不要套用上表其中一列。

### 斷點 ≤ 800px【實作，未截圖驗證】

- 多欄全部變單欄，圖片高 15 到 17rem，仍保留出血。
- 便箋左右撐滿 `--pad`，bottom 5.6rem，字級 1rem。
- 標題 top 9.6rem；軌道高 4rem。
- 路線地點改用另一組座標：(22,78)、(14,55)、(46,7)、(44,34)、(50,91)，地圖高 44rem。
- 破洞改用直式輪廓，標題區 left 15%、right 13%。
- 座席數字移出圖外，放在圖下方。
- 直式畫面（寬高比 < .95）主體水平置中，並在標題淡出後往上移 .12 NDC，把下方讓給便箋。

## Elevation & Depth

深度來自真的 3D 場景。介面沒有任何 `box-shadow` 陰影，焦點環除外。

### 招牌技法：紅土石版畫，八個步驟

自寫 WebGL2，不用函式庫、不用現成模型或圖片。每一格畫面依序做：

1. **建模。** 程式產生三角形。頂點 9 個浮點數：位置 3、法線 3、材質座標 2（單位公尺）、材質編號 1。
2. **算太陽。** 由 `time`（0 到 1）決定方向、低日照程度、夜晚程度。
3. **畫陰影圖。** 2048² 深度圖，正交投影。只有場景、時間或可動部件改變時才重畫。
4. **先寫深度。** 關掉顏色輸出畫一次，之後以 `EQUAL` 比對，每個像素只上色一次。
5. **三色上色。** 每個材質有暗部色 d 與亮部色 l，依受光分階混合。同時輸出法線、受光值、材質編號。
6. **描邊。** 後製時比對鄰近像素的深度、法線、材質，有落差就上墨。
7. **刻線與接觸陰影。** 陰影處加 45 度平行刻線，凹角處再加反向交叉線。
8. **天空、星星、紙粒。** 最後疊上，蓋住數位感。

少了第 6、7 步就只是廉價 3D；少了第 5 步的分階就不像印刷。

### 太陽與時間

`time` 是一整天：0 日出在右側，.5 正午，1 日落在左側。可用範圍 .012 到 .988。

```js
const a = Math.PI * time, sy = Math.sin(a);
sun = norm([Math.cos(a), Math.max(sy, 0) * .8 + .16, .55]);
const edge = Math.min(time, 1 - time);
night = 1 - smooth((edge - .015) / .075);  // edge ≤ .015 全夜，≥ .09 全日
low   = 1 - smooth((edge - .05) / .3);     // edge ≤ .05 最低，≥ .35 完全白天
```

`+ .16` 讓太陽永遠不低於地平線，**長影從不消失**。z 固定 .55，正面因此總有光。

天空只有三組漸層，y 是視線仰角的正弦值：

```glsl
vec3 sky(float y){ y=max(y,0.);
 vec3 hd=tri(.0,.07,.93),td=tri(.05,.30,.65),   // 白天：地平線、高空
      hl=tri(.0,.50,.50),tl=tri(.46,.54,.0),    // 低日照
      hn=tri(.52,.48,.0),tn=tri(1.,.0,.0);      // 夜
 float k=pow(clamp(y*2.1,0.,1.),.62);
 return mix(mix(mix(hd,td,k),mix(hl,tl,k),low),mix(hn,tn,k),night); }
```

天空沒有藍色，連正午也沒有。

### 陰影

- 光源相機：中心 C 沿太陽方向退 `2.4R`；半寬與半高都是 R；近 `.2R`、遠 `4.6R`。
- 畫深度時 `polygonOffset(1.5, 3)`。
- 取樣時沿法線外推 .55 公尺，3×3 取樣平均，步距 .00042，深度偏移 .0011。

### 上色

```glsl
float nl=dot(n,sun), lit=smoothstep(.0,.32,nl)*shadow(n);
float amb=.5+.5*n.y, ao=mix(.80,1.,amb);
// …依材質設定 d（暗）、l（亮）、ink（墨線 0–1）、em（自發光 0–1）…
lit*=mix(1.,.34,night);
float q=lit; q=mix(q,floor(q*4.+.5)/4.,.45);      // 45% 強度的四階分色，印刷感的來源
vec3 c=mix(d*ao, l*mix(.93,1.,amb), q);
c=mix(c,U,ink);
c=mix(c,c*vec3(.62,.60,.62),night*(1.-em));
float hz=1.-exp(-pow(dist/haze,1.6)); c=mix(c,sky(0.02),hz*.92);   // 遠處褪進地平線色
c0=vec4(c,(float(K)+1.)/32.);                     // alpha 存材質編號
c1=vec4(n*.5+.5, mix(max(q,em),1.,hz));           // alpha 存受光值，給刻線用
```

抗鋸齒線條函式，所有格線、樓板線、接縫都靠它；線太密時會自動淡出，避免摩爾紋：

```glsl
float ln(float x,float per,float w){float f=fwidth(x);float d=abs(fract(x/per-.5)-.5)*per;
 float a=1.-smoothstep(w,w+f*1.2,d);return a*(1.-smoothstep(per*.25,per*.7,f));}
```

### 材質表

d 與 l 是 `tri(赭褐, 紅土, 象牙)` 權重。

| # | 材質 | d 暗部 | l 亮部 | 紋理 |
|---|---|---|---|---|
| 0 | 大地 | .52 .48 0 | 0 .86 .14，斑塊混向 0 .7 .3 | 3.4m 格隨機刺草叢；高於 3–22m 的坡面加等高岩層線，間距 5.5m、半寬 .55m |
| 1 | 白牆 | .30 .20 .50 | 象牙 | 無 |
| 2 | 鋁網 | .32 .18 .50 | 象牙 | 見下 |
| 3 | 玻璃 | .86 .08 .06 | .7 .12 .18 混天空 | 3m × 4.2m 窗框；夜間自發光 .6 |
| 4 | 混凝土 | .50 .12 .38 | .08 .08 .84 | 無 |
| 5 | 木 | .60 .36 .04 | 0 .52 .48 | 每 .8m 一道，強度 .25 |
| 6 | 樹冠 | .98 .02 0 | .52 .26 .22 | 雜訊打散受光 |
| 7 | 路面 | .84 .06 .10 | .52 .12 .36 | 無 |
| 8 | 水 | 亮部混 45% 赭褐 | 反射方向的天空 | 橫向波紋，墨 .22 |
| 9 | 深色 | 1 0 0 | .86 .10 .04 | 隧道、車窗、人 |
| 10 | 座椅 | .7 .3 0 | 0 .8 .2 | 1.1 × 1.4m 椅格；每 15m 一道淺色走道 |
| 11 | 藺草帶 | .55 .40 .05 | 0 .30 .70 | 每 .42m 一道，強度 .4 |
| 12 | 赭色塗裝 | .55 .45 0 | 0 .95 .05 | 無 |
| 13 | 屋面 | .42 .18 .40 | 0 .06 .94 | 每 2.6m 一道，強度 .38 |
| 14 | 內部燈光 | 白天 .8 .14 .06 | 白天 .55 .2 .25 | 夜間轉暖白，由下往上變紅，自發光 1 |
| 15 | 磨石子 | .35 .25 .40 | 0 .10 .90 | 隨機石粒，強度 .55 |
| 16 | 球場 | .45 .5 .05 | 0 .55 .45 | 無 |
| 17 | 鋪面 | .34 .30 .36 | 0 .20 .80 | 4m 方格，強度 .2 |

**鋁網是綠美圖的重點。** 從表面沿視線往內推 `2.6 / max(-V·n, .22)` 公尺，在那個深度畫樓板線（間距 4.8m）和豎線（3.1m），所以轉動時裡面的樓板會有視差。近看切換成菱形網孔（.62 × .26m 格），遠看只剩淡淡的樓板線。

### 後製（整段）

`A` 是顏色與材質編號，`Bn` 是法線與受光，`Z` 是深度，`px` 是每 CSS 像素對應的裝置像素數。描邊與刻線都乘 `px`，換解析度時粗細不變。

```glsl
// iz：深度換成 1/距離，在螢幕空間是線性的，平面不會誤判成邊
float iz(ivec2 q){q=clamp(q,ivec2(0),ivec2(res)-1);float z=texelFetch(Z,q,0).r*2.-1.;
 return (ff+nf-z*(ff-nf))/(2.*ff*nf);}

// 天空：帶抖動的橫向刻線，仰角越高越明顯；夜間加星星
if(bg){c=sky(rd.y);sh=1.;float ang=atan(rd.x,rd.z);
 float y=rd.y*150.;float w=fwidth(y);float t=smoothstep(.02,.5,rd.y);
 float s=abs(fract(y+vn(vec2(ang*14.,y*.12))*1.2)-.5);
 c=mix(c,U,(1.-smoothstep(.06+.12*t,.06+.12*t+w,s))*t*.20*(1.-smoothstep(.3,.9,w)));
 if(night>.01){vec2 g=vec2(ang*46.,rd.y*46.);vec2 k=floor(g);float h=hash(k);
  if(h>.93&&rd.y>.04){float r=length(fract(g)-.5);
   c=mix(c,I,(1.-smoothstep(.03+.09*fract(h*91.),.06+.1*fract(h*91.),r))*night*.85);}}}

// 描邊：深度二階差、法線差、材質差，三者取大
float w0=iz(q);int st=max(1,int(px*.55+.5));ivec2 dx=ivec2(st,0),dy=ivec2(0,st);
float l1=abs(iz(q+dx)+iz(q-dx)-2.*w0)/w0,l2=abs(iz(q+dy)+iz(q-dy)-2.*w0)/w0;
float e=smoothstep(.018,.06,max(l1,l2));
// ne = 與右、下鄰點的法線差；樹冠不做，否則全黑
if(!leaf&&!bg)e=max(e,smoothstep(.12,.3,ne)*.8);
if(!bg&&max(abs(a1.a-a.a),abs(a2.a-a.a))>.015)e=max(e,.75);
float fade=bg?.55:exp(-pow(dist/haze,1.6)*1.4);

// 接觸陰影：7 個方向，半徑 2 + 2.6i 像素
for(int i=0;i<7;i++){float t=float(i)*.449+hash(gl_FragCoord.xy)*.449;float rr=(2.+float(i)*2.6)*px;
 ivec2 v=ivec2(vec2(cos(t),sin(t))*rr);float m=(iz(q+v)+iz(q-v))*.5/w0-1.;
 oc+=smoothstep(.0008,.012,m)*(1.-smoothstep(.06,.2,m));}
oc/=7.;                                    // 夜間的發光材質（14）再乘 1-night
c=mix(c,U,oc*.42*fade);

// 陰影刻線：間距 5.2px，45 度；凹角再加反向線
float hs=1.-smoothstep(.1,.55,sh);
float g=(gl_FragCoord.x+gl_FragCoord.y)/px;float f=abs(fract(g/5.2)-.5)*5.2;
float g2=(gl_FragCoord.x-gl_FragCoord.y)/px;float f2=abs(fract(g2/5.2)-.5)*5.2;
float lw=.35+.45*hs;
c=mix(c,U,(1.-smoothstep(lw,lw+.8,f))*hs*.24*fade);
c=mix(c,U,(1.-smoothstep(.3,1.1,f2))*hs*oc*.3*fade);

// 上墨與紙粒
c=mix(c,U,e*fade*mix(.72,.5,night));
float gr=hash(floor(gl_FragCoord.xy/px*1.3))-.5,gb=vn(gl_FragCoord.xy/px*.6)-.5;
c+=(gr*.045+gb*.035);
```

雜訊函式：

```glsl
float hash(vec2 p){p=fract(p*vec2(.1031,.1030));p+=dot(p,p.yx+33.33);return fract((p.x+p.y)*p.x);}
float vn(vec2 p){vec2 i=floor(p),f=fract(p);f=f*f*(3.-2.*f);
 return mix(mix(hash(i),hash(i+vec2(1,0)),f.x),mix(hash(i+vec2(0,1)),hash(i+vec2(1,1)),f.x),f.y);}
```

### 相機

`t` 注視點、`az` 方位（0 = 從 +z 看）、`el` 仰角、`d` 距離、`f` 垂直視角。

```js
eye = [t[0] + d*sin(az)*cos(el),  t[1] + d*sin(el),  t[2] + d*cos(az)*cos(el)];
eye.y = Math.max(eye.y, floor(eye.x, eye.z) + 1.6);   // 不鑽進地面
near = Math.max(.4, d * .01);  far = 4200;
```

`sx`、`sy` 是鏡頭平移，單位 NDC，正值往右、往上。它移動主體而不改變透視，用來讓出標題與便箋的位置。傳進投影矩陣時要取負號。

直式畫面把距離乘上 `clamp(1.5 / 寬高比, 1, 3) ** .72`，並取消 `sx`。

### 效能

| 機制 | 規則 |
|---|---|
| 靜止不畫 | 畫面參數沒變就不送。沒有常駐動畫迴圈 |
| 靜止解析度 | `min(max(dpr,1.5), 2, sqrt(3.4e6/(W×H)))`，總像素上限約 340 萬 |
| 移動解析度 | 用 `fenceSync` 量每格毫秒：> 34ms 時倍率 ×.8（下限 .34），< 20ms 時 +.02（上限 1） |
| 停下補畫 | 最後一格移動後 140ms，以完整解析度重畫 |
| 不排隊 | 顯示卡還沒畫完上一張，就不送新的 |
| 預先建模 | 載入 900ms 後，利用閒置時間逐一建好五個場景 |

## Shapes

紙是撕的，所以沒有一條直邊。圓角只有一處：開場的「看路線」膠囊鈕。

### 撕邊演算法

全站所有撕邊都用同一個函式：在線段中間附近找一點，往垂直方向隨機推開，兩半再各自重複，直到線段短於 `min`。

```js
function jag(pts, amp, seed, min = 5) {
  const r = rng(seed), out = [];
  const cut = (a, b) => {
    const l = Math.hypot(b[0]-a[0], b[1]-a[1]); if (l < min) { out.push(a); return; }
    const f = .35 + r()*.3, o = (r()-.5) * 2 * amp * Math.min(l, 260);
    const m = [mix(a[0],b[0],f) - (b[1]-a[1])/l*o, mix(a[1],b[1],f) + (b[0]-a[0])/l*o];
    cut(a, m); cut(m, b);
  };
  for (let i = 0; i < pts.length-1; i++) cut(pts[i], pts[i+1]);
  out.push(pts[pts.length-1]); return out;
}
```

位移與線段長度成正比，所以大彎小齒並存，這是手撕感的來源。`rng` 必須是固定種子，否則每次縮放視窗紙都會重撕。

| 用在哪裡 | amp | min | 做法 |
|---|---|---|---|
| 開場破洞 | .12 | 5 | 26 點輪廓（手機 16 點） |
| 紙頁上下緣 | .06 | 6 | 寬度分 6 段，每點上下隨機 ±9px |
| 便箋、頁首、按鈕、副標 | .035 | 6 | `clip-path: polygon()`，內縮 4px |
| 太陽提示標籤 | .035 | 6 | 內縮 2px |
| 紙上照片 | .035 | 6 | 內縮 6px，立面圖 3px |

**紙頁邊緣要兩層：** SVG 高 64px，外層纖維 `--rim` 的基線在 38px，內層紙色在 26px，**種子不同**。露出的纖維寬窄不一，才像真的紙。

### 開場破洞

滿版 SVG 畫三層，用 `evenodd` 挖洞：

1. 底層 `rim-hole`：同一組輪廓以 (48%, 48%) 為中心縮到寬 .985、高 .98，同一種子，露出約 1% 到 2% 的纖維。
2. 上層象牙紙。
3. 裁在紙面範圍內的細格線，赭褐、透明度 .2：垂直線在 3.6%、26.8%、50%、73.2%、96.4%，一條水平中線，加一條 `4 4` 虛線拱弧。手機不畫。

桌機輪廓，臺中市的示意形狀，單位是畫面比例：

```js
[[.115,.30],[.225,.25],[.325,.27],[.415,.19],[.5,.205],[.585,.13],[.667,.155],[.75,.095],[.84,.125],
 [.925,.215],[.905,.36],[.835,.43],[.76,.42],[.70,.52],[.635,.57],[.6,.68],[.52,.72],[.485,.84],
 [.415,.925],[.345,.90],[.30,.93],[.235,.875],[.172,.82],[.145,.70],[.10,.56],[.118,.42]]
```

手機輪廓：

```js
[[.15,.16],[.42,.125],[.66,.15],[.88,.11],[.95,.22],[.90,.36],[.955,.5],[.87,.62],[.91,.74],
 [.70,.86],[.47,.885],[.24,.85],[.09,.74],[.14,.59],[.055,.45],[.11,.3]]
```

換主題時，洞的形狀要跟主題有關，不能是隨意的一團。

### 星

六個尖角，內圈收得很深。全站唯一的「可以拖」符號。

```svg
<svg viewBox="0 0 28 32"><path d="M14 0 16.6 11.2 27.6 7.6 18.8 16l8.8 8.4-11-3.6L14 32l-2.6-11.2-11 3.6L9.2 16 .4 7.6l11 3.6z"/></svg>
```

太陽是象牙底、1.4px 赭褐框；紙上的拖把是紅土底、1.2px 赭褐框。圖形 34 × 38px，觸控區 56 或 60px。路線圖上的紅土星是地點標記，隨連結點擊，不能拖。

### 地形：紅土平原與臺地

```js
const plain = (flat, amp, seed) => (x, z) => {
  const r = Math.hypot(x, z), k = smooth((r - flat) / (flat * 1.6));       // 中央平，外圍才起
  const n = noise2(x*.0042+seed, z*.0042+5)*.65 + noise2(x*.011+3, z*.011+seed)*.35;
  const mesa = smooth((n-.5)/.09)*.75 + smooth((n-.64)/.05)*.45;           // 陡升後變平，兩層臺地
  return k*(mesa*amp + noise2(x*.03, z*.03)*4)
       + smooth((r - flat*.8)/flat)*noise2(x*.02+8, z*.02)*3 - .05;
};
```

`noise2` 是整數雜湊的二維值雜訊，輸出 0 到 1，以 smoothstep 內插。地形用極座標網格，半徑 `R × (i/圈數)^1.75`，近密遠疏。

| 場景 | plain(flat, amp, seed) | 陰影 R | haze | 樹 |
|---|---|---|---|---|
| 綠美圖 | 230, 90, 0 | 185 | 1100 | 95 |
| 會展 | 330, 110, 7 | 270 | 1500 | 90 |
| 東豐 | 專用溪谷 | 330，中心 (-60,10,0) | 1000 | 130 |
| 巨蛋 | 250, 90, 13 | 175 | 1000 | 80 |
| 公園 | 110, 46, 21，疊上土丘 | 92 | 620 | 90 |
| 全景 | 620, 210, 31 | 620 | 2300 | 190 |

### 共用配件

- **桉樹：** 斜幹到樹高 45% 處，分 3 到 4 枝，枝端各一顆壓扁的二十面體（高是寬的 .58，表面粗糙 .34）。高 7 到 19 公尺。樹冠要扁、要碎，不能是圓球。
- **人：** 高約 1.8 公尺，六角錐身加圓頭，顏色深、白、赭隨機。沒有人就看不出建築多大。
- **三角形寫入時一律帶公尺單位的材質座標**，紋理才會在每座建築上同一個比例。

### 五座建築怎麼畫

共同規則：**先抓一個別人一眼認得的結構特徵，做到真的能鑽進去看；其餘簡化。** 每座至少有遠景、貼近、另一側、俯視四種看法。

**1. 綠美圖：八個錯落的白盒，浮在細柱上**

- 八座量體 `[中心x, 中心z, 寬, 深, 底高, 頂高]`：
  `[-62,-18,40,34,6,30] [-28,4,36,36,5,48] [-30,-38,34,30,8,22] [6,-22,38,34,6,38] [6,17,34,32,5,20] [41,-4,36,38,7,43] [44,-36,30,28,5,27] [74,10,32,34,5,12]`
- 四面鋁網（材質 2）；頂部 .5m 厚女兒牆，屋面下沉 2.1m。
- 圓柱半徑 .3，間距約 9m，架空 5 到 8m。第 1、4、5、7 座底層有退縮玻璃大廳。
- 屋頂有小機房與 9 叢灌木（第 3 座除外）。四座小橋連接量體。
- 橢圓鋪面 224 × 156m，撒 68 個人。

**2. 會展中心：樹形柱撐起葉形格柵，兩側是波浪屋頂**

- 大樹之門 78 × 56m，頂高 25m。六根樹柱在 x = -25、0、25，z = ±15。
- 樹幹底半徑 1.7、頂 .95、高 9.5；7 枝往外 4.6m 到高 16.5；每枝再分 3 枝到頂，半徑 11.5m。
- 頂是 5.2m 菱形格柵，邊緣向下彎；62% 的格子有板，其中約三分之一赭色、其餘白色，其他留空，所以地上有光斑。
- 展館 150 × 92m，在 x = 128。屋面高 `21 + 3.2·sin(3.2πu) + 1.5·cos(2.2πv)`，出簷 7%，厚 1.4m；兩長邊玻璃，25 道白色扶壁。
- 西館是同一模型轉 180 度放在 x = -128，獨立成 `west` 部件，高度可由 0 升到 1。

**3. 東豐：箱梁高架穿過溪谷，進入雙孔隧道**

- 路線 `z = 46·sin((x+30)/150)`，x 從 -430 到 200，橋面高 21m，寬 23m。
- 斷面：橋面半寬 11，護欄高 1.15，外側垂板到 -.9，斜收到底板半寬 5、深 -3.4。中央分隔高 .9。
- 每 10 段一座錘頭墩：矩形柱 5.2 × 2.6m，上方橫梁長 12m，兩支斜撐。
- 溪流 `z = -26 - .42x + 34·sin(x/95 + .8)`，和道路斜交，水面高 .2m。
- 隧道口在 x = 196：40m 寬混凝土牆，雙孔圓心相距 11.4m，內半徑 4.75、外框 5.5，外凸 1.3m，兩側翼牆。
- 26 輛車、中央雙臂路燈。

**4. 巨蛋：兩向交織的藺草帶**

- 平面是超橢圓，指數 2.35，半徑 98 × 80m。
- 兩個方向各 60 條帶，由高 4.5 到 34m，沿途轉 .62 弧度，帶寬 ±.0142 弧度。
- **壓一挑一：** 每條帶的半徑加 `cos((f·.62/(π/60) + 方向相位)·π) × .006`，兩方向相位差 1。交叉處真的一前一後，影子也會交錯。
- 牆身中段外鼓：`.885 + .115·sin(clamp((y-3)/34)·.92π + .16)`。
- 藺草後是 .86 倍的發光牆，三道水平木環，44 支斜撐。
- 看臺 30 排，半徑 .40 到 .84，第 15 排是白色走道；中央 32 × 19m 球場。
- 屋頂五層環，每層縮 .19、升 2.6m，第一層外徑 1.035；獨立成 `roof` 部件，可整片上移。

**5. 美樂地：共融公園與陽光公廁**

- 三座土丘，最高 9m。三道滑梯，最寬 4.2m，磨石子面、白扶手、赭色側板。
- 六角攀爬網高 8.8m、半徑 7m，8 圈繩。鞦韆長 18.6m：兩張一般座椅、一片輪椅平臺、一個圓盤。
- 緩坡寬 2.6m，繞土丘 4.4 弧度到頂，外側有欄杆。沙坑、三個彈跳圓、旋轉盤。
- 公廁是 19.6 × 12.4m 橢圓白屋頂，中央開 .46 倍的橢圓天窗，9 根木格柵，牆身在柱後退縮。
- 所有設施由一條 3.4m 環路與一條 3m 橫路接起來，路面貼著地形走。

**全景：** 同一批模型放進同一片平原。綠美圖 (-250,60) 放大 1.15、會展 (120,-210) 1.05、巨蛋 (330,70) 1.05（藺草密度 .7）、公園 (-20,210) 1.25，後方一條高架橫貫。

**這些造型是依文字事實自繪的推想，不是測繪。** 頁面上必須寫明。

## Motion & Micro-interaction

### Token

| Token | 什麼在動 | 做法 |
|---|---|---|
| `camera-follow` | 鏡頭追上捲動 | 每 16.7ms 補上差距的 10%：`1 - .9^(dt/16.7)` |
| `offset-follow` | 環視與太陽追上手 | 每格至少補 12% |
| `note-move`、`note-fade` | 便箋進場 | 從下方 26px、轉 1.2 度歸位 |
| `title-fade` | 章節標題淡出 | 進度超過 .13 時 |
| `count-bump` | 頁首計數 | 放大 1.7 倍、轉 -12 度；class 300ms 後移除並彈回 |
| `star-hover` | 星 | 轉 45 度、放大 1.2 倍 |
| `tear-fall`、`tear-fade` | 撕下的票根 | 往左 8%、往下 70vh、轉 -22 度，最後 300ms 淡出 |
| `tear-return` | 沒撕完就放手 | 每格乘 .82 彈回 |

`camera-follow`、`offset-follow`、`tear-return` 沒有固定終點，記的是走完 63% 所需時間，以 60fps 計。

**不劫持捲動。** 頁面捲動是瀏覽器原生的，只有鏡頭慢半拍。

### 開場時間軸（p = 開場捲動進度）

| p | 畫面 |
|---|---|
| 0 → .06 | 左下註解淡出 |
| 0 → .50 | 破洞放大：`z = p/.5`，`scale = 1 + 11z³`，中心 (46%, 46%)，手機 (50%, 46%) |
| .10 → .26 | 第一段標題淡出 |
| .50 | 紙完全離開，隱藏 SVG |
| .50 → .64 | 第二段標題淡入 |
| 全程 | 鏡頭從方位 6 度轉到 30 度，距離 860 到 720 公尺，太陽 .085 升到 .17 |

三次方讓破洞起初幾乎不動，最後才衝開。改成線性會像單純縮放圖片。

### 章節時間軸

每章四個機位，分三段。每段**前 20% 停留、中間 60% 移動、後 20% 停留**：

```js
f = p * 3;  i = floor(f);  t = smoothstep((f - i - .2) / .6);
距離用對數內插：d = exp(mix(log(a.d), log(b.d), t));   // 偽碼：推近時速度感才均勻
```

便箋在 p = 1/6、1/2、5/6 切換。切換時，使用者先前的環視與太陽偏移會自動歸零，確保便箋描述的東西在畫面裡。

### 機位表【實作】

```js
const CAM = {
  all: [
    { t:[0,60,0], az:6,  el:7.5, d:860, f:36, time:.085, sy:-.32 },
    { t:[0,40,0], az:30, el:13,  d:720, f:38, time:.17,  sy:-.2 }],
  end: [
    { t:[0,60,0], az:-24, el:8, d:840, f:36, time:.95,  sy:-.2 },
    { t:[0,60,0], az:-10, el:6, d:800, f:36, time:.985, sy:-.2 }],
  museum: [
    { t:[4,20,0],    az:28,  el:5.5, d:250, f:34, time:.36, sx:.16, sy:-.26 },
    { t:[-20,5,14],  az:-24, el:2.6, d:58,  f:52, time:.3,  sx:.12 },
    { t:[-20,21,22], az:34,  el:5,   d:31,  f:44, time:.3,  sx:.2 },
    { t:[6,14,-6],   az:-35, el:42,  d:262, f:34, time:.3,  sx:-.14 }],
  expo: [
    { t:[6,14,0],    az:24,  el:5,   d:172, f:38, time:.68, sx:.2, sy:-.24, west:0 },
    { t:[0,20,-4],   az:14,  el:-15, d:40,  f:62, time:.4,  sx:-.12, west:0 },
    { t:[100,12,20], az:40,  el:9,   d:190, f:36, time:.66, sx:-.18, west:0 },
    { t:[-20,4,0],   az:-28, el:34,  d:420, f:36, time:.7,  sx:.14, west:1 }],
  road: [
    { t:[-10,24,0],   az:-42, el:13, d:330, f:38, time:.1,  sx:.05, sy:-.22 },
    { t:[-60,16,-10], az:-60, el:-3, d:80,  f:50, time:.13, sx:-.1 },
    { t:[60,24,24],   az:-88, el:6,  d:90,  f:48, time:.2,  sx:.14 },
    { t:[196,27,46],  az:-80, el:8,  d:78,  f:42, time:.62, sx:.2 }],
  arena: [
    { t:[0,20,0],   az:25, el:6,  d:275, f:36, time:.985, sx:.16, sy:-.2, roof:0 },
    { t:[40,22,74], az:24, el:-2, d:40,  f:58, time:.72,  sx:-.05, roof:0 },
    { t:[0,34,0],   az:16, el:31, d:330, f:36, time:.68,  sx:-.14, roof:62 },
    { t:[0,8,0],    az:0,  el:54, d:235, f:38, time:.62,  sx:.14, roof:420 }],
  park: [
    { t:[2,6,4],    az:18, el:19, d:112, f:38, time:.64, sx:.1, sy:-.24 },
    { t:[-13,5,0],  az:16, el:11, d:40,  f:45, time:.6,  sx:-.12 },
    { t:[32,3,-6],  az:28, el:9,  d:27,  f:45, time:.64, sx:-.16 },
    { t:[38,3,27],  az:15, el:30, d:30,  f:42, time:.5,  sx:.16 }],
};
```

`west` 是西館升起比例；`roof` 是屋頂上移公尺數，超過 330 就不畫。

紙上照片用同一引擎拍，存成 2D canvas：

```js
const SHOT = {
  elev:    { scene:'museum', t:[2,27,0],    az:0,    el:1.3, d:1500, near:1370, f:4.2, time:.3, haze:9e4 },
  gateUp:  { scene:'expo',   t:[8,22,0],    az:-140, el:-38, d:26,   f:74, time:.42, parts:{ west:[0,0] } },
  gateTop: { scene:'expo',   t:[0,24,0],    az:12,   el:78,  d:150,  f:30, time:.4,  parts:{ west:[0,0] } },
  pier:    { scene:'road',   t:[-20,13,0],  az:40,   el:1,   d:62,   f:46, time:.3 },
  portal:  { scene:'road',   t:[196,26,46], az:-98,  el:14,  d:62,   f:40, time:.56 },
  weave:   { scene:'arena',  t:[20,19,78],  az:14,   el:4,   d:26,   f:46, time:.62 },
  toilet:  { scene:'park',   t:[38,3,27],   az:-32,  el:46,  d:27,   f:40, time:.4 },
};
```

立面圖退到 1500 公尺、視角約 4 度，得到近乎正投影的建築立面；實際的 `f` 依圖框高寬比重算。照片在進入視窗前 700px 才拍，一格拍一張。

### 手勢

| 手勢 | 觸發與換算 | 狀態改變 | 觸控 | 鍵盤 |
|---|---|---|---|---|
| 繞著看 | 拖舞台：水平 1px = .28 度；滑鼠垂直 1px = .16 度，累計限 -30 到 40 度 | 即時轉鏡頭 | 只收水平，垂直留給捲動（`touch-action:pan-y`） | ← → 每次 8 度 |
| 移動太陽 | 沿軌道拖星：`time = 1 - x/軌道寬` | 影子、天色、夜燈一起變；標題在 edge < .2 時換成象牙色 | 相同（`touch-action:none`） | 方向鍵每次 .04；← ↑ 往傍晚 |
| 留下這個角度 | 點按鈕 | 拍 460 × 560 存進記憶體；按鈕顯示「已夾進行程夾」1800ms；上限 8 張 | 相同 | Enter／空白鍵 |
| 拉鋁網 | 水平拖：拉滿畫布寬 = 170 單位，範圍 0–100，初始 18 | 縫張成菱形，鋁片變寬，後面的人漸漸看得見；文字分四段 | `pan-y` | 每次 4 |
| 走公里帶 | 拖星，範圍 0–9.6，初始 3.2 | ≤ 5.5 說已通車，之後說未通車 | `none` | 每次 .1；PageUp／PageDown 1 公里 |
| 撕行程 | 沿虛線拖星到 94% | 下聯跟手轉到 -6 度；過門檻後落下，950ms 後清空全部畫面並歸零 | `none` | ← → 每次 10% |

太陽在軌道上的位置：`x = 1 - time`，`y = 100 - 400·x·(1-x)`（軌道高的百分比）。軌道是同一條拋物線：`M0 100 Q50 -100 100 100`，虛線 `4 5`，透明度 .55。

拖過任何一次太陽後，所有「拖曳移動太陽」標籤淡出，不再教學。

### 路線描線

路線以 Catmull-Rom 轉貝茲通過五個地點，兩點之間插入一個偏移中點，讓線自然彎。描線進度只跟捲動走：

```js
p = clamp((.75*innerHeight - map.top) / (.05*innerHeight + map.height));
path.style.strokeDashoffset = length * (1 - p);
```

### 減少動態（`prefers-reduced-motion`）【實作，未截圖驗證】

- 機位直接切換，沒有中間過程；環視與太陽立即到位。
- 破洞不放大，p > .3 時直接消失。
- 路線一開始就完整。
- CSS 轉場全部壓成 .01ms；撕下的票根直接消失，60ms 後清空。
- 所有互動仍可操作。

## Voice & Content Strategy

說話的人是一位周到、口風很緊的旅程管家。他先去看過，把事情安排好，然後不多問。

| 規則 | 說明 |
|---|---|
| 用「您」和「我們」 | 對方是客人，我們做事 |
| 說做了什麼 | 不說「極致」「尊榮」「頂級」 |
| 隱私寫成服務 | 一章最多一句，順口帶過，不寫成條款 |
| 數字照實 | 沒完工就寫目標年份，示意就寫示意 |
| 短句 | 便箋 2 到 3 句，約 30 到 50 字 |

例句：

- 開場：「每一道地平線，都先替您看過。」
- 隱私：「15,500 席。您的位置我們先不寫在這裡，見面時再告訴您。」
- 隱私：「您若不想被人群看見，也容易。一萬兩千人裡，沒有人會記得您。」
- 誠實：「西館預定 2031 年。畫面裡升起的量體是我們的推想，請以完工為準。」
- 撕掉之後：「已經撕掉。沒有副本，我們也不記得。」

**說到的隱私必須是真的。** 畫面只存在分頁記憶體，不寫 localStorage、不發任何網路請求；撕掉時先清空畫布像素，再把寬高設為 0。

空狀態：「這裡還是空的。回到任何一景，選『留下這個角度』，畫面就會夾進來。」此時隱藏撕線。

### 臺中版事實（數字不可改）

| 地點 | 事實 |
|---|---|
| 臺中綠美圖 | SANAA；8 座量體，12 到 48 公尺；約 58,000 平方公尺；美術館與圖書館 |
| 國際會展中心 | 東館 2,360 攤位、12,600 人，2026-03-23 啟用；西館 2031 |
| 東豐快速道路 | 全長 9.6 公里；東勢到石岡 5.5 公里 2026-11-23 通車；全線目標 2029 |
| 臺中巨蛋 | 隈研吾；15,500 席；目標 2030 |
| 美樂地計畫 | 253 座共融公園、108 座陽光公廁、707 處遊戲場 |

以上取自任務說明，本文件沒有另行查證。

## Components

### 風格原生互動原則

互動來自旅程本身：**走過去看、等太陽移動、夾一張、撕掉一張。** 會動的東西都用同一顆星標示，使用者學一次就會。

不做固定的是／否按鈕對。需要決定時，讓使用者做一個實際的動作；反悔就把手放開。

### 頁首 `.top`

三片撕邊象牙紙：左邊品牌，右邊「路線」「行程夾 n」。最小高 44px，懸停反白。外層 `pointer-events:none`，只有紙片收點擊。

【已知缺陷】捲到象牙紙上時，紙片和底色相同，形狀消失，捲過的文字會從旁邊穿出來。【推導】偵測頁首下方的紙色，在象牙紙上改成赭褐底、象牙字。

### 便箋 `.note`

象牙底、撕邊，一次只出現一張。離場不延遲、進場延遲 120ms，避免重疊。隱藏時 `visibility:hidden`，輔助科技不會一次讀到四張。

### 太陽與軌道 `.arc` `.star`

`role="slider"`，數值 0–100，`aria-valuetext` 報「清晨／白天／傍晚／夜晚」。

【已知缺陷】巨蛋開場 `time:.985`，星在最左端，壓在標題「臺」字上。【推導】`time > .9` 或 `< .1` 時把星往上移到標題之上，或讓該章標題 top 加 4rem。

### 紙上照片 `.ph`

3D 引擎拍的靜態圖，撕邊，下方 14px 圖說。貼邊的照片要真的出血到螢幕邊緣，圖說再補回 `--pad`。

### 數量圖：照數畫，不准示意個數

| 圖 | 規則 | 自我檢查 |
|---|---|---|
| 攤位 | 59 × 40 = 2,360 格；每 4 × 6 格一區，區間走道寬 2.1／1.7 格；16% 隨機紅土，其餘象牙；12,600 個 `sand` 點只落在走道 | `#booths` 的 `data-n=2360`、`data-k=12600` |
| 座席 | 44 排共 15,500 點；前 20 排分 24 區，其餘 36 區；第 9,041 點放大成赭褐圓點，就是「您」 | `#seats` 的 `data-n=15500` |
| 果園 | 253 棵樹、108 個公廁屋頂、707 個遊具（滑梯、鞦韆、攀爬架隨機），打散排列；格寬 34px，手機 19px | `#field` 的 `data-n=253,108,707` |
| 路線圖散點 | 253 點，避開五個地名 | 無【推導：補 `data-n`】 |

先決定格數再推算大小，不要先畫滿再宣稱數字。隨機一律用固定種子 17、3 等，重整後不變。

### 拉鋁網 `#mesh`

由後往前：紅土牆、`sand` 地板（底部 18%）、赭褐人形拿著象牙紙（x = 33%）、鋁片、鋁片右緣 3px 赭褐邊與 26px 投影。`o = 值/100`：

- 鋁片寬 = 畫布寬 × (.62 + .38o)，拉開時真的變寬。
- 每個孔是菱形，半高 `max(.7, sin(1.35o) × 15.5 / 2)`，手機乘 .62。
- 橫向孔距 57px，奇數列錯開半格。用 `evenodd` 挖洞。

四段文字：

| o | 文字 |
|---|---|
| < .12 | 還是一片鋁板。後面有沒有人，看不出來。 |
| < .5 | 縫張開了。光進來了，人還只是影子。 |
| < .85 | 看得出有人，看不出是誰。綠美圖的外皮停在這裡附近。 |
| ≥ .85 | 拉到底，什麼都看得見。這就太開了。 |

鋁片最窄也有畫布寬的 62%，人站在 33%，所以人永遠在鋁片後面。改動人的位置或鋁片寬度時，要維持這個關係。

### 公里帶 `#km`

左側高架有墩柱，右側穿過紅土山。0 到 5.5 公里是 11px 赭褐實線加象牙虛線標線，之後是 3px 赭褐虛線。豎線標出東勢、石岡、全線 9.6 公里。

### 行程夾與撕線 `.ticket`

上下兩聯象牙紙，中間 2px 紅土虛線，兩端各一個半徑 12px 的赭褐半圓，看起來像打了孔。畫面寬 `min(11.5rem,42%)`，第 2、3 張各轉 1.5 度與 -1.4 度。

下聯 `transform-origin:100% 0`：從左邊開始撕，右上角還連著。

### 結尾

夜景全景，「臺中」兩字佔滿畫面，象牙色、透明度 .94。底部赭褐頁尾，寫明這是風格練習、造型為推想。

### 無障礙

- 所有拖曳都是 `role="slider"`，有 `tabindex="0"`、`aria-label`、`aria-valuenow`，方向鍵可操作。
- 焦點環 3px 紅土，外加 3px 象牙圈，深淺底都看得見。
- 結果文字用 `aria-live="polite"`，撕掉行程用 `assertive`。
- 有「跳到路線」連結；純裝飾的 canvas 與 SVG 都是 `aria-hidden`。

### 沒有 WebGL2 時

【已知缺陷】備用靜態圖的位置（`STILL`）是空的。窗景只剩紅土底色與文字，紙上照片會變成破圖。【推導】用同一引擎預先輸出開場、結尾、五個章節與七張照片，寫進 `stills.json` 再建置。鍵名是 `all`、`end`、`museum`、`expo`、`road`、`arena`、`park`，以及 `s_elev`、`s_gateUp`、`s_gateTop`、`s_pier`、`s_portal`、`s_weave`、`s_toilet`。

### 其他已知缺陷

- 換機位時環視角度會歸零，但舞台的 `aria-valuenow` 沒有跟著更新，報讀的是舊角度。【推導】歸零時一併寫回 0。
- 版面只在**寬度**改變時重算。只改視窗高度時，破洞輪廓不會更新。【推導】高度變化超過 80px 也重算，但要排除手機網址列伸縮。
- 立面圖底部會露出一條淺色帶，是地面以下的天空色。【推導】在模型下方加一塊地層，或把畫面下緣對齊地面。

### 換一個主題【推導】

1. 每個主題找一個結構特徵、四個值得看的位置、一組可以照數畫的數字。
2. 保留三色混色規則。換掉紅土時，新的主色也必須能當大地與天空。
3. 破洞改成新主題的輪廓。
4. 每張紙設計一個只屬於該主題的動作，不要重複使用拉網和公里帶。
5. 模型全部重畫。不沿用其他風格的素材。

## Do's and Don'ts

**要**

- 讓大地佔滿畫面，建築是大地上的東西。
- 影子要長。白天場景的 `time` 放在 .1 到 .4 或 .6 到 .9。
- 每個模型放人、放樹，尺度才讀得出來。
- 每張紙換一種構圖，紙色有深有淺。
- 示意的地方寫「示意」，推想的地方寫「推想」。

**不要：這些會讓它看起來廉價**

| 失敗樣子 | 原因 | 修法 |
|---|---|---|
| 像 Three.js 範例 | 平滑漸層光、沒有描邊與刻線 | 補回四階分色、描邊、45 度刻線、紙粒 |
| 像漫畫濾鏡 | 描邊太黑太粗，遠近一樣 | 墨色最多 72%，隨距離淡出，不用純黑 |
| 樹變成一團黑 | 樹冠也做了法線描邊 | 樹冠跳過法線描邊 |
| 天空出現藍或紫 | 用了三色以外的顏色 | 一律經過 `tri()` |
| 牆面布滿條紋雜訊 | 陰影偏移不足 | 確認 .55m 法線外推與 .0011 深度偏移 |
| 遠處格線閃爍 | 用固定寬度畫線 | 用 `ln()`，太密就淡出 |
| 撕邊像鋸齒剪刀 | 每齒一樣大 | 用 `jag()`，位移跟線段長度成正比 |
| 撕邊像貼上去的波浪 | 只有一層 | 加上不同種子的纖維層 |
| 建築像積木 | 沒有結構特徵，只有外形 | 先做可以貼近看的那一處 |
| 換景時閃一下 | 紙不夠高 | 紙高 ≥ 視窗高 + 128px |
| 手機捲不動 | 舞台吃掉垂直手勢 | 舞台與鋁網用 `touch-action:pan-y` |
| 像旅行社範本 | 三欄卡片、照片加標題 | 每張紙重新構圖 |

**也不要**

- 不要拿其他風格的插圖、SVG 或模型來用。素材一沿用，整頁品質就掉。
- 不要用固定的是／否按鈕。
- 不要用圖庫照片，也不要用生成圖假裝 3D。角度一轉就穿幫。
- 不要劫持捲動。
- 不要把紅土色縮成按鈕顏色。
- 不要宣稱沒做到的隱私。

### 驗收清單

每一項都要實際量測。桌機 1440 × 900，手機 375 × 812。

**結構與事實**

- [ ] `main > section` 共 14 個，順序與高度符合 Layout 的表。
- [ ] 五個章節各有 4 張便箋，任何時刻最多 1 張有 `.on`。
- [ ] `#booths` 為 2360／12600，`#seats` 為 15500，`#field` 為 `253,108,707`。
- [ ] 臺中版事實表的數字全部一致。
- [ ] 單一 HTML，`performance.getEntriesByType('resource')` 中沒有 http 請求；主控台 0 錯誤。

**畫面**

- [ ] 五座建築 × 四個機位，加開場兩個，共 22 張截圖，逐張看過：主體沒被便箋遮住，鏡頭沒穿牆或鑽地。
- [ ] 從開場、每章第一機位與夜景各取 5 個天空像素，都符合 R > G > B。
- [ ] 陰影處看得到 45 度刻線，間距約 5.2 CSS px。
- [ ] 每張紙上下緣都有兩層撕邊。
- [ ] 任意捲動位置，不會同時看到兩個不同場景。

**版面**

- [ ] 兩種尺寸 `document.documentElement.scrollWidth === innerWidth`。
- [ ] 互動目標最小邊 ≥ 44px。
- [ ] 小字對比 ≥ 4.5:1。壓在地景上的大標題，取字框內背景最差的一點，≥ 3:1。
- [ ] 頁首在象牙、赭褐、紅土三種紙上都看得清，太陽星不壓標題。

**手勢**

- [ ] 舞台左右拖 100px，`aria-valuenow` 改變 28。
- [ ] 太陽拖到最左，`aria-valuetext` 為「夜晚」，標題轉成象牙色，玻璃亮起。
- [ ] 換到下一個機位後，環視歸零。
- [ ] 鋁網值 0、30、60、100，出現四段不同文字。
- [ ] 公里帶 5.5 說已通車，5.6 說未通車。
- [ ] 留下 1 張，計數變 1；第 9 張被擋下並顯示「行程夾滿了，先撕掉再留」。
- [ ] 撕線拖到 50% 放手，會彈回 0，畫面還在。
- [ ] 撕線過 94%，950ms 後計數歸 0。
- [ ] 以上全部可只用鍵盤完成。
- [ ] 手機在舞台上往上滑，頁面會捲動。

**狀態與效能**

- [ ] 減少動態：破洞不縮放、路線完整、鏡頭直接切換，內容不缺。
- [ ] 關掉 WebGL2：窗景有靜態圖，沒有破圖，文字都讀得到。
- [ ] 停止操作 1 秒後，不再有新的繪製。
- [ ] 目標裝置捲動時每格 ≤ 34ms；停下 140ms 後畫面恢復清晰。

**流程**

- [ ] 至少兩輪「截圖 → 列缺陷 → 修正」，留下紀錄。
- [ ] 與參考實作逐章並排比較。
- [ ] 所有【已知缺陷】都已修掉，或寫明保留的理由。
- [ ] 輸出檔的建置時間晚於所有原始檔。
