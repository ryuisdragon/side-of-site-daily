---
version: alpha
name: 提燈走進實驗室 Lantern Walk
description: 一條連續的鏡頭穿過夜色裡的展間。燈是唯一的主角，資訊寫在從天花板垂下的紀錄紙上，每次推進、轉向或操作都會改變空間的光影與狀態。
colors:
  primary: "#16302F"
  paper: "#E6E8D8"
  cream: "#F6ECD2"
  lamp: "#FFB765"
  night: "#0F3A40"
  night-deep: "#0B2B30"
  fog: "#2C6064"
  still-ground: "#18484D"
  room-dim: "#061B1F"
  red: "#8A3426"
  focus-on-paper: "#B0341C"
  wall-gyro: "#8D3A2A"
  wall-tower: "#1C5B64"
  wall-rain: "#8F6B24"
  wall-clock: "#74344A"
  wall-moss: "#3F6A56"
typography:
  label-action:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 17px
    fontWeight: 700
    lineHeight: 1.75
  label-field:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
  label-plan:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1
  sm:
    display:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans TC", "PingFang TC", sans-serif'
      fontSize: 104px
      fontWeight: 400
      lineHeight: 1
    hall:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans TC", "PingFang TC", sans-serif'
      fontSize: 52px
      fontWeight: 400
      lineHeight: 1.05
    title:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans TC", "PingFang TC", sans-serif'
      fontSize: 36px
      fontWeight: 400
      lineHeight: 1.05
    value:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans TC", "PingFang TC", sans-serif'
      fontSize: 23px
      fontWeight: 400
      lineHeight: 1.15
    stat:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans TC", "PingFang TC", sans-serif'
      fontSize: 30px
      fontWeight: 400
      lineHeight: 1.3
    lead:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 17px
      fontWeight: 400
      lineHeight: 1.8
    line:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 15.5px
      fontWeight: 400
      lineHeight: 1.65
    note:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 14px
      fontWeight: 400
      lineHeight: 1.7
  xl:
    display:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans TC", "PingFang TC", sans-serif'
      fontSize: 176px
      fontWeight: 400
      lineHeight: 1
    hall:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans TC", "PingFang TC", sans-serif'
      fontSize: 96px
      fontWeight: 400
      lineHeight: 1.05
    title:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans TC", "PingFang TC", sans-serif'
      fontSize: 50px
      fontWeight: 400
      lineHeight: 1.05
    value:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans TC", "PingFang TC", sans-serif'
      fontSize: 28px
      fontWeight: 400
      lineHeight: 1.15
    stat:
      fontFamily: '"WDXL Lubrifont TC", "Noto Sans TC", "PingFang TC", sans-serif'
      fontSize: 50px
      fontWeight: 400
      lineHeight: 1.3
    lead:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 21px
      fontWeight: 400
      lineHeight: 1.8
    line:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 17px
      fontWeight: 400
      lineHeight: 1.75
    note:
      fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif'
      fontSize: 15px
      fontWeight: 400
      lineHeight: 1.7
rounded:
  none: 0px
spacing:
  action-border: 2px
  action-gap: 12px
  rule-top: 2px
  rule-bottom: 1px
  home-height: 48px
  home-padding: 22px
  plan-width: 52px
  plan-height: 348px
  plan-right: 18px
  focus-width: 3px
  sm:
    board-width: 343px
    board-padding: 20px
    action-height: 46px
  xl:
    board-width: 400px
    board-padding: 30px
    intro-width: 420px
    intro-padding: 34px
    action-height: 50px
motion:
  camera-follow:
    duration: 340ms
    delay: 0ms
    timingFunction: ease-out
  camera-follow-touch:
    duration: 90ms
    delay: 0ms
    timingFunction: ease-out
  pointer-follow:
    duration: 600ms
    delay: 0ms
    timingFunction: ease-out
  room-mood:
    duration: 450ms
    delay: 0ms
    timingFunction: ease-out
  room-kick:
    duration: 700ms
    delay: 0ms
    timingFunction: ease-out
  action-tilt:
    duration: 450ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 1.9, 0.5, 1)
  action-color:
    duration: 150ms
    delay: 0ms
    timingFunction: ease
components:
  outdoors:
    backgroundColor: "{colors.night}"
    textColor: "{colors.cream}"
    typography: "{typography.xl.display}"
  hall-sign:
    backgroundColor: "{colors.night-deep}"
    textColor: "{colors.cream}"
    typography: "{typography.xl.hall}"
  fog:
    backgroundColor: "{colors.fog}"
  lamp:
    backgroundColor: "{colors.lamp}"
    textColor: "{colors.primary}"
  door:
    backgroundColor: "{colors.red}"
    textColor: "{colors.cream}"
  room-gyro:
    backgroundColor: "{colors.wall-gyro}"
    textColor: "{colors.cream}"
  room-tower:
    backgroundColor: "{colors.wall-tower}"
    textColor: "{colors.cream}"
  room-rain:
    backgroundColor: "{colors.wall-rain}"
  room-clock:
    backgroundColor: "{colors.wall-clock}"
    textColor: "{colors.cream}"
  room-moss:
    backgroundColor: "{colors.wall-moss}"
    textColor: "{colors.cream}"
  room-dim:
    backgroundColor: "{colors.room-dim}"
    textColor: "{colors.cream}"
  still-image:
    backgroundColor: "{colors.still-ground}"
    textColor: "{colors.cream}"
  intro-sheet:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.lead}"
    width: "{spacing.xl.intro-width}"
    padding: "{spacing.xl.intro-padding}"
  board:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.primary}"
    typography: "{typography.xl.line}"
    rounded: "{rounded.none}"
    width: "{spacing.xl.board-width}"
    padding: "{spacing.xl.board-padding}"
  board-title:
    typography: "{typography.xl.title}"
  board-field:
    typography: "{typography.label-field}"
  board-value:
    typography: "{typography.xl.value}"
  board-reply:
    typography: "{typography.xl.note}"
  board-focus:
    backgroundColor: "{colors.focus-on-paper}"
    width: "{spacing.focus-width}"
  action:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.primary}"
    typography: "{typography.label-action}"
    rounded: "{rounded.none}"
    height: "{spacing.xl.action-height}"
  action-selected:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.paper}"
  floor-plan:
    width: "{spacing.plan-width}"
    height: "{spacing.plan-height}"
  floor-plan-label:
    backgroundColor: "{colors.night-deep}"
    textColor: "{colors.cream}"
    typography: "{typography.label-plan}"
  end-stat:
    typography: "{typography.xl.stat}"
  home-link:
    height: "{spacing.home-height}"
    padding: "{spacing.home-padding}"
---

# 提燈走進實驗室 Lantern Walk

## Overview

像提著燈走進一棟夜裡的建築。鏡頭從屋外開始，穿過門廊，依序經過各個展間，最後退回屋外，看見屋內燈火映出的輪廓。

**大膽全花在一條不中斷的鏡頭與光影推進。** 沒有切換頁面，也沒有場景跳接。資訊像實體的紙，掛在房間裡。

適合 3 到 6 件、有空間感或建築構造故事的內容，例如大型場館、展覽、工作室介紹、年度作品。不適合低階裝置為主的讀者、需要快速查找的內容，或頻繁更新的清單。

### 來源與狀態

- **狀態：** 視覺語言已確認；互動採風格原生原則，不寫死固定二元按鈕。
- **參考實作：** 本文件的 token 取自一份單檔 HTML 參考實作；兩者衝突時以本文件為準。
- **參考來源：** Veora Day 4，[Noomo Agency](https://noomoagency.com/)（96／94）。
- **取用的觀念：** 分段的鏡頭路徑、捲動帶動空間、平滑追隨。
- **來源限制：** 讀過原站的程式，沒有看過實際畫面，也沒有找到它的霧與景深設定。霧、燈光、房間和物件都是本作自訂。

## Colors

夜是藍綠色，燈是暖色。兩者的落差就是整個畫面的對比。

| Token | 為什麼存在 | 何時用 | 何時不用 |
|---|---|---|---|
| `night` #0F3A40、`night-deep` #0B2B30 | 夜裡仍看得見輪廓 | 屋外、走廊、平面圖標籤 | 不改成黑色或紫藍色 |
| `fog` #2C6064 | 遠處退進空氣裡 | 空間的霧 | 不當介面底色 |
| `lamp` #FFB765 | 唯一的光源 | 燈、窗、深底的焦點框 | 不當按鈕底色，不當文字色 |
| `paper` #E6E8D8 | 紀錄紙，偏綠的灰白 | 紀錄紙、已啟用操作鍵的字 | 不當房間的牆 |
| `primary` #16302F | 紙上的墨 | 紙上文字、框線、已啟用操作鍵底 | 不放在夜色上 |
| `cream` #F6ECD2 | 被燈照到的字 | 標題、統計、深底文字 | 不放在紙上 |
| `wall-*` | 每間房一種牆，走過就記得 | 房間的牆、一般版的區塊底 | 不混用在同一間 |
| `room-dim` #061B1F | 收燈剪影模式 | 暗室對照或收燈後的房間 | 不當頁面底 |
| `red` #8A3426 | 門與小配件 | 空間裡的物件 | 不當警示 |
| `focus-on-paper` #B0341C | 紙上要看得見焦點 | 紙上的鍵盤焦點 | 不當裝飾 |
| `still-ground` #18484D | 靜態圖載入前的底 | 一般版的圖框 | 不用在空間模式 |

`wall-rain` #8F6B24 配 `cream` 只有 4.15:1，不要在這面牆上直接寫小字；文字都放在紀錄紙上。

## Typography

WDXL Lubrifont TC 是門牌與標題，Noto Sans TC 是紀錄紙上的內容。

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700&family=WDXL+Lubrifont+TC&display=swap">
```

空間模式的字隨鏡頭距離縮放，表中的尺寸是停在它面前時的大小。`sm` 是直式畫面，`xl` 是桌面。

| Token | 桌面 | 直式畫面 | 用途 |
|---|---|---|---|
| `display` | 176px，直排或大橫標 | 104px | 屋外標題 |
| `hall` | 96px | 52px | 走廊或門牌標示 |
| `title` | 50px | 36px | 紀錄紙上的名稱 |
| `value` | 28px | 23px | 三欄關鍵數值 |
| `stat` | `clamp(30px, 3.5vw, 50px)` | 同左 | 結尾摘要 |
| `lead` | 21px | 17px | 入口的引言 |
| `line` | 17px | 15.5px | 一句話說明 |
| `note` | 15px | 14px | 操作後的現場回應 |
| `label-field` | 13px | 13px | 欄位名稱 |
| `label-plan` | 15px | 不顯示 | 平面圖標籤 |
| `label-action` | 17px | 17px | 紀錄紙操作鍵 |

一般版的標題是 `min(19svh, 168px)`，直式畫面 88px；引言是 `clamp(19px, 2vw, 27px)`，最寬 26em。

## Layout

### 路線與展間

軌道沿著連續路線依序進入各展間，停留點放慢鏡頭讓讀者與房內模型或建築構造互動，最後退回屋外總覽。

### 紀錄紙

寬 400px，內距 `28px 30px 20px`。名稱、說明、三欄資料、情境操作鍵、現場回應，由上往下排。三欄資料上方 2px 線、下方 1px 線，欄間 1px。

直式畫面寬 `min(343px, 100vw − 32px)`，內距 `18px 20px 10px`，位在畫面下方，展間畫面在上方。

### 平面圖

右側 18px 處有一張 52 × 348px 的展間平面圖，標示目前所在位置與光影狀態，點房間可跳轉。寬度 900px 以下隱藏。

### 一般版

沒有 WebGL2、沒有腳本或要求減少動態時使用。每間房是 `1.55fr 1fr` 兩欄：模型圖面與紀錄紙左右交替。寬度 760px 以下改單欄。

任何版本都不得出現橫向捲動。

## Elevation & Depth

深度是真的空間，不需要陰影 token。

- 視角 42 度，直式畫面 56 度。
- 霧的密度：室內 .034，屋外 .014。遠處的房間因此自然退後。
- 紀錄紙是平的，沒有陰影和圓角，靠燈光與房間分開。

## Shapes

- 房子由牆、門框、窗和地板組成，都是直角（`rounded.none`）。
- 展間裡的主體建築或裝置用圓、柱、格柵與曲線，和直角的房間形成對比。
- 紀錄紙是長方形，已啟用的操作鍵會微傾 1.6 度，像手押上去的標牌。

## Motion & Micro-interaction

### Token

| Token | 什麼在動 | 做法 |
|---|---|---|
| `camera-follow` | 鏡頭追捲動 | 指數追隨，時間常數 340ms |
| `camera-follow-touch` | 觸控時 | 時間常數 90ms，避免手指和畫面脫節 |
| `pointer-follow` | 提燈與視線朝指標微轉 | 時間常數 600ms |
| `room-mood` | 房間亮度與光帶隨互動改變 | 時間常數 450ms |
| `room-kick` | 操作模型或換角時的空間反應 | 時間常數 700ms 衰減 |
| `action-tilt` | 紀錄紙操作鍵 | 啟用時微傾 ±1.6 度，按下沉 3px |
| `action-color` | 操作鍵底色與文字 | 150ms |

前五項沒有固定終點，時間是走完 63% 所需。

### 鏡頭與光

- 路徑通過所有停留點，速度在房間裡放慢，不會倒退或過頭。
- 燈擺動用彈簧，剛性 38、阻尼 3.2；亮度閃爍不超過 ±3.5%，不可做成頻閃效果。
- 房間亮度隨互動情境切換（提燈微光、滿光檢視、剪影暗室），而不綁死特定評分結果。

連續掉格時自動降低解析度，最低到 .7 倍，不減少物件。

## Voice & Content Strategy

- **語氣：** 提燈帶路的人低聲介紹展間，像怕吵醒建築裡的靜謐。
- **引言：** 一至兩句交代空間背景與走訪節奏。
- **項目說明：** 一句話，25 至 35 字以內。
- **操作後的現場回應：** 每次切換視角、編織密度、席次配置或工期進度時，紀錄紙底部以 14 至 24 字低聲描寫畫面裡剛發生的變化。
- **結尾摘要：** 放在 `aria-live="polite"`，呼應展間目前的檢視狀態或窗景。
- **日期與數字：** 「2026 年 12 月 22 日」，關鍵尺度明確標出單位。
- **空狀態：** 沒有內容時只有屋外，窗全暗，寫「今晚大家都睡了。」

## Components

### 風格原生互動原則

提燈走進實驗室的互動是**捲動推進（Scroll-Push）＋提燈移光＋紀錄紙空間操控**：

1. **捲動推鏡與平面圖跳房：** 捲動帶領視線逐間走入，指標移動帶動暖色提燈光暈；右側平面圖反映所在展間並可直接跳轉。
2. **紀錄紙上的情境操控鍵：** 垂掛的紀錄紙不是投票卡，而是每一間房的**現場控制台**——依照該展間的建築主題，可設計成多視角切換（正面／等角／細節放大）、立面編織密度的即時調校、場館席次或工期進度的可視化切換。
3. **窗景即時映射：** 屋外結尾的窗戶映照各展間當下的光線或檢視模式，提供空間收束感，絕不強制套用二元按鈕。

### 紀錄紙

一個 `<section>`，`aria-labelledby` 指向名稱。三欄資料用 `<dl>` 列出該展間最關鍵的三項規格。它是真正的 HTML，所以永遠可以選取和用鍵盤操作。

### 紀錄紙操作鍵（視角／構造／尺度切換）

高 50px（手機 46px）、2px 框、間距 12px、直角，可依該房情境排成 2 至 4 鍵或結合滑桿。

| 狀態 | 樣式 | 對房間的影響 |
|---|---|---|
| 預設 | 透明底、`primary` 框與字 | 顯示待機檢視選項 |
| 滑過 | 底色 #16302F，不透明度約 11% | 無 |
| 按下 | 下沉 3px | 無 |
| 已啟用 | `primary` 底、`paper` 字、微傾 ±1.6 度 | 切換展間視角、編織光帶、席次分區或工期模型，同步更新現場回應 |
| 鍵盤焦點 | 3px `focus-on-paper` 外框，外距 3px | 無 |

使用 `<button type="button" aria-pressed>`，每個鍵的語意皆對應展間內具體可見的空間變化。

### 平面圖

每個房間是一個連結，滑過或聚焦時出現 15px 標籤。鍵盤可以依序走過全部房間。

### 結尾

退到屋外，窗戶映照各展間目前的狀態。動態摘要放在 `aria-live="polite"`，可附高 48px 的重返入口連結。

## Do's and Don'ts

**要**

- 每間房聚焦一個建築或實驗主題，其他物件只用來說明空間。
- 每次移動停留點都重走一遍全程，確認鏡頭沒有穿牆。
- 讓紀錄紙上的操控鍵直接驅動房內模型、視角或光影變化。
- 更新場景後實際打開減少動態模式檢查。

**不要**

- 不要寫死固定的是非二元決策按鈕（yes/no 按鈕對）；互動方式應隨內容與情境設計。
- 不要切換頁面或淡出淡入換房。
- 不要把紀錄紙做成半透明玻璃或圓角卡片。
- 不要增加第二種光色；冷光會讓燈失去意義。
- 不要霓虹、掃描線或任何科幻介面元素。
- 不要把重要文字只畫在三維場景裡。
- 不要劫持捲動；使用者停手，鏡頭就停。
