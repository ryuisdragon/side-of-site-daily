---
version: alpha
name: 光的六種手感 MIT Effects
description: 深茄紫展台上只有一系琥珀光。六種微互動特效——文字解碼、磁吸按鈕、聚光卡片、流光邊框、黏液融球、粒子漩渦——全部以原生 CSS 與 JavaScript 移植 MIT 授權來源的效果原理，游標與觸碰就是光源，靠近、點按、拖曳都會讓畫面回應。
colors:
  primary: "#FFB454"
  ink: "#19141f"
  stage: "#221b2b"
  line: "#3b3047"
  text: "#f3ecf4"
  muted: "#b5a8bd"
  amber: "#ffb454"
  amber-hi: "#ffe0ad"
  amber-lo: "#e0702c"
  on-amber: "#2a1606"
  beam-core: "#fff3dc"
  vfx-core: "#3a2334"
  vfx-edge: "#1d1626"
typography:
  display:
    fontFamily: '"Noto Serif TC", "Songti TC", serif'
    fontSize: 136px
    fontWeight: 900
    lineHeight: 1.16
  section-title:
    fontFamily: '"Noto Serif TC", "Songti TC", serif'
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.35
  beam-title:
    fontFamily: '"Noto Serif TC", "Songti TC", serif'
    fontSize: 35px
    fontWeight: 700
    lineHeight: 1.4
  card-title:
    fontFamily: '"Noto Serif TC", "Songti TC", serif'
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.35
  lead:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", system-ui, sans-serif'
    fontSize: 26px
    fontWeight: 500
    lineHeight: 1.75
  button-label:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", system-ui, sans-serif'
    fontSize: 17px
    fontWeight: 700
    lineHeight: 1.75
  body:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", system-ui, sans-serif'
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.75
  card-body:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", system-ui, sans-serif'
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.75
  note:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", system-ui, sans-serif'
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.75
  source-label:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", system-ui, sans-serif'
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.75
  hint:
    fontFamily: '"Noto Sans TC", "PingFang TC", "Microsoft JhengHei", system-ui, sans-serif'
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.75
rounded:
  stage: 20px
  card: 18px
  card-inner: 17px
  beam: 24px
  pill: 99px
spacing:
  wrap-width: 1080px
  gutter: 20px
  section-top-max: 128px
  section-top-min: 64px
  hero-top: 64px
  stage-border: 1px
  card-gap: 16px
  card-padding: 28px
  card-min-height: 250px
  magnet-stage-height: 340px
  goo-stage-height: 420px
  vfx-min-height: 420px
  beam-max-width: 720px
  beam-border: 2px
  hint-inset: 20px
  focus-width: 3px
motion:
  reveal:
    duration: 600ms
    delay: 0ms
    timingFunction: ease
  scramble-tick:
    duration: 55ms
    delay: 350ms
    timingFunction: linear
  shimmer:
    duration: 4500ms
    delay: 0ms
    timingFunction: linear
  ripple:
    duration: 650ms
    delay: 0ms
    timingFunction: ease-out
  spark:
    duration: 700ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0.7, 0.3, 1)
  ghost-fade:
    duration: 300ms
    delay: 0ms
    timingFunction: ease
  beam-spin:
    duration: 5000ms
    delay: 0ms
    timingFunction: linear
components:
  page:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.text}"
    typography: "{typography.body}"
  hero-title:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.text}"
    typography: "{typography.display}"
  source-label:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.amber}"
    typography: "{typography.source-label}"
  note:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.muted}"
    typography: "{typography.note}"
  stage:
    backgroundColor: "{colors.stage}"
    textColor: "{colors.text}"
    rounded: "{rounded.stage}"
  hint:
    backgroundColor: "{colors.stage}"
    textColor: "{colors.muted}"
    typography: "{typography.hint}"
  magnet-solid:
    backgroundColor: "{colors.amber}"
    textColor: "{colors.on-amber}"
    typography: "{typography.button-label}"
    rounded: "{rounded.pill}"
  magnet-line:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.amber-hi}"
    typography: "{typography.button-label}"
    rounded: "{rounded.pill}"
  card:
    backgroundColor: "{colors.stage}"
    textColor: "{colors.text}"
    rounded: "{rounded.card}"
    padding: "{spacing.card-padding}"
  card-body-text:
    backgroundColor: "{colors.stage}"
    textColor: "{colors.muted}"
    typography: "{typography.card-body}"
  beam-panel:
    backgroundColor: "{colors.stage}"
    textColor: "{colors.text}"
    rounded: "{rounded.beam}"
    width: "{spacing.beam-max-width}"
  vfx-stage:
    backgroundColor: "{colors.vfx-edge}"
    textColor: "{colors.text}"
    rounded: "{rounded.stage}"
  focus-ring:
    backgroundColor: "{colors.amber-hi}"
    width: "{spacing.focus-width}"
  stage-border:
    backgroundColor: "{colors.line}"
  spark:
    backgroundColor: "{colors.amber-hi}"
  beam-glow:
    backgroundColor: "{colors.amber-lo}"
  beam-peak:
    backgroundColor: "{colors.beam-core}"
  vfx-core-glow:
    backgroundColor: "{colors.vfx-core}"
---

# 光的六種手感 MIT Effects

## Overview

一座深茄紫色的展台，只打一系琥珀光。六種微互動特效排成一條參觀路線：標題先解碼、按鈕迎上來、卡片被燈掃過、邊框有光繞行、液滴黏在一起、最後點亮粒子漩渦。每種效果都由游標或手指觸發，沒有操作時畫面自己示範，讀者不用讀說明就知道怎麼玩。

**大膽全花在「光會回應手」這件事。** 底色、字體、版面都壓到最安靜，讓每一次靠近、點按、拖曳的回饋成為主角。

適合作品集、產品亮點頁、活動主視覺、需要「摸起來有質感」的單頁展示。不適合資訊密集的後台、長文閱讀，或低階裝置為主且無法降級的場景。

### 來源與狀態

- **狀態：** 視覺語言已確認；互動採風格原生原則，不寫死固定二元按鈕。
- **參考實作：** 本文件的 token 取自一份單檔 HTML 參考實作；兩者衝突時以本文件為準。
- **授權查證：**六種效果只移植下列 MIT 來源的**效果原理**，程式碼為自行撰寫，未複製任何來源的元件碼。

| 效果 | 原理來源 | 授權 |
|---|---|---|
| 文字解碼＋流光副標 | Motion Primitives（motion-primitives.com） | MIT |
| 磁吸按鈕＋點擊漣漪火花 | Motion Primitives、Cult UI（cult-ui.com） | MIT |
| 聚光卡片 | Cult UI | MIT |
| 流光邊框 | Libraries.dev border-beam 風格 | MIT |
| 黏液融球 | Libraries.dev gooey | MIT |
| 粒子能量漩渦 | 00vchannel/00GameDevs-VFX-Library | MIT |
| 3D 繪圖引擎 | Three.js r128 | MIT |

- **授權紅線：** React Bits 與 Animate UI 是 MIT + Commons Clause——可用於客戶網站，但**不可販售或再散布元件本身**。若把這兩家的元件包進販售的模板裡再賣，會踩 Commons Clause；要嘛避開，要嘛只移植原理、程式碼自己寫（如本規格參考實作的做法）。Aceternity UI 為自有授權、Skillry 為付費產品，同樣不進本規格。實際採用前再確認當下 LICENSE 原文。

## Colors

夜是深茄紫，光是琥珀。整頁只有一系強調色，所有特效共用同一道光。

| Token | 為什麼存在 | 何時用 | 何時不用 |
|---|---|---|---|
| `ink` #19141f | 展廳的暗 | 頁面底、線框按鈕底 | 不改成純黑，會失去茄紫的溫度 |
| `stage` #221b2b | 展台面，比底亮一階 | 特效舞台、卡片、流光面板 | 不當頁面底，層次會塌掉 |
| `line` #3b3047 | 暗處的邊 | 舞台與卡片邊框、幽靈按鈕框 | 不當文字色 |
| `text` #f3ecf4 | 被光照到的字 | 主文、標題 | 不當底色 |
| `muted` #b5a8bd | 退後的說明 | 附註、卡片內文、舞台提示 | 不寫關鍵行動文字 |
| `amber` #ffb454 | 唯一的光源 | 強調、來源標籤、實心按鈕底、光暈 | 不當大面積底色 |
| `amber-hi` #ffe0ad | 光最亮的芯 | 焦點框、火花、聚光中心、線框按鈕字 | 不當內文字色 |
| `amber-lo` #e0702c | 光的尾焰 | 漸層收尾、光暈外圈 | 不單獨當文字色（對比不足） |
| `on-amber` #2a1606 | 琥珀上的墨 | 實心琥珀按鈕的文字 | 不放在暗底上 |
| `beam-core` #fff3dc | 流光最亮的一瞬 | 流光邊框漸層的峰值 | 不擴散成第二種光色 |
| `vfx-core` #3a2334、`vfx-edge` #1d1626 | 粒子舞台的放射底 | 粒子漩渦舞台背景 | 不用在其他舞台 |

不要引入第二種強調色；冷色光一進來，琥珀就不再是唯一光源。

## Typography

Noto Serif TC 是展品標籤，Noto Sans TC 是說明牌。標題用襯線壓場，內文用黑體保持安靜。

```html
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700&family=Noto+Serif+TC:wght@700;900&display=swap" rel="stylesheet">
```

字級在實作中以 `clamp()` 隨視窗縮放；token 記錄的是上限換算值（1rem = 16px）。

| Token | 上限 | 實作 clamp | 用途 |
|---|---|---|---|
| `display` | 136px | `clamp(3rem, 12vw, 8.5rem)` | 主標題，900 字重，行高 1.16 |
| `section-title` | 40px | `clamp(1.6rem, 4vw, 2.5rem)` | 每區標題，襯線 700 |
| `beam-title` | 35px | `clamp(1.5rem, 4vw, 2.2rem)` | 流光面板標題 |
| `card-title` | 24px | 固定 1.5rem | 聚光卡片標題 |
| `lead` | 26px | `clamp(1.1rem, 2.6vw, 1.6rem)` | 流光副標，500 字重 |
| `button-label` | 17px | 固定 1.05rem | 磁吸按鈕，700 字重 |
| `body` | 16px | 固定 | 內文，行高 1.75 |
| `card-body`／`note` | 15px | 固定 .95rem／.925rem | 卡片內文、移植方式附註 |
| `source-label` | 14px | 固定 .875rem | 每區上方的來源與授權標籤，琥珀色 |
| `hint` | 13px | 固定 .8rem | 舞台角落的操作提示 |

## Layout

- 內容寬 `min(1080px, 100% − 40px)` 置中，左右各留 20px。
- 每區上方留白 `clamp(64px, 10vw, 128px)`；主視覺至少 92vh，標題垂直置中。
- 每區結構固定：來源標籤（琥珀小字）→ 襯線標題 → 舞台 → 附註（移植方式一句話）。
- 舞台是 `stage` 底、1px `line` 邊框、20px 圓角的展台；操作提示固定在舞台左下角，不擋互動。
- 聚光卡片三欄、間距 16px、最小高 250px；760px 以下改單欄、最小高 200px。
- 磁吸舞台高 340px（手機直排 380px）；黏液舞台高 420px（手機 360px）；粒子舞台高 `min(76vh, 620px)`、最小 420px。
- 流光面板最寬 720px，內距 `clamp(32px, 6vw, 64px)`。
- 任何寬度都不得出現橫向捲動（桌面與 375px 手機皆已截圖驗證）。

## Elevation & Depth

深度靠光，不靠陰影。

- 舞台與頁面的層次只用底色一階差（`ink` → `stage`）加 1px 邊框，沒有投影 token。
- 聚光卡片的光分兩層：邊框層的放射漸層半徑 220px（`amber-hi` → `amber-lo` 35% → 透明 70%），內層半徑 260px、琥珀 20% 透明度；邊框先亮、底色跟上。
- 流光邊框疊一層同形狀的模糊光暈（blur 10px、透明度 .8），光像溢出邊緣。
- 示範光點帶雙層光暈：8px 半透明環加 24px 琥珀輝光。
- 粒子舞台底是放射漸層（`vfx-core` 中心 → `vfx-edge` 70%），粒子本身在 shader 裡畫圓形光點，零貼圖。

## Shapes

- 舞台 20px、卡片 18px（內層 17px）、流光面板 24px：大圓角是展台的邊。
- 按鈕一律藥丸形（99px）；火花、液滴、示範光點、漣漪都是正圓。
- 沒有直角元素；銳角會跟「光的流動」打架。

## Motion & Micro-interaction

### Token

| Token | 什麼在動 | 做法 |
|---|---|---|
| `reveal` | 區塊進場 | 上移 16px 淡入，600ms；只有 JS 啟用時才先隱藏，且有逾時保底 |
| `scramble-tick` | 標題解碼 | 每 55ms 換一批隨機字，350ms 後逐字鎖定，每字間隔 220ms |
| `shimmer` | 副標流光 | 250% 寬漸層裁切在文字上，4.5s 線性循環 |
| `ripple` | 點擊漣漪 | 650ms ease-out 擴散淡出 |
| `spark` | 點擊火花 | 14 顆 7px 光點，700ms cubic-bezier(0.2, 0.7, 0.3, 1) 飛散縮小 |
| `ghost-fade` | 示範光點進出 | 300ms 淡入淡出 |
| `beam-spin` | 流光邊框 | conic-gradient 角度旋轉一圈 5s 線性循環 |

### 六種效果的參數

1. **文字解碼**（Motion Primitives）：隨機字池是「光影流星火水雲電波晶塵焰虹霧霓漩環粒融」這類光感字，未鎖定的字以琥珀 65% 透明度顯示；標題的 `aria-label` 給讀屏完整文字，動畫層 `aria-hidden`。
2. **磁吸按鈕**（Motion Primitives、Cult UI）：游標進入 210px 範圍，按鈕以彈簧（剛性係數 .12、阻尼 .78）朝游標位移，位移係數 .45 隨距離衰減；點擊迸發漣漪加 14 顆火花（飛散 50–100px）。閒置 1.2 秒後示範光點沿橢圓軌跡自動示範。
3. **聚光卡片**（Cult UI）：游標座標寫進每張卡片的 CSS 變數 `--mx/--my`，三張連動、鄰卡接餘光；閒置 2 秒後光源自動繞行（每張相位差 2.1 rad）。
4. **流光邊框**（Libraries.dev）：`@property --ang` 旋轉 conic-gradient，遮罩只留 2px 邊框，漸層峰值 `beam-core`；舊瀏覽器不支援 `@property` 時退化為靜態漸層邊框。面板上有暫停／繼續流光的切換（`aria-pressed`）。
5. **黏液融球**（Libraries.dev）：8 顆漂移液滴加一顆跟隨指標的領頭滴與拖尾滴，SVG 先模糊再拉高透明度對比，靠近的圓長出液橋；指標靠近時液滴被吸過去（吸引係數 .5）。低階手機上 SVG filter 較吃效能。
6. **粒子漩渦**（00GameDevs-VFX-Library）：Three.js r128，粒子位置由 shader 即時計算，桌面 11,000 顆、窄螢幕（<600px）5,000 顆；點擊引爆煙火。Three.js 載不到時顯示設計好的 fallback（琥珀光環加繁中說明），不是黑洞。

### 降級

- `prefers-reduced-motion`：全部動畫與轉場停用，磁吸、火花、示範光點關閉，進場內容直接顯示，提示文字改為說明已依系統設定關閉。
- 動畫迴圈只在舞台進入視窗時跑（IntersectionObserver），離開即停。
- 正式開啟需要網路載 Three.js 與 Google Fonts；離線時粒子區走 fallback、字體退回系統字。

## Voice & Content Strategy

- **語氣：** 展場導覽員，句子短、先講手感再講原理。
- **每區標題**是邀請句（「靠近一點，按鈕會迎上來」），不是功能名詞。
- **來源標籤**固定格式：「效果名｜原理參考 來源，MIT 授權」，放在標題上方，琥珀小字。
- **附註**一句話交代移植方式，讓讀者知道這是原生重寫、不是貼上元件。
- **舞台提示**只寫一個動作（「移動或觸碰畫面，拖出一顆新的液滴」），閒置示範時明說正在自動示範。
- **結尾**固定授權聲明：僅參考 MIT 來源的效果原理、程式碼自行撰寫、Three.js 為 MIT。

## Components

### 風格原生互動原則

這套系統的互動是**手就是光源**：靠近、點按、拖曳、閒置觀看，每種效果用自己的物理回應，不套用固定的是非二元決策按鈕。

1. **靠近即回應：** 磁吸按鈕迎向游標、聚光卡片邊框追光、液滴被指標吸引——距離本身就是輸入。
2. **點按即迸發：** 點擊磁吸按鈕放漣漪火花、點擊粒子舞台引爆煙火、點擊重播讓標題重新解碼；回饋在原地發生，不跳頁、不彈窗。
3. **拖曳即塑形：** 在黏液舞台移動或觸碰，拖出一顆新的液滴並與既有液滴融合。
4. **閒置即示範：** 沒人操作時示範光點、聚光繞行、液滴漂移、粒子自動播放——畫面永遠活著，但一碰就交還控制權。
5. **流光可暫停：** 唯一需要開關的是持續旋轉的流光邊框，用面板內的切換控制並以 `aria-pressed` 宣告狀態。

### 舞台

`<div class="stage">` 包住每種效果，`overflow: hidden` 加 `isolation: isolate` 讓光不溢出展台。提示文字絕對定位在左下，`pointer-events: none`。

### 磁吸按鈕

藥丸形、內距 18px 34px、700 字重。實心版琥珀底配 `on-amber` 字；線框版 `ink` 底、琥珀框、`amber-hi` 字。鍵盤觸發（`detail === 0`）時漣漪從按鈕中心迸發。焦點框 3px `amber-hi`、外距 4px。

### 聚光卡片

外層 1px 內距當邊框光的畫布，內層 17px 圓角、`stage` 底加暖光漸層；內容靠下對齊，標題襯線、內文 `muted`。卡片本身不可點，互動是光的移動。

### 流光面板

24px 圓角、`stage` 底，2px 流光邊框加模糊光暈層。內容是「只強調一件事」的文案加暫停切換與幽靈按鈕（1px `line` 框、藥丸形，滑過時框轉琥珀）。

### 黏液與粒子舞台

黏液是全幅 SVG，`touch-action: pan-y` 保留垂直捲動；粒子舞台游標為十字，canvas 對讀屏隱藏（`aria-hidden`），fallback 光環加說明在載入失敗時出現。

## Do's and Don'ts

**要**

- 每種效果標明原理來源與 MIT 授權，程式碼自己寫。
- 閒置時讓畫面自己示範，一有操作立刻交還控制權。
- 先做 fallback 再做特效：載不到函式庫、減少動態、舊瀏覽器都要有體面的退路。
- 窄螢幕降低粒子數，動畫只在舞台可見時跑。
- 更新效果後實際打開減少動態模式與手機寬度檢查。

**不要**

- 不要把 React Bits／Animate UI 的元件包進要販售或再散布的模板（Commons Clause）；Aceternity／Skillry 未讀條款前不採用。
- 不要引入第二種強調色或冷色光。
- 不要寫死固定的是非二元決策按鈕；互動隨效果的物理設計。
- 不要讓特效劫持捲動；黏液舞台保留 `pan-y`，使用者停手畫面就停。
- 不要把重要文字只畫在 canvas 或 shader 裡。
- 不要用頻閃或高頻跳動製造刺激；光的節奏以秒計，不以幀計。
