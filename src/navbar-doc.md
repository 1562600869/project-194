# 导航栏组件 CSS 使用文档

> 本文档描述带有搜索框的响应式导航栏组件的 CSS 类设计、Flex 布局原理及响应式折叠断点。

---

## 1. 文件结构

```
src/
├── index.html      # 导航栏组件示例页面
├── navbar.css      # 导航栏全部样式
└── navbar-doc.md   # 本文档
```

在 HTML 文件中引入 CSS：

```html
<link rel="stylesheet" href="navbar.css" />
```

---

## 2. HTML 结构概览

```html
<nav class="navbar">
  <a class="logo" href="#">MyBrand</a>

  <ul class="nav-links" id="navLinks">
    <li><a href="#">首页</a></li>
    <li><a href="#">产品</a></li>
    ...
  </ul>

  <div class="search-box">
    <input type="text" placeholder="搜索..." />
    <button>搜索</button>
  </div>

  <button class="hamburger" id="hamburger">
    <span></span><span></span><span></span>
  </button>
</nav>
```

导航栏由四个直接子元素组成：`.logo`、`.nav-links`、`.search-box`、`.hamburger`。

---

## 3. 核心 CSS 类说明

### 3.1 `.navbar` — 导航栏容器

```css
.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 24px;
  height: 64px;
  position: sticky;
  top: 0;
  z-index: 1000;
}
```

| 属性 | 值 | 说明 |
|------|------|------|
| `display` | `flex` | 启用 Flexbox 弹性布局，子元素默认水平排列 |
| `align-items` | `center` | 交叉轴（垂直方向）居中对齐 |
| `justify-content` | `space-between` | 首尾子元素紧贴容器边缘，中间元素均分剩余空间 |
| `position` | `sticky` | 粘性定位，滚动时固定在视口顶部 |
| `z-index` | `1000` | 确保导航栏始终覆盖在页面内容之上 |

**布局效果**：`.logo` 靠左、`.nav-links` 居中、`.search-box` 靠右。

---

### 3.2 `.logo` — 品牌标识

```css
.logo {
  flex-shrink: 0;
  font-size: 1.5rem;
  font-weight: 700;
  white-space: nowrap;
}
```

| 属性 | 值 | 说明 |
|------|------|------|
| `flex-shrink` | `0` | **禁止收缩**——即使容器空间不足，Logo 也不会被压缩变形 |
| `white-space` | `nowrap` | 防止品牌名称换行 |

**设计意图**：Logo 是品牌标识，必须始终完整可见，因此通过 `flex-shrink: 0` 保证其在任何视口宽度下都不会被挤占。

---

### 3.3 `.nav-links` — 导航链接列表

```css
.nav-links {
  display: flex;
  align-items: center;
  gap: 24px;
  flex: 1;
  justify-content: center;
  list-style: none;
}
```

| 属性 | 值 | 说明 |
|------|------|------|
| `display` | `flex` | 将 `<ul>` 的列表项水平排列 |
| `gap` | `24px` | 各链接之间保持 24px 的统一间距 |
| `flex` | `1` | 等同于 `flex-grow: 1; flex-shrink: 1; flex-basis: 0`，**占据所有剩余空间** |
| `justify-content` | `center` | 链接在可用空间内居中分布 |
| `list-style` | `none` | 移除默认的列表圆点 |

**设计意图**：`flex: 1` 让导航链接区域自动填充 Logo 和搜索框之间的空白，配合 `justify-content: center` 实现视觉上的居中效果。

---

### 3.4 `.search-box` — 搜索框

```css
.search-box {
  display: flex;
  align-items: center;
  flex-shrink: 0;
  border-radius: 24px;
  overflow: hidden;
}
```

| 属性 | 值 | 说明 |
|------|------|------|
| `display` | `flex` | 将输入框和按钮排列在同一行 |
| `align-items` | `center` | 输入框与按钮垂直居中 |
| `flex-shrink` | `0` | 搜索框不会被压缩，保持最小可用尺寸 |
| `border-radius` | `24px` | 胶囊形状的外观 |
| `overflow` | `hidden` | 配合圆角裁剪内部子元素 |

搜索框内部的输入框和按钮：

```css
.search-box input {
  width: 200px;     /* 桌面端固定宽度 */
}

.search-box button {
  padding: 8px 16px;
  background: #e94560;
}
```

**设计意图**：`.search-box` 作为一个独立的弹性子元素，与 `.logo` 同样设置了 `flex-shrink: 0`，确保在桌面端始终完整显示。

---

## 4. Flex 布局总览

以下示意图展示桌面端 `.navbar` 的 Flex 空间分配：

```
┌──────────────────────────────────────────────────────────────┐
│  .navbar (display: flex; justify-content: space-between)     │
│                                                              │
│  ┌────────┐    ┌──────────────────────┐    ┌──────────────┐ │
│  │ .logo  │    │    .nav-links        │    │ .search-box  │ │
│  │ shrink │    │    flex: 1           │    │   shrink: 0  │ │
│  │  : 0   │    │  (占满剩余空间)       │    │              │ │
│  └────────┘    └──────────────────────┘    └──────────────┘ │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

三个子元素的空间策略：

| 元素 | flex-grow | flex-shrink | 效果 |
|------|-----------|-------------|------|
| `.logo` | 0（默认） | 0 | 固定尺寸，不伸不缩 |
| `.nav-links` | 1 | 1（默认） | 弹性伸缩，填充剩余空间 |
| `.search-box` | 0（默认） | 0 | 固定尺寸，不伸不缩 |

---

## 5. 响应式断点

### 5.1 平板断点 `@media (max-width: 768px)`

当视口宽度缩小到 **768px 及以下** 时触发以下变化：

```css
@media (max-width: 768px) {
  .navbar   { flex-wrap: wrap; height: auto; }
  .hamburger { display: flex; order: 3; }
  .nav-links { display: none; flex-direction: column; width: 100%; order: 4; }
  .nav-links.open { display: flex; }
  .search-box input { width: 120px; }
}
```

**行为说明：**

1. **`.navbar` 启用 `flex-wrap: wrap`**：允许子元素换行，为折叠后的菜单腾出空间。
2. **`.hamburger` 可见**：`display: flex` 使汉堡菜单图标显示，用户点击后通过 JS 为 `.nav-links` 添加 `.open` 类来展开菜单。
3. **`.nav-links` 默认隐藏**：`display: none` 将其隐藏，添加 `.open` 类后以纵向列表形式展示。
4. **搜索框缩小**：输入框宽度从 200px 缩减到 120px，但仍保持在导航栏内可见。

折叠后的布局层次：

```
┌─────────────────────────────────────┐
│  .logo              .search-box  ☰  │  ← 第一行
├─────────────────────────────────────┤
│  .nav-links（折叠菜单，默认隐藏）     │  ← 第二行（展开时）
│    ├─ 首页                           │
│    ├─ 产品                           │
│    ├─ 关于                           │
│    └─ 联系我们                       │
└─────────────────────────────────────┘
```

### 5.2 手机断点 `@media (max-width: 480px)`

当视口宽度缩小到 **480px 及以下** 时进一步调整：

```css
@media (max-width: 480px) {
  .logo { font-size: 1.2rem; }
  .search-box { order: 4; width: 100%; margin: 12px 0 0; }
  .search-box input { width: 100%; flex: 1; }
}
```

**行为说明：**

1. **Logo 缩小**：字号从 1.5rem 降至 1.2rem，节约水平空间。
2. **搜索框换行**：通过 `order: 4` 将搜索框移到折叠菜单下方，`width: 100%` 使其占满整行。
3. **输入框自适应**：`flex: 1` 让输入框充满搜索框容器的全部宽度。

手机端的布局层次：

```
┌──────────────────────┐
│  .logo            ☰  │  ← 第一行
├──────────────────────┤
│  .nav-links（折叠）   │  ← 第二行（展开时）
├──────────────────────┤
│  .search-box（满宽）  │  ← 第三行（展开时）
└──────────────────────┘
```

### 5.3 断点汇总表

| 断点 | 触发条件 | `.logo` | `.nav-links` | `.search-box` | `.hamburger` |
|------|----------|---------|-------------|---------------|-------------|
| 桌面 | > 768px | 正常显示 | 水平排列 | 固定宽度 | 隐藏 |
| 平板 | ≤ 768px | 正常显示 | 折叠隐藏 | 宽度缩小 | 显示 |
| 手机 | ≤ 480px | 字号缩小 | 折叠隐藏 | 满宽换行 | 显示 |

---

## 6. 使用方式

### 6.1 快速开始

1. 将 `navbar.css` 复制到项目中。
2. 在 HTML 的 `<head>` 中引入：
   ```html
   <link rel="stylesheet" href="navbar.css" />
   ```
3. 按照第 2 节的 HTML 结构搭建导航栏。
4. 添加以下 JavaScript 实现汉堡菜单的折叠/展开交互：
   ```js
   document.getElementById('hamburger')
     .addEventListener('click', function () {
       document.getElementById('navLinks')
         .classList.toggle('open');
     });
   ```

### 6.2 自定义

- **修改主题色**：全局替换 `#e94560`（品牌色）和 `#1a1a2e`（背景色）即可。
- **调整断点**：修改 `@media` 查询中的 `768px` 和 `480px` 值。
- **增加导航项**：直接在 `.nav-links` 内添加更多 `<li>` 元素即可。

---

## 7. 已知限制

- **搜索无结果提示**：当前组件未包含搜索结果为空时的提示样式（如"未找到相关内容"的 UI 反馈）。如需此功能，请自行添加 `.search-no-result` 等相关样式类。
- **键盘无障碍**：汉堡菜单的 `aria-expanded` 状态需在 JS 中手动维护。
- **IE 兼容性**：Flexbox 布局在 IE11 中存在已知问题，本组件未做特殊兼容处理。

---

## 8. 浏览器兼容性

| 浏览器 | 最低版本 |
|--------|----------|
| Chrome | 57+ |
| Firefox | 52+ |
| Safari | 11+ |
| Edge | 16+ |

> 以上版本均完整支持 Flexbox 和 `@media` 查询。
