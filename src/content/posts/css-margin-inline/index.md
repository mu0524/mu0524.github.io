---
title: "margin: 0 auto，那個 0 你真的要嗎？"
published: 2026-12-31T13:40:00+08:00
description: "只是想讓標題置中，上下間距卻跟著不見了？從 margin: 0 auto 的那個 0 說起，整理 margin-inline 跟 margin 的差別、什麼時候該用哪一個，附 CodePen 範例。"
image: ./cover.png
tags: [CSS, margin, 邏輯屬性]
category: 前端開發
subcategory: CSS
draft: false
---

## 🔍 前言

要讓區塊水平置中，手指會自己打出這行：

```css
margin: 0 auto;
```

寫了這麼多年，我從來沒懷疑過前面那個 `0`

直到有次只是想讓標題置中，結果標題跟下面內文黏在一起了 😶

兇手就是那個 `0`：我想改的只有左右，它卻**順便把上下也歸零**

而 `margin-inline` 就是只管左右的寫法：

```css
margin-inline: auto;
```

---

## 🧩 差在哪裡？

先講結論：

| 寫法 | 會動到哪幾邊 |
| --- | --- |
| `margin` | 上、右、下、左，**四邊一起設定** |
| `margin-inline` | 只有行內方向的兩邊，一般網頁就是**左、右** |
| `margin-block` | 只有區塊方向的兩邊，一般網頁就是**上、下** |

![margin: 0 auto 會設定四邊，上下變成 0、左右變成 auto；margin-inline: auto 只設定左右，上下維持原本的值](./compare.png)

`margin` 是四邊的簡寫，不管你寫幾個值，四邊都會被設定到，**沒有「這邊我不想動」的選項**

`margin-inline` 則是這兩個屬性的簡寫：

```css
margin-inline: 20px 40px;

/* 等同於 */
margin-inline-start: 20px; /* 行的開頭，一般是左邊 */
margin-inline-end: 40px;   /* 行的結尾，一般是右邊 */
```

只寫一個值，就是兩邊一樣

> [!NOTE]
> 這裡的 `inline` 指的是**文字排列的方向**，跟 `display: inline` 沒有關係，區塊元素一樣可以用

---

## 😶 那個 0 做了什麼好事

假設標題本來就有設定下方間距，後來想在某個區塊裡讓它置中：

```css del={8} ins={9}
.title {
  width: fit-content;
  margin-bottom: 32px;
}

.newsArea .title {
  /* 只是想置中 */
  margin: 0 auto;       /* margin-bottom 變成 0 */
  margin-inline: auto;  /* margin-bottom 還是 32px */
}
```

切換看看，注意**標題和內文之間的距離** 👇

:::codepen{title="margin: 0 auto vs margin-inline: auto" height="380"}
```html
<div class="buttons">
  <button data-mode="" class="current">原本</button>
  <button data-mode="useMargin">margin: 0 auto</button>
  <button data-mode="useInline">margin-inline: auto</button>
</div>
<div class="box" id="box">
  <h2 class="title">最新消息</h2>
  <p class="text">標題原本設定了 margin-bottom: 32px</p>
</div>
<p class="result">目前標題的 margin-bottom：<b id="value"></b></p>
```
```css
body {
  margin: 0;
  padding: 20px;
  background: #f5f5f5;
  color: #454545;
  font-family: system-ui, sans-serif;
}

.buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 16px;
}

button {
  padding: 8px 16px;
  border: 1px solid #c7c7c7;
  border-radius: 999px;
  background: #fff;
  color: #454545;
  font-size: 14px;
  cursor: pointer;
}

button.current {
  background: #454545;
  color: #fff;
}

.box {
  padding: 20px;
  border-radius: 12px;
  background: #fff;
}

.title {
  width: fit-content;
  margin: 0 0 32px;
  padding: 8px 16px;
  background: #e6e6e6;
  font-size: 24px;
}

.useMargin .title {
  margin: 0 auto;
}

.useInline .title {
  margin-inline: auto;
}

.text {
  margin: 0;
  padding: 8px 16px;
  border: 1px dashed #929292;
}
```
```js
const box = document.getElementById("box");
const value = document.getElementById("value");
const buttons = document.querySelectorAll("button");

function update() {
  const title = box.querySelector(".title");
  value.textContent = getComputedStyle(title).marginBottom;
}

buttons.forEach((button) => {
  button.addEventListener("click", () => {
    buttons.forEach((item) => item.classList.remove("current"));
    button.classList.add("current");
    box.className = `box ${button.dataset.mode}`;
    update();
  });
});

update();
```
:::

兩個都有置中，但 `margin: 0 auto` 讓標題直接貼到內文上

最麻煩的是它**不會報錯**，畫面只是「怪怪的」。  
然後我就會很自然地再補一行 `margin-bottom: 32px` 把它救回來，自己挖洞自己填 🫠

> [!TIP]
> 寫之前先問自己：上下的間距，我是**真的要歸零**，還是**根本沒想到它**？  
> 沒想到的話，就用 `margin-inline`

---

## 🌏 它其實不是「左右」

前面一直說 `margin-inline` 是左右，嚴格來說不太對

`margin-left` 永遠是左邊，這種叫**物理屬性**。  
`margin-inline-start` 是「文字開頭的那一邊」，會跟著書寫方向改變，這種叫**邏輯屬性**

| 書寫方向 | `margin-inline-start` 是哪一邊 | `margin-inline-end` 是哪一邊 |
| --- | --- | --- |
| 中文、英文橫書 | 左 | 右 |
| 阿拉伯文、希伯來文（`direction: rtl`） | 右 | 左 |
| 直書（`writing-mode: vertical-rl`） | 上 | 下 |

下面的方塊都只寫了 `margin-inline-start: 60px`，切換書寫方向，看看空白跑去哪一邊：

:::codepen{title="margin-inline-start 會跟著書寫方向改變" height="380"}
```html
<div class="buttons">
  <button data-mode="" class="current">橫書</button>
  <button data-mode="rtl">由右到左</button>
  <button data-mode="vertical">直書</button>
</div>
<div class="box" id="box">
  <div class="item">margin-inline-start</div>
</div>
```
```css
body {
  margin: 0;
  padding: 20px;
  background: #f5f5f5;
  color: #454545;
  font-family: system-ui, sans-serif;
}

.buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 16px;
}

button {
  padding: 8px 16px;
  border: 1px solid #c7c7c7;
  border-radius: 999px;
  background: #fff;
  color: #454545;
  font-size: 14px;
  cursor: pointer;
}

button.current {
  background: #454545;
  color: #fff;
}

.box {
  width: 100%;
  height: 260px;
  border-radius: 12px;
  background: #e6e6e6;
}

.box.rtl {
  direction: rtl;
}

.box.vertical {
  writing-mode: vertical-rl;
}

.item {
  margin-inline-start: 60px;
  padding: 16px;
  background: #454545;
  color: #fff;
}
```
```js
const box = document.getElementById("box");
const buttons = document.querySelectorAll("button");

buttons.forEach((button) => {
  button.addEventListener("click", () => {
    buttons.forEach((item) => item.classList.remove("current"));
    button.classList.add("current");
    box.className = `box ${button.dataset.mode}`;
  });
});
```
:::

如果網站有阿拉伯文版，用 `margin-left` 的地方要一個一個翻成 `margin-right`，用 `margin-inline-start` 就不用另外改

沒有這種需求也沒關係，光是「不會動到上下」就已經值得用了

---

## 🎯 什麼時候用哪一個？

| 想做的事 | 寫法 |
| --- | --- |
| 水平置中，上下不要動 | `margin-inline: auto` |
| 水平置中，上下**確定要歸零** | `margin: 0 auto` |
| 四邊一起清掉 | `margin: 0` |
| 只改上下 | `margin-block: 20px` |
| 只改一邊 | `margin-bottom: 20px` |
| 多語系網站，要跟著書寫方向走 | `margin-inline-start`／`margin-inline-end` |

所以 `margin` 沒有不好，**四邊都要設定**的時候，它還是最短的寫法

`padding` 也有同樣的一組：`padding-inline`、`padding-block`，用法一模一樣

---

## ⚠️ 注意事項

**1. 還是要有寬度才能置中**

`margin-inline: auto` 置中的條件跟 `margin: 0 auto` 一樣：區塊元素要有 `width`、`max-width` 或 `width: fit-content`，不然它本來就撐滿整列，沒有空間可以分

**2. 跟 `margin-left` 混用時，後面的贏**

一般橫書的情況下，`margin-inline-start` 和 `margin-left` 設定的是同一邊，權重相同時，寫在後面的會蓋掉前面的：

```css
.item {
  margin-inline: 40px;
  margin-left: 0; /* 左邊變成 0，右邊還是 40px */
}
```

同樣的道理，`margin-inline` 後面如果又寫了 `margin`，會整個被蓋掉

**3. 直書元素不能用它水平置中**

`margin-inline` 看的是**元素自己的**書寫方向。如果標題本身設了 `writing-mode: vertical-rl`，它的 inline 方向就變成上下，這時候水平置中要改用 `margin-block: auto`

---

## 🌐 瀏覽器支援

| 瀏覽器 | 支援版本 |
| --- | --- |
| Chrome | 87+ |
| Edge | 87+ |
| Firefox | 66+ |
| Safari | 14.1+ |

主流瀏覽器從 2021 年起就都支援了，除非專案還要顧很舊的裝置，不然可以放心用。  
最新狀況可以到 [Can I Use](https://caniuse.com/mdn-css_properties_margin-inline) 確認

---

## 🏆 總結

- `margin` 一次設定**四邊**，`margin-inline` 只設定**行內方向的兩邊**
- 只想置中，用 `margin-inline: auto`，上下間距不會被順手歸零
- `margin-inline` 會跟著書寫方向走，多語系網站特別好用
- 四邊都要設定的時候，`margin` 還是最方便

下次手指又自動打出 `margin: 0 auto` 的時候，先看一眼那個 `0`，確定是你要的再留著 😌
