# HTML 簡報設計規範
> 給 AI 的製作說明。依照本規範產出的 HTML 簡報應呈現一致的暖米色風格、乾淨的版面與流暢的投影片切換體驗。

---

## 一、基本結構

每份簡報是一個**單一 HTML 檔案**，所有 CSS 與 JS 內嵌，無需外部依賴。

```
<body>
  <div class="deck">           ← 所有投影片的容器
    <div class="slide active"> ← 第一張預設 active
    <div class="slide">
    ...
  </div>
  <div class="nav">            ← 底部左右切換按鈕
  <div class="dots">           ← 右側圓點導覽（JS 動態產生）
  <span class="slide-num">     ← 右上角頁碼
</body>
```

---

## 二、色彩系統

### 背景（三種輪替使用，讓相鄰頁有層次感）

| Token | Hex | 用途 |
|---|---|---|
| `theme-light` | `#FAF8F4` | 主要頁面，最淺 |
| `theme-warm` | `#F0EBE1` | 次要頁面，中性暖 |
| `theme-accent` | `#FDF5EC` | 強調頁面，微橘調 |

### 文字

| 用途 | Hex |
|---|---|
| 標題 h1 / h2 / strong | `#1A1208` |
| 內文 p / li | `#6B5D4F` |
| 輔助說明 / 次要資訊 | `#9C8A7A` |
| 極淺（meta、頁碼） | `#C8B8A8` |

### Accent（橘）

| 用途 | 值 |
|---|---|
| 主色 | `#E07B39` |
| label / h3 / 數字 | `#E07B39` |
| 深橘（tag 文字） | `#C05A1A` |
| 淡底（tag 背景） | `rgba(224,123,57,0.12)` |
| 邊框 | `rgba(224,123,57,0.25)` |

### 語意色

| 語意 | 背景 | 文字 |
|---|---|---|
| 成功 / 綠 | `rgba(52,168,83,0.12)` | `#2A7A3B` |
| 警示 / 黃 | `rgba(251,188,4,0.15)` | `#A07000` |
| 危險 / 紅 | `rgba(220,53,69,0.10)` | `#A8202E` |

---

## 三、字體規格

```css
font-family: 'Helvetica Neue', Arial, 'PingFang TC', 'Microsoft JhengHei', sans-serif;
```

| 元素 | 大小 | 字重 | 顏色 | 備註 |
|---|---|---|---|---|
| `.label` | 11px | 700 | `#E07B39` | 全大寫，letter-spacing: 3px，每頁左上角章節標記 |
| `h1` | clamp(36px, 5vw, 64px) | 800 | `#1A1208` | 封面大標 |
| `h2` | clamp(24px, 3vw, 38px) | 700 | `#1A1208` | 每頁標題 |
| `h3` | 11px | 700 | `#E07B39` | 全大寫，letter-spacing: 2px，區塊小標 |
| `p` / `li` | clamp(13px, 1.3vw, 16px) | 400 | `#6B5D4F` | 內文，line-height: 1.8 |
| `strong` | 同上 | 600 | `#1A1208` | 強調詞 |

---

## 四、版面系統

### 投影片 padding
```css
.slide { padding: 60px 80px; }
```

### 欄位佈局

```css
/* 雙欄 — 最常用 */
.cols-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 48px; }

/* 三欄 — 用於並排比較三項 */
.cols-3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 28px; }
```

### 分隔線
```css
.divider { width: 100%; height: 1px; background: rgba(26,18,8,0.08); margin: 22px 0; }
```

---

## 五、元件庫

### Card（資訊卡）
```html
<!-- 預設白底 -->
<div class="card"> ... </div>

<!-- Accent 橘調底 -->
<div class="card card-accent"> ... </div>
```
```css
.card {
  background: #ffffff;
  border: 1px solid rgba(26,18,8,0.08);
  border-radius: 12px;
  padding: 22px 26px;
  box-shadow: 0 1px 4px rgba(26,18,8,0.06);
}
.card-accent {
  border-color: rgba(224,123,57,0.25);
  background: #FDF5EC;
}
```

---

### Tag（標籤徽章）
```html
<span class="tag">預設橘</span>
<span class="tag tag-green">成功</span>
<span class="tag tag-yellow">警示</span>
<span class="tag tag-red">危險</span>
```
```css
.tag         { background: rgba(224,123,57,0.12); color: #C05A1A; border-radius: 6px; padding: 4px 12px; font-size: 12px; font-weight: 600; }
.tag-green   { background: rgba(52,168,83,0.12);  color: #2A7A3B; }
.tag-yellow  { background: rgba(251,188,4,0.15);  color: #A07000; }
.tag-red     { background: rgba(220,53,69,0.10);  color: #A8202E; }
```

---

### Status Badge（狀態標記）
```html
<div class="status-flow">
  <span class="status-badge s-draft">Draft</span>
  <span class="arrow">→</span>
  <span class="status-badge s-sfp">Stage for Publish</span>
  <span class="arrow">→</span>
  <span class="status-badge s-online">Online</span>
  <span class="arrow">→</span>
  <span class="status-badge s-offline">Offline</span>
</div>
```
```css
.status-flow   { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
.status-badge  { padding: 5px 14px; border-radius: 20px; font-size: 12px; font-weight: 600; }
.s-draft       { background: rgba(26,18,8,0.08);   color: #6B5D4F; }
.s-sfp         { background: rgba(251,188,4,0.18); color: #8A6200; }
.s-online      { background: rgba(52,168,83,0.15); color: #256A35; }
.s-offline     { background: rgba(220,53,69,0.12); color: #A8202E; }
.arrow         { color: #C8B8A8; font-size: 14px; }
```

---

### Decision Card（決策條列）
適合用於「設計決策」、「目標條列」、「步驟說明」。
```html
<div class="decision">
  <div class="decision-num">①</div>
  <div class="decision-body">
    <h4>標題</h4>
    <p>說明文字</p>
  </div>
</div>
```
```css
.decision       { display: flex; gap: 14px; align-items: flex-start; background: #ffffff; border: 1px solid rgba(26,18,8,0.07); border-radius: 10px; padding: 16px 18px; margin-bottom: 10px; box-shadow: 0 1px 3px rgba(26,18,8,0.05); }
.decision-num   { min-width: 30px; height: 30px; background: #E07B39; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 12px; font-weight: 700; color: #fff; flex-shrink: 0; }
.decision-body h4 { font-size: 14px; font-weight: 600; color: #1A1208; margin-bottom: 3px; }
.decision-body p  { font-size: 13px; color: #9C8A7A; line-height: 1.6; }
```

---

### Feature Row（功能說明列）
適合用於功能列舉、痛點說明。
```html
<div class="feature-row">
  <div class="feature-icon">🔍</div>
  <div>
    <h4>功能標題</h4>
    <p>說明文字</p>
  </div>
</div>
```
```css
.feature-row        { display: flex; gap: 12px; align-items: flex-start; padding: 11px 0; border-bottom: 1px solid rgba(26,18,8,0.07); }
.feature-row:last-child { border-bottom: none; }
.feature-icon       { font-size: 17px; min-width: 26px; margin-top: 2px; }
.feature-row h4     { font-size: 14px; font-weight: 600; color: #1A1208; margin-bottom: 3px; }
.feature-row p      { font-size: 13px; color: #9C8A7A; line-height: 1.55; }
```

---

### Impact Number（大數字強調）
適合封底或成果頁。
```html
<div class="impact-grid">
  <div class="impact-num">
    <span class="big">30</span>
    <div class="desc">說明文字</div>
  </div>
</div>
```
```css
.impact-grid   { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; }
.impact-num    { text-align: center; background: #ffffff; border: 1px solid rgba(224,123,57,0.2); border-radius: 12px; padding: 22px 16px; box-shadow: 0 1px 4px rgba(26,18,8,0.06); }
.impact-num .big  { font-size: clamp(28px, 3.5vw, 48px); font-weight: 800; color: #E07B39; display: block; }
.impact-num .desc { font-size: 13px; color: #9C8A7A; margin-top: 6px; line-height: 1.4; }
```

---

### Timeline Table（版本迭代表）
```html
<table class="timeline">
  <thead><tr><th>版本</th><th>時間</th><th>主要變動</th></tr></thead>
  <tbody>
    <tr><td>V1.0</td><td>2023/03</td><td>說明</td></tr>
  </tbody>
</table>
```
```css
.timeline          { width: 100%; border-collapse: collapse; font-size: clamp(12px, 1.15vw, 15px); }
.timeline th       { text-align: left; padding: 10px 16px; font-size: 10px; letter-spacing: 2px; text-transform: uppercase; color: #E07B39; border-bottom: 1.5px solid rgba(26,18,8,0.1); }
.timeline td       { padding: 12px 16px; color: #6B5D4F; border-bottom: 1px solid rgba(26,18,8,0.06); vertical-align: top; line-height: 1.65; }
.timeline td:first-child  { color: #E07B39; font-weight: 700; white-space: nowrap; }
.timeline td:nth-child(2) { color: #9C8A7A; white-space: nowrap; }
```

---

## 六、投影片版型範例

每頁的 HTML 骨架如下：

```html
<div class="slide theme-light">        <!-- theme-light / theme-warm / theme-accent -->
  <div class="label">01 · 章節名稱</div>
  <h2>投影片標題</h2>

  <!-- 選擇以下其中一種版型 -->

  <!-- A. 雙欄 -->
  <div class="cols-2"> ... </div>

  <!-- B. 三欄 -->
  <div class="cols-3"> ... </div>

  <!-- C. 單欄條列 -->
  <ul> ... </ul>

  <!-- D. 全幅表格 -->
  <table class="timeline"> ... </table>
</div>
```

### 建議背景輪替順序

| 投影片類型 | 建議背景 |
|---|---|
| 封面 | `theme-light` |
| Overview / 架構 / 成果 | `theme-light` |
| 流程 / 迭代 / 版型 | `theme-warm` |
| 痛點 / 強調段落 | `theme-accent` |

---

## 七、導覽列（JS 樣板）

每份簡報必須包含以下三個固定元素與對應 JS：

```html
<!-- 底部切換按鈕 -->
<div class="nav">
  <button class="nav-btn" id="prevBtn" onclick="changeSlide(-1)" disabled>&#8592;</button>
  <span class="nav-counter" id="counter">1 / N</span>
  <button class="nav-btn" id="nextBtn" onclick="changeSlide(1)">&#8594;</button>
</div>

<!-- 右側圓點（JS 動態產生，不需手寫） -->
<div class="dots" id="dots"></div>

<!-- 右上角頁碼 -->
<span class="slide-num" id="slideNum">01</span>

<script>
  const slides = document.querySelectorAll('.slide');
  const total  = slides.length;
  let   cur    = 0;

  const dotsEl = document.getElementById('dots');
  slides.forEach((_, i) => {
    const d = document.createElement('div');
    d.className = 'dot' + (i === 0 ? ' active' : '');
    d.onclick = () => goTo(i);
    dotsEl.appendChild(d);
  });

  function goTo(n) {
    slides[cur].classList.remove('active');
    dotsEl.children[cur].classList.remove('active');
    cur = Math.max(0, Math.min(n, total - 1));
    slides[cur].classList.add('active');
    dotsEl.children[cur].classList.add('active');
    document.getElementById('counter').textContent = (cur + 1) + ' / ' + total;
    document.getElementById('slideNum').textContent = String(cur + 1).padStart(2, '0');
    document.getElementById('prevBtn').disabled = cur === 0;
    document.getElementById('nextBtn').disabled = cur === total - 1;
  }

  function changeSlide(dir) { goTo(cur + dir); }

  document.addEventListener('keydown', e => {
    if (e.key === 'ArrowRight' || e.key === 'ArrowDown') changeSlide(1);
    if (e.key === 'ArrowLeft'  || e.key === 'ArrowUp')  changeSlide(-1);
  });
</script>
```

---

## 八、製作原則

1. **背景輪替**：相鄰投影片使用不同 theme，避免連續兩頁相同背景
2. **每頁一個主題**：`h2` 標題直接說明本頁重點，不超過一行
3. **`.label` 必寫**：每頁左上角的章節標記（如 `01 · Project Overview`）是必要的視覺錨點
4. **文字量控制**：每個 `li` 不超過 2 行；`p` 說明不超過 3 行；密度高的內容用 Feature Row 或 Decision Card 拆分
5. **三欄版型慎用**：只在內容真的對等並列時使用，否則用雙欄或 Decision Card 堆疊
6. **Emoji 圖示**：Feature Row 的 `.feature-icon` 使用 emoji，簡單直覺，不需要 icon library
7. **不要加捲軸**：所有內容必須在單一畫面顯示完，若內容過多要拆成兩頁
8. **語言**：標題與 `.label` 可中英混用；內文全繁體中文；技術名詞（Drawer、Toggle、Booking）保留英文原文

---

## 九、給 AI 的快速指令格式

當你要求 AI 製作新簡報時，可以這樣下指令：

```
請依照 slide-design-spec.md 的規範，
製作一份 HTML 簡報，主題是「[主題]」。

內容架構：
1. 封面（title、subtitle、meta 資訊）
2. [章節一]
3. [章節二]
...

請輸出單一 HTML 檔案，所有 CSS 與 JS 內嵌。
```
