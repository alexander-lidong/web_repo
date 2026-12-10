# HTML 基础语法介绍

HTML（HyperText Markup Language，超文本标记语言）是构建网页的标准语言。它通过**标签（tag）**来描述页面内容的结构和含义，而不是负责样式与交互（那分别由 CSS 和 JavaScript 负责）。

---

## 1. 基本结构

一个完整的 HTML 文档由固定的骨架组成：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>页面标题</title>
</head>
<body>
    <h1>Hello, HTML!</h1>
    <p>这是页面内容。</p>
</body>
</html>
```

各部分含义：

| 部分 | 作用 |
| --- | --- |
| `<!DOCTYPE html>` | 声明文档类型，告诉浏览器使用 HTML5 标准解析 |
| `<html>` | 根元素，包裹整个文档，`lang` 属性声明语言 |
| `<head>` | 存放元信息（字符集、视口、标题、引入的样式/脚本），不直接显示在页面上 |
| `<body>` | 存放页面上可见的所有内容 |

---

## 2. 标签、元素与属性

### 2.1 标签的分类

- **双标签（成对出现）**：`<p>内容</p>`，由开始标签和结束标签组成。
- **单标签（自闭合）**：`<img src="a.png">`、`<br>`、`<input>`、`<hr>`，没有结束标签。

### 2.2 元素的组成

```html
<a href="https://example.com" target="_blank" title="示例">点击访问</a>
<!-- ↑开始标签        ↑属性名   ↑属性值                                ↑结束标签 -->
```

- 属性写在开始标签内部，格式为 `属性名="属性值"`。
- 一个元素可以有多个属性，用空格分隔。
- 属性名不区分大小写，但推荐小写；属性值建议用双引号包裹。

### 2.3 嵌套与注释

标签可以嵌套，但必须正确闭合、不能交叉：

```html
<!-- 正确 -->
<div><p>文本</p></div>

<!-- 错误：标签交叉 -->
<div><p>文本</div></p>
```

HTML 注释写法：

```html
<!-- 这是注释，不会显示在页面上 -->
```

---

## 3. 常用标签

### 3.1 文本内容

```html
<h1>一级标题</h1>   <!-- h1 ~ h6 表示六级标题 -->
<p>段落文本</p>
<strong>加粗强调</strong>
<em>斜体强调</em>
<span>行内容器，无特定语义</span>
<br>                <!-- 换行 -->
<hr>                <!-- 水平分割线 -->
```

### 3.2 列表

```html
<!-- 无序列表 -->
<ul>
    <li>苹果</li>
    <li>香蕉</li>
</ul>

<!-- 有序列表 -->
<ol>
    <li>第一步</li>
    <li>第二步</li>
</ol>

<!-- 自定义列表 -->
<dl>
    <dt>术语</dt>
    <dd>术语的解释</dd>
</dl>
```

### 3.3 链接与图片

```html
<a href="https://example.com">站外链接</a>
<a href="#section1">页内锚点</a>
<a href="mailto:hi@example.com">发送邮件</a>

<img src="logo.png" alt="网站 Logo" width="200" height="100">
```

- `alt` 属性在图片加载失败或读屏软件中提供替代文本，属于必填属性。

### 3.4 容器与语义化布局

```html
<header>页头</header>
<nav>导航</nav>
<main>
    <section>区块</section>
    <article>独立文章</article>
    <aside>侧边栏</aside>
</main>
<footer>页脚</footer>

<div>通用块级容器</div>
<span>通用行内容器</span>
```

`header`、`nav`、`main`、`footer` 等称为**语义化标签**，比无意义的 `div` 更利于可读性、SEO 与无障碍访问。

### 3.5 表格

```html
<table>
    <thead>
        <tr>
            <th>姓名</th>
            <th>年龄</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>张三</td>
            <td>25</td>
        </tr>
    </tbody>
</table>
```

### 3.6 表单

```html
<form action="/submit" method="post">
    <label for="name">用户名</label>
    <input id="name" name="name" type="text" placeholder="请输入用户名" required>

    <input type="email" name="email">
    <input type="password" name="pwd">
    <input type="checkbox" name="agree">
    <input type="radio" name="gender" value="male">

    <select name="city">
        <option value="bj">北京</option>
        <option value="sh">上海</option>
    </select>

    <textarea name="remark" rows="3"></textarea>

    <button type="submit">提交</button>
</form>
```

常见 `input` 类型：`text`、`email`、`password`、`number`、`checkbox`、`radio`、`date`、`file`、`submit`。

---

## 4. 块级元素与行内元素

| 特性 | 块级元素（block） | 行内元素（inline） |
| --- | --- | --- |
| 典型标签 | `div`、`p`、`h1`~`h6`、`ul`、`li`、`section` | `span`、`a`、`strong`、`em`、`img` |
| 是否独占一行 | 是 | 否 |
| 宽度 | 默认占满父容器 | 由内容决定 |
| 可否设置宽高 | 可 | 通常不可（`img` 除外） |

---

## 5. 特殊字符（实体）

HTML 中的 `<`、`>`、`&` 等字符有特殊含义，需用字符实体表示：

| 实体 | 显示结果 | 说明 |
| --- | --- | --- |
| `&lt;` | &lt; | 小于号 |
| `&gt;` | &gt; | 大于号 |
| `&amp;` | &amp; | 与符号 |
| `&quot;` | &quot; | 双引号 |
| `&nbsp;` | （不换行空格） | 空格 |
| `&copy;` | &copy; | 版权符号 |

---

## 6. 引入 CSS 与 JavaScript

```html
<head>
    <!-- 引入外部样式表 -->
    <link rel="stylesheet" href="style.css">
    <!-- 内联样式 -->
    <style>
        body { margin: 0; }
    </style>
</head>
<body>
    <!-- 行内样式 -->
    <p style="color: red;">红色文字</p>

    <!-- 引入脚本，放在 body 末尾可避免阻塞渲染 -->
    <script src="app.js"></script>
</body>
```

---

## 7. 书写规范建议

1. 标签名与属性名统一小写。
2. 属性值使用双引号包裹。
3. 保持正确的缩进层级，提升可读性。
4. 为图片提供有意义的 `alt`，为表单控件关联 `label`。
5. 优先使用语义化标签，而不是清一色的 `div`。
6. 一个页面只保留一个 `<h1>`，标题层级不要跳跃。
7. 使用 `meta charset="UTF-8"` 避免中文乱码；移动端加上 viewport 声明。

---

## 8. 一个最小示例

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>我的第一个页面</title>
</head>
<body>
    <header>
        <h1>你好，世界</h1>
    </header>
    <main>
        <p>这是一个 <strong>HTML</strong> 示例页面。</p>
        <ul>
            <li>结构：HTML</li>
            <li>样式：CSS</li>
            <li>交互：JavaScript</li>
        </ul>
    </main>
    <footer>
        <p>&copy; 2026</p>
    </footer>
</body>
</html>
```

将其保存为 `index.html`，用浏览器打开即可看到效果。
