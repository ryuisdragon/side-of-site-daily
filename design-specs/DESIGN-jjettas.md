---
version: alpha
name: 口袋裡的介面 Pocket Interface
description: 一隻縫了名字的皮手套就是整個介面。大衣袖子橫掃桌面換場，目錄、進度、數值和時段都由口袋裡的舊東西擔任。
colors:
  primary: "#16202B"
  bone: "#F6F0E2"
  thread-red: "#C4213A"
  on-thread: "#FFFFFF"
  leather: "#DD9A32"
  leather-shade: "#B5711E"
  seam: "#7E4A12"
  brass: "#C99A3C"
  cloth-celadon: "#BCD5CC"
  cloth-lining: "#1F3242"
  cloth-lining-patch: "#294356"
  cloth-pink: "#F1C4BD"
  cloth-teal: "#123F47"
  cloth-rain: "#9CC3DA"
  cloth-mist: "#D4DEE0"
  cloth-moss: "#28452F"
  coat: "#7B3341"
  coat-dark: "#5F2431"
  coat-light: "#A9605F"
  coat-gold: "#D3A066"
  thimble: "#DCE3E2"
typography:
  sm:
    display:
      fontFamily: '"LXGW Marker Gothic", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 161.3px
      fontWeight: 400
      lineHeight: 0.98
      letterSpacing: -0.02em
    name:
      fontFamily: '"LXGW Marker Gothic", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 55.5px
      fontWeight: 400
      lineHeight: 1.02
      letterSpacing: -0.01em
    title-end:
      fontFamily: '"LXGW Marker Gothic", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 66px
      fontWeight: 400
      lineHeight: 1.04
    title-pocket:
      fontFamily: '"LXGW Marker Gothic", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 32.3px
      fontWeight: 400
      lineHeight: 1.14
    line:
      fontFamily: '"Chocolate Classical Sans", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 16px
      fontWeight: 400
      lineHeight: 1.55
    label-tool:
      fontFamily: '"LXGW Marker Gothic", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 20px
      fontWeight: 400
      lineHeight: 1.02
    note:
      fontFamily: '"Chocolate Classical Sans", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 14px
      fontWeight: 400
      lineHeight: 1.5
  xl:
    display:
      fontFamily: '"LXGW Marker Gothic", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 315px
      fontWeight: 400
      lineHeight: 0.98
      letterSpacing: -0.02em
    name:
      fontFamily: '"LXGW Marker Gothic", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 110.9px
      fontWeight: 400
      lineHeight: 1.02
      letterSpacing: -0.01em
    title-end:
      fontFamily: '"LXGW Marker Gothic", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 123.8px
      fontWeight: 400
      lineHeight: 1.04
    title-pocket:
      fontFamily: '"LXGW Marker Gothic", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 77.8px
      fontWeight: 400
      lineHeight: 1.14
    summary:
      fontFamily: '"LXGW Marker Gothic", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 36px
      fontWeight: 400
      lineHeight: 1.5
    line:
      fontFamily: '"Chocolate Classical Sans", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 23px
      fontWeight: 400
      lineHeight: 1.7
    label-tool:
      fontFamily: '"LXGW Marker Gothic", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 26px
      fontWeight: 400
      lineHeight: 1.02
    note:
      fontFamily: '"Chocolate Classical Sans", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 17px
      fontWeight: 400
      lineHeight: 1.7
    header:
      fontFamily: '"Chocolate Classical Sans", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 16px
      fontWeight: 400
      lineHeight: 1.4
    tooltip:
      fontFamily: '"Chocolate Classical Sans", "Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 15px
      fontWeight: 400
      lineHeight: 1
rounded:
  none: 0px
  focus: 6px
spacing:
  progress-line: 3px
  thread-width: 4px
  thread-outline: 7px
  sm:
    page-margin: 20px
    tool-height: 56px
    tool-width: 172px
    hand-nav-width: 260px
    hand-nav-height: 120px
    pencil-width: 140px
  xl:
    page-margin: 57.6px
    item-margin: 72px
    tool-height: 70px
    tool-width: 196px
    hand-nav-width: 236px
    hand-nav-height: 138px
    pencil-width: 200px
    button-size: 108px
    watch-width: 104px
motion:
  scroll-follow:
    duration: 85ms
    delay: 0ms
    timingFunction: ease-out
  thread-fly:
    duration: 900ms
    delay: 0ms
    timingFunction: cubic-bezier(0.65, 0.05, 0.36, 1)
  knot-tie:
    duration: 177ms
    delay: 430ms
    timingFunction: ease-out
  finger-fold:
    duration: 96ms
    delay: 0ms
    timingFunction: ease-out
  finger-reach:
    duration: 75ms
    delay: 0ms
    timingFunction: ease-out
  spool-turn:
    duration: 500ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
  yarn-shrink:
    duration: 450ms
    delay: 0ms
    timingFunction: cubic-bezier(0.34, 1.56, 0.64, 1)
  thread-tail:
    duration: 700ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
  fingertip-tuck:
    duration: 420ms
    delay: 0ms
    timingFunction: cubic-bezier(0.34, 1.3, 0.64, 1)
  name-tag:
    duration: 150ms
    delay: 0ms
    timingFunction: ease
components:
  scene-opening:
    backgroundColor: "{colors.cloth-celadon}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.display}"
    padding: "{spacing.xl.page-margin}"
  scene-pocket:
    backgroundColor: "{colors.cloth-lining}"
    textColor: "{colors.bone}"
    typography: "{typography.xl.title-pocket}"
  scene-gyro:
    backgroundColor: "{colors.cloth-pink}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.name}"
    padding: "{spacing.xl.item-margin}"
  scene-tower:
    backgroundColor: "{colors.cloth-teal}"
    textColor: "{colors.bone}"
  scene-rain:
    backgroundColor: "{colors.cloth-rain}"
    textColor: "{colors.primary}"
  scene-clock:
    backgroundColor: "{colors.cloth-mist}"
    textColor: "{colors.primary}"
  scene-moss:
    backgroundColor: "{colors.cloth-moss}"
    textColor: "{colors.bone}"
  scene-end:
    backgroundColor: "{colors.cloth-celadon}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.title-end}"
  item-line:
    typography: "{typography.xl.line}"
  item-note:
    typography: "{typography.xl.note}"
  end-summary:
    typography: "{typography.xl.summary}"
  header:
    typography: "{typography.xl.header}"
  progress-line:
    height: "{spacing.progress-line}"
    rounded: "{rounded.none}"
  thread-spool:
    backgroundColor: "{colors.thread-red}"
    textColor: "{colors.on-thread}"
    typography: "{typography.xl.label-tool}"
    width: "{spacing.xl.tool-width}"
    height: "{spacing.xl.tool-height}"
  leather-tool:
    backgroundColor: "{colors.leather}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.label-tool}"
    width: "{spacing.xl.tool-width}"
    height: "{spacing.xl.tool-height}"
  hand-nav:
    backgroundColor: "{colors.leather}"
    width: "{spacing.xl.hand-nav-width}"
    height: "{spacing.xl.hand-nav-height}"
  hand-name-tag:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.bone}"
    typography: "{typography.xl.tooltip}"
  thimble:
    backgroundColor: "{colors.thimble}"
  category-button:
    size: "{spacing.xl.button-size}"
  pocket-watch:
    backgroundColor: "{colors.brass}"
    width: "{spacing.xl.watch-width}"
  art-lining-patch:
    backgroundColor: "{colors.cloth-lining-patch}"
  art-leather-shade:
    backgroundColor: "{colors.leather-shade}"
  art-seam:
    backgroundColor: "{colors.seam}"
  coat-sleeve:
    backgroundColor: "{colors.coat}"
  coat-plaid-dark:
    backgroundColor: "{colors.coat-dark}"
  coat-plaid-light:
    backgroundColor: "{colors.coat-light}"
  coat-plaid-gold:
    backgroundColor: "{colors.coat-gold}"
---

# 口袋裡的介面 Pocket Interface

## Overview

像一位裁縫把口袋翻出來，用裡頭的舊東西整理今天。左手戴著皮手套，五根手指各縫一個名字；一條格紋大衣袖子橫過桌面，把上一件推走，露出下一塊布。

**唯一的大膽是那隻手：手套就是目錄、導覽和結論。** 其餘功能都交給口袋裡的實物，不再另外畫介面圖示。

適合正好五件左右、需要個人口吻的內容，例如人物故事、工藝品牌、每日筆記。不適合超過十件的清單，因為手指不夠用；也不適合沒有「主人」的企業資訊。

### 來源與狀態

- **狀態：** 視覺語言已確認；互動採風格原生原則，不寫死固定二元按鈕。
- **參考實作：** 本文件的 token 取自一份單檔 HTML 參考實作；兩者衝突時以本文件為準。
- **與實作的差異：** 參考版的綁線與收指由一組固定按鈕帶動。本文件保留兩種動作，改成裁縫的手部操作，見 Components。
- **參考來源：** Veora Day 36，[Justin Jefferson（JJettas）](https://jjettas.com/)（UI 9.7／UX 9.5）。
- **取用的觀念：** 人物的物件直接變成介面、釘住的舞台、傾斜 7 度的斜向換場，以及斜邊經過時頁首跟著換色。
- **來源限制：** 讀過原站的程式和樣式，沒有看過實際畫面，影片與照片內容也不確定。手套、大衣和所有口袋物件都是本作自訂。

## Colors

每一幕是一塊布，手套、紅線和大衣在每塊布上都不變。

| 幕 | 布色 | 字 |
|---|---|---|
| 開場、結尾 | `cloth-celadon` | `primary` |
| 翻口袋 | `cloth-lining`，內層 `cloth-lining-patch` | `bone` |
| 第一則 | `cloth-pink` | `primary` |
| 第二則 | `cloth-teal` | `bone` |
| 第三則 | `cloth-rain` | `primary` |
| 第四則 | `cloth-mist` | `primary` |
| 第五則 | `cloth-moss` | `bone` |

| Token | 為什麼存在 | 何時用 | 何時不用 |
|---|---|---|---|
| `primary` #16202B | 帶藍的墨色 | 淺布上的字、所有插畫輪廓 | 不放在 `cloth-teal`、`cloth-moss`、`cloth-lining` 上 |
| `bone` #F6F0E2 | 舊鈕扣的白 | 深布上的字、捲尺尺面 | 不當整幕布色 |
| `leather` #DD9A32 | 手套，畫面裡最暖的一塊 | 手、皮製工具 | 不當布色，不當文字色 |
| `thread-red` #C4213A | 綁過的東西才有紅色 | 紅線、線軸 | 不表示錯誤，不做裝飾 |
| `brass` #C99A3C | 舊金屬 | 懷錶、袖扣 | 不進文字 |
| `coat`、`coat-*` | 格紋大衣 | 只給袖子 | 不進介面 |
| `leather-shade`、`seam`、`thimble` | 皮革暗面、縫線、頂針 | 插畫 | 不進介面 |

紅線要包一層 `primary` 外框（線寬 4px，外框 7px），才能在每一塊布上都看得見。

## Typography

LXGW Marker Gothic 像裁縫用的記號筆，負責標題、名稱和刻在物件上的字。Chocolate Classical Sans 負責說明。Saira Extra Condensed 600／700 只用在捲尺刻度。

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=LXGW+Marker+Gothic&family=Chocolate+Classical+Sans&family=Saira+Extra+Condensed:wght@600;700&display=swap">
```

`sm` 是 375 × 812 的換算值，`xl` 是 1440 × 900。實作請用算式。

| Token | 桌面 CSS | 手機 CSS | 用途 |
|---|---|---|---|
| `display` | `min(35svh, 24vw)` | `min(43vw, 21svh)` | 開場標題，兩行 |
| `title-end` | `min(8.6vw, 18svh)` | `min(17.6vw, 72px)` | 結尾標題 |
| `name` | `min(7.7vw, 17svh)` | `min(14.8vw, 60px)` | 每則名稱，一行 |
| `title-pocket` | `min(5.4vw, 11svh)` | `min(8.6vw, 5.4svh)` | 翻口袋標題 |
| `summary` | `min(2.5vw, 36px)` | 21px | 結尾摘要 |
| `line` | 23px，最寬 16em | 16px | 一句話說明 |
| `label-tool` | 26px | 20px | 工具上的字 |
| `note` | 17px | 14px | 操作後的一句話 |
| `header` | 16px | 14px | 頁首 |
| `tooltip` | 15px | 不顯示 | 手指上的名字標籤 |

高度 740px 以下的手機另有縮小級距，見參考實作。

## Layout

整頁是一張釘住的桌面。八幕疊在同一處，內容左右鏡射交替。

```text
|━━━━━━━━━✎ 進度線與鉛筆                             |
| 名稱                     懷錶      [   插畫   ]     |
| 一句話   (鈕扣)                    [          ]     |
| [紅線軸] [皮製工具]                 捲尺 ──── 9.2    |
|                   ✋ 五指導覽                        |
```

- 左右邊距 4vw，發明幕的文字從 5vw 開始，文字欄寬 43vw，插畫寬 45vw。
- 手指導覽固定在底部正中，寬 236px、高 138px。
- 進度線距上緣 32px，鉛筆停在線的末端。

### 停留點

以視窗高為單位：開場 .4、翻口袋 .6、每則 1、結尾 .4，每次掃過 .9。手機全部乘 .72。

### 手機版（≤760px）

- 名稱在上、插畫居中、捲尺與工具在下，左右邊距 20px。
- 懷錶和鈕扣縮到 66px 與 70px，壓在插畫角落。
- 手指導覽寬 260px，每根手指至少 44px 寬。
- 不得出現橫向捲動。

## Elevation & Depth

沒有陰影 token。前後關係由疊放決定，由後到前是：布、插畫與文字、大衣袖子、手指導覽、鉛筆、紅線。

物件的厚度靠亮面與暗面兩色，例如 `leather` 對 `leather-shade`。

## Shapes

- 插畫一律用 `primary` 描邊，線寬 5px，圓角接頭。
- 換場的邊界是傾斜 7 度的直線，跟著手臂的角度走。
- 手套要有縫線、補丁和袖口，避免白手套卡通感。
- 沒有卡片和圓角容器。焦點框圓角 6px。

## Motion & Micro-interaction

### Token

| Token | 什麼在動 | 做法 |
|---|---|---|
| `scroll-follow` | 整張桌面追捲動 | 時間常數 85ms |
| `thread-fly` | 紅線從線軸飛到手指 | 線頭先到，線尾在 55% 之後跟上收走 |
| `knot-tie` | 手指上的結收緊 | 線飛到一半開始，延遲 430ms |
| `finger-fold` | 手指彎下或伸直 | 時間常數 96ms |
| `finger-reach` | 滑過時手指伸長 | 時間常數 75ms，幅度 .12 |
| `spool-turn` | 滑過線軸時轉動 | 右移 9px |
| `yarn-shrink` | 用掉線後線軸變瘦 | `scaleY(.72)` |
| `thread-tail` | 線軸拉出一截線尾 | 沿路徑畫出 |
| `fingertip-tuck` | 皮指套折回 | `scaleX` 到 -.42，滑過時先縮到 .88 |
| `name-tag` | 手指名字標籤 | 淡入 |

`scroll-follow`、`knot-tie`、`finger-*` 是指數追隨，時間是走完 63% 所需。

### 大衣袖子換場

1. 手臂斜 7 度橫過桌面，方向每次左右交替。
2. 標題的字、插畫和工具被手臂碰到才開始移動，一個接一個堆在手臂前，最多歪 16 度。
3. 新布從手臂後方露出，邊界就是手臂的斜線。頁首在斜線經過時同步換色。
4. 手套導覽在掃動開始時收下去，新的一幕到位前 14% 再伸上來。

所有位置只由捲動算出，倒捲時手臂會把東西送回原位。只有綁線和收指是時間動畫。

`prefers-reduced-motion: reduce`，或橫放且高度不到 520px 時，改成直向段落：沒有釘住、手臂和飛線，手勢與摘要仍即時改變。

## Voice & Content Strategy

- **語氣：** 上了年紀的手藝人，話少，每樣東西都有來歷。
- **項目說明：** 一句話，25 字以內。
- **物件來歷：** 每件兩短句，先說來源再說用途，例如「一天一支。畫到哪裡，就剩到哪裡。」
- **互動語彙：** 用手的動作命名，例如「綁上食指」「拉開捲尺」「解開這個結」「彎起手指」，並寫出是哪根手指。不寫抽象的表態詞。
- **操作回應：** 「紅線綁在食指上了。」「食指又空著了。」
- **結尾：** 「教授看了看自己的手，把它放回口袋。想改主意的話，點一下那根手指。」
- **日期與數字：** 「2026 年 12 月 22 日」。
- **空狀態：** 張開的手套和「今天口袋是空的。」這是延伸，未經確認。

## Components

### 風格原生互動原則

口袋裡的介面的互動核心是**一隻手能做的事**：指、綁、量、彎。

1. **手指就是目的地：** 點手指前往那一則，滑過時手指伸長並亮出名字。頂針套在哪根手指，人就在哪一則。
2. **紅線用來記住關係：** 從線軸拉出線頭，拖到任何一根手指就打一個結。把同一條線再拖到另一根手指，兩則就被綁在一起，像翻花繩一樣把整隻手串成自己的地圖。點結就解開。
3. **彎手指是在數數：** 讀完一則，那根手指自己彎下來，像邊看邊數。點彎著的手指，它會伸直並帶人回去。
4. **結尾是手勢，不是成績：** 最後那隻手呈現看過幾則、哪幾根綁在一起。畫面不要求讀者對每一則表態。

| 操作 | 狀態 |
|---|---|
| 點手指前往、滑過伸長、頂針顯示位置 | 參考實作已有 |
| 按線軸，紅線飛到目前手指打結，再按解開 | 參考實作已有 |
| 手指彎下與伸直的動態 | 參考實作已有，改成由「讀完」帶動是延伸 |
| 拖線頭到任一手指、同一條線串兩指 | 延伸，尚未實作 |

### 手套導覽

一張手套插畫，上面疊五個等寬的 `<button>`。

| 狀態 | 樣式 | 對畫面的影響 |
|---|---|---|
| 預設 | 手指微彎，縫著名字 | 無 |
| 滑過 | 手指伸長，上方出現墨色名字標籤 | 無 |
| 目前位置 | 戴上頂針，設 `aria-current` | 該則在桌面上 |
| 綁線 | 指節上一個紅結 | 結尾大手同步 |
| 彎下 | 指尖收進掌心 | 結尾大手同步 |
| 鍵盤焦點 | 3px 內框，淡白底，顯示名字標籤 | 無 |

### 紅線軸

寬 196px、高 70px，白字寫在紅線上。滑過時線團右移 9px；用過後線團變瘦，拉出一截線尾。拖曳必須有等價操作：按一下，線就綁到目前這一則的手指。

使用 `<button type="button" aria-pressed>`，結果寫在旁邊的 `aria-live="polite"`。

### 皮製工具

同尺寸的皮革物件，放該則內容特有的動作，例如翻開內襯、重播插畫。只有內容真的需要時才出現，沒有就只留線軸。

### 口袋物件

| 物件 | 擔任的功能 | 行為 |
|---|---|---|
| 鉛筆 | 頁面進度 | 越畫越短，到底剩 42% |
| 捲尺 | 關鍵數值 | 隨捲動拉出，讀數在尺盒開口 |
| 懷錶 | 時段 | 只有一根針，字寫在錶面 |
| 四孔鈕扣 | 類別 | 線縫過哪一孔就是哪一類 |

字直接刻在物件上，旁邊不再放標籤。捲尺需有 `role="img"` 與完整的 `aria-label`。

## Do's and Don'ts

**要**

- 新增功能時，先問口袋裡哪樣東西本來就做這件事。
- 東西離開畫面必須是被手臂推走的。
- 紅色只留給紅線，讓綁過的手指一眼可見。
- 每次操作都說出是哪一根手指。
- 倒捲檢查一次，確定東西會回到原位。

**不要**

- 不要寫死固定的是非二元決策按鈕（yes/no 按鈕對）；互動方式應隨內容與情境設計。
- 不要在物件旁另放圖示加標籤。
- 不要用淡出或交叉溶接換場。
- 不要把手套畫成白色或表情符號的樣子。
- 不要讓所有幕的掃動方向相同。
- 不要在同一則放超過兩件可按的工具。
