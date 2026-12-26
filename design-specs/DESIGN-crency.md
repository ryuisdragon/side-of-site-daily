---
version: alpha
name: 亮色貼紙模型 Crency
description: 滿版純色場、逐字錯位的巨型混排標題，加上墨線描邊、三階平塗、可以抓起來轉的 3D 模型。章與章用階梯邊咬合，全頁只有粉紅、萊姆、墨紫三個主色。
colors:
  primary: "#1B0A3C"
  lime: "#C4F03A"
  pink: "#FF5C9C"
  lilac: "#DCD0FA"
  white: "#FFFFFF"
  plum: "#452B78"
  booth-empty: "#4A3672"
  shadow: "#B39EDB"
  shadow-on-ink: "#331F5C"
  white-mid: "#DFD1F9"
  white-shade: "#AD94DE"
  lime-mid: "#ACC538"
  lime-shade: "#858B32"
  pink-mid: "#DF4B98"
  pink-shade: "#AD3588"
  lilac-mid: "#C1ABF4"
  lilac-shade: "#9679D9"
typography:
  caption:
    fontFamily: '"Chiron GoRound TC", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif'
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.55
  nav:
    fontFamily: '"Chiron GoRound TC", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif'
    fontSize: 17px
    fontWeight: 800
    lineHeight: 1.75
  sm:
    hero-title:
      fontFamily: '"Dela Gothic One", "PingFang TC", "Noto Sans TC", sans-serif'
      fontSize: 142.5px
      fontWeight: 400
      lineHeight: 1.04
    chapter-title:
      fontFamily: '"Dela Gothic One", "PingFang TC", "Noto Sans TC", sans-serif'
      fontSize: 112.5px
      fontWeight: 400
      lineHeight: 0.98
    sub:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif'
      fontSize: 27px
      fontWeight: 800
      lineHeight: 1.22
      letterSpacing: 0.005em
    body:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif'
      fontSize: 17px
      fontWeight: 500
      lineHeight: 1.75
    count:
      fontFamily: '"WDXL Lubrifont TC", sans-serif'
      fontSize: 58px
      fontWeight: 400
      lineHeight: 0.86
  xl:
    hero-title:
      fontFamily: '"Dela Gothic One", "PingFang TC", "Noto Sans TC", sans-serif'
      fontSize: 273.6px
      fontWeight: 400
      lineHeight: 1.04
    chapter-title:
      fontFamily: '"Dela Gothic One", "PingFang TC", "Noto Sans TC", sans-serif'
      fontSize: 218.9px
      fontWeight: 400
      lineHeight: 0.98
    chapter-title-narrow:
      fontFamily: '"WDXL Lubrifont TC", "PingFang TC", "Noto Sans TC", sans-serif'
      fontSize: 218.9px
      fontWeight: 400
      lineHeight: 0.98
    sub:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif'
      fontSize: 47.5px
      fontWeight: 800
      lineHeight: 1.22
      letterSpacing: 0.005em
    lead:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif'
      fontSize: 23px
      fontWeight: 800
      lineHeight: 1.55
    body:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif'
      fontSize: 18px
      fontWeight: 500
      lineHeight: 1.75
    pull-label:
      fontFamily: '"Chiron GoRound TC", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif'
      fontSize: 18px
      fontWeight: 800
      lineHeight: 1.4
    pull-output:
      fontFamily: '"WDXL Lubrifont TC", sans-serif'
      fontSize: 30.6px
      fontWeight: 400
      lineHeight: 1
    count:
      fontFamily: '"WDXL Lubrifont TC", sans-serif'
      fontSize: 123.8px
      fontWeight: 400
      lineHeight: 0.86
    stat:
      fontFamily: '"WDXL Lubrifont TC", sans-serif'
      fontSize: 187.2px
      fontWeight: 400
      lineHeight: 0.86
    overlap-number:
      fontFamily: '"WDXL Lubrifont TC", sans-serif'
      fontSize: 216px
      fontWeight: 400
      lineHeight: 0.8
    footer-title:
      fontFamily: '"Dela Gothic One", "PingFang TC", "Noto Sans TC", sans-serif'
      fontSize: 201.6px
      fontWeight: 400
      lineHeight: 0.98
rounded:
  none: 0px
  track: 9px
  focus: 12px
  knob: 23px
spacing:
  column-gap: 24px
  caption-top: 12px
  track-border: 3px
  track-height: 18px
  slider-height: 56px
  knob-width: 68px
  knob-height: 46px
  focus-width: 4px
  focus-offset: 4px
  sticker-rim-sm: 4px
  sticker-rim-xl: 7px
  route-stroke: 30px
  sm:
    page-margin: 20px
    step: 28px
  xl:
    page-margin: 51.8px
    step: 79.2px
motion:
  title-rise:
    duration: 1000ms
    delay: 0ms
    timingFunction: cubic-bezier(.16,1,.3,1)
  title-char-stagger:
    duration: 1000ms
    delay: 70ms
    timingFunction: cubic-bezier(.16,1,.3,1)
  title-line-stagger:
    duration: 1000ms
    delay: 300ms
    timingFunction: cubic-bezier(.16,1,.3,1)
  sticker-pop:
    duration: 450ms
    delay: 120ms
    timingFunction: cubic-bezier(.34,1.8,.64,1)
  sticker-hover:
    duration: 400ms
    delay: 0ms
    timingFunction: cubic-bezier(.34,1.8,.64,1)
  knob-press:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(.34,1.8,.64,1)
  route-draw:
    duration: 4600ms
    delay: 0ms
    timingFunction: ease-in-out
  turntable-inertia:
    duration: 269ms
    delay: 0ms
    timingFunction: ease-out
components:
  page:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.body}"
  hero:
    backgroundColor: "{colors.pink}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.hero-title}"
    padding: "{spacing.xl.page-margin}"
  hero-lead:
    backgroundColor: "{colors.pink}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.lead}"
  nav-link:
    backgroundColor: "{colors.pink}"
    textColor: "{colors.primary}"
    typography: "{typography.nav}"
  chapter-lilac:
    backgroundColor: "{colors.lilac}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.body}"
  chapter-lime:
    backgroundColor: "{colors.lime}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.body}"
  chapter-ink:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.white}"
    typography: "{typography.xl.body}"
  chapter-ink-title:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.lime}"
    typography: "{typography.xl.chapter-title-narrow}"
  chapter-pink:
    backgroundColor: "{colors.pink}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.body}"
  slider:
    height: "{spacing.slider-height}"
  slider-track:
    backgroundColor: "{colors.white}"
    rounded: "{rounded.track}"
    height: "{spacing.track-height}"
  slider-track-ink:
    backgroundColor: "{colors.primary}"
  slider-fill-lime:
    backgroundColor: "{colors.lime}"
  slider-fill-pink:
    backgroundColor: "{colors.pink}"
  slider-knob:
    backgroundColor: "{colors.pink}"
    rounded: "{rounded.knob}"
    width: "{spacing.knob-width}"
    height: "{spacing.knob-height}"
  focus-ring:
    backgroundColor: "{colors.primary}"
    rounded: "{rounded.focus}"
    width: "{spacing.focus-width}"
  booth-empty-cell:
    backgroundColor: "{colors.booth-empty}"
  booth-filled-cell:
    backgroundColor: "{colors.pink}"
  model-dark-part:
    backgroundColor: "{colors.plum}"
  model-shadow:
    backgroundColor: "{colors.shadow}"
  model-shadow-ink:
    backgroundColor: "{colors.shadow-on-ink}"
  model-white-mid:
    backgroundColor: "{colors.white-mid}"
  model-white-shade:
    backgroundColor: "{colors.white-shade}"
  model-lime-mid:
    backgroundColor: "{colors.lime-mid}"
  model-lime-shade:
    backgroundColor: "{colors.lime-shade}"
  model-pink-mid:
    backgroundColor: "{colors.pink-mid}"
  model-pink-shade:
    backgroundColor: "{colors.pink-shade}"
  model-lilac-mid:
    backgroundColor: "{colors.lilac-mid}"
  model-lilac-shade:
    backgroundColor: "{colors.lilac-shade}"
  footer:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.white}"
    typography: "{typography.xl.body}"
---

# 亮色貼紙模型 Crency

## Overview

一張攤開的彩色紙，上面貼著會動的立體貼紙。每章一整片純色，標題大到佔滿半個畫面，每個字換字體、換大小、歪一點；底下放一座墨線描邊的 3D 模型，抓著就能轉，拉桿一拉就變形。

**大膽全花在兩件事：逐字錯位的巨型標題，以及能抓、能轉、能動手的模型。** 其餘只有短文和圖說，保持安靜。

適合 3 到 6 個有形體、有具體數字的主題（建築、產品、設施、地方）。不適合長文、密集資料表，或沒有東西可以建模的抽象題目。

### 怎麼讀這份文件

| 標記 | 意思 |
|---|---|
| 無標記 | 直接取自 `index.html` 的程式碼 |
| 【截圖】 | 從專案既有截圖看到的現象 |
| 【推算】 | 由程式碼算出，沒有在瀏覽器量測 |
| 【推演】 | HTML 裡沒有，是本文件補上的修正或延伸，尚未驗證 |

- **參考實作：** `../batch5/crency/index.html`（主題「台中蓋很大」，五個建設）。可讀的原始碼在同層 `work/`：`page.html`、`engine.js`、`models.js`、`app.js`，用 `build.mjs` 合成單檔。
- **動工前規格：** `../batch5/crency/spec.md`。與 HTML 不同時以 HTML 為準，本文件已採用 HTML 的值，例如標題行高是 .98 不是 .86，鞦韆阻尼是 .988 不是 .985，標題起始位移是 105% 不是 115%。
- **參考來源：** crency.agency。只取方法：亮色場、錯位混排字、一筆畫線、可拖的東西。原站的實際畫面沒有看過，依據只有它的 HTML、CSS、JS。
- **主題可換，配方不變。** 五座模型是示範。做新主題時照「造形規則」重新建模，不要搬這五座。
- 示範文案的數字來自原 brief，本文件沒有另行查證。

### 最短重現路徑

1. 用原生 HTML、CSS、JS 做成單一檔案，不需要任何 3D 套件。
2. 照 Colors 鋪六塊純色區，照 Shapes 的多邊形表做出階梯邊。
3. 照 Typography 的參數表排出錯位標題。這一步完成時，畫面就應該已經有七成像。
4. 照 Elevation & Depth 寫渲染器：三階平塗、墨線、平面投影、貼紙白邊。先用一個方塊加一棵樹測試。
5. 照 Shapes 建模，照機位表拍出主視角與其他角度。
6. 接上 Motion 的拖曳、拉桿、鋪格、撥點。
7. 套用「已知缺陷與修正」，再跑最後的驗收清單。

## Colors

### 三個主色加中性色

| Token | 為什麼存在 | 何時用 | 何時不用 |
|---|---|---|---|
| `primary` #1B0A3C 墨紫 | 所有的線和字，也是唯一的深底 | 文字、描邊、第三章底、頁尾 | 不換成純黑，會跟亮色脫節 |
| `lime` #C4F03A 萊姆 | 第一強調色 | 第二、五章底、hero 路線、樹、深底上的標題 | 不在粉紅、淡紫、白底上當文字 |
| `pink` #FF5C9C 粉紅 | 第二強調色 | hero、第四章底、模型重點構件、拉桿把手 | 不在淡紫、白、萊姆底上當文字 |
| `lilac` #DCD0FA 淡紫 | 墨紫的淺階，讓眼睛休息 | 第一章底、模型地面、次要屋頂 | 不當文字色 |
| `white` #FFFFFF | 建築量體與貼紙白邊 | 模型主體、深底文字、描邊大字的填色 | 不當整章底色 |

其餘 token 只在模型內出現：`plum` 是窗、河、暗面，`booth-empty` 是空攤位，`*-mid` 與 `*-shade` 是平塗的第二、三階。它們由著色器相乘算出，手繪或改用其他引擎時直接套這些值。

### 底色順序

| 段落 | 底色 | 標題色 | 拉桿填色／把手 |
|---|---|---|---|
| hero | 粉紅 | 第一行墨紫，第二行白字墨邊 | 無 |
| 一 `.mus` | 淡紫 | 墨紫 | 萊姆／粉紅 |
| 二 `.exp` | 萊姆 | 墨紫 | 粉紅／白 |
| 三 `.road` | 墨紫 | 萊姆 | 粉紅／萊姆，軌道底墨紫、框白 |
| 四 `.dome` | 粉紅 | 墨紫 | 萊姆／白 |
| 五 `.play` | 萊姆 | 白字墨邊，靠右 | 無拉桿 |
| 頁尾 | 墨紫 | 萊姆 | 無 |

規則：相鄰兩章不同底色；全頁只有一章深底，放在中段；同一個亮色重複時至少隔兩章。

### 三階平塗

法線與光線的內積 `d` 決定用哪一階，不做漸變：

| 條件 | 乘上的顏色 | 白 | 萊姆 | 粉紅 | 淡紫 |
|---|---|---|---|---|---|
| `d > .46` 受光 | 1, 1, 1 | #FFFFFF | #C4F03A | #FF5C9C | #DCD0FA |
| `.1 < d ≤ .46` 中間 | .875, .82, .975 | #DFD1F9 | #ACC538 | #DF4B98 | #C1ABF4 |
| `d ≤ .1` 背光 | .68, .58, .87 | #AD94DE | #858B32 | #AD3588 | #9679D9 |

三個係數的藍色都降得最少，所以陰影偏紫。這是整套模型看起來屬於同一張紙的原因，不可換成乘灰色。

### 對比

以 WCAG 相對亮度計算【推算】。

| 前景／底色 | 對比 | 結論 |
|---|---|---|
| 白／墨紫 | 18.2:1 | 任何字級 |
| 墨紫／萊姆（雙向） | 13.7:1 | 任何字級 |
| 墨紫／淡紫 | 12.5:1 | 任何字級 |
| 墨紫／粉紅（雙向） | 6.3:1 | 任何字級 |
| **粉紅／`booth-empty`** | **3.5:1** | 只當色塊，不放字 |
| **白／粉紅** | **2.9:1** | 只能是帶墨邊的巨型字 |
| **萊姆／粉紅** | **2.2:1** | 只當裝飾線 |
| **粉紅／淡紫** | **2.0:1** | 必須有墨線框 |
| **`booth-empty`／墨紫** | **1.8:1** | 空格的底紋，不承載唯一資訊 |
| **白／淡紫** | **1.5:1** | 必須有墨線框 |
| **白／萊姆** | **1.3:1** | 只能是帶墨邊的巨型字 |
| **萊姆／淡紫** | **1.1:1** | 必須有墨線框 |

**低於 4.5:1 的使用限制：** 白字放在粉紅或萊姆上時，字級至少 14vw 且必須有 `.05em` 墨紫描邊，讀字靠的是描邊。色塊相鄰對比不足時，中間一定要有墨線。

## Typography

一個標題裡交錯使用兩種字體，是這個風格的簽名。

| 角色 | 字體 | 工作 |
|---|---|---|
| 粗胖 `.g`（a） | Dela Gothic One 400 | 標題裡重而方的字 |
| 窄高 `.g.b`（b） | WDXL Lubrifont TC 400 | 標題裡瘦而高的字、所有大數字、拉桿讀數 |
| 內文 | Chiron GoRound TC 500 | 短文、圖說 |
| 內文重 | Chiron GoRound TC 800 | 副標、導覽、拉桿標籤 |

四個字體檔都依實際用字做子集，以 base64 woff2 內嵌，`font-display:block`，離線可用。開發時可先用線上字體：

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Dela+Gothic+One&family=WDXL+Lubrifont+TC&family=Chiron+GoRound+TC:wght@500;800&display=block">
```

**改文案就要重做子集。** 收字範圍要包含 JS 裡會換上去的字，例如「捲到一半」「在隧道裡，尚未通車」，否則拉桿一動就掉到後備字體。

### 字級算式

`sm` token 是 375px 寬的換算值，`xl` 是 1440×900 的換算值。實作請用算式。

| 元素 | 桌機 | 手機（≤760px） | 行高 |
|---|---|---|---|
| hero `h1` | `min(19vw, 32svh)` | `38vw`，可換行 | 1.04 |
| 第一章 `h2` | `15.2vw` | `30vw` | .98 |
| 第二章 `h2` | `18.6vw` | `38vw`，可換行 | .98 |
| 第三章 `h2` | `18.8vw` | `38vw`，可換行 | .98 |
| 第四章 `h2`，兩字 | `29vw`，左右撐開 | `43vw` | 1 |
| 第五章 `h2` | `23vw`，靠右 | `30vw` | .98 |
| 頁尾標題 | `14vw` | `18.5vw` | .98 |
| 副標 `.sub` | `clamp(27px, 3.3vw, 52px)` | 同 | 1.22 |
| hero 引言 `.lead` | `clamp(18px, 1.6vw, 24px)`，最寬 16em | 同，不限寬 | 1.55 |
| 內文 | `clamp(17px, 1.25vw, 19px)`，最寬 33em | 同 | 1.75 |
| 圖說 | 16px，最寬 30em | 同 | 1.55 |
| 導覽 | 17px | 16px | 1.75 |
| 拉桿讀數 | `1.7em` | 同 | 1 |
| 攤位計數 | `clamp(58px, 8.6vw, 140px)`，`tabular-nums` | 同 | .86 |
| 三個統計數字 | `clamp(64px, 13vw, 210px)` | 同 | .86 |
| 壓圖數字 15,500 | `clamp(90px, 15vw, 250px)` | `34vw` | .8 |
| 里程站名 | 16px | 15px | 1.4 |
| 頁尾導覽 | `clamp(20px, 2vw, 30px)` | 同 | 1.3 |

字距全部為 0，只有副標是 .005em。內文與圖說加 `text-wrap:pretty`。

### 錯位標題的做法

每個字是一個 `.g`，外層管字體、大小、上下偏移、旋轉、左邊距；內層 `<i>` 只管進場動畫，兩者的 `transform` 才不會互相覆蓋。

```html
<h2 class="t" aria-label="綠美圖">
  <span class="l l1" aria-hidden="true">
    <span class="g a" style="--s:1;--y:0;--r:-2;--m:0;--i:0;--ln:0"><i>綠</i></span>
    <span class="g b" style="--s:1.3;--y:.1;--r:0;--m:-.01;--i:1;--ln:0"><i>美</i></span>
    <span class="g a" style="--s:.86;--y:-.06;--r:3;--m:.01;--i:2;--ln:0"><i>圖</i></span>
  </span>
</h2>
```

```css
.t{font-weight:400;line-height:.98;white-space:nowrap}
.t .l{display:block}
.g{display:inline-block;font-family:"Dela Gothic One","PingFang TC","Noto Sans TC",sans-serif;
  font-size:calc(1em*var(--s,1));margin-left:calc(var(--m,0)*1em);
  transform:translateY(calc(var(--y,0)*1em)) rotate(calc(var(--r,0)*1deg))}
.g.b{font-family:"WDXL Lubrifont TC","PingFang TC","Noto Sans TC",sans-serif}
.g i{display:inline-block;font-style:normal}
```

`--i` 在整個標題內連續編號，`--ln` 是行號，都從 0 起算。

**實際參數**（字體／大小 s／下移 y／旋轉 r／左距 m）：

| 標題 | 各字 |
|---|---|
| hero 第一行 | 台 a/1/0/-2/0 · 中 b/1.2/.05/0/-.02 |
| hero 第二行 | 蓋 b/1.14/.02/0/0 · 很 a/.8/-.1/4/.02 · 大 a/1.16/.03/-3/.01 |
| 一 | 綠 a/1/0/-2/0 · 美 b/1.3/.1/0/-.01 · 圖 a/.86/-.06/3/.01 |
| 二 | 國 b/1.12/.06/0/0 · 際 a/.74/-.06/3/.02 · 會 a/1/.03/-2/.01 · 展 b/1.2/.08/0/.01 |
| 三 | 東 a/1/.02/-3/0 · 豐 b/1.26/.1/0/-.01 · 快 a/.86/-.08/4/.02 · 速 b/1.2/.06/0/.01 |
| 四 | 巨 a/1/0/-3/0 · 蛋 b/1.22/.04/2/0 |
| 五 | 美 b/1.2/.05/0/0 · 樂 a/.9/-.03/-4/.02 · 地 a/1.04/.04/3/.02 |
| 頁尾 | 改 b/1.1/.04/0/0 · 天 a/.8/-.04/-3/.02 · 再 a/.92/.02/2/.01 · 來 b/1.1/.05/0/.01 · 看 a/.84/-.03/3/.02 |

**換新標題時的規則**

1. 窄高字放大到 1.1–1.3，補足它看起來比較瘦的份量；粗胖字 .74–1.16。
2. 窄高字原則上不旋轉（示範只有「蛋」轉 2 度）；粗胖字轉 2 到 4 度，相鄰的粗胖字方向相反。
3. 上下偏移在 -.1 到 .1 之間，縮小的字往上、放大的字往下。
4. 左距在 -.02 到 .02 之間，字要貼著，不可散開。
5. 每個標題至少各有一個 a 和 b，同一種最多連續兩個。

### 白字墨邊

```css
color:#fff; -webkit-text-stroke:.05em var(--ink); paint-order:stroke fill;
```

`paint-order` 讓描邊畫在填色後面，看得見的外框是 .025em。壓圖的 15,500 用 `.09em`。

## Layout

### 共用尺寸

| 名稱 | 值 | 1440px | 375px |
|---|---|---|---|
| `--pad` 左右邊距 | `clamp(20px, 3.6vw, 64px)` | 51.8px | 20px |
| `--step` 階梯高度 | `clamp(28px, 5.5vw, 96px)` | 79.2px | 28px |
| 欄 | 12 欄，欄距 24px | 每欄約 89.4px | 單欄 |
| 章上內距 | `calc(var(--step) + 5vw)` | 151.2px | 72px（step + 44） |
| 章下內距 | `calc(var(--step) + 7vw)` | 180px | 88px（step + 60） |

模型舞台用負邊距 `calc(var(--pad)*-1)` 出血到視窗邊緣。文字一律留在邊距內。

### 每章構圖不同

```text
hero   ┌ 導覽                          綠美圖貼紙 ┐
       │ 台中        會展貼紙                      │   標題兩行：第一行靠左、第二行靠右
       │ 道路貼紙         蓋 很 大                  │   萊姆路線從第一行上面、第二行下面穿過
       └ 引言      巨蛋貼紙        遊戲場貼紙      ┘
一     標題左上；文字與拉桿在 1–4 欄，模型在 5–12 欄並向右出血；下接滿版深色立面，再接俯視與近景
二     標題橫跨，模型滿版往上壓；一列文字（5:4:3）；兩張圖（5:7）；滿版 2,360 格
三     標題橫跨，壓在模型前面；里程拉桿滿欄寬；兩張圖一大一小、上緣錯開
四     兩個字分站左右，模型從中間往上頂 27vw；下方大圖 7、數字壓在圖的右緣、小圖 5
五     標題靠右，模型往上疊 13vw；三張近景（4:5:4）；三個統計數字加滿版點陣
```

### 舞台與圖的尺寸

| 元件 | 桌機 | 手機 |
|---|---|---|
| hero 區 | 高 `max(100svh, 720px)` | `max(100svh, 700px)` |
| 一 舞台 | 高 `min(62vw, 900px)`，上距 5vw | 92vw，上移 6vw |
| 一 立面 | 滿版，高 `clamp(230px, 33vw, 520px)`，底墨紫 | 66vw |
| 一 俯視 | 1–6 欄，高 31vw，上移 3vw 疊到立面 | 66vw，上移 4vw |
| 一 架空近景 | 7–12 欄，高 29vw，右上圓角 14vw，底粉紅 | 64vw |
| 二 舞台 | `min(52vw, 800px)`，上移 11vw | 74vw，上移 14vw |
| 二 樹之門仰視 | 高 34vw，上方兩角圓角 18vw，底粉紅 | 寬 78%，高 80vw |
| 二 俯視 | 高 27vw | 58vw |
| 二 攤位格 | 59×40 格，格高是格寬的 .62 | 40×59 格，正方格 |
| 三 舞台 | `min(54vw, 820px)`，上移 8vw | 96vw，上移 12vw |
| 三 隧道口 | 1–7 欄並向左出血，高 32vw，底白 | 滿版，62vw |
| 三 橋墩 | 8–12 欄，高 34vw，上移 4vw，底粉紅 | 左縮 18%、向右出血，78vw |
| 四 舞台 | `min(60vw, 900px)`，上移 27vw | 92vw，上移 20vw |
| 四 看台 | 高 46vw，向左出血，底墨紫，跨兩列 | 滿版，84vw |
| 四 編織近景 | 高 27vw，底淡紫 | 66vw |
| 五 舞台 | `min(58vw, 880px)`，上移 13vw | 94vw，上移 10vw |
| 五 三張近景 | 高 25、32、25vw；外側兩張粉紅底，圓角 12vw 分別在右下、左上；中間墨紫底 | 各 62vw，中間那張滿版 |
| 五 點陣 | 高 `min(44vw, 640px)` | 150vw |

**留白原則：** 1440px 時舞台高約是視窗高的 83% 到 99%【推算】，一個畫面只看一座模型。文字列永遠在模型之後，只有第一章並排。

### hero 的疊放

| z-index | 內容 |
|---|---|
| 1 | 第一行標題，左內距 .32em |
| 2 | 萊姆路線 SVG |
| 3 | 第二行標題，右對齊，上移 .03em |
| 4 | 五張建築貼紙 |
| 5 | 小貨車 SVG、引言 |
| 6 | 導覽 |

路線壓住第一行、鑽到第二行後面，靠的就是這個順序。少了它，線會變成普通背景裝飾。

貼紙位置（寬×高；位置）：

| 貼紙 | 桌機 | 手機 |
|---|---|---|
| 1 綠美圖 | 29×20vw；right 1vw, top 3% | 47×34vw；right -3vw, top 15% |
| 2 會展 | 27×15vw；left 47vw, top 27% | 41×28vw；right 0, top 36% |
| 3 道路 | 35×16vw；left -1vw, top 44% | 54×32vw；left -5vw, top 61% |
| 4 巨蛋 | 24×15vw；left 34vw, bottom 5vw | 41×29vw；left 0, bottom 18% |
| 5 遊戲場 | 25×16vw；right 0, bottom 5vw | 46×31vw；right -1vw, bottom 15% |

手機的第二行在「很」後面換行，`.g:nth-child(3)` 改用 `margin-left:1.02em` 把「大」推到右邊。

### 斷點

| 條件 | 改變 |
|---|---|
| CSS `max-width:760px` | 所有 12 欄格線改單欄堆疊；舞台改用 vw 高度；標題放大並允許兩字一行 |
| JS `innerWidth < 760` | 描邊由 1.7 降到 1.2、貼紙白邊由 7 降到 4、立面拍攝範圍加寬、標尺字由 34px 降到 22px |
| 元件寬 < 760 | 攤位改 40 欄；點陣改直式排列；推開半徑由 95 降到 52 |
| `prefers-reduced-motion` | 見 Motion |

`body` 用 `overflow-x:clip`，不用 `hidden`。

## Elevation & Depth

介面沒有陰影、模糊、光暈。深度只有三個來源：z-index 的穿插、模型的墨線與平面投影、貼紙的白邊。

### 渲染器架構

- 全頁只建立**一個**離螢幕的 WebGL2 canvas。每次畫完就 `drawImage` 到各處的 2D canvas。頁面上有 22 張 3D 畫面（5 個舞台、17 個靜態視角），各開一個 WebGL context 會超過瀏覽器上限。
- context 設定 `{antialias:true, alpha:true, premultipliedAlpha:true}`。畫布只放大不縮小，畫在左下角，複製時取 `y = canvas.height - h`。
- 像素比上限 2。
- 顏色直接輸出，不做 gamma 或色調映射，否則模型的粉紅會跟頁面的粉紅不同。
- 不開 `CULL_FACE`。法線背對鏡頭時在著色器裡翻面。

每個頂點 13 個浮點數：位置 3、法線 3、顏色 3、uv 2、花紋編號 1、平滑旗標 1。直線另外存成端點對。

### 每一幀的繪製順序

1. 清成透明，開深度測試，關混色。
2. **實體面**，三階平塗加花紋。
3. **外輪廓**：同一份幾何，平滑面（球、管）沿螢幕空間法線往外推一個線寬，只畫背對鏡頭的面。平面不走這條。
4. **投影**：把幾何沿光線壓到 `y = .06`，填單色。
5. **墨線**：平面的稜線用螢幕空間等寬四邊形畫，深度往前 .0016 避免閃爍。
6. **半透明面**（鋁網），最後開混色畫。

光線方向 `normalize(-.5, .85, .55)`，固定在世界座標。轉動模型其實是移動相機，所以陰影永遠落在地面的同一處。

### 著色器

```glsl
#version 300 es
// 頂點。mode 0 實體、1 外輪廓、2 投影
precision highp float;
in vec3 p,n,c; in vec2 uv; in vec2 k;      // k.x 花紋、k.y 平滑旗標
uniform mat4 M; uniform vec3 L; uniform vec2 R; uniform float mode,w;
out vec3 N,C; out vec2 U; flat out vec2 K; out vec3 G;
void main(){
  vec3 q=p; G=p;
  if(mode>1.5){ q=vec3(p.x-L.x/L.y*p.y, .06, p.z-L.z/L.y*p.y); G.x=q.x; G.z=q.z; }
  gl_Position=M*vec4(q,1.);
  if(mode>.5&&mode<1.5){
    vec2 d=(M*vec4(n,0.)).xy*R;
    gl_Position.xy+=d/max(length(d),1e-5)*w*2./R*gl_Position.w;
  }
  N=n; C=c; U=uv; K=k;
}
```

```glsl
#version 300 es
// 片段
precision highp float;
in vec3 N,C; in vec2 U; flat in vec2 K; in vec3 G;
uniform vec4 clip; uniform float boxy; uniform vec3 L,E,ink,sc; uniform float mode;
out vec4 o;
float g(float x,float T){            // 抗鋸齒條紋，太密時退成平均色，避免摩爾紋
  float w=fwidth(x), f=abs(fract(x)-.5), a=smoothstep(.5-T-w,.5-T+w,f);
  return mix(a,2.*T,clamp(w*1.8-.35,0.,1.));
}
void main(){
  vec3 n=normalize(N);
  if(mode>1.5){                      // 投影：超出底座的部分丟掉
    vec2 e=abs(G.xz-clip.xy)/clip.zw;
    if(G.y<.4||(boxy>.5?max(e.x,e.y):length(e))>1.)discard;
    o=vec4(sc,1.); return;
  }
  if(mode>.5){ if(K.y<.5||dot(n,E)>.12)discard; o=vec4(ink,1.); return; }
  if(dot(n,E)<0.)n=-n;
  float d=dot(n,L); vec3 c=C; float a=1.; int k=int(K.x+.5);
  // 在這裡依 k 套用下表的花紋
  vec3 s=d>.46?c:d>.1?c*vec3(.875,.82,.975):c*vec3(.68,.58,.87);
  o=vec4(s,a);
}
```

`E` 是由目標指向相機的單位向量。`sc` 預設 (.7, .62, .86)，深底立面改 (.2, .12, .36)。

| 編號 | 花紋 | 片段程式 |
|---|---|---|
| 1 | 菱形鋁網，半透明 | `float m=max(g(U.x+U.y,.13),g(U.x-U.y,.13)); a=.34+.62*m;` |
| 2 | 窗格 | `float m=max(g(U.x,.07),g(U.y,.17)); c=mix(vec3(.27,.17,.47),c,m);` |
| 3 | 直條牆板 | `c=mix(c,c*vec3(.66,.56,.86),g(U.x,.17));` |
| 4 | 座位點 | `vec2 f=fract(U)-.5; float r=length(f*vec2(1.,1.1)),w=fwidth(U.x)+fwidth(U.y); float m=1.-smoothstep(.34-w*.5,.34+w*.5,r); c=mix(c,vec3(1.),mix(m,.36,clamp(w-.5,0.,1.)));` |
| 5 | 粉紅斜線，代表還沒完成 | `c=mix(c,vec3(1.,.361,.612),g(U.x+U.y,.22));` |
| 6 | 等高線 | `c=mix(c,vec3(.106,.039,.235),.6*g(U.y,.035));` |
| 7 | 地面圓點 | `vec2 f=abs(fract(U)-.5); float w=fwidth(U.x)+fwidth(U.y); c=mix(c,c*vec3(.8,.72,.93),1.-smoothstep(.1,.1+w,length(f)));` |

墨線的頂點著色器：

```glsl
in vec3 a,b; in vec2 k;              // k.x 是 ±1 的側邊，k.y 是 0 或 1 的端點
uniform mat4 M; uniform vec2 R; uniform float w;
void main(){
  vec4 A=M*vec4(a,1.),B=M*vec4(b,1.); vec2 s=R*.5,d=B.xy/B.w*s-A.xy/A.w*s;
  d=d/max(length(d),1e-4);
  vec4 P=k.y>.5?B:A; vec2 f=vec2(-d.y,d.x)*k.x*w*.5+d*(k.y*2.-1.)*w*.4;
  P.xy+=f/s*P.w; P.z-=.0016*P.w; gl_Position=P;
}
```

每條線六個頂點，`k` 依序是 (-1,0) (1,0) (1,1) (-1,0) (1,1) (-1,1)。

**線寬**（CSS px，乘像素比）：主舞台 1.7，手機 1.2；靜態圖 1.6，近景 1.8 到 2，全景密集者 1.4；hero 貼紙 1.1。

### 相機

參數 `{yaw, pitch, size, fitW, at, ortho}`。`size` 是目標點處可見的垂直範圍（世界單位），`fitW` 是至少要容納的水平範圍。

```js
size = Math.max(size, fitW * h / w);          // 窄畫面自動退後，模型不會被切掉
f = ortho ? .02 : .44;                        // 視角弧度，約 25.2°
D = size / 2 / Math.tan(f / 2);
E = [sin(yaw)*cos(pitch), sin(pitch), cos(yaw)*cos(pitch)];
eye = at + E * D;
X = [cos(yaw), 0, -sin(yaw)];  Y = cross(E, X);
r = Math.max(size * 2.6, 320);  near = Math.max(D - r, D * .08);  far = D + r;
```

### 貼紙白邊

1. 把模型畫到暫存畫布。
2. 複製一份，用 `source-in` 填滿白色，得到剪影。
3. 半徑 `r = 7 × 像素比`（手機 4），把剪影沿 24 個方向各蓋一次，再用 `.55r` 蓋一圈補中間的洞。
4. 最後蓋上原圖。

只有 hero 五張，以及第一、二章的俯視圖有白邊。主舞台不加，因為它直接站在色場上。

### 沒有 WebGL 時

網址加 `?nogl` 可強制測試。同一份幾何改用軟體深度緩衝逐格計算，最寬 900 格再放大。保留三階平塗與墨線，沒有花紋、投影和外輪廓，半透明面改成斜線網點。

## Shapes

### 介面形狀

- 圖與色塊以直角為主，只在一到兩個角用很大的圓角（12 到 18vw），像剪刀剪出來的弧。
- 拉桿是全頁唯一的膠囊形，因為它是要握住的東西。
- 沒有圓角卡片、外框容器、分隔線、圖示。

### 階梯邊

每章往上蓋住前一章一個 `--step`，再用 `clip-path` 剪出三到四段高低差。缺口露出的是前一章的底色，所以前一章的下內距必須多留一個 `--step`。

```css
.ch{--step:clamp(28px,5.5vw,96px);margin-top:calc(var(--step)*-1);
  padding-top:calc(var(--step) + 5vw);padding-bottom:calc(var(--step) + 7vw);
  clip-path:polygon(var(--e))}
```

上緣各段，寫成「起點% 到 終點%：深度（× step）」，底邊一律是直線：

| 章 | 各段 |
|---|---|
| 一 | 0–24：.7 · 24–57：0 · 57–83：1 · 83–100：.35 |
| 二 | 0–18：0 · 18–46：.8 · 46–76：.25 · 76–100：1 |
| 三 | 0–31：1 · 31–52：.3 · 52–88：.75 · 88–100：0 |
| 四 | 0–14：.4 · 14–39：1 · 39–68：0 · 68–100：.6 |
| 五 | 0–27：.2 · 27–61：.9 · 61–79：.4 · 79–100：0 |
| 頁尾 | 0–36：0 · 36–64：.8 · 64–100：.3 |

例如第一章：

```css
--e:0 calc(var(--step)*.7),24% calc(var(--step)*.7),24% 0,57% 0,57% var(--step),83% var(--step),
    83% calc(var(--step)*.35),100% calc(var(--step)*.35),100% 100%,0 100%;
```

各段寬度不可相等，相鄰兩段至少差 .35 個 step，不要用斜線或波浪。

### hero 路線

`viewBox="0 0 1440 900"`，`preserveAspectRatio="xMidYMid slice"`，線寬 30，圓頭圓角：

```text
M-60 250C120 120 300 90 420 220S470 520 640 500 760 250 930 262 1010 470 900 560
560 640 470 560 250 470 190 610 330 850 560 800 880 640 1040 700 1290 830 1500 640
```

一條線至少繞出一個大圈，並穿過兩行標題之間。做新主題時自己畫一條，不要沿用這條路徑。

### 造形規則（做新主題時照這個來）

1. **先給底座。** 橢圓或長方形厚板，側面墨紫，頂面淡紫或白。模型站在底座上，投影也剪在底座內。
2. **只用基本形。** 方塊、圓盤、厚板、管、折線管、球。所有曲線都由短線段組成。
3. **一座只誇張一個特徵。** 錯落、分枝、貫穿、編織、繞圈，選一個。
4. **白是主體，粉紅與萊姆是重點。** 粉紅給最想讓人看的構件，萊姆給植物與活動面。同一座模型裡，粉紅大構件不超過兩組。
5. **一定要有尺度。** 樹和人是固定零件，每座都要出現。
6. **還沒完成的畫成斜線地面。** 不要用半透明或灰色。
7. **會被掀開的，裡面要先做好。**
8. **固定亂數種子。** `s = s*16807 % 2147483647`，會展用 7，道路用 11。

共用零件：

| 零件 | 作法（縮放 s） |
|---|---|
| 樹 | 墨紫樹幹，高 4s、半徑 .45s 到 .3s、5 邊；萊姆橢球，中心高 6s、半徑 2.9×3.3×2.9 s、12×8 格 |
| 人 | 下寬上窄的管，高 1.7s、半徑 .55s 到 .32s、6 邊，粉紅、白或萊姆；墨紫圓頭，中心高 2.35s、半徑 .5s |

### 五座模型的作法（示範）

座標是 (x, y 向上, z 朝向觀者)。

**一、錯開的白盒子。鋁網往上捲。** 1 單位 = 1 公尺。底座是中心 (0,-3)、半徑 92×56 的橢圓。八個量體，欄位是中心 x、z、寬、深、底高、頂高：

```text
-54,-12,32,30, 5,27 | -25,-24,32,28,6.5,41 |  5,-19,29,32, 5,48 | 34,-25,30,27,6.5,35
-37, 17,31,27,4.5,19 |  -6, 15,33,28,5.5,31 | 25, 11,29,30, 5,23 | 53,  3,25,28, 4,12
```

- 每個量體下方是細柱陣列，間距約 9、半徑 .34、內縮 2.2。編號 i 照上面的順序從 0 起算，八個裡有五個（`i % 3 ≠ 1`）下方另有 42% 大小的深色核心。
- 內盒四邊各縮 1.2，花紋 2（窗格，su 3.6、sv 4.4）。奇數編號的屋頂是萊姆色，種五棵樹。
- 鋁網是比內盒大一圈的半透明盒，花紋 1（su、sv 2.5）。捲起比例 p：底部升到 `底 + (頂 − 底) × p`，頂端比量體高 .6；p ≥ .985 時不畫。
- 三塊萊姆草地、11 棵樹、12 個人。

**二、樹形大門。西館長出來。** 底座長方形 262×124。

- 樹柱六棵，位置 x ±17、z 30、4、-22。主幹高 11、半徑 2 到 1.5；在高 10.6 分五枝，每枝伸到半徑 5.4、高 21；每枝再分兩枝到半徑 11.2、高 33，左右各偏 .42 弧度，另有一枝往內到半徑 4。全部粉紅，接點補一顆球。
- 頂棚在高 33，64×82，由 9 根縱向白梁、11 根橫向淡紫梁交錯，留空見天，四周粉紅邊框高 3.4。
- 展館高 19、深 72，牆面花紋 3，正面一條窗帶。屋頂四個波，`y = h + (2.2 + 4.6·|sin(4πt)|)·g`，分 48 段，每一波的谷線畫一條墨線。
- 東館 x 34 到 122，粉紅屋頂。西館 x -122 到 -34，淡紫屋頂，高度乘上 g；g ≤ .02 時只畫斜線地面。
- 46 個人、兩側各 8 棵行道樹。

**三、地形剖面。開車。** 長 340，x = 170 是起點、-170 是終點，`x = 170 − 340 × 公里/9.6`。

```js
roadZ = x => 15*sin(x*.021) + 4*sin(x*.05 + 1);   // 橋面高固定 17
// ss(a,b,x)：把 x 在 a 到 b 之間映成 0–1 後做 t²(3−2t)
d = |z − roadZ(x)|;  n = sin(x*.06 + z*.09)*3 + sin(x*.13 − z*.07)*2.2;
back = ss(12,52, roadZ(x)−z) * (30 + 12*sin(x*.045 + 2));
front = ss(26,52, z−roadZ(x)) * 8;
h = 5 + n*.7 + back + front;
river = (x−88)*.95 + z*.55;  h -= (17 + back) * exp(−river²/260);        // 河谷
near = ss(20,7,d);  h = h*(1−near) + min(h,6)*near;                        // 橋下淨空
rg = ss(−99,−83,x) * ss(−39,−55,x);                                         // 隧道山脊
h = max(−6, h + rg*(30 − h*.25)*(1 − .35*ss(10,60,d)));
```

- 地形 92×30 格，花紋 6，高度每 5 單位一條線；平均高度超過 27 改淡紫，其餘萊姆。
- 四周側面往下切到 -7，白底加等高線，像切開的蛋糕。河面是高 .4 的深紫平面。
- 橋面 160 段、半寬 4.6。已通車是粉紅底、白色虛線；未通車是花紋 5。橋墩每 7 段一根，隧道附近不畫。
- 隧道 x 從 -92 到 -46，兩端是拱半徑 6.6 的白色洞口，內部填墨紫。
- 120 個候選樹點（避開道路 11 單位內）、26 個候選房屋點，約一半粉紅屋頂。
- 車是墨紫貨箱加萊姆車頭，上方有一顆粉紅指路球，高度取 `max(地形, 17) + 15`，進隧道時仍看得見位置。

**四、編織外殼。編。** 半徑 66×53，底座 96×80。殼的曲面，u 是高度 0 到 1、t 是角度：

```js
f = u*1.32;  r = cos(f)^.62 * k;  c = cos(t);  s = sin(t);
P = [ c*|c|^-.12*66*r,  3.5 + 33*sin(f)^.88*k,  s*|s|^-.12*53*r ];
```

編織是這一座的核心：

1. 兩個方向各 34 條，共 68 條。正向白色、反向萊姆色。
2. 每條 26 段，從底部往上，角度 `t = t0 ± 1.15u`。
3. 往外推 `.95 ± .8·cos(2u·1.15/(2π)·34·π)`，兩方向取相反正負號，交會處就自然一上一下。
4. 半寬 `1.75·(1 − .62u)`，越往上越細。兩側與端頭都畫墨線。
5. 進度 p：第 k 條的長度是 `clamp(p·1.25 − ((7k) % 34)/34·.25, 0, 1)`，所以前緣參差不齊，不是一刀切平。
6. 裡面墊一層 .955 倍的墨紫暗殼，只蓋到編好的高度。
7. p > .9 時長出白色屋頂蓋。

看台兩層，72 等分，每 9 份是一條白色走道。下層半徑比 .36 到 .56、高 4 到 10、粉紅；上層 .6 到 .86、高 13 到 24、深紫；都用花紋 4。中央是萊姆球場、10 個球員，外圍 22 棵樹、20 個人。

**五、遊戲場。盪。** 底座 43×29，白色，上面有粉紅、淡紫、兩塊萊姆色地墊。

- 溜滑梯塔高 7，四角錐頂；螺旋滑道 40 段，半徑 4.4，繞 1.2 圈。
- 無障礙坡道折三次，爬升 .1 → 2.4 → 4.6 → 6.6，每段兩側有扶手與 7 根立柱。
- 鞦韆架高 9，一座坐板、一座鳥巢，繩長 7，擺角各乘 1 與 -.8。蹺蹺板傾角是擺角的 .45 倍。
- 半球攀爬網半徑 5.6：6 條經線墨紫、3 條緯線粉紅。
- 公廁 14×8，前高 6、後高 9，粉紅斜屋頂上四扇白色天窗，牆上一顆粉紅太陽。

### 機位表

主舞台，欄位是 yaw/pitch（弧度）、size、fitW、at：

| 舞台 | 機位 |
|---|---|
| 一 | .5/.33, 100, 206, (0,17,0) |
| 二 | -.36/.3, 112, 306, (0,10,0) |
| 三 | .22/.5, 132, 206, 跟車：(clamp(x,±104), 11, roadZ(x)·.5) |
| 四 | .35/.4, 120, 236, (0,12,0) |
| 五 | -.45/.52, 58, 112, (0,3.5,0) |

靜態視角：

| 圖 | 狀態 | 機位 |
|---|---|---|
| hero 一 | 罩網 | .55/.36, 104, 210, (0,18,0) |
| hero 二 | 西館完成 | -.5/.42, 110, 330, (0,8,0) |
| hero 三 | 3.4 公里 | .2/.5, 120, 440, (0,8,0) |
| hero 四 | 編滿 | .4/.42, 110, 225, (0,12,0) |
| hero 五 | 預設 | -.5/.62, 52, 106, (0,3,0) |
| 立面，正交 | 罩網 | 0/.03, 73, 172（手機 236）, (2,27,0)（手機 x 14） |
| 俯視 | 網全捲起 | .32/1.45, 140, 225, (0,0,0) |
| 架空近景 | 罩網 | -.62/.055, 34, 無, (-16,10,24) |
| 樹之門仰視 | 預設 | .42/-.12, 46, 無, (0,21,12) |
| 會展俯視 | 西館完成 | 0/1.32, 140, 310, (0,0,4) |
| 隧道口 | 0 公里 | 1.12/.2, 58, 無, (-40,24,roadZ(-42)) |
| 橋墩 | 9.6 公里 | -.5/.16, 46, 無, (90,13,roadZ(90)) |
| 看台 | 編到 34% | .5/.72, 98, 無, (0,10,0) |
| 編織近景 | 編滿 | -.6/.24, 40, 無, (-30,20,34) |
| 公廁 | 預設 | -.5/.42, 19, 23, (22,4,-12) |
| 坡道 | 預設 | -.42/.4, 24, 37, (-12,6,1) |
| 遊戲場俯視 | 預設 | 0/1.45, 64, 92, (0,0,0) |

每座至少要有主視角、俯視或立面、貼近細節三種。近景要貼到構件被畫面切斷，不能只是縮小的全景。

立面另畫 12 與 48 公尺兩條萊姆虛線（線寬 3，線段 10、間隔 8），用 `destination-over` 畫在建築後面，標籤靠右。

## Motion & Micro-interaction

### Token

| Token | 什麼在動 | 做法 |
|---|---|---|
| `title-rise` | 標題每個字 | 由下 105%、`skewY(6deg)` 歸位，同時由上往下揭開 |
| `title-char-stagger` | 同上 | 每字延遲 `i × 70ms` |
| `title-line-stagger` | 同上 | 每行再加 `ln × 300ms` |
| `sticker-pop` | hero 貼紙 | scale 0 到 1，會衝過頭再回來，延遲 `d × 120ms`，d 從 1 到 5 |
| `sticker-hover` | hero 貼紙，滑過或聚焦 | 轉 -4 度、放大 1.07 |
| `knob-press` | 拉桿把手 | 放大 1.14、轉 -5 度 |
| `route-draw` | 路線與貨車 | 4.6 秒畫一次，不循環 |
| `turntable-inertia` | 放手後的模型 | 每幀乘 .94，token 是走完 63% 的時間【推算】 |

```css
@keyframes rise{
  from{transform:translateY(105%) skewY(6deg);clip-path:inset(-10% -20% 100% -20%)}
  to{transform:none;clip-path:inset(-20% -20% -20% -20%)}}
.js .t.wait i{opacity:0}
.js .t.go i{animation:rise 1s cubic-bezier(.16,1,.3,1) both;
  animation-delay:calc(var(--i)*.07s + var(--ln)*.3s)}
```

結束狀態的 `clip-path` 要往外放 20%，否則轉了角度的字會被切邊。

### 進場順序

1. 等字體就緒，最多等 1.5 秒。
2. hero 標題五個字在 1.58 秒內全部到位；貼紙在 1.05 秒內全部彈出；路線同時開始畫【推算】。
3. 之後的標題露出 25% 時觸發，只播一次。
4. 靜態圖在距離視窗 60% 時開始排隊，一次畫一張，間隔 30ms，避免捲動卡住。

路線：從全長的 2% 畫到 84.5%，緩動是二次方緩入緩出。貨車在線頭，上移 14，依前 8 單位的方向旋轉；角度超過 90 度時水平翻面，不會倒著開。

### 手勢總表

| 手勢 | 觸發 | 結果 | 觸控 | 鍵盤 |
|---|---|---|---|---|
| 轉模型 | 舞台上橫拖 | 每像素 .0062 弧度，模型跟著手指走，放手有慣性 | 橫滑；直滑仍是捲頁 | 左右鍵 ±.16 弧度 |
| 改仰角 | 滑鼠直拖 | 每像素 .004 弧度，範圍 -.28 到 .6 | 不提供，留給捲頁 | 上下鍵 ±.08 |
| 捲動轉一點 | 捲頁 | `yaw += q × .55`，q 是舞台中心離視窗中心幾個視窗高，限制 ±1 | 同 | 無 |
| 捲鋁網 | 拉桿 0–100 | 網往上收；讀數「罩著」「捲到一半」「全捲起」，界線是 3 與 97 | 同 | 原生 range |
| 拉時間 | 拉桿 2026–2031，每步 .05 | 西館高度 `ss(2026.4, 2031, v)`；讀數只顯示整年 | 同 | 原生 range |
| 開車 | 拉桿 0–9.6，每步 .01，初始 1.6 | 車移動、鏡頭跟車、左側文字換路段說明 | 同 | 原生 range |
| 編織 | 拉桿 0–100，初始 100 | 草條縮短或變長，露出看台 | 同 | 原生 range |
| 鋪攤位 | 在格子上塗 | 筆刷半徑 2.3 格（手機 2.6），兩點間補滿；人數 = `round(n/2360 × 12600)` | 橫向塗 | 方向鍵 ±40，End 全滿，Home 清空 |
| 推鞦韆 | 橫拖第五章模型 | 每像素加 .0011 角速度，上限 ±.09 | 同 | 左右鍵 ±.04 |
| 撥點 | 指標掃過點陣 | 半徑 95（手機 52）內的點被推開再彈回；游標改成墨紫圓圈 | 手指滑過 | 無，屬裝飾 |

開車的文字界線：小於 .15「從東勢出發」；到 5.35「東勢往石岡，已通車」；到 5.5「到石岡了，通車到這裡」；隧道內「在隧道裡，尚未通車」；其餘「前面還沒通車，目標 2029 年」；超過 9.5「全線終點，目標 2029 年」。

舞台與可塗、可撥的區域都設 `touch-action:pan-y`，舞台與攤位用 `setPointerCapture`。

### 物理參數（以 60fps 為準）

```js
// 轉盤慣性：|vel| ≤ .0004 停止
user += vel;  vel *= .94;
// 鞦韆：初始角 .35，週期約 1.45 秒，約 11 秒停下【推算】
sv = (sv - Math.sin(ang) * .0052) * .988;  ang = clamp(ang + sv, -1.15, 1.15);
// 點：f 是推力，總速度 ≤ .6 停止
f = (1 - d / rad) * 3.4;  v += 方向 * f;
v = (v + (home - pos) * .035) * .84;  pos += v;
```

沒有東西在動時不重畫，不要開常駐的動畫迴圈。

### 攤位格

- 2,360 = 59×40。未鋪是 `booth-empty`，已鋪是粉紅加上緣 36% 的白色，像攤位的遮陽棚。底是墨紫，格縫 `max(1, 格寬 × 9%)`。
- 開場先用粗胖體把「台中」畫到小畫布，取透明度大於 120 的格子當已鋪。使用者一看就懂這是能畫的。
- 全滿後再按一次會清空重來。

### 點陣

三個圖形的點數是硬性條件：樹 253 顆墨紫、小屋 108 顆粉紅、滑梯 707 顆白色。

1. 每個圖形是 0 到 1 座標的 `Path2D`，用 `evenodd` 判斷點在不在裡面。
2. 以交錯排列（列距 = 間距 × .866）取樣，二分搜尋間距 26 次，找到點數夠多的最大間距。
3. 在附近微調間距與起點，最多 900 次，直到剛好等於目標數。
4. 點半徑是間距的 .43 倍。粉紅與白點加 2px 墨線（手機 1.3px）。

桌機三個圖形左、中、右排開；手機是樹與小屋在上、滑梯在下。

### 減少動態

`prefers-reduced-motion: reduce` 時：標題與貼紙直接出現，路線直接畫到 84.5%，沒有慣性、鞦韆擺動、捲動帶動的旋轉，點不會被推開。拖曳、拉桿、塗格照常可用。

### 沒有 JavaScript

隱藏狀態全部掛在 `.js` 之下，由 `<head>` 內的一行程式加上。沒有 JS 時標題、文字、完整路線都看得到，貨車隱藏，模型區是空的【截圖】。

## Voice & Content Strategy

語氣像帶朋友看模型的人：短句、口語、講看得到的東西，直接叫你動手。

| 位置 | 寫法 | 例子 |
|---|---|---|
| 主標 | 4 到 6 字，一句話不是名稱 | 「台中蓋很大」 |
| 副標 | 兩行、每行 5 到 10 字，一個具體畫面 | 「八個白盒子，／踮著腳站。」 |
| 副標，帶動作 | 前句給事實，後句叫你動手 | 「東館有 2,360 格攤位。／用畫的，把它擺滿。」 |
| 短文 | 40 到 70 字，誰做的、長怎樣、什麼時候 | 「外牆的格柵取自藺草編織，一條壓一條往上收，目標 2030 年完工。」 |
| 拉桿標籤 | 動詞開頭的一句話 | 「把鋁網往上捲」「自己編一次」 |
| 圖說 | 說出這個角度在看什麼 | 「走到樓下，細柱子把整棟房子抬離地面。」 |
| 頁尾 | 一句道別 | 「改天再來看」 |

- 數字用半形，千分位加逗號，數字與中文之間留空格。
- 還沒完成的直接說「還沒通車」「要等到 2031 年」。
- 不寫「打造」「賦能」「全新體驗」，不用驚嘆號，標題上方不放英文小標。
- 頁尾要寫明模型是示意，不是測量圖，並列出哪些部分是推測的。

## Components

### 選互動的方法

先問「這個東西怎麼來的、怎麼用」，再把答案變成一個手勢。每章一種，不重複：

| 主題的特徵 | 手勢 | 示範 |
|---|---|---|
| 外皮 | 往上捲 | 鋁網 |
| 時間 | 往後拉 | 西館 2026 到 2031 |
| 容量 | 用畫的鋪滿 | 2,360 格 |
| 路線 | 開過去 | 9.6 公里 |
| 工法 | 編到一半停下來 | 藺草外殼 |
| 遊戲 | 甩一下 | 鞦韆 |
| 數量 | 撥開來看 | 1,068 顆點 |

不放固定的是非二選一決策按鈕。

### 模型舞台 `.stage`

```html
<div class="stage" data-stage="museum" tabindex="0" role="slider"
     aria-label="旋轉綠美圖模型" aria-valuemin="0" aria-valuemax="360"><canvas></canvas></div>
```

| 狀態 | 樣式 |
|---|---|
| 預設 | `cursor:grab` |
| 拖曳中 | `cursor:grabbing` |
| 焦點 | 4px 墨紫外框，外距 4px，圓角 12px；深底章節改萊姆色 |

`aria-valuenow` 每次重畫時更新成 0 到 360 的角度。

### 拉桿 `.pull`

`<label>` 包住一行文字（左標籤、右 `output`）和原生 `<input type="range">`。

| 部位 | 規格 |
|---|---|
| 整體 | 高 56px，寬 100%，`touch-action:pan-y` |
| 軌道 | 高 18px，圓角 9px，3px 邊框 `--fg`，底色 `--trk` |
| 已走過的部分 | `--fill` 純色，寬度由 `--v`（0–100）決定，把手遮住接縫 |
| 把手 | 68×46px，圓角 23px，3px 墨紫邊，底色 `--knob`，上移 17px |
| 按下 | 放大 1.14、轉 -5 度，250ms |
| Firefox | 軌道 12px、把手 62×40px，沒有按下動畫 |

`linear-gradient(var(--fill),var(--fill))` 在這裡只是單色填滿的寫法，不是漸層。

每支拉桿都設 `aria-valuetext`，內容與畫面讀數相同。里程拉桿下方的站名左右各縮 34px，對齊把手中心；5.5 公里放在 `left:57.3%`。

### 其他元件

| 元件 | 規格 |
|---|---|
| hero 貼紙 | `<a>` 連到該章，`aria-label="看綠美圖"`，內含一張 canvas |
| 頂部導覽 | 純文字，間距 4px × 26px，上下內距 9px；滑過出現 4px 底線、偏移 6px。不固定在頂端 |
| 計數 | 數字在上、單位在下；第二個上移 .9vw，不對齊 |
| 三個統計 | `<dl>` 三等分，數字在上；第二個下移 2.6vw，第三個上移 .8vw |
| 壓圖數字 | 白字墨邊，左移 11vw 壓住大圖右緣，`aria-hidden`，圖說再寫一次同樣的數字 |
| 靜態圖 | `<canvas role="img">` 加完整 `aria-label`，下方 12px 接圖說 |
| 頁尾 | 標題滿欄，導覽 1–6 欄，說明 7–12 欄 |

空、載入、錯誤狀態：攤位清空時顯示「0 個攤位、0 人進場」；模型未畫出前露出章節底色，不放轉圈圖示；沒有 WebGL 走軟體繪圖。

### 已知缺陷與修正

照抄 HTML 會連這些一起抄走。修正都是【推演】，做完要實際檢查。

| 缺陷 | 依據 | 修正 |
|---|---|---|
| 桌機頁尾「再」字空白，畫面讀成「改天　來看」 | 【截圖】`r3n-0.png`。DOM 有這個字，較早的手機截圖正常，原因未查明 | 先確認字體子集含「再」，再等動畫結束後重拍；兩者都正常才算排除 |
| 手機上貨車開到畫面右緣，車頭被切掉 | 【截圖】`r3m-top-0.png`。SVG 用 `slice` 裁切，停點仍是 84.5% | 手機另畫一條直式路線與停點，或把停點改在裁切後仍可見的位置 |
| 拖曳轉得比手快，停住不放仍繼續滑 | 按住時慣性也在累加 | 按住時不跑慣性；放手前 80ms 內沒有移動就把 `vel` 歸零 |
| 手機捲過攤位格會留下一塊，滿格時會整片清空 | `pointerdown` 就立刻塗或清空 | 觸控時等橫移超過 6px 才開始塗；清空改成放手且沒有移動時才執行 |
| 螢幕更新率 120Hz 時，慣性、鞦韆、點陣快一倍 | 每幀固定係數 | 用時間差換算：`vel *= .94 ** (dt / 16.67)`，其餘同理，或固定步長 |
| WebGL context 遺失後模型不再更新 | 沒有監聽 `webglcontextlost` | 監聽後改走軟體繪圖，或重建資源 |
| 縮放視窗跨過斷點，已畫的攤位重設，立面取景也不更新 | 欄數改變就重新鋪字；取景只在載入時算 | 跨斷點時依序號搬移已鋪的格子；取景改成函式，每次重算 |
| 寬度剛好 760px 時，CSS 用手機版、JS 用桌機版 | `max-width:760px` 對 `innerWidth < 760` | JS 改用 `matchMedia('(max-width:760px)')` |
| 沒有 JS 時模型區空白 | 只有空的 canvas | 每張放一張預先輸出的圖當 `<noscript>` 內容 |
| 舞台沒有看得見的操作提示 | 只有 hero 引言提到可以轉 | 第一個舞台進場時自動輕轉約 10 度再回正，只做一次；減少動態時不做 |

## Do's and Don'ts

**要**

- 整章一個純色，從左到右鋪滿。
- 標題大到會跟模型相碰，讓模型壓住字，或讓字壓住模型。
- 每章換構圖、換手勢、換特徵。
- 同一份幾何拍出三種以上角度，使用者才相信它是真的。
- 讓文案裡的數量能在畫面上數得出來。

**不要**

| 做錯的樣子 | 為什麼會變廉價 |
|---|---|
| 重用任何插畫資產，包括本檔五座模型、路線與點陣圖形 | 同一個東西出現第二次就是素材庫。每個主題重畫 |
| 固定的是非二選一決策按鈕 | 跟內容無關，風格的主動性就沒了 |
| 深底、發光、紫藍漸層 | 正好是這個風格要反對的科技感樣板 |
| 標題每個字同大小、同字體、排整齊 | 剩下一般粗體字，簽名消失 |
| 隨機亂歪，角度超過 4 度或字距散開 | 錯位要像手排，不是打翻 |
| 模型用柔和漸層光、環境光遮蔽或金屬材質 | 跟平塗的紙感衝突，變成 3D 素材 |
| 陰影用灰色或黑色 | 顏色會髒，必須偏紫 |
| 模型沒有墨線，或線寬隨遠近變粗變細 | 白色量體會溶進亮底 |
| 模型沒有底座、樹、人 | 看不出大小，像積木 |
| 階梯邊等寬、改成波浪或斜切 | 變成常見的分段裝飾 |
| 白字直接放在粉紅或萊姆上 | 對比只有 2.9 與 1.3 |
| 加第四個彩色，例如藍水、橘屋頂 | 三色一破，整頁就散 |
| 把圖放進圓角卡片加陰影 | 失去剪紙感 |
| 鎖住直向捲動 | 手機上會卡在模型裡出不去 |
| 近景只是把全景縮小再放一次 | 看不到新東西，等於重複 |

### 驗收清單

在 1440×900 與 375×812 各跑一次，另測 768×1024。數量以示範主題為準，換主題時代入新數字。這份清單是目標，**本文件撰寫時沒有重新執行**。

**結構與版面**

- [ ] 章節數等於主題數（示範是 5），另有 hero 與頁尾；`main > section` 共 6 個。
- [ ] `document.documentElement.scrollWidth` 等於視窗寬。
- [ ] 相鄰兩章底色不同，整頁深底章節只有 1 個，不含頁尾。
- [ ] 每章上緣有 3 到 4 段階梯，缺口露出前一章的底色，沒有露出頁面墨紫底。
- [ ] hero 截圖中，路線蓋住第一行標題，並從第二行標題後面通過。
- [ ] 五章的「標題、模型、文字」排法沒有兩章相同。

**標題**

- [ ] 每個標題同時用到兩種字體，旋轉角度都在 ±4 度內。
- [ ] 動畫結束後逐一核對所有標題的字，沒有缺字、切邊或後備字體。
- [ ] 375px 寬時標題完整留在畫面內。

**色彩**

- [ ] 所有內文、圖說、拉桿文字對比 ≥ 4.5:1。
- [ ] 白字在亮底上時，全部有墨紫描邊。
- [ ] 截圖取色，模型受光面的粉紅與頁面粉紅都是 #FF5C9C。

**模型**

- [ ] 每座有 3 種以上角度（含主舞台），主體沒有被意外切掉。
- [ ] 同一平面只有一個顏色，看不到漸變；全部構件有墨線。
- [ ] 投影沒有超出底座。
- [ ] 全頁只建立 1 個 WebGL context。

**互動**

- [ ] 每個舞台橫拖 300px 與按一次左右鍵，`aria-valuenow` 都會改變。
- [ ] 套用修正後，橫拖 100px 轉 .62 弧度（約 36 度）；按住不動時完全靜止。
- [ ] 放手後 2 秒內停下。
- [ ] 拉桿推到兩端：鋁網「罩著」與「全捲起」；時間 2026 與 2031；里程 0.0 與 9.6；編織 0% 與 100%。
- [ ] 里程 5.4、5.51、7.0 時，文字分別說到石岡、還沒通車、在隧道裡。
- [ ] 攤位按 End 是 2,360 與 12,600，再按右鍵不增加；按 Home 是 0 與 0。
- [ ] 點陣總數 1,068，三個圖形是 253、108、707，改變視窗寬度後仍相同。
- [ ] 手機從模型上往上滑會捲頁，橫滑會轉模型。
- [ ] 觸控目標高度 ≥ 44px。
- [ ] 只用鍵盤可以完成每一章的主互動，焦點框看得見。

**降級與效能**

- [ ] 減少動態：所有標題立即可見，沒有自動或慣性動作，拖曳與拉桿仍可用。
- [ ] `?nogl`：五座模型仍畫得出來，主控台沒有錯誤。
- [ ] 關閉 JavaScript：標題、內文、導覽全部可讀。
- [ ] 斷網開啟，沒有任何外部請求。
- [ ] 靜止 15 秒後，不再有動畫影格請求。

**文案與資產**

- [ ] 頁面文字沒有 `undefined`、`NaN` 或佔位文字。
- [ ] 模型、路線、點陣圖形都是為這個主題重新畫的。
- [ ] 沒有固定的是非二選一按鈕。
- [ ] 頁尾寫明哪些部分是示意。

原專案的 `../batch5/crency/work/test.mjs` 已涵蓋其中多項，用法是 `node test.mjs slide`、`floor`、`modes`，以及 `node test.mjs drag museum,expo,road,dome,park`。執行會覆蓋 `work/shots/` 內的 `t-*.png`。
