---
version: alpha
name: 終點攝影機 Photo Finish
description: 每件東西都是一場比賽。換場時一條紅色終點線掃過滿版場館，線的兩側被拉成長條，下一場從線裡一欄一欄被寫出來。
colors:
  primary: "#D1462D"
  finish-line: "#E01B1B"
  finish-line-edge: "#FFFFFF"
  lane-cream: "#FFF6E3"
  ink: "#231512"
  black: "#141414"
  night: "#0B1F22"
  track-deep: "#8E2A1C"
  arena-open: "#0F4247"
  arena-amber: "#F6AE2D"
  arena-amber-ink: "#3A0D10"
  arena-amber-digit: "#FFC45A"
  arena-amber-paper: "#FFF1D2"
  arena-night: "#0A3A43"
  arena-night-ink: "#0A2C33"
  arena-night-cream: "#FFF3D6"
  arena-night-red: "#E2452B"
  arena-rain: "#8FA9A2"
  arena-rain-panel: "#1E2B2B"
  arena-rain-text: "#F2F0E6"
  arena-rain-brass: "#E9BE72"
  arena-rain-ink: "#2B1712"
  arena-yellow: "#FFD21F"
  arena-yellow-red: "#D9201F"
  arena-yellow-paper: "#FFF6D8"
  arena-dark: "#062A1E"
  arena-dark-lamp: "#E6F2B4"
  arena-dark-ink: "#0B2618"
  arena-dark-text: "#EDF4D2"
  arena-end: "#06181B"
  date-red: "#C8321F"
  focus-blue: "#1B6BFF"
typography:
  sm:
    name:
      fontFamily: '"Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 65.3px
      fontWeight: 900
      lineHeight: 1
      letterSpacing: -0.03em
    title-end:
      fontFamily: '"Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 54.8px
      fontWeight: 900
      lineHeight: 1
      letterSpacing: -0.03em
    score:
      fontFamily: '"Big Shoulders Display", "Arial Narrow", Impact, sans-serif'
      fontSize: 46px
      fontWeight: 900
      lineHeight: 1
      letterSpacing: -0.01em
    line:
      fontFamily: '"Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 16px
      fontWeight: 500
      lineHeight: 1.6
    result:
      fontFamily: '"Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 17px
      fontWeight: 900
      lineHeight: 1.5
  xl:
    name:
      fontFamily: '"Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 152.6px
      fontWeight: 900
      lineHeight: 1
      letterSpacing: -0.035em
    title-end:
      fontFamily: '"Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 106.6px
      fontWeight: 900
      lineHeight: 1
      letterSpacing: -0.03em
    score:
      fontFamily: '"Big Shoulders Display", "Arial Narrow", Impact, sans-serif'
      fontSize: 58px
      fontWeight: 900
      lineHeight: 1
      letterSpacing: -0.01em
    line:
      fontFamily: '"Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 18px
      fontWeight: 500
      lineHeight: 1.6
    meta:
      fontFamily: '"Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 15px
      fontWeight: 500
      lineHeight: 1.6
    date:
      fontFamily: '"Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 21px
      fontWeight: 900
      lineHeight: 1.5
    result:
      fontFamily: '"Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 22px
      fontWeight: 900
      lineHeight: 1.5
    label-signal:
      fontFamily: '"Noto Sans TC", "Noto Sans CJK TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 18px
      fontWeight: 900
      lineHeight: 1
rounded:
  none: 0px
spacing:
  signal-height: 54px
  signal-min-width: 128px
  signal-padding: 28px
  signal-border: 3px
  signal-gap: 12px
  nav-hit-height: 44px
  nav-bar-height: 7px
  nav-gap: 6px
  sm:
    page-margin: 20px
    flag-pole: 96px
  xl:
    page-margin: 66.2px
    flag-pole: 118px
    flag-width: 86px
    flag-height: 58px
motion:
  scroll-follow:
    duration: 85ms
    delay: 0ms
    timingFunction: ease-out
  floodlight-dim:
    duration: 170ms
    delay: 0ms
    timingFunction: ease-out
  lane-run:
    duration: 260ms
    delay: 0ms
    timingFunction: ease-out
  camera-flashes:
    duration: 2300ms
    delay: 0ms
    timingFunction: linear
  flag-raise:
    duration: 750ms
    delay: 0ms
    timingFunction: cubic-bezier(0.17, 1.5, 0.35, 0.96)
  flag-lower:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.55, 0.055, 0.675, 0.19)
  flag-wave:
    duration: 500ms
    delay: 0ms
    timingFunction: ease-in-out
  signal-press:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.19, 1, 0.22, 1)
components:
  arena-opening:
    backgroundColor: "{colors.arena-open}"
    textColor: "{colors.lane-cream}"
    padding: "{spacing.xl.page-margin}"
  arena-gyro:
    backgroundColor: "{colors.arena-amber}"
    textColor: "{colors.arena-amber-ink}"
    typography: "{typography.xl.name}"
  score-gyro:
    backgroundColor: "{colors.arena-amber-ink}"
    textColor: "{colors.arena-amber-digit}"
    typography: "{typography.xl.score}"
  caption-gyro:
    backgroundColor: "{colors.arena-amber-paper}"
    textColor: "{colors.arena-amber-ink}"
    typography: "{typography.xl.line}"
  arena-tower:
    backgroundColor: "{colors.arena-night}"
    textColor: "{colors.arena-night-cream}"
    typography: "{typography.xl.name}"
  score-tower:
    backgroundColor: "{colors.arena-night-red}"
    textColor: "{colors.finish-line-edge}"
    typography: "{typography.xl.score}"
  caption-tower:
    backgroundColor: "{colors.arena-night-cream}"
    textColor: "{colors.arena-night-ink}"
    typography: "{typography.xl.line}"
  arena-rain:
    backgroundColor: "{colors.arena-rain}"
    typography: "{typography.xl.name}"
  score-rain:
    backgroundColor: "{colors.arena-rain-brass}"
    textColor: "{colors.arena-rain-ink}"
    typography: "{typography.xl.score}"
  caption-rain:
    backgroundColor: "{colors.arena-rain-panel}"
    textColor: "{colors.arena-rain-text}"
    typography: "{typography.xl.line}"
  arena-clock:
    backgroundColor: "{colors.arena-yellow}"
    textColor: "{colors.black}"
    typography: "{typography.xl.name}"
  score-clock:
    backgroundColor: "{colors.arena-yellow-red}"
    textColor: "{colors.finish-line-edge}"
    typography: "{typography.xl.score}"
  caption-clock:
    backgroundColor: "{colors.black}"
    textColor: "{colors.arena-yellow-paper}"
    typography: "{typography.xl.line}"
  arena-moss:
    backgroundColor: "{colors.arena-dark}"
    textColor: "{colors.arena-dark-lamp}"
    typography: "{typography.xl.name}"
  score-moss:
    backgroundColor: "{colors.arena-dark-lamp}"
    textColor: "{colors.arena-dark-ink}"
    typography: "{typography.xl.score}"
  caption-moss:
    backgroundColor: "{colors.arena-dark-ink}"
    textColor: "{colors.arena-dark-text}"
    typography: "{typography.xl.line}"
  caption-meta:
    typography: "{typography.xl.meta}"
  arena-results:
    backgroundColor: "{colors.arena-end}"
    textColor: "{colors.lane-cream}"
    typography: "{typography.xl.title-end}"
  result-strip:
    backgroundColor: "{colors.lane-cream}"
    textColor: "{colors.ink}"
    typography: "{typography.xl.result}"
  date-strip:
    backgroundColor: "{colors.date-red}"
    textColor: "{colors.finish-line-edge}"
    typography: "{typography.xl.date}"
  signal-key:
    backgroundColor: "{colors.finish-line-edge}"
    textColor: "{colors.black}"
    typography: "{typography.xl.label-signal}"
    rounded: "{rounded.none}"
    height: "{spacing.signal-height}"
    width: "{spacing.signal-min-width}"
    padding: "{spacing.signal-padding}"
  signal-flag:
    backgroundColor: "{colors.finish-line-edge}"
    width: "{spacing.xl.flag-width}"
    height: "{spacing.xl.flag-height}"
  nav-bar:
    height: "{spacing.nav-bar-height}"
  finish-line:
    backgroundColor: "{colors.finish-line}"
  page-ground:
    backgroundColor: "{colors.night}"
  track:
    backgroundColor: "{colors.primary}"
  track-deep:
    backgroundColor: "{colors.track-deep}"
  focus-ring:
    backgroundColor: "{colors.focus-blue}"
---

# 終點攝影機 Photo Finish

## Overview

像在決賽夜的體育場裡看轉播。看台坐滿人，投光燈一排排亮起，每件東西都占滿一座自己的場館，字幕條斜斜切進畫面下緣。

**唯一的大膽是終點線：一條紅線掃過滿版畫面，線的兩側被時間拉長，下一場從線裡被寫出來。** 標題、字幕和按鍵都被同一條線切開。

適合能各自成為一個項目、有動作高潮的內容，例如運動、競賽、公益活動、年度成果。不適合安靜的主題，也不適合每件都長得差不多的清單。

### 來源與狀態

- **狀態：** 視覺語言已確認；互動採風格原生原則，不寫死固定二元按鈕。
- **參考實作：** 本文件的 token 取自一份單檔 HTML 參考實作；兩者衝突時以本文件為準。
- **與實作的差異：** 參考版的舉旗、閃光燈與場燈轉暗由一組固定按鈕帶動。本文件保留這些效果，改成轉播台與看台的操作，見 Components。
- **參考來源：** Veora Day 18，[Champions for Good Club](https://www.champions4good.club/)（UI 95／UX 96）。
- **取用的觀念：** 一項運動一個顏色世界、滿版插畫隨捲動演出、標題逐字傾斜進場。
- **來源限制：** 讀過原站的程式和樣式，沒有看過實際畫面，只讀了其中一支動畫檔的開頭。終點攝影機轉場、場館和配色都是本作自訂。

## Colors

一場一個光線世界，相鄰兩場的明暗要拉開。

| 場次 | 場館主色 | 名稱 | 數值底／字 | 字幕底／字 |
|---|---|---|---|---|
| 入場 | `arena-open`，跑道 `primary` | 記分牌燈泡 | 無 | `lane-cream`／`ink` |
| 第一場：室內 | `arena-amber` | `arena-amber-ink` | `arena-amber-ink`／`arena-amber-digit` | `arena-amber-paper`／`arena-amber-ink` |
| 第二場：夜場 | `arena-night` | `arena-night-cream` | `arena-night-red`／白 | `arena-night-cream`／`arena-night-ink` |
| 第三場：雨戰 | `arena-rain` | 白 | `arena-rain-brass`／`arena-rain-ink` | `arena-rain-panel`／`arena-rain-text` |
| 第四場：衝線 | `arena-yellow` | `black` | `arena-yellow-red`／白 | `black`／`arena-yellow-paper` |
| 第五場：熄燈後 | `arena-dark` | `arena-dark-lamp` | `arena-dark-lamp`／`arena-dark-ink` | `arena-dark-ink`／`arena-dark-text` |
| 成績 | `arena-end`，跑道 `primary` | `lane-cream` | 無 | `lane-cream`／`ink` |

場館是有光影的插畫，表中主色取自場地或天空最大的一塊。`arena-amber` 用實作的地板色 #F6AE2D，動態規格寫的是 #F2A21B。

| Token | 為什麼存在 | 何時用 | 何時不用 |
|---|---|---|---|
| `primary` #D1462D | 跑道 | 入場與成績的跑道；雨戰改用濕跑道的暗紅 | 不當字幕底 |
| `finish-line` #E01B1B | 終點線，配白邊 | 只給轉場線 | 不當按鍵或裝飾 |
| `lane-cream` #FFF6E3 | 分道線與紙 | 分道線、日夜共用的字幕條 | 不當場館色 |
| `black` #141414 | 計時器與格紋 | 記分牌框、時間刻度 | 不當整場底色 |
| `focus-blue` #1B6BFF | 場館裡沒有的顏色 | 鍵盤焦點框 | 不做他用 |
| `night` #0B1F22 | 頁面底 | 畫布載入前 | 不當場館色 |

### 已知對比不足

lint 會留下一個警告，token 照參考版原值記錄：

| 組合 | 目前 | 說明 |
|---|---|---|
| 白對 `arena-night-red` | 4.10:1 | 只用在 46px 以上的數值，符合大字 3:1。不得用來寫小字 |

雨戰場的白色名稱必須落在濕跑道上（#6E2A22 到 #A83B2A，對比至少 6.32:1）。它壓到蠟筒的亮面時對比會下降，移到 `arena-rain` 天空上則只有 2.51:1，因此不得上移。lint 不檢查這一組。

## Typography

Noto Sans TC 900 縱向拉高並前傾，做出壓縮體的重量。500 負責字幕。Big Shoulders Display 900 只寫數字。記分牌的字是程式排出的燈泡點陣，不是字體。

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Big+Shoulders+Display:wght@900&family=Noto+Sans+TC:wght@500;900&display=swap">
```

`sm` 是 375 × 812 的換算值，`xl` 是 1440 × 900。實作請用算式。

| Token | 桌面 CSS | 手機 CSS | 用途 |
|---|---|---|---|
| `name` | `min(10.6vw, 19svh)` | 17.4vw | 名稱，再加 `scaleY(1.34) skewX(-7deg)`，手機為 1.42 與 -5 度 |
| `title-end` | `min(7.4vw, 13svh)` | 14.6vw | 成績標題，`scaleY(1.3) skewX(-7deg)` |
| `score` | 58px | 46px | 關鍵數值 |
| `result` | 22px | 17px | 成績摘要 |
| `date` | 21px | 18px | 日期條 |
| `line` | 18px | 16px | 說明，最寬 38em |
| `label-signal` | 18px | 18px | 信號鍵 |
| `meta` | 15px | 14px | 類別與時段 |

拉高和傾斜只用在標題。字幕條本身傾斜，裡面的字要轉正。

## Layout

滿版畫布釘住視窗，資訊像轉播字幕壓在下緣。

```text
| ━━━ ━━━ ━━━ ─── ─── ─── ───   場次進度            |
|   [記分牌]                                         |
|                              (   主角   )          |
| 名 稱（巨大、前傾）                                  |
| /9.2/ 一句話，類別與時段 /                           |
| / 信號鍵 /                                          |
```

- 左右邊距 4.6vw，字幕下緣 `max(6svh, 34px)`。
- 第四場的字幕靠右，主角從左側衝進來。
- 場次進度在最上方，每格可點，點擊高度 44px。

### 賽程

以視窗高為單位：入場 1.5，五場各 2.2，成績 1.1。相鄰兩場交界的前後各 .4 是轉場。

### 手機版（≤760px）

- 主角在上方三分之二，文字與按鍵在下方，左右邊距 20px。
- 入場記分牌改成兩行，日期條與內文條上下疊。
- 信號鍵撐滿寬度。
- 不得出現橫向捲動。

## Elevation & Depth

深度由場館透視產生：看台、投光燈、場地、主角、字幕，由後到前。

- 主角有落在場地上的實心橢圓影子。
- 字幕條與按鍵是平的，不加陰影。
- 光來自投光燈和物件自己的燈，場館暗下來時才看得到燈的作用。

## Shapes

- 介面全部是傾斜 -7 度的直角平行四邊形，沒有圓角。
- 旗子是邊緣起伏的四邊形，旗桿寬 5px。
- 看台是碗形，一排排都有人，越靠兩側越大。
- 終點線永遠筆直，兩側的影像拉成長條。底部跑著時間刻度。

## Motion & Micro-interaction

### Token

| Token | 什麼在動 | 做法 |
|---|---|---|
| `scroll-follow` | 比賽追捲動 | 時間常數 85ms |
| `floodlight-dim` | 場燈轉暗或恢復 | 時間常數 170ms，最暗時蓋上一半黑 |
| `lane-run` | 成績頁選手跑動 | 時間常數 260ms，位置再經緩入緩出 |
| `camera-flashes` | 看台閃光燈 | 2.3 秒內此起彼落 |
| `flag-raise` | 旗子從按鍵後甩上來 | 由 96 度轉到 9 度，會過頭 |
| `flag-lower` | 收旗 | 快速倒下 |
| `flag-wave` | 旗面擺動 | 重複三次後停住 |
| `signal-press` | 信號鍵 | 滑過上移 3px，按下沉 3px |

時間常數是走完 63% 所需。

### 終點攝影機轉場

1. 紅線從一側進場，配兩道白邊，寬度是畫面寬的 .0035，至少 3px。
2. 線兩側的影像沿 2.7 次方拉成長條，拉伸範圍在中段最大，是畫面的 .42。
3. 下一場從線後出現，標題、字幕與按鍵以同一條線裁切。
4. 名稱逐字進場：平移 80px、傾斜 14 度、`scaleY(.95)`，字與字錯開 .07 的進度。
5. 方向隨場次變化：往左、往上、往右都要出現，不得全部相同。

比賽本身也由捲動推進：陀螺跑到四千圈後歪倒、燈塔一節節越過橫桿、分道線捲上蠟筒、鐘衝線、苔蘚點亮全場。倒捲就是慢動作倒帶。

`prefers-reduced-motion: reduce` 時改成一般直向版面，每場一張靜態大圖，內容與按鍵完整。

## Voice & Content Strategy

- **語氣：** 轉播員，認真報導不該參賽的選手。
- **項目說明：** 一句話，25 字以內。
- **記分牌：** 六個字以內，報現況，例如「睡著了」「遲到七秒」。
- **圍板標語：** 從該場說明取一段，例如「醒來仍然指著北方」。
- **互動語彙：** 用轉播與裁判的話，例如「看慢動作」「再跑一次」「開燈」「請看台亮燈」。跟著該場的規則走，不固定成一組。
- **成績：** 說發生了什麼，例如「三位衝線，兩位還蹲在起跑線。」
- **結尾：** 「燈留一盞，門不鎖。」
- **日期與數字：** 「2026 年 12 月 22 日」。
- **空狀態：** 空場館，記分牌顯示「今天休兵」。這是延伸，未經確認。

## Components

### 風格原生互動原則

終點攝影機的互動核心是**觀眾同時是轉播員和看台上的人**：

1. **終點線可以抓：** 按住紅線左右拖，一欄一欄地看上一場怎麼變成下一場，像裁判判讀終點照片。放手後它繼續掃完。第二場的線是橫的，就上下拖。
2. **看台會回應：** 點看台任何一處，那一區亮起閃光燈，沿著座位傳開。點得越多，場子越熱。
3. **燈光可以指揮：** 點投光燈，一排排關掉或打開。暗下來時，會發光的主角才顯出本事。
4. **成績是跑出來的：** 每看完一場，那位選手在成績頁自己衝過終點。還沒看的蹲在起跑線，點他的跑道就鳴槍，並回到那一場。

| 操作 | 反應 | 狀態 |
|---|---|---|
| 捲動掃過終點線、點場次進度跳場 | 轉場、進度填滿 | 參考實作已有 |
| 拖曳終點線 | 影像沿線拉伸，可來回判讀 | 延伸 |
| 點看台 | `camera-flashes` 由該處擴散 | 閃光已有，點擊觸發是延伸 |
| 點投光燈 | `floodlight-dim` | 轉暗已有，點擊觸發是延伸 |
| 看完一場 | `lane-run` 跑過終點 | 跑動已有，自動觸發是延伸 |

點擊區分層：主角與字幕優先，其次投光燈，最後才是看台。每種操作都要有鍵盤等價操作。

### 信號鍵

斜切的按鍵，放該場特有的一個動作，例如「再跑一次」。白底黑字，3px 框用該場的名稱色，高 54px。

| 狀態 | 樣式 | 對場館的影響 |
|---|---|---|
| 預設 | 旗子收在後方 | 無 |
| 滑過 | 上移 3px | 無 |
| 按下 | 沉 3px | 無 |
| 執行中 | 旗子甩上來並擺動，外加 3px 外框 | 動作開始，記分牌同步更新 |
| 鍵盤焦點 | 4px `focus-blue` 外框，加 4px 白邊 | 無 |

旗色跟著裁判語意走：白旗代表動作成立，其他顏色只在該場規則真的有這種旗號時才加。旗子是確認，不是選項。

使用 `<button type="button">`，一場最多一顆，沒有合適的動作就不放。

### 轉播字幕

名稱、數值塊和說明條三件一組，都是真正的 HTML。數值塊前加螢幕報讀用的欄位名。

### 場次進度

七格橫條，走過的填白，每格是有 `aria-label` 的 `<button>`。

### 成績頁

五條跑道，選手停在各自的位置。摘要放在 `aria-live="polite"`。

## Do's and Don'ts

**要**

- 每場先決定光從哪裡來，再決定顏色。
- 標題大到和場地一樣有份量，並讓終點線切過它。
- 讓主角的動作在該場中段達到高潮，停留點落在那裡。
- 記分牌說的話要和畫面同步。
- 至少安排兩場亮場，避免整頁都是夜景。

**不要**

- 不要寫死固定的是非二元決策按鈕（yes/no 按鈕對）；互動方式應隨內容與情境設計。
- 不要用深色場館配螢光線條的電競風。
- 不要用淡出、推移或縮放換場。
- 不要讓場館空無一人。
- 不要加圓角、陰影或漸層按鈕。
- 不要把紅色終點線用在轉場以外的地方。
- 不要把字幕條擺成卡片網格。
