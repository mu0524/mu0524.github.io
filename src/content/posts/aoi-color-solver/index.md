---
title: "叫 AI 玩調色遊戲，它玩到 100%"
published: 2026-12-29T15:00:00+08:00
description: "本來只是想看 Claude Code 幫我玩線上調色遊戲，攪顏料的畫面很療癒；結果它從手動試色，一路玩到推導混色公式，最後做成一個會自動調色的瀏覽器擴充功能"
image: ./cover.png
tags: [Claude Code, AI, 擴充功能]
category: AI 工具
subcategory: Claude Code
draft: false
---

![左邊是方吉自己拿著刮刀，困惑地看著調色盤上攪得混濁的顏料；右邊是方吉抱著杯子休息，筆電伸出機械手臂幫忙把顏料攪成均勻的淡藍色](./intro.png)

## 🔍 前言

[Aoi Colormatching](https://aoicolormixing.com/match/) 是一個線上調色遊戲：給你一個目標顏色和九種顏料，一份一份加進調色盤，用刮刀攪勻，再看吻合度有幾 %

我把網址丟給 Claude Code，只說了一句「操控這個遊戲」，想看它會怎麼玩

它真的自己加顏料、拿刮刀攪拌，看藍色、綠色、白色慢慢融成一片，意外地很療癒 😂

![調色盤上的藍、綠松石、白色顏料已經攪成一片藍色，上方是目標色天青藍 #4992C6](./first-mix.png)

第一題「天青藍」就拿到 98%。然後我多說了一句：「我想看你玩到 100%」，事情就開始往奇怪的方向發展了

---

## 🎨 顏料混色不是平均

98% 用肉眼已經看不出差別，但色碼不會騙人：目標是 `#4992C6`，調出來是 `#4A97CD`

要完全相同，就不能靠感覺，得先知道「這幾種顏料加在一起會變成什麼顏色」

直覺會想到 RGB 取平均，但顏料不是這樣混的。拉拉看下面的滑桿，黃色加藍色，平均會變成灰，顏料卻會偏綠：

:::codepen{title="RGB 平均 vs 顏料混色" height="480"}
```html
<div class="colors">
  <div><span id="avg"></span>RGB 平均<b id="avgText"></b></div>
  <div><span id="paint"></span>像顏料一樣混<b id="paintText"></b></div>
</div>
<div id="controls"></div>
```
```css
body {
  margin: 0;
  padding: 20px;
  background: #fff;
  color: #454545;
  font: 15px/1.6 "Noto Sans TC", sans-serif;
}
.colors {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  margin-bottom: 16px;
}
.colors span {
  display: block;
  height: 120px;
  margin-bottom: 8px;
  border-radius: 16px;
}
.colors b {
  display: block;
}
label {
  display: grid;
  grid-template-columns: 20px 3em 1fr 3em;
  gap: 10px;
  align-items: center;
  min-height: 36px;
}
label i {
  width: 20px;
  height: 20px;
  border: 1px solid #e6e6e6;
  border-radius: 50%;
}
input {
  width: 100%;
  accent-color: #454545;
}
```
```js
const paints = [
  { name: "黃色", hex: "#ffda00", drops: 3 },
  { name: "鈷藍", hex: "#1d4ec6", drops: 3 },
  { name: "白色", hex: "#f6f3ee", drops: 2 },
  { name: "洋紅", hex: "#d91f7a", drops: 0 },
];
const $ = (id) => document.getElementById(id);
const toRgb = (hex) => [1, 3, 5].map((i) => parseInt(hex.slice(i, i + 2), 16));
const toHex = (rgb) =>
  "#" + rgb.map((v) => Math.round(v).toString(16).padStart(2, "0")).join("").toUpperCase();

// sRGB 與線性光互轉
const toLinear = (v) => {
  v /= 255;
  return v <= 0.04045 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4;
};
const toSrgb = (l) =>
  255 * (l <= 0.0031308 ? 12.92 * l : 1.055 * l ** (1 / 2.4) - 0.055);

// 依份數加權：encode 轉換後取平均，再用 decode 轉回來
function mix(encode, decode) {
  const total = paints.reduce((sum, p) => sum + p.drops, 0);
  if (!total) return "#FFFFFF";
  return toHex(
    [0, 1, 2].map((ch) =>
      decode(paints.reduce((sum, p) => sum + p.drops * encode(toRgb(p.hex)[ch]), 0) / total)
    )
  );
}

const POWER = 0.025;
const MIN = 0.001; // 色版為 0 時的下限

function render() {
  const avg = mix((v) => v, (v) => v);
  const paint = mix(
    (v) => Math.max(toLinear(v), MIN) ** POWER,
    (v) => toSrgb(v ** (1 / POWER))
  );
  $("avg").style.background = $("avgText").textContent = avg;
  $("paint").style.background = $("paintText").textContent = paint;
}

$("controls").innerHTML = paints
  .map(
    (p, i) => `<label><i style="background:${p.hex}"></i>${p.name}
      <input type="range" min="0" max="5" value="${p.drops}" data-i="${i}">
      <span>${p.drops} 份</span></label>`
  )
  .join("");
$("controls").addEventListener("input", (e) => {
  paints[e.target.dataset.i].drops = Number(e.target.value);
  e.target.nextElementSibling.textContent = `${e.target.value} 份`;
  render();
});
render();
```
:::

顏料是靠「吸收光」呈現顏色，每多加一種，就再擋掉一部分光，所以效果比較接近**相乘**，不是相加

Claude 把每次調出來的顏色記下來，拿不同公式去比對，最接近的是：先轉成線性光，再取**加權的冪平均**，指數大約 0.03，幾乎等於幾何平均

```
混色 = ( Σ 份數 × 顏料^0.03 ÷ 總份數 ) ^ (1 / 0.03)
```

這也解釋了為什麼黑色和濃色特別難控制，多加一份就回不去了

> [!NOTE]
> 這是從調色結果反推的近似公式，不是遊戲的原始碼

---

## ✂️ 關鍵是「倒掉一半」

有了公式，就能把所有組合算過一遍，挑最接近的那組。但調色盤**最多只能放 10 份**，只用整數份的話，第二題「石楠紫」最好的配方還是差了約 2 個色階

解法是一顆很不起眼的按鈕：**倒掉一半**

我原本以為它是加太多時用來反悔的，其實它可以把刻度變細：

| 做法 | 能調的最小單位 |
| --- | --- |
| 直接加 | 1 份 |
| 倒掉一半，再繼續加 | 0.5 份 |
| 倒掉兩次 | 0.25 份 |

第一輪調到 `#8E87A3`，跟目標 `#8F88A4` 的三個色版都只差 1，得到 99%；第二輪先算好一組含 0.5 份的配方再動手，就是 100% 了 ✨

![遊戲結果畫面：目標與調出的顏色都是 #8F88A4，吻合度 100%](./perfect.png)

---

## 🧩 做成擴充功能

既然流程都固定了，我就問它：「那你做成一個擴充功能？」

![自動調色流程：讀題後計算配方，加料攪拌，再量色；色碼相同就交卷，不同就把誤差記下來，回到計算配方](./flow.png)

遊戲頁面右上角會多一個面板，按下「自動調到 100%」，它就會自己讀題、算配方、加料、攪拌、量色，**色碼完全相同才交卷**

![擴充功能面板顯示三星題的配方與完全相同的結果，遊戲畫面的吻合度是 100%](./extension.png)

### 三星題打臉了公式

第一次實戰三星題「深綠」，調出來的紅色就差了 35

原因是這組顏料有好幾個的紅色值是 `0`，在相乘的世界裡，0 會把整個色版吃掉，所以要給它一個下限值，而之前的題目剛好都沒遇過

補上下限之後還是有小誤差。Claude 試了三種更複雜、更像真實光譜的模型，結果一種更差、一種遇到鮮豔的顏料就錯得離譜、一種表現忽好忽壞，最後全部放棄，改成**保留簡單的公式，用已經調過的結果去修正附近的誤差**

### 看起來合理的原因，不一定是原因

改完之後，結果反而更差

截圖上有幾塊深色，看起來就是**還沒攪勻就去量顏色**，很合理吧？但它沒有直接改，而是先做了一個實驗：同一坨顏料連續攪 9 輪，看量到的顏色會不會變

結果從第 2 輪開始，色碼就完全沒變過，**猜錯了**

把每一筆紀錄攤開來看才發現，公式預測得很準，程式是「明知道會差 4，還是選了那個配方」，因為更接近的組合都已經試過了。真正的問題是刻度不夠細，讓它學會倒掉兩次之後，深綠一次就中 🎯

> [!TIP]
> 找到一個聽起來很合理的原因時，先花一分鐘驗證，再決定要不要照著改

---

## 📊 換成沒看過的題目

深綠試了三十次左右才過，不能算數。所以接著讓它連續玩 6 題沒看過的：

| 目標色 | 第幾次命中 | 花費時間 |
| --- | --- | --- |
| `#98369B` | 2 | 32 秒 |
| `#AC651D` | 5 | 109 秒 |
| `#C97F63` | 5 | 91 秒 |
| `#93C5B6` | 2 | 31 秒 |
| `#958CAC` | 1 | 8 秒 |
| `#B98C97` | 7 | 130 秒 |

6 題全部調到色碼完全相同。不過樣本不多，不代表每題都會中，所以試滿 8 次還沒命中時，它會停下來，不會硬交卷

---

## 🖐️ 手動玩也用得到的技巧

- **先定色相，再調深淺**：先用兩三種顏料抓出顏色，再加白色或黑色
- **黑色和濃色最後加**：一次一份，加多了很難救
- **差一點點時，先倒掉一半再補**：不要硬加
- **滿 10 份之後，再點顏料不會有反應**：記得看份數

擴充功能適合自己玩，跟朋友連線對戰時就關掉吧，不然就沒意思了

---

## 📝 小結

- 🎨 顏料混色接近相乘，不是 RGB 平均
- ✂️ 「倒掉一半」可以做出 0.5、0.25 份，是 100% 的關鍵
- 🔬 簡單的公式加上實測修正，比複雜的模型好用
- 🧪 合理的解釋也要先驗證

本來只是想看 AI 玩遊戲，最後多了一個擴充功能和一條混色公式。不過說真的，我最喜歡的還是看它攪顏料 🥄
