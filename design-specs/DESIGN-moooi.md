---
version: alpha
name: 夜間開館 Night Museum
description: 一間晚上才開的美術館。每個主題是轉台上的一座建築模型，各住一個有自己壁紙、地毯、植物和燈的房間；把燈關掉，建築自己亮起來。
colors:
  primary: "#EFE8DA"
  night: "#04110F"
  malachite: "#0F3D36"
  brass: "#D9A04E"
  madder: "#9E2F3C"
  ink-day: "#0C332D"
  shade-day: "#EFE6D3"
  dot-label: "#04110FBD"
<<ROOMCOLORS>>
typography:
  body:
    fontFamily: '"Chocolate Classical Sans", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif'
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.85
  wordmark:
    fontFamily: '"Noto Serif TC", "Songti TC", serif'
    fontSize: 22px
    fontWeight: 200
    lineHeight: 1
    letterSpacing: 0.04em
  hint:
    fontFamily: '"Chocolate Classical Sans", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif'
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.4
  nav:
    fontFamily: '"Chocolate Classical Sans", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif'
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  lamp-label:
    fontFamily: '"Chocolate Classical Sans", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif'
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1
  dot-label:
    fontFamily: '"Chocolate Classical Sans", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif'
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1
  enter:
    fontFamily: '"Chocolate Classical Sans", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif'
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1
  sm:
    entrance-title:
      fontFamily: '"Noto Serif TC", "Songti TC", serif'
      fontSize: 50px
      fontWeight: 200
      lineHeight: 1.12
      letterSpacing: -0.035em
    room-title:
      fontFamily: '"Noto Serif TC", "Songti TC", serif'
      fontSize: 48.75px
      fontWeight: 200
      lineHeight: 1.12
      letterSpacing: -0.03em
    door-title:
      fontFamily: '"Noto Serif TC", "Songti TC", serif'
      fontSize: 56px
      fontWeight: 200
      lineHeight: 1.1
      letterSpacing: -0.03em
    note-title:
      fontFamily: '"Noto Serif TC", "Songti TC", serif'
      fontSize: 26px
      fontWeight: 200
      lineHeight: 1.25
    lead:
      fontFamily: '"Chocolate Classical Sans", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif'
      fontSize: 17px
      fontWeight: 400
      lineHeight: 1.65
    official:
      fontFamily: '"Chocolate Classical Sans", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif'
      fontSize: 16px
      fontWeight: 400
      lineHeight: 1.5
    figure:
      fontFamily: '"Belleza", "Chocolate Classical Sans", serif'
      fontSize: 25px
      fontWeight: 400
      lineHeight: 1.12
      letterSpacing: -0.01em
  xl:
    entrance-title:
      fontFamily: '"Noto Serif TC", "Songti TC", serif'
      fontSize: 144px
      fontWeight: 200
      lineHeight: 1.06
      letterSpacing: -0.035em
    room-title:
      fontFamily: '"Noto Serif TC", "Songti TC", serif'
      fontSize: 100.8px
      fontWeight: 200
      lineHeight: 1
      letterSpacing: -0.02em
    door-title:
      fontFamily: '"Noto Serif TC", "Songti TC", serif'
      fontSize: 144px
      fontWeight: 200
      lineHeight: 1.1
      letterSpacing: -0.03em
    note-title:
      fontFamily: '"Noto Serif TC", "Songti TC", serif'
      fontSize: 34px
      fontWeight: 200
      lineHeight: 1.25
    lead:
      fontFamily: '"Chocolate Classical Sans", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif'
      fontSize: 21.6px
      fontWeight: 400
      lineHeight: 1.65
    official:
      fontFamily: '"Chocolate Classical Sans", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif'
      fontSize: 19px
      fontWeight: 400
      lineHeight: 1.5
    figure:
      fontFamily: '"Belleza", "Chocolate Classical Sans", serif'
      fontSize: 34px
      fontWeight: 400
      lineHeight: 1.12
      letterSpacing: -0.01em
rounded:
  none: 0px
  focus: 2px
  pill: 50px
spacing:
  hairline: 1px
  figure-row: 2px
  door-edge: 3px
  enter-top: 22px
  enter-padding: 34px
  enter-height: 50px
  dot-hit: 44px
  lamp-hit-width: 120px
  lamp-hit-height: 92px
  sm:
    edge: 20px
    header-top: 16px
    footer-bottom: 10px
    text-bottom: 70px
  xl:
    edge: 51.84px
    header-top: 34px
    footer-bottom: 30px
    text-bottom: 117px
    text-column: 344px
    title-gap: 28.8px
    nav-gap: 30.24px
motion:
  doors-close:
    duration: 900ms
    delay: 0ms
    timingFunction: cubic-bezier(.215,.61,.355,1)
  door-title-in:
    duration: 600ms
    delay: 420ms
    timingFunction: ease-out
  door-subtitle-in:
    duration: 600ms
    delay: 670ms
    timingFunction: ease-out
  doors-hold:
    duration: 900ms
    delay: 0ms
    timingFunction: linear
  door-text-out:
    duration: 420ms
    delay: 0ms
    timingFunction: ease-in
  doors-open:
    duration: 1200ms
    delay: 0ms
    timingFunction: cubic-bezier(.455,.03,.515,.955)
  camera-arrive:
    duration: 2200ms
    delay: 120ms
    timingFunction: cubic-bezier(.215,.61,.355,1)
  first-arrive:
    duration: 2400ms
    delay: 0ms
    timingFunction: cubic-bezier(.215,.61,.355,1)
  lamp-room:
    duration: 900ms
    delay: 0ms
    timingFunction: cubic-bezier(.45,.05,.55,.95)
  lamp-building:
    duration: 900ms
    delay: 180ms
    timingFunction: cubic-bezier(.45,.05,.55,.95)
  viewpoint:
    duration: 1500ms
    delay: 0ms
    timingFunction: cubic-bezier(.645,.045,.355,1)
  roof-lift:
    duration: 1300ms
    delay: 200ms
    timingFunction: cubic-bezier(.645,.045,.355,1)
  ui-fade:
    duration: 500ms
    delay: 0ms
    timingFunction: ease
  reduced-fade:
    duration: 200ms
    delay: 0ms
    timingFunction: linear
components:
  page:
    backgroundColor: "{colors.night}"
    textColor: "{colors.primary}"
    typography: "{typography.body}"
  wordmark:
    textColor: "{colors.primary}"
    typography: "{typography.wordmark}"
    padding: 11px
  header-hint:
    textColor: "{colors.primary}"
    typography: "{typography.hint}"
  entrance-title:
    textColor: "{colors.primary}"
    typography: "{typography.xl.entrance-title}"
  room-title:
    textColor: "{colors.primary}"
    typography: "{typography.xl.room-title}"
  room-title-day:
    backgroundColor: "{colors.park.wall}"
    textColor: "{colors.ink-day}"
    typography: "{typography.xl.room-title}"
  text-column:
    typography: "{typography.body}"
    width: "{spacing.xl.text-column}"
  figure:
    typography: "{typography.xl.figure}"
  note-title:
    typography: "{typography.xl.note-title}"
  enter:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.ink-day}"
    typography: "{typography.enter}"
    rounded: "{rounded.pill}"
    height: "{spacing.enter-height}"
    padding: "{spacing.enter-padding}"
  lamp-switch:
    typography: "{typography.lamp-label}"
    width: "{spacing.lamp-hit-width}"
    height: "{spacing.lamp-hit-height}"
  story-dot:
    backgroundColor: "{colors.primary}"
    size: "{spacing.dot-hit}"
  story-dot-label:
    backgroundColor: "{colors.dot-label}"
    textColor: "{colors.primary}"
    typography: "{typography.dot-label}"
    rounded: "{rounded.none}"
  floor-nav:
    typography: "{typography.nav}"
  portrait-text-ground:
    backgroundColor: "{colors.night}"
    textColor: "{colors.primary}"
  portrait-text-ground-day:
    backgroundColor: "{colors.shade-day}"
    textColor: "{colors.ink-day}"
  focus-ring:
    backgroundColor: "{colors.brass}"
    rounded: "{rounded.focus}"
  focus-ring-day:
    backgroundColor: "{colors.madder}"
  door-title:
    textColor: "{colors.primary}"
    typography: "{typography.xl.door-title}"
  door-edge:
    backgroundColor: "{colors.brass}"
    width: "{spacing.door-edge}"
  favicon:
    backgroundColor: "{colors.malachite}"
<<ROOMCOMPONENTS>>
---

# 夜間開館 Night Museum

## Overview

一間晚上才開的美術館。每個主題是一座建築模型，放在黃銅鑲邊的轉台上，住進一個完整佈置過的房間：滿版壁紙、圓地毯、一盞特製的燈、鏡頭前幾片失焦的大葉子。

**整個作品只押一個動作：把燈關掉，建築自己亮起來。** 每個房間亮的方式不同，而且那個不同要說出一件關於這座建築的事。

適合 3 到 7 個有實體、有數字可查的主題（建築、工程、器物）。不適合長文、即時資訊、大量並列的清單，也不適合沒有形體可做成模型的抽象題目。

### 本文件怎麼讀

| 標記 | 意思 |
|---|---|
| 【實作】 | 值取自 `index.html`，照做即可。沒標記的數值都屬於這一類 |
| 【推導】 | HTML 裡沒有，是依同一套規則延伸的建議 |
| 【已知缺陷】 | HTML 裡確實存在的問題。新作品要修掉，不要照抄 |

程式碼區塊除非另註「偽碼」或【推導】，都是從 `index.html` 原樣節錄。3D 長度單位是場景單位，不是像素；角度未註明時是弧度。

### 核定與來源

- **參考實作：** 同資料夾 `index.html`，單一檔案，字型與 three.js r160（全域 `THREE` 版）都內嵌。它是唯一標準；`spec.md` 是寫程式之前的計畫。
- **參考來源：** Moooi，*A Life Extraordinary*。取用的觀念是「場景是佈置過的房間」「燈是互動」「轉場是劇場」。
- **來源限制：** 只讀過原站的程式，沒有看過實際畫面。模型、壁紙、燈具、配色和文字都是本作自訂，沒有使用原站素材。

`spec.md` 與 HTML 不一致的地方，一律採 HTML：

| 項目 | `spec.md` | HTML（採用） |
|---|---|---|
| 標題出現時機 | 門關上之後 | 關門開始後 420ms 就進場，與關門重疊 |
| 指到燈時的預覽 | 暗 25% | 暗 28% |
| 屋頂掀開 | 1500ms | 1300ms，延遲 200ms |
| 內文字級 | 16–17px | 16px |
| 沒有 WebGL | 內嵌各房靜態圖 | 只有掛載點，圖不存在【已知缺陷】 |
| 文字對比 | 兩種燈光下都達 4.5:1 | 霧室與樹門的牆色不足（見 Colors） |

### 最小重建順序

1. 照 Layout 搭 HTML 層與 CSS，用假背景確認六個畫面的文字位置。
2. 建渲染器、後製、一個房間（牆、護牆板、地板、地毯、台座、燈、前景葉）。先不放模型，**空房間就要好看**。
3. 做一座模型，加上 `glows`，把開燈與關燈兩個狀態調到都成立。
4. 接上燈、轉台、三個視點。
5. 接上門和手勢，再複製到其餘房間。
6. 跑文末驗收清單。

## Colors

三種礦物顏料加中性色。房間之間的差別是**光打在哪一種顏料上**，不是再加一個色相。

### 基本色

| Token | 名稱 | 何時用 | 何時不用 |
|---|---|---|---|
| `primary` #EFE8DA | 骨白 | 深色房間的所有文字、圓點、入館鍵底 | 不放在黃銅或白晝房間上當文字 |
| `night` #04110F | 夜 | 頁面底、深色遮罩、載入前畫面 | 不用純黑 #000 代替 |
| `malachite` #0F3D36 | 孔雀石 | 序廳與夜路的底色家族、葉子、圖示底 | 不當小字顏色疊在深房間 |
| `brass` #D9A04E | 黃銅 | 燈、欄杆、台座鑲邊、門縫、焦點框 | 不當內文色，不放在淺牆上當文字 |
| `madder` #9E2F3C | 茜紅 | 地毯、巨蛋房、白晝房的焦點與滑過色 | 不放在深色房間當文字（對 `night` 只有 2.68） |
| `ink-day` #0C332D | 白晝墨 | 白晝房間文字、入館鍵文字 | 只在 `body.day` 或骨白底上使用 |
| `shade-day` #EFE6D3 | 白晝遮罩 | 白晝房間的文字底與字影 | 不當牆色 |
| `dot-label` | 夜 74% | 圓點標籤底 | 不擴大成面板 |

### 六個房間

| 群組 | 房間 | 牆 | 紋 A／B | 地板 | 地毯底／紋 | 霧 | 台座 |
|---|---|---|---|---|---|---|---|
| `hall` | 序廳 | #0C332D | #174A40／#23594C | #0A1F1B | #7A2330／#C58A44 | #061A16 | #0E2F29 |
| `green` | 霧中八室 | #5F8F80 | #76A293／#82AD9E | #35594F | #3F7566／#CFD8C8 | #9DBCB0 | #E9ECE1 |
| `gate` | 樹門之下 | #9A6425 | #B47A32／#7F4E19 | #4A2B10 | #6F3F16／#E0B368 | #B98440 | #6B3B15 |
| `road` | 夜行高架 | #0A2622 | #15403A／#1D5147 | #061512 | #0C2F2A／#2B6557 | #061714 | #0E2F29 |
| `dome` | 藺草月亮 | #7C2430 | #932F3B／#A8483F | #3A1015 | #5C1A23／#D09A55 | #4D141C | #3D1016 |
| `park` | 一百零八盞 | #E6DCC6 | #D7C9AB／#D6B0A0 | #C9B48F | #EEE4CF／#D9C49B | #EFE6D3 | #F3EAD8 |

配色規則：紋樣與牆色只差一點明度，遠看是布料，近看才讀得出圖案。六間裡只有一間是白晝，它是節奏上的換氣，不要做第二間。

### 材質與光的固定色

| 用途 | 色值 |
|---|---|
| 共用樹葉／樹幹 | #2F6B58 #24594B #3D7C62 #1C4A3F／#5B4630 |
| 人偶（隨機四選一） | #9E2F3C #EFE8DA #1A2F2B #D9A04E |
| 白色建材 | #F6F2E9 #F3ECDD #F8F3E8 #E9E0CD |
| 木與編材 | #C98F4B #D8AD68 #EAC98D |
| 室內暖光（發光色） | #FFB75C #FF9D3C #FFB861 #FFC06A #FFC36B #FFA64D #FFC774 |
| 車頭燈／車尾燈 | #FFF0CC／#FF2A3A |
| 燈泡底色／發光色 | #FFF1D8／#FFC67D |
| 前景葉 | 闊葉 #174C40（黃銅房 #5A3A12）、蕨 #3A7A62（霧室 #2A6352）、燈心草 #123F37（茜紅房 #4E1A1A） |

各房的主光、補光、輪廓光、半球光色值在 Components「房間設定表」。

### 對比

以下是 **token 平塗計算值**，未含燈光、暗角、紋樣混色與顆粒。撰寫本文件時沒有做畫面取樣；驗收仍須用截圖取樣文字周圍的實際像素。

| 文字／底 | 牆 | 紋 A | 紋 B | 使用限制 |
|---|---|---|---|---|
| 骨白／序廳 | 11.28 | 8.24 | 6.61 | 可直接放字 |
| 骨白／霧中八室 | **3.01** | **2.34** | **2.05** | 內文不可直接壓牆。大標 h2 對牆底剛過 3:1，壓到紋樣就不足 |
| 骨白／樹門之下 | **4.08** | **2.99** | 5.73 | 內文不可直接壓牆 |
| 骨白／夜行高架 | 13.12 | 9.43 | 7.42 | 可直接放字 |
| 骨白／藺草月亮 | 8.00 | 6.36 | 4.70 | 可直接放字 |
| 白晝墨／一百零八盞 | 10.10 | 8.40 | 6.93 | 可直接放字 |

【已知缺陷】橫式畫面的文字欄沒有任何底，霧室與樹門開燈時內文不足 4.5:1。

【推導】修正方式是在文字側加一道由畫面邊緣淡出的 `night` 漸層，放在 `.room` 的 `::before`，不可做成有邊界的面板。平塗計算上，霧室至少 40%、樹門至少 24% 才能讓最淺的紋樣達標；實作請用 55% 起跳，再以截圖取樣確認。白晝房不需要。

| 其他配對 | 比值 | 限制 |
|---|---|---|
| 入館鍵：`ink-day`／`primary` | 11.28 | 無 |
| 圓點標籤：骨白／夜 74% 疊純白 | 6.95（最差情況） | 不可再降透明度 |
| 直式文字底：骨白／夜 90% 疊純白 | 12.32（最差情況） | 無 |
| 直式白晝底：`ink-day`／遮罩 90% 疊純黑 | 8.88（最差情況） | 無 |
| 門中央字：霧室／樹門（中心遮罩 93%） | 6.87／6.22（最淺或最不利紋樣） | 遮罩不可省 |
| 黃銅／序廳牆 | 5.95 | 可當滑過色 |
| 黃銅／夜行高架牆 | 6.92 | 可當滑過色 |
| 黃銅／藺草月亮牆 | **4.22** | 只給焦點框或大字 |
| 黃銅／霧室牆、樹門牆 | **1.59、2.15** | 【已知缺陷】滑過色與焦點框都看不清。【推導】焦點改成 2px 骨白加外圈 2px `night` |
| 茜紅／白晝牆、紋 A、紋 B | 5.27、**4.39**、**3.62** | 只用在滑過與焦點，不當內文 |
| 骨白／黃銅 | **1.90** | 禁用 |
| `ink-day`／`night` | **1.40** | 禁用。關燈時文字必須切回骨白 |

## Typography

三種字，各做一件事：Noto Serif TC 200 是館名與展間名，Chocolate Classical Sans 是說明，Belleza 是數字與拉丁字。HTML 裡的縮寫 `NST`、`CCS`、`Blz` 依序是這三種。

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Belleza&family=Chocolate+Classical+Sans&family=Noto+Serif+TC:wght@200&display=swap">
```

參考實作把三種字做成**子集**後以 WOFF2 base64 內嵌（`font-display:block`）。改任何一個字都要重做子集，否則新字會掉到系統字。

`sm` 是 375×812 的換算值，`xl` 是 1440×900。實作請用算式：

| Token | 橫式 CSS | 直式 CSS | 用途 |
|---|---|---|---|
| `entrance-title` | `clamp(50px, min(10vw, 19vh), 144px)`／1.06 | 同左，行高 1.12，逗號後斷行 | 序廳標題，橫排置中 |
| `room-title` | `clamp(64px, min(7vw, 12.4vh), 118px)`／1，**直排** | `clamp(42px, 13vw, 64px)`／1.12，橫排 | 展間名，像館外的掛軸 |
| `door-title` | `clamp(56px, 10vw, 144px)`／1.1 | 同左 | 門上的展間名 |
| 門副標 | `clamp(17px, 1.5vw, 22px)`，上距 1em | 同左 | 建築正式名稱 |
| `lead` | `clamp(17px, 1.5vw, 22px)`／1.65 | 同左 | 序廳兩句話 |
| `official` | 19px／1.5；拉丁名 20px 另起一行 | 16px，拉丁名同行 | 正式名稱 |
| `body` | 16px／1.85 | 16px／1.7 | 說明與筆記 |
| `figure` | 數字 34px／1.12，單位 16px／1.3 | 25px，單位 15px | 數字列 |
| `note-title` | 34px／1.25 | 26px | 視點筆記標題 |
| `wordmark` | 22px，字距 .04em | 20px | 左上館名 |
| `dot-label` | 15px | 14px | 圓點標籤 |

- 大字用 200 的細字重，靠尺寸取得份量。不加粗、不加描邊。
- 字距：標題 −.02 到 −.035em，只有館名是正字距。
- 數字與單位以 baseline 對齊，間距 .5em（直式 .3em）。
- 段落用 `text-wrap: pretty`。不做全大寫小標。
- 序廳文字疊在場景上，所以帶 `night` 字影：標題 `0 0 50px` 75%，內文 `0 0 18px` 95% 加 `0 0 4px` 60%。

## Layout

### 視窗就是舞台

頁面不捲動。`html, body` 高 100%、`overflow:hidden`、`overscroll-behavior:none`。六個畫面用雜湊網址切換：無雜湊是序廳，其餘 `#green #gate #road #dome #park`，首尾相接。

由後到前的層：

| 層 | 元素 | z | 說明 |
|---|---|---|---|
| 1 | `#gl` canvas | — | 整個 3D 房間，`aria-hidden` |
| 2 | `#catch` | — | 透明，接拖曳與滑動，`touch-action:none` |
| 3 | `.room` 文字、`.dot` 圓點 | 3 | `.room` 本身 `pointer-events:none` |
| 4 | 頁首、燈鈕、頁尾 | 4 | 同上，只有連結與按鈕可點 |
| 5 | `#doors` 兩片門 | 20 | 在 `#stage` 外面，不受舞台縮放影響 |

`#stage` 包住 1 到 4，手勢回饋時整體縮放。

### 橫式展間

- 邊距 `--edge: clamp(20px, 3.6vw, 60px)`。
- 展間名與文字欄並排、**底部對齊**，距底 `clamp(92px, 13vh, 132px)`，兩者間距 `clamp(18px, 2vw, 34px)`。
- 文字欄寬 `min(21.5rem, 27vw)`，1440px 時是 344px。
- 文字左右輪流：左、右、左、右、左。在右側時改 `row-reverse`，展間名永遠貼外緣。
- 模型不在正中央。鏡頭用 `setViewOffset` 平移畫面寬的 **13.5%**，讓模型靠向文字的另一側。
- 內容順序：展間名 → 正式名稱 → 一段說明 → 數字列。文字欄約占畫面寬四分之一，其餘全給房間。
- 頁首距頂 `clamp(16px, 2.6vw, 34px)`：左館名、右提示。頁尾距底 `clamp(14px, 2.3vw, 30px)`：左各館名、右「下一間」。

### 序廳

置中直列，上內距 `clamp(92px, 14.5vh, 150px)`：標題、兩句話、入館鍵。五座模型縮到 .36 倍，排在同一張轉台上，中心半徑 4.05，每座相隔 72°。模型群下移畫面高的 20%（直式 17%）。沒有燈鈕、圓點和右上提示。

### 直式（寬 ÷ 高 < .82）

由 JS 判斷並加上 `.port`。

- 模型在上：畫面上移 20%，拉近視點時補到 23%。
- 文字在下：底部 56% 是遮罩漸層，透明 → 26% 處 90% → 底部 97%。
- 展間名改橫排，內文左右各 20px，距底 `70px + safe-area`。
- 數字列改橫向換行，間距 2px／16px。
- 頁尾只留各館名並平均分布，每個至少 44px 寬；「下一間」隱藏。
- 看筆記時隱藏展間名，把高度讓給筆記。

### 其他斷點

| 條件 | 改變 |
|---|---|
| 高 ≤ 640px 且寬高比 ≥ .82 | 內文 15px／1.6，欄寬 `min(24rem, 36vw)`，h2 `clamp(40px, 13vh, 70px)`，h1 `clamp(40px, 17vh, 90px)`，數字 24px，文字距底 70px，隱藏右上提示 |
| 寬 ≤ 1100px 且寬高比 ≥ .82 | 「下一間」只留箭頭 |

【已知缺陷】「回到全景」約 35px 高，橫式頁尾連結約 43px 高。【推導】新作品把兩者的可點高度補到 44px。寬 1100px 以下的箭頭鈕也沒有可讀名稱，請加 `aria-label`。

### 完整樣式

以下是參考實作的 CSS（不含 `@font-face`）。與上面的說明衝突時以此為準。

```css
<<SRC 14-121>>
```

### HTML 骨架

```html
<body data-room="0">
<div id="stage">
  <div id="poster" role="img" aria-label="…"></div>
  <canvas id="gl" aria-hidden="true"></canvas>
  <div id="catch"></div>
  <header class="ui"><a href="#" data-go="0">館名</a><p>拖曳模型可以轉動</p></header>
  <main class="ui">
    <section class="room c on"><div class="in"><h1>…</h1><p>…</p><button id="enter" type="button">入館</button></div></section>
    <!-- 每個主題一間；class l = 文字在左，r = 文字在右 -->
    <section class="room l"><div class="in">
      <h2>展間名</h2>
      <div class="col">
        <p class="of">正式名稱 <span class="num">Latin Name</span></p>
        <p class="txt">說明</p>
        <p class="fig"><span><b>8</b>個量體</span></p>
        <div class="note" hidden><h3>視點名</h3><p>筆記</p></div><!-- 共三則 -->
        <button class="back" type="button">回到全景</button>
      </div>
    </div></section>
  </main>
  <div id="dots" class="ui"></div>
  <button id="lamp" class="ui" type="button" hidden><i></i><span>關燈</span></button>
  <footer class="ui"><nav class="floors" aria-label="展間"><a href="#green" data-go="1">…</a></nav>
    <button id="next" type="button"><span>往下走</span><svg viewBox="0 0 13 24" fill="none" stroke="currentColor" stroke-width="1.2" aria-hidden="true"><path d="M6.5 0v22M1 17l5.5 6 5.5-6"/></svg></button></footer>
</div>
<div id="doors" hidden><canvas id="dl"></canvas><canvas id="dr"></canvas><div><p id="dt"></p><p id="ds"></p></div></div>
<p id="live" aria-live="polite"></p>
</body>
```

【已知缺陷】`.note` 的內容只在按鈕可見時才該出現「回到全景」，但該按鈕在全景狀態也看得到，按下去沒有變化。【推導】加上 `.back{display:none}` 與 `.noted .back{display:inline-block}`。

## Elevation & Depth

深度全部來自真的 3D 房間、光和景深。介面層不疊陰影，唯一例外是入館鍵：`3px 3px 14px rgba(0,0,0,.35)`，滑過時下沉 2px、影子縮成 `2px 2px 7px rgba(0,0,0,.4)`。

### 房間的構造

所有房間共用同一副骨架，由外到內。y 向上，鏡頭在 +z。

| 順序 | 物件 | 幾何 | 材質 |
|---|---|---|---|
| 1 | 牆 | 半徑 23、高 46 的圓柱內面，弧長 216°，中心 (0, 24, 3)，開口朝鏡頭 | 壁紙貼圖重複 9×5，粗糙 .82 |
| 2 | 護牆板 | 半徑 22.8、高 2.2 | 牆色 ×.62（白晝房 ×.86），粗糙 .7 |
| 3 | 欄杆 | 半徑 22.7、高 2.2 處，截面 .1×.1 | 黃銅，粗糙 .35、金屬 .8 |
| 4 | 地板 | 半徑 95 圓面 | 木拼貼圖重複 20×20，粗糙 .42、金屬 .05 |
| 5 | 地毯 | 半徑 10.6（序廳 11.5、白晝房 13.7），厚 .07 | 圓形貼圖，粗糙 .98 |
| 6 | 台座 | 上半徑 6.55、下 6.25、高 .86，中心 y .5；底腳半徑 5.9／6.1、高 .12 | 台座色，粗糙 .38 |
| 7 | 鑲邊 | 半徑 6.6、厚 .05，y .955 | 黃銅，粗糙 .3、金屬 .9 |
| 8 | 轉台 | 原點 y 1.02，蓋板半徑 6.5、厚 .1 | 台座色，粗糙 .5；模型放在上方 .08 |
| 9 | 燈 | 見 Components | 垂直吊線伸出畫面 |
| 10 | 光錐 | 上半徑 1、下 6.4 的開口圓柱，從燈到 y .5 | 加色混合，只有邊緣漸隱，沒有實體感 |
| 11 | 前景葉 | 三株，掛在**鏡頭**上，z 為 −11、−9、−7.5 | 雙面，刻意落在景深之外 |

- **木地板：** 1024 貼圖分 8 欄 × 4 列，隔欄錯開半塊；每塊明度乘 .8 到 1.22 的亂數，塊間留 2px 縫，每塊再畫 7 條 7% 黑的直紋。
- **地毯：** 底色滿圓，在半徑 .975／.93／.72／.695 處畫 10／3／3／7px 的圈，內外圈之間放 44 個放射紋樣。紋樣隨房間換：一般是枝葉，路是同心弧，巨蛋是交叉編條。白晝房只有淡圈，因為上面要放真的計數物件。
- 一座模型的占地要收在半徑 6.35 到 6.4 的圓盤內，最高約 4.5。

### 光

一間房恰好六個來源：半球光、投影主光、補光、輪廓光、燈的點光、環境貼圖。主光是唯一在開燈時投影的燈。

- 主光 `SpotLight(…, 0, .6, .75, 0)`：半影 .75、不衰減、瞄準 (0, 1.2, 0)，陰影 2048²、near 4、far 42、bias −.0006、normalBias .025、radius 3.2。
- 環境貼圖是四片發光板臨時搭的攝影棚，再經 PMREM 模糊 .03。黃銅要有東西可反射，少了它金屬會變黑。

```js
<<SRC 681-685>>
```

**關燈不是把畫面調暗，是兩條曲線交叉。** `S.L` 是房間光 1 → 0，`S.G` 是建築光 0 → 1，而且晚 180ms 起步。剩下的微光順序很重要：主光幾乎歸零、補光留 22%、輪廓光留 34%，所以建築熄燈後仍有剪影。

```js
<<SRC 716-725>>
```

每座模型用同一種資料結構登記會亮的東西：

```js
<<SRC 297-298>>
```

`glows` 是 `{材質, 開燈強度, 關燈強度}`，`lights` 是關燈後才亮的點光。常用範圍：開燈 .02 到 .35，關燈 1.15 到 2.4；燈籠 3.4、路燈 4.5、車燈 7 是刻意的亮點。

### 鏡頭

- 垂直視角 26°，near .5、far 220。這是展示櫃的長焦感，不要改成 45° 以上。
- 距離由畫面決定：模型房要裝得下寬 21.5、高 12.6；直式寬 13.4、高 17；序廳寬 18.4、高 11.6，直式 13.4、11.6。
- 每個視點只有四個數：方位 `az`、仰角 `el`、距離倍率 `d`、注視點 `f`。
- 轉的是**轉台**，不是鏡頭。壁紙不動，模型轉，才像在看展品。

```js
<<SRC 706-715>>
```

### 後製

順序固定。全部手寫著色器，不依賴 EffectComposer。

1. 場景畫進 HalfFloat、4 倍多重取樣的目標，附深度貼圖。
2. 泛光：取亮部（門檻 .72 到 1.5），縮四次、放大四次，每次 ×.9。
3. 環境遮蔽：半解析度，14 個取樣，再做保邊模糊。模型的重量主要來自這一步。
4. 近景虛化：只抓距離 16 以內的東西（就是前景葉），四分之一解析度做高斯模糊後疊回。**遠處不虛化。**
5. 合成：遮蔽 → 近景 → 泛光 → 暗角 → ACES（曝光前乘 .62）→ 飽和 1.07 → sRGB → 顆粒 ±1.1%。

| 參數 | 開燈 | 關燈 |
|---|---|---|
| 泛光強度 | .4（霧室 .2、白晝 .16） | .62 |
| 暗角 | .62（霧室 .3、白晝 .16） | .62（霧室與白晝 .6） |
| 曝光 | 房間設定 `exp` | `exp` × 1.12 |

霧的近端是鏡頭距離 +8，遠端 +58（霧室與白晝房 +62）。

```js
<<SRC 580-630>>
```

`renderPost` 的四個引數由 `draw()` 傳入：

```js
<<SRC 741-744>>
```

### 效能降級

像素倍率上限：橫式 1.75、直式 2。連續 24 個畫格平均超過 40ms 時降為 1，動態改為每 66ms 更新一次；超過 140ms 時停止環境動態。只在有變化時重畫（`dirty` 計數）。模型在第一次進房時才建立；序廳會一次建立全部。

## Shapes

- 介面幾乎沒有形狀：文字、1px 線、圓點。圓角只有入館鍵（50px 膠囊）和焦點框（2px）。圓點標籤是直角。
- 沒有卡片、外框、面板、分隔線。資訊靠位置分組。
- 圓是這間館的母題：地毯、台座、轉台、光錐、圓點。方正的建築放在圓盤上才顯得像展品。

### 共用建模工具

所有形體都由程式產生，沒有外部模型或圖片。亂數一律用固定種子，每次開啟都一樣。

```js
<<SRC 221-226>>
<<SRC 262-278>>
```

`sweep` 沿一串點拉出任意截面（橋面、護欄、步道、溜滑梯）；`taper` 是由粗到細的管子（樹柱、枝條、鞦韆架）。大量重複的東西用 `InstancedMesh`，靜態零件依材質合併成一個幾何。

共用點景：樹是五顆擾動過的二十面體疊成一團加細樹幹；人是一根錐柱加一顆球，高約 .16。人的作用是給尺度，每座模型放 40 到 95 個，不做表情與姿勢。

### 建築怎麼畫：八條規則

1. **先抓一個結構真相。** 八個量體、分枝的柱、跨河的橋、上下交錯的編織、輪椅能上的坡。模型要在五步外就認得出那一點，其他細節服從它。
2. **能數的就真的數。** 文案寫 2,360 個攤位，模型裡就是 2,360 個實體。數字與物件對不上，這個作品就不成立。
3. **比例同一把尺。** 高度依實際公尺換算，不為了好看拉高單一棟。
4. **材料只有四種：** 骨白建材、木或編材、黃銅、玻璃（發光面）。綠與紅只給植物與點景。
5. **表皮要有厚度。** 網、格柵、肋條離開內核一段距離，關燈後才會透出來。
6. **沒蓋好的用線。** 已完工是實體，未完工是骨白或淡金的輪廓線（透明度 .75 到 .9），不要做成半透明實體。
7. **每座都要有一個能掀開或湊近的內部。** 屋頂抬起 3.4 到 3.6，內部物件只在抬起時才顯示。
8. **底盤是場地。** 半徑 6.35 到 6.4，放鋪面、草地、樹與人，不要讓建築直接站在空盤上。

地形、位置與次要細節是示意，文案要說明白。

### 五座模型的作法

這是規則的示範，也是重建本作時的數值。換主題時沿用作法，**不要搬走模型本身**。

**1. 綠美圖：八個罩著網的盒子**

- 1 單位 = 10.9 公尺（倍率 .092）。八個量體 `[高, 寬, 深, x, z, 旋轉]`：`[48,30,26,-.35,-1.95,.05] [40,26,26,2.35,-2.15,-.07] [33,26,28,-3.1,-1.75,.1] [28,28,25,2.75,.45,.06] [24,27,25,-2.85,.85,-.06] [20,28,27,.05,.75,.03] [16,29,21,-1.45,3.2,.09] [12,31,22,1.75,3.05,-.05]`，前三項是公尺。
- 量體底部離地 4.2、5、6 公尺輪替，每個用 4×4 根半徑 .022 的細柱撐起。
- 內核各邊縮 .1，貼一張兩層樓的玻璃貼圖（窗格、書架、樓板亮帶），同一張當發光貼圖，色 #FFB75C，.1 → 1.5。
- 外皮是四片平面，貼菱形網貼圖（粗線 12px、細線 9px 交錯，透明底），`depthWrite:false` 且最後畫。每面挖 0 到 2 個窗洞，洞口加 .1 深的框。
- 外皮高出屋頂 .1，屋頂放 5 到 9 棵樹；最高的一座不放。

**2. 會展：樹門、東館、只有輪廓的西館**

- 樹門在 x −1.35，寬 2.3、長 7.6、高 2.55。兩排各五根柱，半徑 .125 → .085；約 1 高處各分出 8 根外枝（半徑 .5 與 .78 交錯）和 4 根內枝，用二次貝茲曲線接上屋簷。
- 屋簷是 39 × 12 條格柵加對角斜條。木色 #C98F4B，關燈時自體發光 #FF9D3C 到 .42，並在樹根 y .45 放一盞點光（強度 16），光才會從根部往上爬。
- 東館 5.05 × 5.7 × 1.15：玻璃盒（透明度 .5）外加密集立鰭；屋頂是 7 片鋸齒弧殼，殼間留採光縫（.1 → 1.7），可抬 3.4。
- 攤位 40 × 59 = 2,360，每兩排靠近形成走道，六色隨機。
- 西館用 `LineSegments` 畫，骨白、透明度 .75。

**3. 東豐：等高線地形上的高架**

- 地形是高度函數加 110 × 220 的極座標網格；河道由正弦曲線壓低。等高線**畫在著色器裡**，間距 .115，每五條加粗，用 `fwidth` 保持線寬。

```js
<<SRC 405-413>>
<<SRC 416-422>>
```

- 路是八點 Catmull-Rom 曲線，等距取 261 點；東側 5.5／9.6 是實體，其餘畫輪廓。
- 實體橋面寬 .47，下緣收窄；加深色路面、兩側護欄、中央分隔、兩條發光邊線。單柱橋墩每 11 點一根，頂上有倒梯形帽梁。
- 曲線低於山體時自動放隧道口：拱形洞、厚 .3、洞內一片 #020807 黑。
- 34 輛車各有車頭與車尾燈，一輪約 62 秒，只跑已通車段。路燈每 6 點一盞，左右交錯。
- 這間房沒有轉台蓋板，地形自己就是底，並抬高 .34。

**4. 巨蛋：真的一上一下的編織**

- 平面是超橢圓，半軸 5.35 與 4.45、指數 2.35；高 2.35，屋緣用 `cos(2a)`、`cos(3a)` 做出起伏；牆身先外鼓再收。
- 兩個方向各 54 條編條，每條繞 .62 弧度。關鍵是偏移量 `amp × 方向 × cos(π(u+v))`，`u`、`v` 是兩組編條的序號座標，於是每個交會點輪流上下。只把兩層管子疊在一起是假的，近看就穿幫。

```js
<<SRC 463-475>>
```

- 屋頂用同一公式，兩向各 46 條，往中心收細 .115 → .03，中央留 16% 的孔。
- 編織後面有一圈發光鼓（.1 → 1.25）。中央點光會投影（強度 2.6、陰影 1024²），關燈時把編紋投到房間牆上。
- 座位 26 排、28 區，合計 15,500，最後一排吃掉四捨五入的餘數。

**5. 美樂地：數得完的地毯**

- 小丘上一條 1.75 圈的螺旋坡道，半徑 2.75 → .78，升高 1.5，兩側扶手，頂端觀景台加茜紅錐頂。
- 與地面齊平的轉盤（附輪椅使用者）、三種座椅的鞦韆、溜滑梯、二十面體攀爬架、一圈採光的白色公廁。
- 地毯上 253 棵樹、707 顆扁圓石、108 盞燈籠，用黃金角 2.399963 排在半徑 7.7 到 13.1 的環上，三類依比例穿插。關燈時燈籠 .35 → 3.4，一起亮。

### 壁紙

每間一種，紋樣來自建築本身。畫在 1024² 的 canvas 上且**四邊無縫**，牆上重複 9×5，門上也用同一張。

| 房間 | 紋樣 | 作法 |
|---|---|---|
| 序廳 | 散落的枝葉 | 9 支隨機角度的枝條 |
| 霧室 | 菱形網裡長枝葉 | 4 欄、錯位半格，線寬 7 |
| 樹門 | 七叉的樹 | 3×3 錯列，枝端放橢圓葉 |
| 夜路 | 等高線與虛線路 | 7 帶、每帶 6 條，首條粗 9 加虛線 |
| 巨蛋 | 編蓆 | 8×8 橫直交替，每格 6 條 |
| 白晝 | 遊具圖案 | 4×4，弧、輪、鞦韆、溜滑梯，隨機轉 90° |

```js
<<SRC 545-555>>
```

### 前景植物

三種：闊葉、蕨、燈心草。左下與右下各一株，第三株由上方倒垂並左右輪替。縮放 1.45／1.2／.95，再乘 `−z／9`；直式縮到 .62，拉近視點時縮到 .8 並往外退。葉子要被畫面切掉，不要完整露出。

```js
<<SRC 645-656>>
```

## Motion & Micro-interaction

### Token

| Token | 什麼在動 | 做法 |
|---|---|---|
| `doors-close` | 兩片壁紙門 | `translateX(±101%)` → 0 |
| `door-title-in`／`door-subtitle-in` | 門上文字 | 下方 3vw 升起並淡入 |
| `doors-hold` | 門關著 | 任何輸入可提早結束 |
| `door-text-out` | 門上文字 | 往上 3vw 淡出 |
| `doors-open` | 兩片門 | 退到 ±101% 並放大到 1.6，原點在外緣 |
| `camera-arrive` | 鏡頭與轉台 | 距離 1.35 → 1，轉台回正 .7 弧度（約 40°） |
| `first-arrive` | 首次載入 | 同上，但只走六成幅度 |
| `lamp-room`／`lamp-building` | 房間光／建築光 | smoothstep，建築晚 180ms |
| `viewpoint`／`roof-lift` | 鏡頭／屋頂 | easeInOutCubic；屋頂落下時不延遲 |
| `ui-fade` | 介面 | 換房時淡出淡入 |
| `reduced-fade` | 減少動態時的全部切換 | 淡出 200ms、換房、淡入 200ms |

`camera-arrive` 與 `viewpoint` 等在 JS 裡是多項式緩動，上面的 `cubic-bezier` 是最接近的 CSS 寫法。

### 換房時間軸

| 時刻 | 發生什麼 |
|---|---|
| 0 | 介面淡出；用目的地的壁紙畫好兩片門，開始關門 |
| 420ms | 展間名升起 |
| 670ms | 正式名稱升起 |
| 900ms | 門關緊。換房間、燈重設為開、鏡頭退到 1.35 |
| 900–1800ms | 停住。點擊、滾輪、觸碰、空白鍵、Enter、↑↓ 都會立刻往下走 |
| 1800ms | 開門，文字淡出 |
| 1920ms | 鏡頭開始推進，轉台轉回 |
| 2420ms | 介面回來 |
| 3000ms | 門收掉，可以再次操作 |
| 4120ms | 鏡頭停穩 |

3D 建模若耗時，會發生在門關緊之後，所以看不到卡頓。關門的 900ms 內還不能跳過。

```js
<<SRC 769-781>>
```

**門的畫法：** 每片半個視窗寬加 1px，壁紙磚 520px（直式 330px），左片鏡像，所以中縫兩側對稱；加一道往外緣變暗的漸層，再以中縫為圓心鋪放射遮罩（93% → 72% → 0）讓字清楚，最後中縫畫 3px 黃銅。白晝房的門用白晝墨。

```js
<<SRC 768-768>>
```

### 手勢

| 動作 | 觸發 | 狀態變化 | 觸控 | 減少動態 |
|---|---|---|---|---|
| 換房 | 滾輪累積 240px；停 180ms 歸零 | 走上面的時間軸 | 垂直滑動放開時 ≥ 64px，上滑往下一間 | 200ms 淡出淡入 |
| 未達門檻的回彈 | 滾輪或滑動中 | 舞台 `scale(1 + m/5)`、透明度 `1 − .8|m|`；m 上限滾輪 .5、觸控 .4，每格追 25% | 同左 | 無 |
| 轉轉台 | 水平拖曳，超過 7px 才鎖定方向 | 旋轉 = 位移 ÷ min(寬, 1100) × 3.4 弧度；放開後每格慣性 ×.92 | 水平拖曳 | 跟手，但沒有慣性 |
| 燈的預覽 | 滑鼠移到燈上且燈開著 | 房間光暗 28%、建築光先亮一點，每格追 16% | 無，直接點 | 保留 |
| 開關燈 | 點燈或按 L | 900ms 交叉；文字「關燈」⇄「開燈」；白晝房在 380ms 時換文字色 | 點燈 | 200ms 線性 |
| 看視點 | 點圓點 | 鏡頭飛過去；說明換成該筆記，位置不變；圓點全部收起；焦點移到「回到全景」 | 點圓點 | 直接到位 |
| 回全景 | 「回到全景」或 Esc | 反向飛回，屋頂落下，焦點回第一個圓點 | 點按鈕 | 直接到位 |
| 視差 | 滑鼠移動 | 鏡頭約 ±2.9° 水平、±2.6° 垂直；葉子依層 ×1、×2、×3；每格追 6% | 無 | 無 |
| 環境 | 常時 | 葉子輕晃 ±.022 弧度、車流、轉盤、鞦韆；序廳轉台每秒 .045 弧度 | 相同 | 全部停止，顆粒也固定 |

滾輪換房後有冷卻：轉場中滾動會讓冷卻延長 350ms，冷卻內繼續滾每次再加 120ms，避免觸控板慣性連跳兩間。

鍵盤：↓、PageDown、空白鍵下一間；↑、PageUp 上一間；←→ 轉台（減少動態時每次 .2 弧度）；L 燈；Esc 回全景；Tab 走到圓點。

```js
<<SRC 785-791>>
<<SRC 797-797>>
```

【已知缺陷】回彈與視差的追隨係數是每畫格固定值，120Hz 螢幕會快一倍。【推導】改用 `1 - Math.pow(1 - k, dt * 60)`。

【已知缺陷】白晝房關燈到 380ms 之間，深色字會短暫疊在變暗的牆上。【推導】把換色時機提早到 200ms 左右，並以截圖確認。

### 規矩

- 只有門是大動作，一次換房只演一次。展間裡的文字不做逐行進場。
- 動態要有因：人轉它、燈換了、車本來就在跑。不要加裝飾性的漂浮。
- 減少動態時內容與功能完全相同。

## Voice & Content Strategy

語氣是帶你走夜間展廳的館員：聲音低，講看得到的東西，知道數字，不推銷。

- **展間名：** 四到五個字的意象，由建築的特徵而來，不寫正式名稱。「霧中八室」「樹門之下」「夜行高架」「藺草月亮」「一百零八盞」。
- **正式名稱：** 緊跟在下，讓意象落地。
- **說明：** 50 到 70 字，三到四句。先說它是什麼，再說看得見的特徵，最後邀請一個動作，通常與關燈有關。
- **數字列：** 二到三個，數字在前、單位在後。約數標「（約）」，未來的事寫「目標」。千分位用半形逗號，日期 `2026.3.23` 或「2026 年 11 月 23 日」。
- **筆記標題：** 動作或部位，三到六個字：「掀開屋頂」「站到樹下」「底層架空」。
- **筆記：** 25 到 60 字，只講鏡頭正在看的東西。
- **誠實：** 示意的地方直接說是示意，沒蓋好的直接說沒蓋好。
- **按鈕：** 說會發生的事：「入館」「關燈」「回到全景」「下一間：樹門之下」。
- **不用：** 驚嘆號、「震撼」「極致」「地標性」、問句開場、英文小標。

本作例句：

> 五座建築搬進同一間美術館，各留一盞燈。走進去，把燈關掉，看它們自己發光。

> 屋頂底下排了 2,360 個小攤位，和東館可容納的數量一樣，一格不少。

> 山擋在前面，路就改走隧道。這座山的位置和形狀是示意，不是測量圖。

【推導】換成別的題目時：

> 月台很長，屋簷很低。關燈以後，只剩末班車的窗還亮著。

【推導】載入中不放文字，讓 `night` 底色停留到畫面淡入（1100ms）。3D 無法啟動時寫：「這台裝置開不了立體展廳，先看照片版。」

本作事實（通車日、座位數等）沿用 HTML 文案，本文件沒有重新查證；再次發布前請核對。

## Components

### 風格原生互動原則

互動來自這間館裡本來就有的東西：**燈、轉台、門、屋頂、視點**。

1. 燈是主角。它是房間裡真的一盞燈，按鈕貼在燈上並跟著燈的投影位置走，不是角落的切換鍵。它切換的是狀態，隨時可以反悔。
2. 操作的對象是物件，不是面板。想看裡面就掀屋頂，想看背面就轉它。
3. 新題目先問「這件東西在現場會怎麼被操作」，再決定手勢。不要套用固定的是非按鈕對。

### 房間設定表

一間房就是這樣一筆資料。`hemi` 是 [天色, 地色, 強度]；`key` 是 [色, 強度, 位置, 錐角]；`fill`／`rim` 是 [色, 強度, 位置]；`wash` 是燈本身的點光；`view` 與圓點的 `v` 是視點；`at` 是圓點在模型座標的位置；`lift` 表示要掀屋頂。

```js
<<SRC 558-570>>
```

### 燈具

都由 `LatheGeometry`、球、環與細管組成，燈泡發光 2.4（夜路與白晝 1.5），關燈留 .02。吊線往上伸 40 出畫面。

| 種類 | 房間 | 形狀 |
|---|---|---|
| `bell` | 序廳（放大 1.45）、巨蛋 | 孔雀石色鐘形罩，口半徑 1.5、高 1.7，黃銅口緣，內藏半徑 .34 的球 |
| `globe` | 霧室 | 三顆紙燈籠，半徑 .95、.6、.46，高低錯開，各有 7 圈骨架 |
| `branch` | 樹門 | 黃銅樹枝分九支，半徑 1.75／1.3／.8，末端小球 |
| `moon` | 夜路 | 壓扁到 .4 的球，外圍半徑 1.15 的黃銅環 |
| `disc` | 白晝 | 半徑 2.1 的淺碟，下方一片光 |

新房間的燈要呼應建築，但不能是建築的縮小版。

### 燈鈕 `#lamp`

以燈的世界座標投影到螢幕，每次重畫更新。透明橢圓感應區 120 × 92px；下方 24px 直線接「關燈」二字，字下 1px 底線。水平限制在距邊 60px 內，垂直 70px（直式 74px）到畫面高 45%。

| 狀態 | 樣式 |
|---|---|
| 開燈中 | 「關燈」，`aria-pressed="false"` |
| 滑過 | 字轉黃銅（白晝茜紅），房間先暗一點 |
| 已關燈 | 「開燈」，`aria-pressed="true"` |
| 焦點 | 2px 黃銅框，外距 4px |

### 圓點 `.dot`

每間三個。感應區 44px，中心 14px 骨白實心、外圈 26px 細環；滑過時外環放大 1.35 倍（250ms）。標籤在右側，離右緣不足 130px 時翻到左側。離開可視範圍（上 60px、左右 12px、下 90%，直式 55%）或正在看某個視點時隱藏。

三個圓點的分工：一個湊近材料、一個進到內部或底下、一個換一種看整體的角度。

### 門、頁首與頁尾

- 門：見 Motion。點擊可跳過停頓。
- 頁尾目前所在的館名有 1px 底線與 `aria-current="page"`；滑過時底線 300ms 浮現。
- 「下一間」的文字帶出下一間的名字，箭頭滑過時下移 5px。

### 無障礙

- 非目前房間設 `inert`；換房與看筆記時在 `aria-live="polite"` 的 `#live` 念出名稱或內容。
- `document.title` 格式：「展間名｜正式名稱｜台中，夜間開館」。
- 上一頁與下一頁可用（`pushState` 加 `popstate`）。

【已知缺陷】沒有 WebGL2 時，`#poster` 會去找 `window.POSTERS[i]`，但檔案裡沒有這個變數，所以只有深色底；白晝房此時仍用白晝墨，對比只有 1.40，等於看不見。燈與圓點也會消失，筆記因此讀不到。【推導】新作品要：

1. 為每間準備開燈狀態的靜態圖並放進 `POSTERS`；
2. 圖缺席時不加 `day`；
3. 在 `.nogl` 下把三則筆記直接展開。

### 做一間新的房間【推導】

| 要決定的事 | 規則 | 例：老火車站 |
|---|---|---|
| 結構真相 | 一句話說得完的特徵 | 長月台與一排相同的木屋架 |
| 主顏料 | 三種擇一，不與前一間相同 | 茜紅 |
| 壁紙 | 特徵化成可重複的單位 | 交錯的屋架三角 |
| 可數的事 | 一個查得到的數字，做成實體 | 屋架數量 |
| 關燈的意思 | 亮起來的東西要說一件事 | 只剩車窗亮著 |
| 燈 | 呼應但不複製 | 圓面掛鐘燈 |
| 三個視點 | 材料、內部、另一個角度 | 屋架接點、候車室、鐵道側 |
| 文字側 | 與前一間相反 | 右 |

章節數不是 5 時，HTML 裡這些寫死的地方都要改：

- `go()` 的 `(i + 6) % 6` 與 `setPanel()` 的 `(i + 1) % 6`；
- `need()` 的 `[1, 2, 3, 4, 5]`、`mount()` 的序廳排列 `[1, 4, 2, 5, 3]`、`n / 5` 與轉角陣列；
- `MAKE`、`WALL`、`ROOMS`、`<section>`、頁尾連結，五處的數量與順序要一致；
- `buildSet`、`light`、`draw`、`place`、`hud`、`paintDoors` 裡以 `S.room === 1`、`i === 3`、`i === 5` 等判斷的特例，建議改成 `ROOMS` 的欄位；
- `hud()` 用「掀開東館」「掀開屋頂」的文字判斷圓點是否跟著屋頂升高，請改看 `lift`。

### 實作與推導對照

| 範圍 | 狀態 |
|---|---|
| 六個畫面、五座模型、六張壁紙、五種燈、三種植物 | 實作 |
| 燈、轉台、十五個視點、門、手勢、鍵盤、網址 | 實作 |
| 橫式、直式、矮視窗、減少動態、效能降級 | 實作 |
| WebGL 失敗時的文字與導覽 | 部分實作；靜態圖與筆記缺席 |
| 文字側漸層、雙色焦點框、44px 補足、畫格無關的追隨 | 推導 |
| 新房間範本、章節數調整、載入與錯誤文案 | 推導 |
| 聲音 | 沒有，也不建議自動播放 |

## Do's and Don'ts

**要**

- 先讓空房間成立，再放建築。
- 開燈和關燈各截一張圖，兩張都要能單獨當海報。
- 讓關燈的效果說一件關於這座建築的事。
- 讓數字與模型裡的實體數量一致，並在程式裡留下可查的計數。
- 保留前景葉、近景虛化和環境遮蔽，三者一起才有「站在房間裡」的感覺。
- 每間換主顏料、壁紙、燈和文字側。

**不要**

- 不要把別的風格或別的作品的插畫、模型、壁紙搬進來，也不要把這裡的模型搬去別的風格。每個風格都要重新畫自己的東西。
- 不要寫死固定的是非二元決定按鈕。互動要隨內容設計。
- 不要用現成的 3D 素材、照片貼圖或生成圖片代替建模；材質精細度不一致會立刻顯得廉價。

會讓它看起來不對的具體錯誤：

| 錯誤 | 看起來像 | 改法 |
|---|---|---|
| 關燈只是整體調暗 | 螢幕亮度降低 | 用 `L`、`G` 兩條曲線，建築晚 180ms |
| 視角開到 45° 以上 | 遊戲畫面 | 維持 26° 與遠距離 |
| 鏡頭繞著模型轉 | 3D 檢視器 | 轉轉台，房間不動 |
| 純色牆或純黑背景 | 商品展示頁 | 滿版壁紙加護牆板、欄杆 |
| 壁紙對比太高 | 圖案搶走建築 | 紋樣只比牆色差一點明度 |
| 黃銅發黑 | 塑膠 | 補上環境貼圖 |
| 沒有環境遮蔽 | 零件浮在空中 | 補回第 3 步後製 |
| 泛光開太大 | 霧濛濛的霓虹 | 開燈 ≤ .4，只有關燈到 .62 |
| 遠景也虛化 | 移軸玩具照 | 只虛化距離 16 以內 |
| 編織只是兩層管子相疊 | 近看穿幫 | 用交錯偏移公式 |
| 文字放進卡片或毛玻璃 | 儀表板 | 文字直接放牆上，必要時用無邊界漸層 |
| 模型放正中央、文字疊上去 | 簡報封面 | 偏移 13.5%，文字在另一側 |
| 門用純色 | 一般頁面轉場 | 用目的地的壁紙，加黃銅中縫 |
| 每間都是黃銅加深綠 | 五間像同一間 | 換主顏料，保留一間白晝 |
| 改字後沒重做字型子集 | 字體忽粗忽細 | 每次改文案都重做 |

### 驗收清單

橫式用 1440×900，直式用 375×812，另測 844×390 與 1024×768。`__m` 是參考實作留在 `window` 的除錯入口，新作品請保留同等的入口。每一項都要實際執行，不能用讀程式碼代替。

**結構**

- [ ] 畫面數 = 主題數 + 1。本作 `__m.ROOMS.length === 6`，`.room` 有 6 個，`.note` 有 15 個。
- [ ] 每個主題恰好 3 個圓點、3 則筆記，順序一致。
- [ ] 四種尺寸下 `document.documentElement.scrollWidth <= innerWidth`，`scrollHeight <= innerHeight`。
- [ ] 每間的展間名、內文、數字與三則筆記都沒有被裁切或壓到頁尾（比對 `getBoundingClientRect()`）。
- [ ] 直接開啟每個雜湊網址都會到對的房間；上一頁會回到前一間。
- [ ] 主控台沒有錯誤。

**數字為真（本作）**

- [ ] 依序走過各間後，`__m.models[2].userData.booths === 2360`。
- [ ] `__m.models[4].userData.seats === 15500`，`strands === 108`。
- [ ] `__m.rug.userData.count` 等於 `[253, 707, 108]`。
- [ ] `__m.models[3].userData.openShare` 與 5.5／9.6 相差小於 .005。

**手勢**

- [ ] 滾輪累積 200px 後停下：不換房，舞台在 1 秒內回到原狀。累積 240px：換房。
- [ ] 觸控垂直滑 50px 不換房，80px 換房。水平滑只轉模型。
- [ ] 一次觸控板長滑只前進一間。
- [ ] 點燈 1100ms 後 `__m.S.L === 0` 且 `__m.S.G === 1`；再點一次會反轉。
- [ ] 點圓點 1600ms 後鏡頭停在該視點，筆記出現，焦點在「回到全景」；Esc 會回到全景。
- [ ] 有 `lift` 的視點會抬起屋頂，內部物件可見。
- [ ] 換房約 3 秒可再次操作；門關緊後點擊可縮短。
- [ ] 只用鍵盤可以走完所有房間、燈和圓點，焦點始終看得見。

**視覺**

- [ ] 每間開燈、關燈各一張截圖。關燈圖的最亮處在建築上，不在牆上。
- [ ] 兩間相鄰的房間並排時，主色明顯不同。
- [ ] 前景葉被畫面切到且失焦，沒有蓋住任何文字。
- [ ] 截圖取樣文字周圍像素：內文 ≥ 4.5:1，24px 以上的大字 ≥ 3:1，焦點框 ≥ 3:1。開燈與關燈都要測。
- [ ] 與 `index.html` 同尺寸並排，構圖、明暗和轉場節奏一致。

**降級**

- [ ] 模擬 `prefers-reduced-motion: reduce`：沒有門、晃動、視差和車流，換房是淡出淡入，功能都在。
- [ ] 停用 WebGL：每間文字、筆記與導覽可讀，且有靜態圖。**參考實作過不了這一項。**
- [ ] 平均畫格時間超過 40ms 時，像素倍率會降到 1。

**文件**

- [ ] `npx @google/design.md lint DESIGN-moooi.md` 為 0 錯誤。霧室與樹門的對比警告是真實限制，不要改色值來消除它。
- [ ] 介面裡沒有固定的是非按鈕對。
