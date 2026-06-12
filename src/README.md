# 带搜索框的导航栏 · CSS 使用文档

本文档说明导航栏组件中 `.logo`、`.nav-links`、`.search-box` 三个区块的
**Flex 布局规则**与**响应式折叠断点**。

配套文件：

| 文件 | 说明 |
| --- | --- |
| `navbar.css` | 导航栏样式（可直接引入） |
| `index.html` | 可在浏览器中打开的演示页面 |

## 快速开始

在页面 `<head>` 中引入样式：

```html
<link rel="stylesheet" href="navbar.css" />
```

按以下结构编写 HTML——`.navbar` 必须是这三个区块的**直接父元素**，
弹性布局才能生效：

```html
<nav class="navbar">
  <a class="logo" href="#">…</a>
  <ul class="nav-links">…</ul>
  <div class="search-box">
    <input type="search" placeholder="搜索…" />
  </div>
</nav>
```

直接用浏览器打开 `index.html` 即可预览，无需任何构建工具或依赖。

---

## 一、整体布局：`.navbar`

`.navbar` 是整个组件的 Flex 容器，决定三个子区块的排列方式。

```css
.navbar {
  display: flex;        /* 三个直接子元素水平排成一行 */
  align-items: center;  /* 在垂直方向居中对齐 */
  gap: 1.5rem;          /* 子元素之间的统一间距 */
  height: 64px;
  padding: 0 1.5rem;
}
```

| 属性 | 作用 |
| --- | --- |
| `display: flex` | 让 `.logo`、`.nav-links`、`.search-box` 沿主轴（水平方向）排列 |
| `align-items: center` | 三者无论高度差异，都垂直居中 |
| `gap` | 控制三个区块之间的间距，无需给子元素单独加 margin |

> 排列顺序由 HTML 中的书写顺序决定：logo → 导航链接 → 搜索框。

---

## 二、三个区块的 Flex 规则

三个区块依靠 `flex` 简写属性（`flex-grow flex-shrink flex-basis`）
分配空间，这也是「搜索框始终靠右」效果的关键。

### 2.1 `.logo` — 固定不伸缩

```css
.logo {
  flex: 0 0 auto;   /* 不放大、不收缩，宽度由内容决定 */
}
```

`flex: 0 0 auto` 表示：无论容器多宽，logo 都保持自身内容宽度，
不会被拉伸或压扁，稳定占据最左侧。

### 2.2 `.nav-links` — 占据剩余空间

```css
.nav-links {
  flex: 1 1 auto;       /* 吃掉剩余空间，把搜索框顶到最右 */
  display: flex;        /* 自身也是 flex 容器，让内部 <li> 横向排列 */
  align-items: center;
  gap: 1.25rem;
  list-style: none;
  margin: 0;
  padding: 0;
}
```

- 外层 `flex: 1 1 auto`：`flex-grow: 1` 让它吸收 `.logo` 与
  `.search-box` 之外的全部剩余宽度，从而把搜索框推到行尾。
- 内层 `display: flex`：`.nav-links` 本身又是一个 Flex 容器，
  使内部的 `<li>` 链接横向并排，用 `gap` 控制链接间距。

### 2.3 `.search-box` — 固定宽度靠右

```css
.search-box {
  flex: 0 0 auto;   /* 桌面端保持固定宽度 */
}

.search-box input[type="search"] {
  width: 220px;     /* 基础宽度 */
}
```

桌面端 `flex: 0 0 auto` 让搜索框保持固定尺寸；由于前面的
`.nav-links` 占满了剩余空间，搜索框自然停靠在导航栏最右端。

### 小结：三者的 `flex` 对照

| 区块 | `flex` 值 | 行为 |
| --- | --- | --- |
| `.logo` | `0 0 auto` | 固定宽度，靠左 |
| `.nav-links` | `1 1 auto` | 弹性扩展，吃掉剩余空间 |
| `.search-box` | `0 0 auto` | 固定宽度，被顶到靠右 |

---

## 三、响应式折叠断点

组件提供两个断点，借助 `flex-wrap`、`order` 与 `flex-basis` 完成折叠重排。

### 断点 A：`≤ 768px`（平板 / 窄屏）

容器开启换行，导航链接折到第二行整行铺开，搜索框拉伸为弹性宽度。

```css
@media (max-width: 768px) {
  .navbar {
    flex-wrap: wrap;   /* 允许子元素换行 */
    height: auto;      /* 高度随内容自适应 */
    row-gap: 0.75rem;  /* 两行之间的间距 */
  }

  .logo        { order: 1; }                 /* 第一行 · 左 */
  .search-box  { order: 2; flex: 1 1 auto; } /* 第一行 · 右，弹性填充 */
  .nav-links   { order: 3; flex: 1 1 100%; } /* 换到第二行并占满整行 */

  .search-box input[type="search"] {
    width: 100%;       /* 输入框充满搜索框 */
  }
}
```

折叠后的版式：

```
┌───────────────────────────────────┐
│  [Logo]            [ 搜索框…… ]     │  ← 第一行
│  首页  产品  文档  价格  关于        │  ← 第二行（nav-links）
└───────────────────────────────────┘
```

关键点：

- `flex-wrap: wrap` 是折叠的前提，否则元素只会被挤压而不换行。
- `order` 重新编排视觉顺序：logo 与搜索框留在第一行，导航链接下移。
- `flex: 1 1 100%` 让 `.nav-links` 的 `flex-basis` 占满整行宽度，
  强制其独占第二行。

### 断点 B：`≤ 480px`（手机）

链接数量在窄屏容易拥挤，故由横向排列改为**纵向堆叠**。

```css
@media (max-width: 480px) {
  .nav-links {
    flex-direction: column;  /* 主轴改为纵向，链接逐行堆叠 */
    align-items: stretch;
    gap: 0;
  }

  .nav-links a {
    padding: 0.6rem 0;
    border-bottom: 1px solid #e4e7eb;  /* 用分隔线区分每条链接 */
  }
}
```

堆叠后的版式：

```
┌──────────────────────┐
│  [Logo]   [ 搜索…… ]  │
│  首页                 │
│  产品                 │
│  文档                 │
│  价格                 │
│  关于                 │
└──────────────────────┘
```

### 断点对照表

| 断点 | 触发宽度 | `.navbar` | `.nav-links` | `.search-box` |
| --- | --- | --- | --- | --- |
| 桌面（默认） | `> 768px` | 单行，固定高度 | 横向，占剩余空间 | 固定宽度靠右 |
| A | `≤ 768px` | 换行，高度自适应 | 折到第二行整行铺开 | 弹性宽度，input 充满 |
| B | `≤ 480px` | 同 A | 纵向堆叠，带分隔线 | 同 A |

---

## 四、可定制项

通过覆盖以下数值即可调整外观，无需改动布局逻辑：

| 目标 | 修改位置 |
| --- | --- |
| 导航栏高度 | `.navbar { height }` |
| 区块间距 | `.navbar { gap }` |
| 链接间距 | `.nav-links { gap }` |
| 搜索框默认宽度 | `.search-box input { width }` |
| 折叠断点位置 | 两处 `@media (max-width: …)` 的取值 |
