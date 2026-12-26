---
version: alpha
name: 球場地面 ACTL Court
description: 頁面本身就是球場地面。畫布底色等於場地色，沒有地平線，白線從 3D 建築腳下一路畫出螢幕外，文字站在同一塊地上。點半座小球場的一格，球打到哪裡，就從哪裡看。
colors:
  primary: "#2A5A96"
  navy: "#0A2952"
  cream: "#EDE6C4"
  pale: "#F7F3E2"
  lime: "#AAF136"
  bar-border: "#EDE6C440"
  net-ball-shadow: "#0A295266"
  shadow:
    on-blue: "#153469"
    on-navy: "#051839"
    on-cream: "#778589"
    on-lime: "#558C26"
    line-cream: "#93A19D"
    line-blue: "#1A3F78"
    paint-lime: "#69A92B"
    paint-navy: "#061D42"
  art:
    deep: "#153A6A"
    plaza: "#DAD8BF"
    hall-floor: "#9FAEB2"
    glass: "#1F497E"
    drum-a: "#103360"
    drum-b: "#173D6D"
    dome-roof: "#6584A4"
    road-deck: "#5579A0"
    hill-low: "#366299"
    hill-high: "#5F80A2"
    seat-mid: "#8299AB"
    net-pad: "#CAD1D1"
    park-tree: "#245088"
    portal-hole: "#06172D"
typography:
  hint:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.6
  zone:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.75
  sm:
    h1:
      fontFamily: '"Noto Serif TC", Georgia, "Songti TC", "PMingLiU", serif'
      fontSize: 82.5px
      fontWeight: 900
      lineHeight: 1.02
      letterSpacing: -0.01em
    h2:
      fontFamily: '"Noto Serif TC", Georgia, "Songti TC", "PMingLiU", serif'
      fontSize: 37.5px
      fontWeight: 900
      lineHeight: 1.08
      letterSpacing: -0.01em
    beat-title:
      fontFamily: '"Noto Serif TC", Georgia, "Songti TC", "PMingLiU", serif'
      fontSize: 28px
      fontWeight: 700
      lineHeight: 1.15
    lead:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 17px
      fontWeight: 400
      lineHeight: 1.7
    body:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 16px
      fontWeight: 400
      lineHeight: 1.7
    nav:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 17px
      fontWeight: 400
      lineHeight: 1.6
    mark:
      fontFamily: '"Noto Serif TC", Georgia, "Songti TC", "PMingLiU", serif'
      fontSize: 20px
      fontWeight: 900
      lineHeight: 1
    fixture-date:
      fontFamily: '"Noto Serif TC", Georgia, "Songti TC", "PMingLiU", serif'
      fontSize: 28px
      fontWeight: 700
      lineHeight: 1.1
      letterSpacing: -0.01em
    foot-word:
      fontFamily: '"Noto Serif TC", Georgia, "Songti TC", "PMingLiU", serif'
      fontSize: 76.9px
      fontWeight: 900
      lineHeight: 1
      letterSpacing: -0.03em
  xl:
    h1:
      fontFamily: '"Noto Serif TC", Georgia, "Songti TC", "PMingLiU", serif'
      fontSize: 144px
      fontWeight: 900
      lineHeight: 1.02
      letterSpacing: -0.01em
    h2:
      fontFamily: '"Noto Serif TC", Georgia, "Songti TC", "PMingLiU", serif'
      fontSize: 74.9px
      fontWeight: 900
      lineHeight: 1.08
      letterSpacing: -0.01em
    beat-title:
      fontFamily: '"Noto Serif TC", Georgia, "Songti TC", "PMingLiU", serif'
      fontSize: 41.8px
      fontWeight: 700
      lineHeight: 1.15
    lead:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 19px
      fontWeight: 400
      lineHeight: 1.75
    body:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 18px
      fontWeight: 400
      lineHeight: 1.75
    nav:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 15px
      fontWeight: 400
      lineHeight: 1.6
    mark:
      fontFamily: '"Noto Serif TC", Georgia, "Songti TC", "PMingLiU", serif'
      fontSize: 24px
      fontWeight: 900
      lineHeight: 1
    fixture-date:
      fontFamily: '"Noto Serif TC", Georgia, "Songti TC", "PMingLiU", serif'
      fontSize: 43.9px
      fontWeight: 700
      lineHeight: 1.1
      letterSpacing: -0.01em
    foot-word:
      fontFamily: '"Noto Serif TC", Georgia, "Songti TC", "PMingLiU", serif'
      fontSize: 295.2px
      fontWeight: 900
      lineHeight: 1
      letterSpacing: -0.03em
rounded:
  none: 0px
  menu: 24px
  link: 30px
  bar: 40px
  full: 9999px
spacing:
  baseline: 12px
  court-line: 3px
  plan-frame: 5px
  plan-line: 4px
  focus-width: 3px
  focus-offset: 4px
  mark-dot: 14px
  clear-fade: 46px
  touch-min: 44px
  sm:
    page-edge: 22.5px
    bar-top: 10px
    bar-height: 56px
    copy-top: 86px
    control-bottom: 18px
    zone-height: 46px
    beats-gap: 12px
    fixture-top: 90px
  xl:
    page-edge: 86.4px
    bar-top: 16px
    bar-height: 64px
    copy-top: 126px
    copy-width: 440px
    lead-width: 560px
    control-width: 340px
    control-bottom: 36px
    zone-height: 62px
    beats-gap: 26px
    plan-row: 210px
    fixture-top: 130px
motion:
  lines-draw:
    duration: 1600ms
    delay: 0ms
    timingFunction: cubic-bezier(0.33, 1, 0.68, 1)
  hero-serve:
    duration: 1150ms
    delay: 500ms
    timingFunction: linear
  shot:
    duration: 950ms
    delay: 0ms
    timingFunction: linear
  beat-out:
    duration: 200ms
    delay: 0ms
    timingFunction: ease
  beat-in:
    duration: 350ms
    delay: 200ms
    timingFunction: ease
components:
  court-hard:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.cream}"
  court-night:
    backgroundColor: "{colors.navy}"
    textColor: "{colors.cream}"
  court-chalk:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.navy}"
  court-grass:
    backgroundColor: "{colors.lime}"
    textColor: "{colors.navy}"
  bar:
    backgroundColor: "{colors.navy}"
    textColor: "{colors.cream}"
    typography: "{typography.xl.nav}"
    rounded: "{rounded.bar}"
    height: "{spacing.xl.bar-height}"
  nav-current:
    backgroundColor: "{colors.lime}"
    textColor: "{colors.navy}"
    rounded: "{rounded.link}"
  hero-title:
    textColor: "{colors.cream}"
    typography: "{typography.xl.h1}"
    width: "{spacing.xl.lead-width}"
  chapter-title:
    typography: "{typography.xl.h2}"
    width: "{spacing.xl.copy-width}"
  beat-title:
    typography: "{typography.xl.beat-title}"
  beat-body:
    typography: "{typography.xl.body}"
  half-court:
    rounded: "{rounded.none}"
    width: "{spacing.xl.control-width}"
  zone:
    typography: "{typography.zone}"
    rounded: "{rounded.none}"
    height: "{spacing.xl.zone-height}"
  zone-pressed:
    backgroundColor: "{colors.lime}"
    textColor: "{colors.navy}"
    typography: "{typography.zone}"
  zone-pressed-on-grass:
    backgroundColor: "{colors.navy}"
    textColor: "{colors.cream}"
    typography: "{typography.zone}"
  fixture-past:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.cream}"
    typography: "{typography.xl.fixture-date}"
  fixture-future:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.navy}"
    typography: "{typography.xl.fixture-date}"
  foot-word:
    backgroundColor: "{colors.navy}"
    textColor: "{colors.lime}"
    typography: "{typography.xl.foot-word}"
---

# 球場地面 ACTL Court

## Overview

打開頁面，螢幕就是一片硬地球場。建築模型站在場上，白線從牆腳延伸到螢幕外；標題站在同一塊地上，白線走到文字旁邊會自己淡掉。左下角有半座小球場，三個格子是三個觀看位置。點一格，一顆網球飛過去落地，鏡頭跟著移動。

**記憶點只有一個：頁面背景就是球場地面。** 大膽全花在這裡。版面其餘部分很安靜：左欄文字、一個控制器、沒有卡片牆、沒有漸層裝飾。

適合 3 到 6 個可以做成立體模型的主題（建築、產品、場地），每個主題要有三個值得看的角度和一組真數字。不適合長文、大量清單或沒有具體形體的概念。

### 怎麼讀這份文件

| 標記 | 意思 |
|---|---|
| 【實作】 | 直接取自參考頁原始碼，數值照抄 |
| 【推定】 | 原始碼沒有，由規則延伸而來，可以調整 |
| 【缺口】 | 參考頁現有的不足。重做時要補上，不要照抄 |

沒有標記的表格與程式碼都是【實作】。台中五建設只是示範題材。換主題時換掉文字與模型，保留地面、配色、鏡頭、球和控制器的規則。

### 來源

- **參考實作：** `sandbox/batch5/actl/index.html`（329,045 bytes，單一檔案）。它由同資料夾 `src/page.html`、`src/scene.js`、`src/app.js` 組成。`spec.md` 是寫程式前的規格，不一致時以程式為準（見「與 spec.md 的出入」）。
- **風格參考：** ACTL（https://actl.me/）。取用的方法是球場作為主視覺、章節即場地、隨捲動環繞的鏡頭。沒有使用對方的素材、字型檔或構圖。
- **來源限制：** 原作者只讀過該站原始碼，沒有看過實際畫面。
- **核定狀態：** 本文件撰寫時沒有看到 Ryu 對這一頁的核定紀錄。

### 最短重做路徑

1. 建立顏色、字型、間距變數（Colors、Typography、Layout）。
2. 只做「地面＋白線＋一個方塊＋陰影」。畫布底色和頁面底色必須完全相同，看不到畫布邊界。**這一步不對，後面都不用做。**
3. 加上偏軸投影，讓模型落在右側而不是縮小；再加上文字避讓（Shapes 的「招牌技法」）。
4. 接上捲動、三個停留點、擊球與控制器（Motion）。
5. 逐一建模，每個主題調好三個鏡頭（Components 的「建模配方」）。
6. 跑文末的驗收清單。

## Colors

三個主色：硬地藍、線白、球綠。深藍是藍的暗階，亮白是線白的亮階。畫面上其他顏色都由這五個值混合，或由陰影相乘得到。沒有灰色、純白、純黑，也沒有紅土橘與草地深綠。

| Token | 角色 | 何時用 | 何時不用 |
|---|---|---|---|
| `primary` #2A5A96 | 硬地藍 | 主場地底色、米白與綠場地上的球場線、模型上的玻璃與遊具 | 不當深藍底上的文字 |
| `navy` #0A2952 | 深藍 | 導覽列、夜場、淺色場地上的文字、人物、樹狀柱 | 不當 `primary` 底上的文字 |
| `cream` #EDE6C4 | 線白 | 藍場地的白線與文字、米白場地底色 | 不當綠底上的文字 |
| `pale` #F7F3E2 | 亮面 | 模型受光面、綠場地上的球 | 不當頁面底色 |
| `lime` #AAF136 | 球綠 | 球、目前位置、地漆數字、樹、綠場地底色 | 不當米白底上的文字或細線 |

**球綠的規則：** 綠色代表「現在在這裡」或「球在這裡」。藍場上它稀少才有效。唯一例外是綠場地那一章，此時角色反轉：球改用 `pale`，已選格子改用 `navy` 底配 `cream` 字。

### 四種場地

每個區塊只設定五個 CSS 變數，區塊內所有元件都從變數取色。

| class | `--surf` 地面 | `--ink` 文字 | `--line` 線 | `--hit` 已選 | `--hitink` | 地漆字 | 球 |
|---|---|---|---|---|---|---|---|
| `.hard` | `primary` | `cream` | `cream` | `lime` | `navy` | `lime` | `lime` |
| `.night` | `navy` | `cream` | `cream` | `lime` | `navy` | `lime` | `lime` |
| `.chalk` | `cream` | `navy` | `primary` | `lime` | `navy` | `navy` | `lime` |
| `.grass` | `lime` | `navy` | `primary` | `navy` | `cream` | `navy` | `pale` |

頁面順序：首屏 `.hard` → 綠美圖 `.hard` → 會展中心 `.chalk` → 東豐 `.night` → 巨蛋 `.hard` → 美樂地 `.grass` → 賽程 `.chalk` → 頁尾（深藍）。首屏與第一章同色是刻意的，靠 12px 底線分開。其餘相鄰區塊都換場地。

### 陰影是顏色相乘，不是黑色透明

3D 場景裡的陰影，是把底色乘上偏冷的係數。

| 對象 | 相乘係數 RGB | 結果 |
|---|---|---|
| 地面 | `.50, .58, .70` | 藍 #153469、深藍 #051839、米白 #778589、綠 #558C26 |
| 白線與地漆 | `.62, .70, .80` | 米白線 #93A19D、藍線 #1A3F78、綠漆 #69A92B、深藍漆 #061D42 |
| 模型暗面 | 最暗到 `.40, .52, .74` | 由光照值內插 |

線的係數比地面亮，所以白線穿過影子時仍看得見。這是「線畫在地上」的關鍵證據。

### 模型專用混色（`colors.art.*`）

`mix(a, b, t)` 表示 `a + (b − a) × t`，直接在 sRGB 數值上計算。

| Token | 混法 | 用在 |
|---|---|---|
| `deep` | navy→primary .35 | 底層核心、看台階面 |
| `plaza` | cream→primary .1 | 基座、廣場 |
| `hall-floor` | cream→primary .4 | 展館地板 |
| `glass` | primary→navy .35 | 建築內層玻璃 |
| `drum-a`／`drum-b` | navy→primary .2／.4 | 編織後方的玻璃筒 |
| `dome-roof` | primary→cream .3 | 巨蛋屋頂底面 |
| `road-deck` | primary→cream .22 | 橋面 |
| `hill-low`～`hill-high` | primary→cream .06～.27 | 山體三角面，每片不同 |
| `seat-mid` | primary→cream .45 | 座位分區 |
| `net-pad` | pale→primary .22 | 攀爬網鋪面 |
| `park-tree` | primary→navy .2 | 綠場地的樹 |
| `portal-hole` | navy→#000 .45 | 隧道口內部，全頁最深色 |

### 對比

由色碼依 WCAG 2.x 相對亮度公式手算，不是量螢幕。門檻：一般文字 4.5:1；大字與介面邊界 3:1。

| 前景／底 | 比值 | 可用範圍 |
|---|---|---|
| `pale`／`navy` | 13.00 | 全部 |
| `cream`／`navy`（雙向） | 11.51 | 全部 |
| `navy`／`lime`（雙向） | 10.57 | 全部 |
| `pale`／`primary` | 6.29 | 全部 |
| `cream`／`primary`（雙向） | 5.57 | 全部，藍色不可再調亮 |
| `lime`／`primary`（雙向） | 5.11 | 全部；現用於地漆與綠場地的控制器線 |

**低於 4.5:1，用途受限：**

| 組合 | 比值 | 限制 |
|---|---|---|
| `cream`／`art.hill-high` | 3.28 | 內文不可壓到山體 |
| `primary`／`navy` | 2.07 | 禁止當文字；只能是夜場的樹、河、山 |
| `pale`／`lime` | 1.23 | 禁止當文字；只能是有陰影的立體物，例如球 |
| `pale`／`cream` | 1.13 | 禁止當文字；只能是模型受光面，靠陰影分辨 |
| `cream`／`lime` | 1.09 | 禁止並置 |

【缺口】東豐第一站在 1440×900 時，內文第一行尾端（約 x 492px）碰到山體左緣，局部對比最差約 3.28:1。重做時把該站鏡頭右移，或把這段文字收窄到 400px 以內。

## Typography

兩種字各有工作。粗宋體是場邊的大看板，也是噴在地上的數字；黑體負責說明與操作。

| 角色 | 字型 | 字重 |
|---|---|---|
| 標題、小標、日期、品牌字、地漆數字 | Noto Serif TC | 900 |
| 內文、導覽、控制器、地漆副標 | Noto Sans TC | 400／700 |

小標與日期的 CSS 寫 700，但頁面只載入 Noto Serif TC 900，實際顯示是 900 的筆畫。重做時直接載入 900 即可。

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;700&family=Noto+Serif+TC:wght@900&display=block">
```

- 【實作】參考頁把字型做成 WOFF2 子集，以 base64 內嵌，離線可用；CSS 內部名稱是 `Serif TC` 與 `Sans TC`。宋體拆成兩個 `@font-face`：CJK 用 `unicode-range: U+2000-FFFF`，拉丁與數字用 `U+0-FF`。
- **換文案一定要重新子集化。** 子集只含原頁用到的字，JavaScript 裡的地漆文字也要算進去。
- 【推定】上面的連結是替代載入法，沒有連線驗證。用連結時，CSS 變數與 Canvas 繪字的字型名稱要一起改成 `Noto Serif TC`、`Noto Sans TC`。
- 地漆貼圖必須等字型載入後才畫，否則會印成後備字型且不再更新。

### 字級

| 用途 | 桌面算式 | ≤760px |
|---|---|---|
| h1 | `clamp(64px, 10vw, 164px)`／1.02 | `clamp(64px, 22vw, 96px)` |
| h2 | `clamp(40px, 5.2vw, 84px)`／1.08 | `clamp(32px, 10vw, 44px)` |
| 小標 `.beat b` | `clamp(30px, 2.9vw, 46px)`／1.15 | 28px |
| 首屏說明 | 19px，最寬 20em | 17px，最寬 18em |
| 內文 | 18px／1.75，最寬 23em | 16px／1.7 |
| 控制器格子 | 16px 粗體 | 相同 |
| 控制器提示 | 14px／1.6 | 隱藏 |
| 導覽 | 15px；761–1100px 時 14px | 17px |
| 品牌字 | 24px／1 | 20px |
| 賽程日期 | `clamp(28px, 3.05vw, 50px)`／1.1 | 相同算式，實得 28px |
| 頁尾大字 | `clamp(76px, 20.5vw, 330px)`／1 | 相同算式 |

標題字距 -.01em，頁尾大字 -.03em。h1 比 h2 大將近一倍（1440px 時 144 對 74.9），所以首屏明顯是開場，不像第零章。

標題手動斷成兩行，每行 2 到 5 字。不要讓瀏覽器自動斷字。

## Layout

### 頁面順序與長度

| 區塊 | 高度 | 內容 |
|---|---|---|
| 首屏 `#top` | 240svh，內層釘住 100svh | 五座縮小模型、球網、h1 |
| 五章 | 各 360svh，內層釘住 100svh | 一座模型、三段文字、控制器 |
| 賽程 `#dates` | 內容高 | 平面球場圖表 |
| 頁尾 | 內容高 | 滿版大字、聲明 |

- 釘住只用 `position: sticky; top: 0`，不攔截捲動。`svh` 前面要先寫 `vh` 當後備。
- `.stage` 最小高 620px。【缺口】視窗高度低於 620px 時，控制器下緣會落在畫面外。重做時改用 `min-height: 0` 並縮小標題，或在矮視窗取消釘住。
- 每個區塊頂端有 `12px solid var(--line)` 的實線，它就是球場底線，也是章節交界。首屏沒有。

### 桌面（以 1440×900 為準）

```
┌ 膠囊導覽 x 4%, y 16, 寬 92%, 高 64 ──────────────────┐
│ x 6%, y 126                                          │
│ 標題兩行  ← 寬 33%，最多 440px    模型視覺中心約 64.5% │
│ 小標                              （偏軸投影，不縮小） │
│ 內文兩行                                             │
│                                                      │
│ ┌──┬──┐ x 6%, 距底 36              地漆數字（場地上） │
│ ├──┴──┤ 寬 33%，最多 340px                           │
└ ━━━━━━━━━━━━ 12px 底線＝下一章 ━━━━━━━━━━━━━━━━━━━━━ ┘
```

| 元素 | 規則 | 1440×900 實得 |
|---|---|---|
| 頁緣 `--edge` | 6% | 86.4px |
| 首屏文字 | `top: 50%; translateY(-46%)`，寬 `min(40%, 560px)` | 560px |
| 章節文字 | `top: max(112px, 14svh)`，寬 `min(33%, 440px)` | 126px，440px |
| 標題到小標 | `margin-top: 26px` | 26px |
| 小標到內文 | 10px | 10px |
| 控制器 | `bottom: 36px`，寬 `min(33%, 340px)`，兩列各 62px | 340×130px |

比例要點：文字欄佔約三成，中間的空地就是場地，不要填東西。模型可以超出右緣，近景時應該超出。

### 響應規則

| 條件 | 變化 |
|---|---|
| 761–1100px | 章節文字寬 38%；導覽 14px、內距 `8px 9px` |
| ≤760px | 文字在上、模型在下、控制器貼底；導覽收進「選單」 |
| 畫布寬高比 < .8 | 鏡頭改用直式參數（見下） |

≤760px 的實際值：導覽距頂 10px、高 56px；文字距頂 86px（首屏 92px）、寬 88%；控制器左右各 6%、距底 18px、每列 46px；提示文字隱藏。375×812 時控制器佔 y 696–794。

鏡頭依畫布寬高比 `asp` 調整。`sx`、`sy` 是投影偏移，畫面位移量為視窗寬高的一半乘上該值。

| `asp` | 距離倍率 | `sx` | `sy` |
|---|---|---|---|
| ≥ 1.5 | 1 | 首屏 .30，章節 .29 | 依停留點 |
| 1.25–1.5 | 1.12 | 同上 | 依停留點 |
| .8–1.25 | 1.3 | .20 | 依停留點 |
| < .8 | `.82 / asp` | 0 | 首屏 -.33，章節 -.20 |

【缺口】約 760–1100px 寬時，文字欄變寬但模型沒有再往右讓，文字會壓到近景模型。後備版在 900×620 的截圖已看到內文疊在橋身上、首屏說明碰到基座。WebGL 版使用相同鏡頭，但沒有在這個尺寸拍過。重做時要在 768、900、1024px 各檢查一次，並加大 `sx` 或距離倍率。

### 賽程：把球場攤平成圖表

- 外框 5px `primary`，寬為版心 88%。欄寬比 `1.15 : 1.35 : 1.35 : 1.15`，兩列各 210px。
- 比例取自球場：左右兩欄是底線區，跨兩列；中間右半切成上下兩格，像發球區。
- **球網就是「現在」。** 5px 深藍直線放在 50%，上下各突出 34px，頂端標「現在」，正中有一顆 30px 綠球，陰影為 `7px 6px 0 -3px`。
- 已發生的填滿 `primary` 配 `cream` 字；還沒發生的留地面色，只有線。
- ≤760px 改兩欄四列（150、170、190、150px）。球網變橫線，距頂 322px，左右各突出 14px。
- 【缺口】「現在」的位置是寫死的，日期過了要手動移。

### 頁尾

深藍底，大字 `lime`，單行不換行，1440px 時約佔 80% 寬。內距 `70px 6% 40px`，聲明 15px，與大字相距 44px。

## Elevation & Depth

深度全部來自真實光照與投影，介面本身沒有陰影。

- 一盞方向光 `normalize(-.55, .9, .42)`，仰角約 52°，從左前上方照下。影子往右後方落。
- 陰影貼圖：桌面 2048²，視窗寬小於 760px 時 1024²，四點取樣，邊緣略軟。
- 球另有一片柔邊圓形接觸影，球越高影子越大越淡。這是全頁唯一的模糊。
- 介面只有兩層：不透明的膠囊導覽，以及控制器。控制器底色等於場地色，白線從它後面穿過。
- 不使用玻璃模糊、發光、浮起的卡片或景深模糊。

## Shapes

- **方的是場地：** 控制器、賽程圖、章節底線，圓角 0。
- **圓的是球和導覽：** 導覽 40px、導覽連結 30px、手機選單 24px、品牌圓點與球為正圓。
- 線寬有等級：章節底線 12px、賽程外框 5px、賽程內線 4px、控制器 3px、導覽外框 1px。

### 招牌技法：頁面就是地面

以下八步依序做，每步都能單獨看出對錯。

**座標約定。** 右手座標，Y 向上，+Z 朝向觀者。地面是 Y = 0，1 單位等於球場 1 公尺。矩陣為 column-major。

**1. 讓畫布消失。** 畫布清除色、地面平面顏色、CSS `background` 三者用同一個色碼。地面是 520×520 的平面，所以永遠看不到地平線。關閉色調映射與霧，`alpha: false`。

**2. 畫標準球場並鋪滿。** 使用真實網球場尺寸，單座重複鋪成 7×4。

| 線 | 位置 | 線寬 |
|---|---|---|
| 雙打邊線 | x = ±5.485，長 23.77 | .085 |
| 單打邊線 | x = ±4.115 | .085 |
| 底線 | z = ±11.885，寬 11.054 | .13 |
| 發球線 | z = ±6.4，寬 8.23 | .085 |
| 中線 | x = 0，z 從 -6.4 到 6.4 | .085 |
| 中心標記 | 底線內側 .32 | .085 |

重複間距為 x 每 18、z 每 36；`i = -3…3`、`j = -2…1`。線是貼地的四邊形（y = .01），不是貼圖，近看才不會糊。

**3. 讓遠方的線消失。** 依與鏡頭的距離淡出：`1 - smoothstep(22, 64, d)`。只淡線，不淡地面，所以遠處是乾淨的底色。

**4. 模型推到右邊，不縮小。** 用偏軸投影，不要平移模型，也不要把畫布縮成右半邊。

```js
const perspective = (fov, asp, n, f, sx, sy) => {
  const t = 1 / Math.tan(fov / 2);
  return new Float32Array([t / asp,0,0,0, 0,t,0,0, -sx,-sy,(f + n) / (n - f),-1, 0,0,2 * f * n / (n - f),0]);
};
// fov 34 度、near .3、far 160；sx .29 會把瞄準點放在畫面寬度的 64.5%
```

**5. 線在文字前停下。** 每次重畫都量文字外框，轉成畫布像素後交給著色器。這讓文字不必加底板。

```js
// 首屏量 .lead；章節量 h2 與目前的 .beat。ts 是它們的 getBoundingClientRect()，cr 是畫布的
const q = canvas.width / canvas.clientWidth;
const clear = [ min(left) - cr.left - 8, cr.bottom - max(bottom) - 6,
                max(right) - cr.left,    cr.bottom - min(top) + 6 ].map((v) => v * q);
const soft = 46 * q;   // 外框內完全不畫，往外 46px 漸回全亮
```

注意 `gl_FragCoord` 的原點在左下，所以上下要用 `cr.bottom` 換算。球的軌跡點也要避讓；球本體、建築和樹不避讓，要靠鏡頭避開文字。

**6. 數字噴在地上。** 用 1024×400 的 Canvas 畫白字，再當成透明遮罩貼到地面。

- 主字：宋體 900，從 250px 起每次減 6px，直到寬度 ≤ 990px；置中，基線 y = 235。
- 副字：黑體 700、74px，基線 y = 355。
- 放在第一站鏡頭與瞄準點之間的空地，並轉到正對第一站。`tp = [前移距離, 寬度]`：

```js
const a = az * Math.PI / 180;
position = [at.x + sin(a) * d, .012, at.z + cos(a) * d];  rotationY = a;  width = s;  depth = s * 400 / 1024;
```

- 地漆用場地的漆色，會被建築影子蓋到。換到其他站時它留在地上，可能是斜的或被裁掉，這是對的。

**7. 畫線開場。** 只在首屏載入時一次：離原點半徑 `46 × (1 − (1 − t)³)` 以外的線先不畫，1.6 秒內由中心擴散到全場。

**8. 依序繪製，避免閃爍。** 地面與線幾乎共平面，所以靠順序，不靠深度。

1. 不透明模型（寫深度）
2. 關閉深度寫入：地面 → 球場線 → 地漆 → 接觸影
3. 開回深度寫入：球、軌跡、球網
4. 半透明網皮，由遠到近

### 核心著色器

頂點欄位為 `pos3 normal3 colour3 uv2 material1`，共 12 個 float。材質編號：0 一般、1 擴張網、2 不受光的線、3 帶框玻璃牆、4 地漆字、6 接觸影。

```glsl
// uGround：1 是地面，-1 是球場線，0 是其他。shade() 回傳 0（影中）到 1（受光）
float open(){ vec2 q=max(max(uClear.xy-gl_FragCoord.xy, gl_FragCoord.xy-uClear.zw),0.); return smoothstep(0.,uSoft,length(q)); }

if(uGround>.5){ float s=shade(.0012); o=vec4(mix(uSurf*vec3(.50,.58,.70),uSurf,s),1.); return; }
if(m==2 && uGround<-.5){                       // 球場線
  if(length(vW.xz)>uDraw) discard;
  float s=shade(.0012); vec3 c=mix(uLine*vec3(.62,.70,.80),uLine,s);
  o=vec4(c,(1.-smoothstep(22.,64.,d))*open()); return; }
if(m==4){ float a=texture(uText,vT).a; if(a<.02) discard;    // 地漆
  float s=shade(.0012); o=vec4(mix(uPaint*vec3(.62,.70,.80),uPaint,s),a*uAlpha*open()); return; }
if(uTrail>.5 && open()<.9) discard;            // 軌跡點不進文字區
if(m==6){ o=vec4(vC,uAlpha*(1.-smoothstep(.35,1.,vT.x))); return; }
if(m==2){ o=vec4(vC,1.); return; }

vec3 N=normalize(vN); if(!gl_FrontFacing) N=-N;
float nl=max(dot(N,uLight),0.), s=nl>0.?shade(.0016+.003*(1.-nl)):0.;
vec3 c=vC; float a=1.;
if(m==3){                                      // 玻璃牆：每單位 5 條窗框，隨機亮窗
  vec2 g=abs(fract(vT*vec2(5.,1.))-.5); float w=fwidth(vT.x*5.);
  c=mix(c,vec3(.93,.90,.77),smoothstep(.45-w,.47,g.x)*.75);
  float h=fract(sin(dot(floor(vT*vec2(5.,2.8)),vec2(12.9,78.2)))*43758.5);
  c=mix(c,vec3(.93,.9,.77),step(.8,h)*.35); }
if(m==1){                                      // 擴張網：菱形孔，遠看自動變成半透明面
  vec2 q=vT*vec2(8.,5.), e=vec2(q.x+q.y,q.x-q.y), w=fwidth(e)+1e-4, g=abs(fract(e)-.5);
  vec2 l=smoothstep(.5-.17-w,.5-.17+w,g); float k=max(l.x,l.y), f=smoothstep(.35,1.1,max(w.x,w.y));
  a=mix(mix(.16,1.,k),.66,f); c*=mix(.93+.07*l.x,1.,f); }
float k=.60+.20*N.y+.62*nl*s;                  // 環境光＋方向光
o=vec4(c*mix(vec3(.40,.52,.74),vec3(1.),clamp(k,0.,1.)),a);
```

牆面 UV 要用世界尺寸（寬與高的單位數），不是 0 到 1，網孔與窗框才會在每棟建築上一樣大。

`shade()` 在陰影貼圖範圍外一律回傳 1，否則場地邊緣會出現一塊方形黑影。陰影正交範圍的半徑：首屏 14.5、一般 10.5、數量場 14。

【推定】可以改用 Three.js，但要保留：無色調映射、直接以 sRGB 數值計算、偏軸投影（改 `projectionMatrix.elements[8]` 與 `[9]`）、上述繪製順序和自訂陰影顏色。用預設 `MeshStandardMaterial` 加灰影，做不出這個風格。

## Motion & Micro-interaction

捲動與點擊共用同一個狀態：**目前的停留點 0、1、2**。點擊只是捲到對應位置，沒有第二套狀態。

### 章內捲動進度

`p = clamp(-section.top / (section.height − stage.height), 0, 1)`

| p | 鏡頭 |
|---|---|
| 0–.22 | 停在第 1 站 |
| .22–.40 | 移到第 2 站，smoothstep |
| .40–.60 | 停在第 2 站 |
| .60–.78 | 移到第 3 站，smoothstep |
| .78–1 | 停在第 3 站 |

文字、球與控制器在 p = .31 與 .69 切換，正好是移動的中點。點擊三格分別捲到 p = .08、.5、.92，都落在停留段內。

### 鏡頭

```js
eye = [ at.x + d*sin(az)*cos(el),  max(.22, at.y + d*sin(el)),  at.z + d*cos(az)*cos(el) ];   // az、el 為弧度
cur += (target - cur) * (1 - Math.exp(-5 * dt));    // 鏡頭，約 0.6 秒到 95%
yaw += (yawTarget - yaw) * (1 - Math.exp(-12 * dt)); // 拖曳，約 0.25 秒到 95%；dt 上限 .1 秒
```

首屏：`az = -.48 + 1.3p` 弧度（約 -27.5° 到 47°），`el` 33° 到 26°，`d = 25`，`at = [0, .2, -.6]`，`sy = -.06`。

章節停留點。`az`、`el` 為度；沒寫 `sy` 就是 -.1；`lift` 是可掀部件升高的單位數。

| 章 | 站 | az | el | d | at | sy | lift | 球落點 x, z |
|---|---|---|---|---|---|---|---|---|
| 綠美圖 | 遠看 | 24 | 17 | 19 | 0, 1.4, -.6 | .1 | 0 | 4.9, 3.6 |
| | 空拍 | -28 | 58 | 19 | 0, .6, -.4 | | 0 | -4.9, 3.9 |
| | 走到底層 | 24 | 3.4 | 8.2 | -2.7, 1, .6 | | 0 | -1.6, 3.5 |
| 會展中心 | 樹下 | -26 | 11 | 14.5 | -1.7, 1, .2 | .08 | 0 | -.6, 4.2 |
| | 掀開東館 | 80 | 50 | 15.5 | 3.1, .3, -.5 | | 9 | 7.2, 1.6 |
| | 看西館的線 | -30 | 24 | 22 | -4.6, .5, 0 | | 0 | -6.4, 4.4 |
| 東豐 | 全線 | 10 | 30 | 25 | .3, .4, 0 | .1 | 0 | 6.2, 4.9 |
| | 橋下 | 82 | -5 | 4.8 | 3, .8, -.6 | | 0 | 2.6, .1 |
| | 隧道口 | 44 | 12 | 9.5 | -3.9, 1.1, -.7 | | 0 | -1.3, 1.9 |
| 巨蛋 | 遠看 | 22 | 15 | 18 | 0, 1, 0 | .09 | 0 | 4.7, 3.9 |
| | 貼近編織 | -30 | 5 | 8.8 | -2.5, 1.05, .1 | | 0 | -2.6, 4.2 |
| | 掀開屋頂 | 14 | 50 | 15.5 | 0, .5, 0 | | 9 | 4.8, 4.2 |
| 美樂地 | 遊戲場 | 14 | 19 | 15.5 | -.1, .7, .2 | .06 | 9 | 3.4, 3.4 |
| | 陽光公廁 | 22 | 10 | 7.4 | 6.4, .85, -4.1 | | 9 | 6.1, -1.9 |
| | 全部數一遍 | -12 | 47 | 27.5 | 36, 0, .2 | | 0 | 29.6, 9.5 |

會展中心「掀開東館」在 `asp < .8` 時改用 `el 72, d 20.5, at [.35, .3, -.5]`，否則攤位會被裁掉。

三站的搭配方式：**一個看全貌、一個看構造、一個看數量或未來。** 仰角與距離要明顯不同；只轉方位角會像同一張圖。

可掀部件：`lift` 超過 1.2 就不再投影，超過 7 就不畫。看起來是屋頂升起後離開。美樂地的 `lift` 反過來用，前兩站先把數量場收在空中，第三站才落下。

### 時間型動態

| 事件 | 觸發 | 時間 | 內容 |
|---|---|---|---|
| 畫線 | 首屏載入一次 | 1.6s，`1-(1-t)³` | 白線由中心擴散 |
| 開球 | 載入後 .5s | 1.15s | 球從 `[6, -13]` 飛入，弧高 4.4 |
| 擊球 | 停留點改變 | .95s | 主弧後兩次小彈跳，見下 |
| 文字退場 | 停留點改變 | .2s | 透明度到 0，下移 14px |
| 文字進場 | 停留點改變 | 延後 .2s，歷時 .35s | 透明度到 1，回到原位。兩段不重疊 |
| 線框生長 | 鏡頭走向西館 | 跟隨鏡頭 | 依建模順序畫出線框 |
| 頁尾大字 | 捲動 | 無時間，跟捲動 | `translateY` 從 100px 到 0 |

`cubic-bezier(0.33, 1, 0.68, 1)` 是 `1-(1-t)³` 的 CSS 近似；參考頁直接用公式。擊球標為 `linear`，是因為彈跳的形狀由軌跡函式決定，不是 easing。

```js
// t 為 0–1；a、b 是起點與落點的 [x, z]；r = .16 是球半徑；h 預設 2.5
function flight(a, b, t, h = 2.5) {
  const leg = [[0,.6, 0,.84, h], [.6,.84, .84,.96, .55], [.84,1, .96,1, .16]].find((l) => t <= l[1]) || [0,1,1,1,0];
  const u = clamp((t - leg[0]) / (leg[1] - leg[0]), 0, 1), k = lerp(leg[2], leg[3], u);
  return [lerp(a[0], b[0], k), .16 + leg[4] * 4 * u * (1 - u), lerp(a[1], b[1], k)];
}
```

- 三段分別為 570、228、152ms，走完路程的 84%、12%、4%。
- 軌跡是 30 顆半徑 .034 的小球，沿路留下不消失，下一球才換掉。
- 起點是球目前的位置，所以連點不會瞬移。第一次的起點是落點加 `[5, 7]`。
- 首屏的球跟著捲動彈跳：`x = 2.4 sin(18u) + .3`、`y = .3 + 3.2 |sin(22u)|`、`z = 7.4 cos(18u)`，半徑 .3，後面拖最多 25 顆漸小的點。
- 【缺口】巨蛋「掀開屋頂」在 1440×900 時，落點在畫面外；會展「掀開東館」的球被下緣切掉一半。重做時每一站都要確認球停在畫面內，且不在控制器後面。

### 手勢

| 手勢 | 觸發 | 反應 | 觸控與鍵盤 |
|---|---|---|---|
| 捲動 | 頁面捲動 | 鏡頭、文字、球、控制器同步 | 相同 |
| 點格子 | `click` | 平滑捲到該站，途中換站即擊球 | 點按；Tab 到格子按 Enter 或空白鍵 |
| 拖曳環繞 | 在畫布上按住左右拖 | 每 px 轉 .28°，範圍 ±180° | 觸控橫拖；聚焦畫布按左右鍵，每次 12°，Home 歸零 |
| 換站 | 停留點改變 | 環繞角自動歸零 | 相同 |
| 選單 | ≤760px 點「選單」 | 文字改「關閉」，面板展開 | Esc 關閉並把焦點還給按鈕 |

- 畫布設 `touch-action: pan-y`：直向滑動交給頁面，橫向才轉模型。游標為 `grab`，按住時為 `grabbing`。
- 文字區設 `pointer-events: none`，在文字上也能拖曳。
- 平滑捲動的時間由瀏覽器決定，沒有指定。從第 1 格直接點第 3 格會經過第 2 站，途中球會先往第 2 站打。
- 格子滑過時只加底線（2px，偏移 5px），不變色。

### 減少動態與後備

| 情況 | 行為 |
|---|---|
| `prefers-reduced-motion: reduce` | 首屏收成 100svh，固定在 p = .3 的角度；鏡頭直接切換；球直接到位並顯示完整軌跡；白線一次畫完；CSS 轉場全關；點擊改為立即跳轉 |
| 沒有 WebGL2 | 用同一批幾何在 Canvas 2D 依深度排序繪製，停用補間，直接切換 |
| 沒有 JavaScript | 三段文字全部展開，控制器隱藏，畫布空白 |
| WebGL 內容遺失 | 恢復時重新載入頁面 |

【缺口】2D 後備版沒有文字避讓、地漆、陰影，白線會穿過標題。重做時至少要在文字外框內遮住線。沒有 JavaScript 時也應放一張靜態圖。

### 效能

- 全頁只有一個 WebGL 畫布，離屏繪製後用 `drawImage` 複製到各章的 2D 畫布。不要開六個 WebGL context。
- 只在鏡頭移動、球在飛、尺寸改變或剛載入時重畫。靜止時不重畫。
- 陰影貼圖每章一張並快取，只有部件升降或線框生長時更新。
- 像素比上限：桌面 1.5、手機 2。畫面間隔累積約 10 次超過 42ms，解析度就乘 .75，最低到 .5。
- 不在畫面內的章節不計算也不繪製；深連結要先捲到定位再畫第一格。

## Voice & Content Strategy

- **語氣：** 像場邊播報員，句子短，說看得到的事。用台灣中文。
- **比喻只用球場：** 上場、開打、熱身、賽程。每章最多一個，不要每句都是球。
- **每段結構：** 小標是一個數字或一個名詞；內文一到兩句、25 到 50 字，先說看到什麼，再說意思。
- **未完成就說未完成：** 計畫中的日期寫「目標」，沒蓋好的只畫線，並在文案說明。
- **示意要講明：** 頁尾固定寫模型是示意，不是工程圖。

範例：

> 台中上場。五座建設，站上同一片球場。有的已經開打，有的還在熱身。

> **2,360 個攤位**　掀開東館屋頂，攤位一格不少都在這裡。

> **西館，2031 年**　還沒蓋好，所以只畫線。等它完工，線框再換成實體。

| 欄位 | 長度 |
|---|---|
| 章名 | 兩行，每行 2–5 字 |
| 小標 | 2–12 字 |
| 內文 | 桌面兩行，手機兩到三行 |
| 格子 | 2–5 字，寫「去哪裡看」，例如「橋下」「掀開屋頂」 |
| 地漆主字 | 10 字元內；副字 12 字元內 |

- 數字要前後一致。【缺口】內文寫「約 58,000 平方公尺」，地漆寫「58,000 m²」少了「約」。
- 長文處理：不截斷、不加捲軸，直接改短。底線是內文與控制器至少相距 8px。

### 示範題材的事實

換題材時整組換掉；沿用時不可改數字。

| 主題 | 事實 |
|---|---|
| 台中綠美圖 | SANAA；8 個錯落白色量體，高 12–48m；鋁擴張網；底層架空；約 58,000m²；美術館＋圖書館 |
| 台中國際會展中心 | Tree Gate；東館 2,360 攤位、12,600 人，2026-03-23 啟用；西館 2031 |
| 東豐快速道路 | 全長 9.6km；東勢到石岡 5.5km 於 2026-11-23 通車；全線目標 2029；高架與隧道 |
| 台中巨蛋 | 隈研吾；藺草編織立面；15,500 席；目標 2030 |
| 美樂地計畫 | 253 座共融公園、108 座陽光公廁、707 處遊戲場 |

## Components

### 膠囊導覽

固定在頂端，不透明 `navy` 底、`cream` 字、1px `bar-border` 外框。左側品牌字前有 14px 綠圓點，間距 10px。右側連結內距 `8px 16px`。

| 狀態 | 樣式 |
|---|---|
| 預設 | `cream` 字 |
| 滑過 | `lime` 字 |
| 目前章節 | `lime` 底、`navy` 字，`aria-current="true"` |
| 焦點 | 3px 目前文字色外框，外距 4px |

目前章節用 `IntersectionObserver`，`rootMargin: "-50% 0px -50% 0px"`，也就是跨過畫面中線的那一章。首屏時沒有任何連結亮起。

手機面板在導覽下方 62px，左右貼齊膠囊，圓角 24px，內距 12px，連結高約 49px。

### 半座小球場（控制器）

這是本風格專屬的控制器。它是球場半邊的俯視圖：上排兩格是左右發球區，下排一格是底線區。

```html
<div class="court" role="group" aria-label="選一個位置看綠美圖">
  <button class="zone" type="button" aria-pressed="true">遠看</button>
  <button class="zone" type="button" aria-pressed="false">空拍</button>
  <button class="zone" type="button" aria-pressed="false">走到底層</button>
</div>
```

```css
.court{display:grid;grid-template-columns:1fr 1fr;grid-template-rows:62px 62px;border:3px solid var(--line);background:var(--surf)}
.zone:nth-child(1){border-right:3px solid var(--line)}
.zone:nth-child(3){grid-column:1/-1;border-top:3px solid var(--line)}
.zone[aria-pressed=true]{background:var(--hit);color:var(--hitink)}
```

| 狀態 | 樣式 |
|---|---|
| 預設 | 地面色底、`--ink` 粗體字 |
| 滑過 | 加底線 |
| 目前位置 | `--hit` 底、`--hitink` 字，三格恰好一格 |
| 焦點 | 3px 外框，內縮 8px |

只有第一章在控制器下方放一句操作提示，之後不重複。提示要有地面色底，否則白線會穿過字。三個站以上時，【推定】用整座球場的六個分區，不要改成分頁點或箭頭。

### 文字段 `.beat`

三段疊在同一位置，只有目前段可見。隱藏時同時設 `visibility: hidden`，報讀軟體才不會一次念三段。

### 無障礙

- 焦點順序：跳過連結 → 品牌 → 導覽 → 各章畫布 → 各章三格。
- 畫布為 `role="slider"`，`aria-valuemin="-180"`、`aria-valuemax="180"`，`aria-label` 寫明是什麼模型以及左右鍵可環繞。
- 可點高度：格子 62px（手機 46px）、手機選單與連結 44px 以上。桌面導覽連結約 40px。
- 【缺口】畫布沒有 `aria-valuetext`，應補「向右轉 12 度」這類說法。
- 【缺口】換站時沒有播報新段落。應在 `.beats` 加 `aria-live="polite"`，並避免快速捲動時連續播報。

### 其他狀態

- **載入中：** 沒有轉圈。底色先出現，字型內嵌，白線畫開就是載入過程。
- **沒有數字：** 不放地漆，不要用文案湊。
- **沒有第三個角度：** 補研究後再做，不要用只轉方位角的畫面充數。

### 建模配方

全部用程式產生幾何，不載入模型檔、圖片或圖示。下列座標是示範比例，**換到別的風格或題材都要重新畫**。

共通規則：

1. 先查真實外形，列出三個不能少的特徵，再建模。
2. 平塗頂點色，一種材質一個色。每個主題四到六色。
3. 建築主體用 `pale`、`cream`；結構用 `navy`；玻璃用 `primary` 系；點綴才用 `lime`。
4. 基座要小而薄（高 .05），讓場地線盡量露出來。
5. 人物是一根收窄圓柱加一顆頭，高約 .17–.42，負責比例尺。樹是球加細柱，球面至少 14 段。
6. 細桿半徑不低於 .007，座位這類小物只畫一片朝上的四邊形。
7. **文案說的數量，場上就有幾個。** 由迴圈產生並回傳計數。

**首屏。** 五座縮小模型分站球網兩側，另加真實比例的網（x ±5.95、柱高 1.12、中央低 .15）。

| 模型 | 位置 | 縮放 | 轉角（弧度） |
|---|---|---|---|
| 綠美圖 | -2.75, 0, 4.4 | .47 | .25 |
| 巨蛋 | 2.9, 0, 4.6 | .5 | -.3 |
| 會展中心 | 2.5, 0, -4.3 | .42 | 0 |
| 美樂地 | -3.1, 0, -4.2 | .52 | .2 |
| 東豐 | 0, 0, -10.2 | .62 | 0 |

首屏隱藏西館線框和美樂地數量場。

**綠美圖：八個罩著網的盒子。** 1 單位等於 12m，所以高度 1 到 4 就是 12 到 48m。

| 量體 | x, z | 寬×深 | 高 | 轉角 |
|---|---|---|---|---|
| 1 | -3.35, .75 | 2.25×2.1 | 2.1 | .05 |
| 2 | -1.45, -1.05 | 2.2×2.35 | 3.15 | -.04 |
| 3 | .35, .95 | 2.2×2.1 | 1.5 | .03 |
| 4 | 1.75, -1.15 | 2.05×2.15 | 4 | -.05 |
| 5 | 3.75, .55 | 2.05×2.2 | 2.6 | .04 |
| 6 | -3.6, -2.35 | 1.9×1.8 | 1 | -.03 |
| 7 | .15, -3.2 | 2×1.85 | 2.35 | .05 |
| 8 | 3.75, -2.75 | 1.95×1.9 | 1.75 | -.02 |

每個量體由內而外：3×3 細柱（半徑 .028）抬高 .42；底層內縮核心，寬深各 42%；玻璃盒每側內縮 .15；每 .36 一片樓板，每側內縮 .11；最外層是材質 1 的網皮，比屋頂高約 .09。屋頂九棵小樹以黃金角散開。網皮和玻璃之間的空隙是重點，貼在一起就只是花紋牆。

**會展中心：樹、屋頂、線框。**

- 樹狀柱：六根，x 為 -3.5、-1.15，z 為 -2.6、-.3、2。主幹到 .75，分四枝到 1.45，每枝再分三枝到屋頂 2.15，半徑由 .095 遞減到 .024。
- 大屋頂：12×17 格，棋盤式填一半。地上的格子樹影是第一站的主角。
- 東館：5.2×6.2，高 1.25，玻璃牆；屋頂六道弧形波浪，前段亮、後段藍，可掀。
- 攤位：40×59 = 2,360 個小方塊，每區 8×10 交錯兩色，約每 11 個一個綠色。
- 西館：同尺寸、同波浪，只有半徑 .024 的 `primary` 圓桿。依建模順序顯示前 n 段，看起來像正在畫。

**東豐：一條沿弧長計算的路。**

- 中心線，t 從 0 到 1：`x = lerp(-8.6, 8.4, t)`、`y = 1.2 + .22 sin(5t)`、`z = 1.9 sin(5.6t − .5) − .7 cos(9t) + lerp(-1.6, .4, t)`。
- 取 1,200 點累計弧長，把總長對應到 9.6km。之後所有位置都用公里數查詢，5.5km 的比例才是真的。
- 4.1–9.6km 是實體：橋面半寬 .34、箱形斷面、外側綠線、每 .5km 一根 T 形墩、15 輛車。
- 0–4.1km 只有 `cream` 線框。
- 山是低多邊形高度場，每片三角形顏色略不同。逐點比較山高與路高，找出交點後放拱形洞口。
- 河用平面色帶。沒有河，高架會失去理由。

**巨蛋：真的有上下的編織。** 平面是超橢圓，剖面中段外鼓。

```js
plan(u,k) = [sgn(cos)·|cos|^.82 · 4.1k,  sgn(sin)·|sin|^.82 · 3.25k]            // 角度 2πu
prof(v)   = .87 + .17·sin(.78πv + .12)
top(u)    = 1.95 + .16·cos(4πu)
F(u,v,off): [x, z] = plan(u, prof(v) + off);  y = .12 + v·(top(u) − .12)
// 兩個方向 s = ±1，各 60 條，每條 40 段，半寬 .0042，扭轉 .1 圈
P(v,e)    = F(i/60 + s·.1v + e,  v,  .012 + s·.0105·cos(2π·v·.1·60))
```

最後的 `cos` 讓兩個方向在每個交叉點輪流在外，這就是「一上，一下」。兩個方向分別用 `pale` 與 `cream`。後方 .075 處放深藍玻璃筒，縫隙才會深。屋頂用同一手法織 40 條，中央留環。掀開後是 24 排、總數恰為 15,500 的座位，中間再放一座小球場。

**美樂地：一組遊具、一間公廁、一整場的數量。**

- 遊戲場：滑梯塔接兩段折返坡道、有靠背的鞦韆、測地線攀爬網、蹺蹺板、兩位輪椅使用者。
- 公廁：屋頂是 15 條木條，浮在牆上方約 .4，陽光條紋落在牆上。
- 數量場：在隔兩座球場外（x 約 36），剛好排在一座球場的寬度內。23×11 = 253 棵樹、18×6 = 108 間小屋、707 顆球每排 27 顆。

### 換主題時

1. 選 3 到 6 個主題，各定一個場地。相鄰場地不同色，綠場地全頁最多一章。
2. 每個主題寫三個站：全貌、構造、數量或未來。先寫鏡頭清單，再建模。
3. 至少一個主題能掀開、一個有未完成的線框、一個能把數量排出來。
4. 重調每個 `at`、`d`、`tp` 和球落點。新模型套舊鏡頭幾乎一定會壓到文字。
5. 重做字型子集，重寫賽程與頁尾大字。

### 與 spec.md 的出入

| 項目 | spec.md | 實際程式 |
|---|---|---|
| 數字與拉丁字 | Gelasio 700 | Noto Serif TC 900。Gelasio 的舊式數字高低不齊，已移除 |
| 內文字級 | 17–19px | 桌面 18px，首屏說明 19px，手機 16px |
| 單行字數 | 不超過 24 字 | 內文最寬 23em，且受 440px 欄寬限制 |
| 左欄 | 約 34% | 33%，最多 440px |
| 導覽 | 只記錄原站高 68px | 高 64px |
| 對比實測 | 「見驗收回報」 | 原作者遇到用量上限中斷，沒有留下回報；本文件重新計算 |

## Do's and Don'ts

**要**

- 先把地面、白線、陰影做對，再放建築。
- 讓線從模型腳下穿出，並延伸到螢幕外。
- 用偏軸投影安排左文右圖，用鏡頭避開文字。
- 讓捲動和點擊改同一個狀態。
- 沒蓋好的只畫線，說出來的數量都畫出來。
- 每個主題重新調三個鏡頭，逐站截圖檢查。

**不要：這些會讓它變廉價或失真**

標示「曾發生」的項目，在第 1 輪截圖或修補紀錄中看得到。

| 失敗模式 | 為什麼壞掉 | 修法 |
|---|---|---|
| 畫布底色和頁面差一點 | 出現方框，變成嵌在頁面的 3D 小工具 | 清除色、地面、CSS 用同一色碼，關閉色調映射 |
| 看得到地平線或天空 | 從「地面」退回「場景」 | 加大地面，只淡出線 |
| 把球場畫成背景圖或 SVG | 線不跟鏡頭走，也接不到影子 | 線必須是場景裡的幾何 |
| 模型壓到內文（曾發生：巨蛋近景） | 米白字疊米白編織，讀不到 | 移動 `at.x` 與 `sx`，逐站檢查 |
| 白線穿過標題（後備版仍有） | 筆畫被切斷 | 做文字避讓，46px 漸淡 |
| 基座太大太灰（曾發生） | 蓋住球場線，招牌技法消失 | 縮成貼合輪廓的薄片，顏色接近線白 |
| 前景樹擋住主體（曾發生） | 六角形大塊佔滿畫面 | 樹移開視線，球面用 14 段 |
| 數量場出現在別站背景（曾發生） | 文字後面全是點，遠景雜亂 | 移到遠處的球場，其他站收起 |
| 灰黑半透明陰影 | 地面變髒 | 用底色乘冷色係數 |
| 預設 PBR 材質、反光、環境貼圖 | 變成通用 3D 展示 | 平塗加一盞方向光 |
| 網皮貼在玻璃上 | 只剩花紋 | 留至少 .15 的空隙 |
| 編織只有交叉、沒有起伏 | 像菱格貼紙 | 用 `cos` 交替內外 |
| 綠球放在綠場地 | 球消失 | 改用 `pale`，已選格改 `navy` |
| 舊式數字（曾發生） | 108 高低不齊，地漆難讀 | 數字用等高的粗宋體 |
| 球直線滑到定點 | 沒有重量 | 主弧加兩次遞減彈跳 |
| 三站只轉方位角 | 像同一張圖 | 仰角和距離都要變 |

另外：

- 不要跨風格重用插畫或模型。同一主題換到別的風格要重新畫。
- 不要放固定的是非決策按鈕。控制器只負責「去哪裡看」。
- 不要把控制器改成圓點、箭頭或分頁標籤。
- 不要加第四種主色、紫藍漸層、玻璃模糊或圓角卡片牆。
- 不要讓每個區塊都淡入上移，也不要自動旋轉模型。
- 不要攔截滾輪或鎖住捲動。

### 驗收清單

在 1440×900、1024×768、900×620、375×812 各檢查一次；3D 截圖要等鏡頭停下約 1.5 秒。標「題材」的項目換主題後改成自己的數字。

| # | 檢查 | 通過標準 |
|---|---|---|
| 1 | 結構 | 6 個 `[data-scene]`、6 個畫布、15 個 `.zone`、15 個 `.beat`、6 個導覽連結（題材） |
| 2 | 橫向溢出 | `scrollWidth <= innerWidth`，另加測 320px 寬 |
| 3 | 畫布無邊界 | 截圖取一點空地像素，與該章 `--surf` 相同，每通道誤差 ≤ 1 |
| 4 | 線出畫面 | 每章第一站，至少兩條白線碰到螢幕邊緣 |
| 5 | 線接影子 | 影子內的線仍可辨識，且比影子內的地面亮（藍場與夜場） |
| 6 | 文字避讓 | 標題與目前段落的外框內沒有白線、地漆或軌跡點 |
| 7 | 文字不壓模型 | 15 站逐站檢查，內文外框內沒有模型像素 |
| 8 | 文字與控制器 | 所有 `.beat` 底部到 `.half` 頂部至少 8px |
| 9 | 模型位置 | 1440×900 第一站，模型中心落在畫面寬 55%–75% |
| 10 | 停留點 | p = .08、.5、.92 時 `data-at` 為 0、1、2；倒捲相同 |
| 11 | 恰好一格 | 每章 `aria-pressed="true"` 與 `.beat.on` 都只有一個，且編號相同 |
| 12 | 點擊 | 點第 2 格後 3 秒內 `data-at` 為 1；快速連點後停在最後一格 |
| 13 | 擊球 | .95 秒內落地，看得到兩次遞減小彈；停下後球在畫面內 |
| 14 | 拖曳 | 左拖 100px，`aria-valuenow` 增加 28；換站後歸零 |
| 15 | 鍵盤 | 畫布按右鍵增加 12，Home 歸零；Enter 可選格；焦點框看得見 |
| 16 | 對比 | 內文 ≥ 4.5:1、大字與控制器線 ≥ 3:1，以截圖實際底色計算 |
| 17 | 真數量 | 攤位 2360、座位 15500、公園 253／108／707（題材） |
| 18 | 靜止不重畫 | 停手 5 秒後，2 秒內繪製次數為 0 |
| 19 | 觸控 | 375px 寬：在畫布直滑能捲頁，橫拖只轉模型；可點高度 ≥ 44px |
| 20 | 減少動態 | 首屏 100svh，切站無補間，15 站內容都到得了 |
| 21 | 無 WebGL2 | 每章仍有模型，標題沒有被線穿過 |
| 22 | 離線與錯誤 | 沒有外部請求、主控台沒有錯誤、沒有缺字方框 |
| 23 | 顏色數 | 介面色碼只有五個基本色與其透明版本 |

第 1、2、8、10、11、12、14、15、17、18 項的主要部分可在主控台執行。請在一般動態設定下，用 1440×900 執行；結果應全部為 `true`。

```js
(async () => {
  const wait = (ms) => new Promise((r) => setTimeout(r, ms)), $$ = (s, r = document) => [...r.querySelectorAll(s)];
  const until = async (f, ms = 3000) => { const t = performance.now(); while (performance.now() - t < ms) { if (f()) return true; await wait(50); } return f(); };
  const out = {}, scenes = $$('[data-scene]:not(.hero)');
  out.structure = [$$('[data-scene]').length, $$('canvas').length, $$('.zone').length, $$('.beat').length, $$('.nav a').length].join() === '6,6,15,15,6';
  out.noOverflow = document.documentElement.scrollWidth <= innerWidth;
  const go = async (s, p) => { const r = s.getBoundingClientRect(), h = s.querySelector('.stage').offsetHeight; scrollTo({ top: r.top + scrollY + (r.height - h) * p, behavior: 'instant' }); await wait(250); };
  out.stations = true; out.onePressed = true; out.gap8 = true;
  for (const s of scenes) for (const [i, p] of [[0, .08], [1, .5], [2, .92], [1, .5], [0, .08]]) {
    await go(s, p);
    if (s.dataset.at !== String(i)) out.stations = false;
    const z = $$('.zone', s).map((e) => e.getAttribute('aria-pressed') === 'true'), b = $$('.beat', s).map((e) => e.classList.contains('on'));
    if (z.filter(Boolean).length !== 1 || b.filter(Boolean).length !== 1 || z.indexOf(true) !== i || b.indexOf(true) !== i) out.onePressed = false;
    if ($$('.beat', s).some((e) => s.querySelector('.half').getBoundingClientRect().top - e.getBoundingClientRect().bottom < 8)) out.gap8 = false;
  }
  const s = scenes[0], c = s.querySelector('canvas'), z = $$('.zone', s), val = () => +c.getAttribute('aria-valuenow');
  await go(s, .08); z[1].click(); out.click = await until(() => s.dataset.at === '1');
  await wait(1500);
  for (const i of [0, 2, 1, 0, 2]) z[i].click(); out.rapid = await until(() => s.dataset.at === '2', 5000);
  await wait(1500);
  const key = (k) => c.dispatchEvent(new KeyboardEvent('keydown', { key: k, bubbles: true }));
  key('Home'); key('ArrowRight'); out.arrow12 = val() === 12; key('Home'); out.home = val() === 0;
  const cap = c.setPointerCapture; c.setPointerCapture = () => {};
  const ptr = (t, x) => c.dispatchEvent(new PointerEvent(t, { clientX: x, clientY: 300, pointerId: 1, bubbles: true }));
  ptr('pointerdown', 700); ptr('pointermove', 600); ptr('pointerup', 600); c.setPointerCapture = cap; out.drag28 = val() === 28;
  await go(s, .08); out.dragReset = val() === 0;
  const f = window.__facts;   // 由建模迴圈回傳的計數
  out.counts = f.expo.booths === 2360 && f.dome.seats === 15500 && f.park.count.join() === '253,108,707';
  await wait(5000);
  const P = CanvasRenderingContext2D.prototype, D = P.drawImage; let n = 0;
  P.drawImage = function (...a) { n++; return D.apply(this, a); }; await wait(2000); P.drawImage = D; out.idle = n === 0;
  console.table(out); return out;
})();
```

### 參考頁的已知狀態

| 項目 | 狀態 |
|---|---|
| 看過的截圖 | 1440×900 首屏、15 站、賽程、頁尾；375×812 首屏、部分站、賽程、選單；900×620 後備版兩張。桌面截圖取自第 2 到 4 輪，最後一次小修後沒有整組重拍 |
| 已知未通過 | 第 7 項：東豐第一站（1440×900）、橋下站（900×620 後備版）。第 13 項：巨蛋第三站的球在畫面外、會展第二站的球被切掉一半。第 21 項：線穿過標題 |
| 沒有驗證 | 撰寫本文件時沒有執行參考頁，也沒有執行上面的腳本；其餘各項通過與否不明。實機觸控、Safari、Firefox、螢幕報讀軟體未測 |
| 格式檢查 | `npx @google/design.md lint` 在撰寫環境無法執行，尚未檢查 |
