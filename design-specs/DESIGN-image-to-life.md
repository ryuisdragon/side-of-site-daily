---
version: alpha
name: 圖活過來 Image to Life
description: 一段 prompt 把任何靜態圖變成電影感的活藝術品。不指定動作，把導演權交給模型——它自己讀圖的視覺語言、構圖、氛圍與隱含能量，用原作風格的原生技法逐步揭示重構，從微動爬到高潮，再無縫回到原構圖做 perfect loop。
colors:
  ink: "#1a1714"
  paper: "#f4efe6"
  accent: "#b03a2e"
  muted: "#6e655a"
motion:
  total:
    duration: 10000ms
    delay: 0ms
    timingFunction: ease-in-out
  awakening:
    duration: 2500ms
    delay: 0ms
    timingFunction: ease-out
  build:
    duration: 4000ms
    delay: 2500ms
    timingFunction: ease-in-out
  climax:
    duration: 2000ms
    delay: 6500ms
    timingFunction: cubic-bezier(0.2, 0.7, 0.3, 1)
  return:
    duration: 1500ms
    delay: 8500ms
    timingFunction: ease-in-out
  camera-push:
    duration: 6500ms
    delay: 0ms
    timingFunction: ease-in-out
components:
  canvas:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
  caption:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.muted}"
  accent-mark:
    backgroundColor: "{colors.accent}"
---

# 圖活過來 Image to Life

## Overview

這不是一套配色，是一套**圖生影片的導演方法**：一段固定 prompt，餵給圖生影片模型（原作是 Kling 4.5 Preview），任何靜態圖——AI 圖、插畫、海報、實拍——都能變成一段有敘事弧的活藝術品。換圖不用改 prompt，因為 prompt 不描述畫面內容，只描述「怎麼活過來」。

**大膽全花在「把導演權交給模型」這件事。** 不逐項指定誰動、怎麼動；叫模型自己分析圖的視覺語言、構圖、氛圍與隱含能量，自主導演一場獨一無二的動畫。人只負責選圖和驗收。

適合藝術圖、插畫、海報、主視覺做 loop 動態；社群貼文的活圖、網站 hero 的呼吸感背景。不適合需要精確動作控制的產品演示、人物口型對話，或畫面資訊必須逐字可讀的場景（動起來文字容易糊）。

### 核定與來源

- **狀態：** 實測通過後收進規格庫。
- **Prompt 來源：** @ibexdream.ai 於 Threads 分享（2026-12-22，https://www.threads.com/@ibexdream.ai/post/DhQxInZCWfw），原作以 Kling 4.5 Preview 把其登上 Midjourney Magazine 的作品動起來。原文為作者串文兩段合併。
- **實測紀錄：** 以一張中國水墨神獸畫（猲狙，紅鬃、骷髏項鍊、雲紋、煙尾、右側落款）實跑：10 秒、720×960 直式、含音效。鏡頭推近、神獸齜牙逼近，中段高潮仰頭怒吼、雙眼紅光、墨點飛濺，最後收回原構圖，落款完整保留，水墨質感全程一致。驗收通過。
- **授權注意：** Prompt 為作者公開分享的使用方法，引用時標明出處；生成影片的商用權利依所用模型平台條款，輸入圖片本身的權利另計。

### Prompt 原文（直接複製）

```text
Transform the supplied image into a cinematic, living artwork. Analyze its visual language, composition, mood, and implied energy to autonomously direct a unique animation. Progressively reveal and reconstruct the artwork through techniques native to its original visual style. Bring individual elements to life with independent motion, natural interactions, and expressive detail.

Build a visual narrative from subtle movement to an extraordinary cinematic climax, letting the artwork transcend its original boundaries. Use purposeful camera movement, dynamic pacing, dramatic transitions, and synchronized sound design.

Preserve the original aesthetic, colors, textures, and visual identity throughout. Adapt the entire narrative to the available duration and seamlessly return to the original composition for a perfect loop.

Let the image itself inspire how it comes alive.
```

## Colors

這套規格不定義配色——**顏色就是原圖的顏色**。Prompt 明文要求保留原美學、色彩、質感與視覺身分；生成結果若色偏、風格漂移，就是失敗，重跑而不是修色。

Frontmatter 的四個 token 只描述實測水墨範例的畫布關係，作為「原圖即配色」的示意：`paper` 是宣紙底、`ink` 是墨、`accent` 是紅鬃與落款印、`muted` 是淡墨。換一張圖，這四個值就換成那張圖自己的主色關係，規格的其餘部分不變。

## Typography

畫面裡的文字屬於原圖（落款、標題字、海報字），規格不新增字體。要求只有一條：**原圖文字全程保留且可讀**——實測中「猲狙」落款完整存活，是驗收項目之一。若生成讓文字變形、消失或長出亂碼，重跑；必要時在 prompt 後補一句強調保留文字與落款。

## Layout

- 畫幅跟原圖走：直式圖出直式影片（實測 720×960），橫式出橫式，不裁切、不加邊框填充。
- 首尾幀都是原圖構圖；中段允許超越原邊界（元素衝出畫框、鏡頭穿越），結尾必須回到原構圖。
- 主體位置與視覺重心不漂移；鏡頭運動是推近、環繞、穿越這類有目的的移動，不是無意義晃動。

## Elevation & Depth

深度來自原圖自己的空間暗示被打開：前景元素先動、背景後動，雲霧、煙、水這類介質負責分層。水墨範例裡煙尾與雲紋先流動，神獸本體隨後逼近——層次是原畫的筆意順序，不是外加的視差效果。

## Shapes

形狀語言完全繼承原作：水墨就用墨暈、飛白、筆觸生長；像素圖就用像素溶解；油畫就用顏料堆疊。Prompt 的關鍵句是 "techniques native to its original visual style"——揭示與重構的手法必須是該風格原生技法，不套用通用轉場。

## Motion & Micro-interaction

### 敘事弧 Token（以 10 秒實測為基準）

| Token | 階段 | 內容 |
|---|---|---|
| `awakening` | 0–2.5s | 微動甦醒：介質先流動（煙、雲、水、光），主體只有呼吸級的動靜 |
| `build` | 2.5–6.5s | 元素各自獨立運動、自然互動，鏡頭有目的推近（`camera-push`），節奏漸強 |
| `climax` | 6.5–8.5s | 電影高潮：主體最大動作（怒吼、躍起、綻放），可超越原邊界，音效同步峰值 |
| `return` | 8.5–10s | 收束回原構圖，動作與介質回到首幀狀態，perfect loop 接點無跳切 |
| `total` | 全長 | 依平台可用時長等比縮放各階段，弧形不變 |

### 結構拆解（prompt 為什麼有效）

1. **導演角色：** 開頭叫模型分析 visual language / composition / mood / implied energy 並 autonomously direct——模型先讀圖再決定動作，所以換圖不用改 prompt。
2. **原生技法重構：** progressively reveal and reconstruct + techniques native to its original visual style——動畫手法從原作風格長出來，不套模板轉場。
3. **元素獨立生命：** individual elements、independent motion、natural interactions——不是整圖一起晃，是每個元素有自己的物理。
4. **敘事弧：** subtle movement → extraordinary cinematic climax，配 purposeful camera movement、dynamic pacing、dramatic transitions、synchronized sound design。
5. **保留約束：** preserve aesthetic / colors / textures / visual identity throughout——風格漂移的煞車。
6. **Loop 收尾：** adapt to available duration + seamlessly return to original composition for a perfect loop——時長自適應且可無限循環播放。
7. **金句收尾：** "Let the image itself inspire how it comes alive."——再次把詮釋權交給圖本身。

### 用法

- 選一張主體明確、有隱含能量的圖（姿態、介質、光影、視線方向都算）；平靜無張力的圖活過來也平靜。
- Prompt 原文整段貼上，不逐圖修改；最多在結尾補一句該圖的保留重點（如文字落款、品牌標誌）。
- 直式圖配直式輸出（社群、手機桌布）；橫式圖配橫式（網站 hero、簡報封面）。
- 驗收四項：風格與色彩未漂移、原圖文字可讀、高潮有記憶點、loop 接點無跳切。不過就重跑，隨機性是這套方法的一部分。
- 強度可調：要更兇就在補句加重 climax，要更靜就要求全程 subtle、拿掉超越邊界。

## Voice & Content Strategy

- 對外說明時講方法不講參數：「把導演權交給模型，圖自己決定怎麼活」。
- 分享成品時標明 prompt 出處 @ibexdream.ai 與所用模型。
- 不把生成結果宣稱為手繪動畫或原作者作品；原圖作者與生成加工要分清楚。

## Components

### 風格原生互動原則

這套規格的互動是**圖自己活，觀者只負責看與重播**，不套用固定的是非二元決策按鈕。

1. **自動循環：** 成品是 perfect loop，嵌入頁面就自動播放、靜音、循環，不需要播放鍵儀式。
2. **懸停喚醒：** 用在網頁時，靜態原圖與活圖同構圖疊放，游標靠近或觸碰才讓它活過來，離開回到靜態——甦醒本身就是互動。
3. **點按重演：** 點擊重播完整敘事弧（甦醒→高潮→回原圖），不跳段、不快轉。
4. **減少動態降級：** `prefers-reduced-motion` 時只顯示原圖靜態版，構圖完全一致，資訊零損失。

### 畫布

影片元素與原圖同寬高比，`object-fit: cover` 不裁主體；海報幀（poster）用原圖本身，載入前後無跳動。

### 說明牌

需要標註時用 `caption`（紙底淡墨字）一行交代方法與出處，不擋畫面、不加浮水印式品牌。

## Do's and Don'ts

**要**

- Prompt 原文整段使用，先讓模型自己導演，再依驗收結果微調補句。
- 選有隱含能量的圖；能量越明確，高潮越有記憶點。
- 驗收風格、文字、高潮、loop 接點四項，不過就重跑。
- 引用方法時標明 @ibexdream.ai 出處與所用模型。
- 網頁嵌入時做懸停喚醒與減少動態降級，靜態原圖永遠是保底。

**不要**

- 不要逐項指定動作清單——那會把導演權收回來，退化成普通圖生影片。
- 不要接受風格漂移：水墨變 3D、插畫變照片，就是失敗。
- 不要裁切原圖構圖去遷就輸出比例；畫幅跟原圖走。
- 不要寫死固定的是非二元決策按鈕；互動是甦醒、重演、循環。
- 不要把生成影片冒充原作者手作，或隱瞞原圖出處。
