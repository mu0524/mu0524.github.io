---
title: "卡片之間的分隔線，還在算 nth-child 嗎？"
published: 2026-12-31T16:56:00+08:00
description: "分隔線用 border 畫，RWD 一換欄數就要重算 nth-child？改用 column-rule 和 row-rule，把線直接畫在 gap 裡，欄數怎麼變都不用改，附 CodePen 範例與備用寫法。"
image: ./cover.png
tags: [CSS, Grid, 切版]
category: 前端開發
subcategory: CSS
draft: false
---

## 🔍 前言

設計稿上三欄卡片，中間各有一條細細的分隔線，很自然會這樣寫：

```css
.cardList {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.card {
  border-right: 1px solid #c7c7c7;
}

/* 每排最後一張不要線 */
.card:nth-child(3n) {
  border-right: 0;
}
```

看起來沒問題，直到平板要改成兩欄 🫠

`3n` 不對了，要先把線加回來，再改成 `2n`。手機一欄又要再改一次，而且線還貼在卡片邊上，不在空隙的正中間，得再用 `padding` 去喬

![border 搭配 nth-child(3n) 在三欄時正常，改成兩欄後會少一條線、右側多出兩條線；改用 column-rule 換成兩欄也不會錯](./border-vs-rule.png)

看中間那張：3 號卡片剛好是 `3n`，線被拿掉，所以左右之間**少了一條**；2 號和 4 號變成每排最後一張，卻沒有被 `3n` 選到，右邊就**多了兩條**。右邊那張改用等等要介紹的 `column-rule`，同樣換成兩欄，一行都不用改

其實分隔線不屬於任何一張卡片，它屬於**卡片之間的空隙**，交給 `gap` 來畫就好：

| 屬性 | 畫什麼 |
| --- | --- |
| `column-rule` | 欄與欄之間的**直線** |
| `row-rule` | 列與列之間的**橫線** |
| `rule` | 兩個方向一次設定 |

![column-rule 畫欄與欄之間的直線，row-rule 畫列與列之間的橫線，rule 兩個方向一起畫](./rule-direction.png)

灰色方塊是卡片，深色的是分隔線。線只會出現在卡片**中間的空隙**，最外圍一條都沒有

---

## ✨ 把線畫在 gap 裡

```css del={9-15} ins={5-6}
.cardList {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
  column-rule: 1px solid #c7c7c7;
  row-rule: 1px solid #c7c7c7;
}

.card {
  border-right: 1px solid #c7c7c7;
}

.card:nth-child(3n) {
  border-right: 0;
}
```

寫法跟 `border` 一樣，粗細、樣式、顏色，橫線也順便一起補上。線會自己待在空隙正中間，最外圍也不會有多的線，完全不用管誰是最後一張

兩個方向都一樣的話，還可以再縮成一行：

```css
.cardList {
  rule: 1px solid #c7c7c7;
}
```

切換欄數比較看看，上面的線會跑掉，下面的不會 👇

:::codepen{title="border 與 rule 換欄數的差別" height="580"}
```html
<p class="notice">你的瀏覽器還不支援 rule，請用 Chrome 或 Edge 149 以上觀看</p>
<div class="buttons">
  <button data-columns="2">2 欄</button>
  <button data-columns="3" class="current">3 欄</button>
  <button data-columns="4">4 欄</button>
</div>
<div id="demo">
  <h2>border + nth-child(3n)</h2>
  <div class="cardList useBorder">
    <div class="card">1</div>
    <div class="card">2</div>
    <div class="card">3</div>
    <div class="card">4</div>
    <div class="card">5</div>
    <div class="card">6</div>
  </div>
  <h2>rule</h2>
  <div class="cardList useRule">
    <div class="card">1</div>
    <div class="card">2</div>
    <div class="card">3</div>
    <div class="card">4</div>
    <div class="card">5</div>
    <div class="card">6</div>
  </div>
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

.notice {
  margin: 0 0 12px;
  font-size: 14px;
}

/* 支援 row-rule 就把提示藏起來 */
@supports (row-rule: 1px solid) {
  .notice {
    display: none;
  }
}

.buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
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

h2 {
  margin: 20px 0 8px;
  font-size: 16px;
}

.cardList {
  --columns: 3;
  display: grid;
  grid-template-columns: repeat(var(--columns), 1fr);
  gap: 16px;
  padding: 16px;
  border-radius: 12px;
  background: #fff;
}

.card {
  padding: 12px 0;
  text-align: center;
}

/* 舊寫法：欄數寫死在 nth-child 裡 */
.useBorder .card {
  border-right: 2px solid #929292;
}

.useBorder .card:nth-child(3n) {
  border-right: 0;
}

/* 新寫法：線畫在 gap 裡 */
.useRule {
  rule: 2px solid #929292;
}
```
```js
const lists = document.querySelectorAll(".cardList");
const buttons = document.querySelectorAll(".buttons button");

buttons.forEach((button) => {
  button.addEventListener("click", () => {
    buttons.forEach((item) => item.classList.remove("current"));
    button.classList.add("current");
    lists.forEach((list) => {
      list.style.setProperty("--columns", button.dataset.columns);
    });
  });
});
```
:::

---

## 📰 column-rule 其實是老屬性

`column-rule` 不是新東西，它本來是給**多欄文字**（`columns`）用的，像報紙那樣把一篇長文分成好幾欄，中間畫線：

```css
.article {
  columns: 3;
  column-gap: 32px;
  column-rule: 1px solid #c7c7c7;
}
```

這個用法各家瀏覽器很早就支援了，可以放心用

新的是後來把它**擴充到 `grid` 和 `flex`**，並補上橫線的 `row-rule`，這一組功能叫做 Gap Decorations

> [!NOTE]
> 所以看到「`column-rule` 全部瀏覽器都支援」先別高興，那是指多欄文字，用在 `grid`、`flex` 上要看下面的支援表

---

## ⚠️ 注意事項

**1. 樣式一定要寫**

`rule: 1px #c7c7c7` 不會有線，跟 `border` 一樣，樣式預設是 `none`，記得補上 `solid`

**2. 沒有 `gap` 就沒有線**

線是畫在空隙裡的，`gap: 0` 就沒有地方可以畫。想要卡片緊貼、中間只有一條線，把 `gap` 設成跟線一樣粗：

```css
.cardList {
  gap: 1px;
  rule: 1px solid #c7c7c7;
}
```

**3. 線不佔空間**

把線從 1px 改成 10px，卡片的寬度也不會變，空隙不夠大時，線會擠到卡片後面，粗細要自己留意

**4. 線不是元素**

不能點、不能放 icon，也沒辦法單獨選到某一條。需要這些的話，還是老實放一個元素

---

## 🌐 瀏覽器支援

| 功能 | Chrome／Edge | Safari | Firefox |
| --- | --- | --- | --- |
| `column-rule` 用在多欄文字 | ✅ | ✅ | ✅ |
| `column-rule` 用在 `grid`、`flex` | 149+ | ❌ | ❌ |
| `row-rule`、`rule` | 149+ | ❌ | ❌ |

不支援的瀏覽器只是**沒有線**，`gap` 還在，版面不會跑掉。線只是裝飾的話，可以直接用

### 一定要有線的備用寫法

iPhone 上的瀏覽器幾乎都是 Safari 的核心，如果設計一定要看得到線，可以先補上這段：

```css
@supports not (row-rule: 1px solid) {
  .cardList {
    overflow: hidden;
  }

  .card {
    position: relative;
  }

  .card::before {
    content: "";
    position: absolute;
    /* 往外推半個 gap，線就會在空隙正中間 */
    inset: -12px;
    border-top: 1px solid #c7c7c7;
    border-left: 1px solid #c7c7c7;
    pointer-events: none;
  }
}
```

![備用寫法的三個步驟：每張卡片在左邊和上面半個 gap 的位置畫線，排起來後外圍的線會落在容器外，再用 overflow: hidden 裁掉](./fallback.png)

1. 每張卡片用 `::before` 往外推半個 `gap`，只畫左邊和上面兩條線
2. 排在一起後，中間的線剛好在空隙正中間，最外圍的線則落在容器（虛線）外面
3. 容器加上 `overflow: hidden`，外圍的線就被裁掉了

所以**一樣不用管欄數**，`-12px` 記得改成自己 `gap` 的一半

代價是卡片的陰影、凸出去的標籤也會一起被裁掉，容器本身也不能有 `padding`，不然外圍的線會露出來

> [!WARNING]
> `@supports` 要用 `row-rule` 判斷，**不要用 `column-rule`**。它是老屬性，每個瀏覽器都會說支援，備用寫法就永遠不會生效

---

## 🏆 總結

| 想要的效果 | 寫法 |
| --- | --- |
| 直線 | `column-rule: 1px solid` |
| 橫線 | `row-rule: 1px solid` |
| 直線加橫線 | `rule: 1px solid` |
| 一定要有線 | `@supports not (row-rule: 1px solid)` 補備用寫法 |

分隔線屬於空隙，不屬於卡片，交給 `gap` 之後，欄數想改幾次都可以

> [!TIP]
> 上面的範例切到 4 欄時，最後一排沒排滿，空格旁邊還是會有線。這條線怎麼拿掉、交叉口要不要斷開，留到下一篇再來處理

下次又在算 `nth-child` 要填 `2n` 還是 `3n` 時，先想想這條線是不是畫錯地方了 😌
