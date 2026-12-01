# CSS 学习笔记

> 依据 W3School 教程整理，覆盖 CSS 的定义与语法、选择器、三种引入方式、注释、背景、边框、轮廓与链接样式。

## 目录

- [一、什么是 CSS](#一什么是-css)
- [二、CSS 语法](#二css-语法)
- [三、CSS 选择器](#三css-选择器)
- [四、三种使用 CSS 的方法](#四三种使用-css-的方法)
- [五、CSS 注释](#五css-注释)
- [六、CSS 背景](#六css-背景)
- [七、CSS 边框](#七css-边框)
- [八、CSS 轮廓](#八css-轮廓)
- [九、CSS 链接](#九css-链接)

## 一、什么是 CSS

- CSS 指的是**层叠样式表**（Cascading Style Sheets）。
- CSS 描述了如何在屏幕、纸张或其他媒体上显示 HTML 元素。
- CSS 节省了大量工作——它可以同时控制多张网页的布局。
- 外部样式表存储在 CSS 文件中。
- CSS 用于定义网页的样式，包括针对不同设备和屏幕尺寸的设计和布局。

总体来说，CSS 是一种描述 HTML 文档样式的语言，它描述应该如何显示 HTML 元素。

样式定义通常保存在外部 `.css` 文件中。通过使用外部样式表文件，只需更改一个文件即可更改整个网站的外观。

## 二、CSS 语法

CSS 规则集（rule-set）由**选择器**和**声明块**组成：

- **选择器**指向需要设置样式的 HTML 元素。
- **声明块**包含一条或多条用分号分隔的声明。
- 每条声明都包含一个 CSS 属性名称和一个值，两者以冒号分隔。
- 多条 CSS 声明用分号分隔，声明块用花括号括起来。

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    p {
      color: red;
      text-align: center;
    }
  </style>
</head>
<body>
  <p>Hello World!</p>
  <p>这些段落是通过 CSS 设置样式的。</p>
</body>
</html>
```

## 三、CSS 选择器

### 1. 元素选择器

元素选择器根据元素名称来选择 HTML 元素。

### 2. 选择器的五种类别

我们可以将 CSS 选择器分为五类：

- **简单选择器**：根据名称、id、类来选取元素。
- **组合器选择器**：根据它们之间的特定关系来选取元素。
- **伪类选择器**：根据特定状态选取元素。
- **伪元素选择器**：选取元素的一部分并设置其样式。
- **属性选择器**：根据属性或属性值来选取元素。

### 3. id 选择器

id 选择器使用 HTML 元素的 `id` 属性来选择特定元素。元素的 id 在页面中是唯一的，因此 id 选择器用于选择一个唯一的元素。

要选择具有特定 id 的元素，请写一个井号（`#`），后跟该元素的 id。

> 注意：id 名称不能以数字开头。

### 4. 类选择器

类选择器选择有特定 `class` 属性的 HTML 元素。如需选取拥有特定 class 的元素，请写一个句点（`.`）字符，后面跟类名。

```css
.center {
  text-align: center;
  color: red;
}
```

您还可以指定只有特定的 HTML 元素会受类的影响。HTML 元素也可以引用多个类。

> 注意：类名不能以数字开头！

### 5. 通用选择器

通用选择器（`*`）选择页面上的所有 HTML 元素。下面的规则会影响页面上的每个元素：

```css
* {
  text-align: center;
  color: blue;
}
```

### 6. 分组选择器

分组选择器选取所有具有相同样式定义的 HTML 元素。最好对选择器进行分组，以最大程度地缩减代码。

如需对选择器进行分组，请用逗号分隔每个选择器：

```css
h1, h2, p {
  text-align: center;
  color: red;
}
```

### 7. 所有简单的 CSS 选择器

| 选择器 | 例子 | 例子描述 |
| --- | --- | --- |
| `.class` | `.intro` | 选取所有 `class="intro"` 的元素。 |
| `#id` | `#firstname` | 选取 `id="firstname"` 的那个元素。 |
| `*` | `*` | 选取所有元素。 |
| `element` | `p` | 选取所有 `<p>` 元素。 |
| `element,element,..` | `div, p` | 选取所有 `<div>` 元素和所有 `<p>` 元素。 |

## 四、三种使用 CSS 的方法

有三种插入样式表的方法：外部 CSS、内部 CSS、行内 CSS。

### 1. 外部 CSS

通过使用外部样式表，只需修改一个文件即可改变整个网站的外观。

每张 HTML 页面必须在 head 部分的 `<link>` 元素内包含对外部样式表文件的引用：

```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" type="text/css" href="mystyle.css">
</head>
<body>
  <h1>This is a heading</h1>
  <p>This is a paragraph.</p>
</body>
</html>
```

外部样式表可以在任何文本编辑器中编写，并且必须以 `.css` 扩展名保存。外部 `.css` 文件不应包含任何 HTML 标签。

### 2. 内部 CSS

如果一张 HTML 页面拥有唯一的样式，那么可以使用内部样式表。内部样式在 head 部分的 `<style>` 元素中进行定义。

### 3. 行内 CSS

行内样式（也称内联样式）可用于为单个元素应用唯一的样式。如需使用行内样式，请将 `style` 属性添加到相关元素，`style` 属性可包含任何 CSS 属性。

```html
<!DOCTYPE html>
<html>
<body>
  <h1 style="color:blue;text-align:center;">This is a heading</h1>
  <p style="color:red;">This is a paragraph.</p>
</body>
</html>
```

> 提示：行内样式失去了样式表的许多优点（把内容与呈现混在了一起），请谨慎使用此方法。

### 4. 多个样式表

如果在不同样式表中为同一选择器（元素）定义了一些属性，则将使用**最后读取**的样式表中的值。

假设某个外部样式表为 `<h1>` 元素设定如下样式：

```css
h1 {
  color: navy;
}
```

然后，假设某个内部样式表也为 `<h1>` 元素设置了如下样式：

```css
h1 {
  color: orange;
}
```

如果内部样式是在链接到外部样式表**之后**定义的，则 `<h1>` 元素将是橙色；如果在链接到外部样式表**之前**定义了内部样式，则 `<h1>` 元素将是深蓝色。

### 5. 层叠顺序

当为某个 HTML 元素指定了多个样式时，会使用哪种样式呢？页面中的所有样式将按照以下规则“层叠”为新的“虚拟”样式表，其中第一优先级最高：

1. 行内样式（在 HTML 元素中）
2. 外部和内部样式表（在 head 部分）
3. 浏览器默认样式

因此，行内样式具有最高优先级，并且将覆盖外部和内部样式以及浏览器默认样式。

## 五、CSS 注释

### 1. 注释语法

注释用于解释代码，以后在编辑源代码时可能会有所帮助，浏览器会忽略注释。

位于 `<style>` 元素内的 CSS 注释，以 `/*` 开始，以 `*/` 结束。可以在代码中的任何位置添加注释，注释也能横跨多行。

### 2. HTML 和 CSS 注释

在 HTML 教程中可以学到，使用 `<!--...-->` 语法在 HTML 源代码中添加注释。下面的例子结合使用了 HTML 注释和 CSS 注释：

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    p {
      color: red; /* 将文字颜色设置为红色 */
    }
  </style>
</head>
<body>
  <h2>My Heading</h2>
  <!-- 这些段落将是红色的 -->
  <p>Hello World!</p>
  <p>这段文本由 CSS 设置样式。</p>
  <p>CSS 注释不会在输出中显示。</p>
</body>
</html>
```

## 六、CSS 背景

CSS 背景属性用于定义元素的背景效果。

### 1. background-color

`background-color` 属性指定元素的背景色。通过 CSS，颜色通常由以下方式指定：

- 有效的颜色名称 —— 比如 `red`
- 十六进制值 —— 比如 `#ff0000`
- RGB 值 —— 比如 `rgb(255,0,0)`

### 2. 不透明度 / 透明度

`opacity` 属性指定元素的不透明度/透明度，取值范围为 0.0–1.0，值越低越透明。

> 注意：使用 `opacity` 属性为元素的背景添加透明度时，其所有子元素都继承相同的透明度，这可能会使完全透明的元素内的文本难以阅读。

### 3. 背景图像

`background-image` 属性指定用作元素背景的图像，默认情况下图像会重复，以覆盖整个元素。

> 注意：使用背景图像时，请使用不会干扰文本的图像。

还可以为特定元素设置背景图像，例如 `<p>` 元素。

### 4. background-repeat

默认情况下，`background-image` 属性在水平和垂直方向上都重复图像。某些图像应只在水平或垂直方向上重复，否则它们看起来会很奇怪。

> 提示：如需垂直重复图像，请设置 `background-repeat: repeat-y;`。

### 5. background-repeat: no-repeat

`background-repeat` 属性还可指定只显示一次背景图像：

```css
body {
  background-image: url("tree.png");
  background-repeat: no-repeat;
}
```

在上例中，背景图像与文本放置在同一位置。我们想要更改图像的位置，以免图像过多干扰文本。

### 6. background-position

`background-position` 属性用于指定背景图像的位置。

### 7. background-attachment

`background-attachment` 属性指定背景图像是应该滚动还是固定的（固定时不会随页面的其余部分一起滚动）：

```css
body {
  background-image: url("tree.png");
  background-repeat: no-repeat;
  background-position: right top;
  background-attachment: fixed;
}
```

### 8. 背景简写

如需缩短代码，也可以在一个属性中指定所有背景属性，它被称为简写属性 `background`。

在使用简写属性时，属性值的顺序为：

1. `background-color`
2. `background-image`
3. `background-repeat`
4. `background-attachment`
5. `background-position`

属性值之一缺失并不要紧，只要按照此顺序设置其他值即可。

## 七、CSS 边框

### 1. 边框属性

CSS `border` 属性允许指定元素边框的样式、宽度和颜色。

### 2. 边框样式

`border-style` 属性指定要显示的边框类型，允许以下值：

- `dotted` —— 定义点线边框
- `dashed` —— 定义虚线边框
- `solid` —— 定义实线边框
- `double` —— 定义双边框
- `groove` —— 定义 3D 坡口边框，效果取决于 `border-color` 值
- `ridge` —— 定义 3D 脊线边框，效果取决于 `border-color` 值
- `inset` —— 定义 3D inset 边框，效果取决于 `border-color` 值
- `outset` —— 定义 3D outset 边框，效果取决于 `border-color` 值
- `none` —— 定义无边框
- `hidden` —— 定义隐藏边框

### 3. 一到四个值

`border-style` 属性可以设置一到四个值（用于上边框、右边框、下边框和左边框）。

## 八、CSS 轮廓

### 1. 轮廓与轮廓属性

轮廓是在元素周围绘制的一条线，位于边框之外，用来凸显元素。

CSS 拥有如下轮廓属性：

- `outline-style`
- `outline-color`
- `outline-width`
- `outline-offset`
- `outline`（简写）

> 注意：轮廓与边框不同！轮廓是在元素边框之外绘制的，并且可能与其他内容重叠。同样，轮廓也不是元素尺寸的一部分——元素的总宽度和高度不受轮廓线宽度的影响。

### 2. 轮廓样式

`outline-style` 属性指定轮廓的样式，并可设置如下值：

- `dotted` —— 定义点状的轮廓
- `dashed` —— 定义虚线的轮廓
- `solid` —— 定义实线的轮廓
- `double` —— 定义双线的轮廓
- `groove` —— 定义 3D 凹槽轮廓
- `ridge` —— 定义 3D 凸槽轮廓
- `inset` —— 定义 3D 凹边轮廓
- `outset` —— 定义 3D 凸边轮廓
- `none` —— 定义无轮廓
- `hidden` —— 定义隐藏的轮廓

> 注意：除非设置了 `outline-style` 属性，否则其他轮廓属性都不会有任何作用。

## 九、CSS 链接

### 1. 设置链接样式

链接可以使用任何 CSS 属性（例如 `color`、`font-family`、`background` 等）来设置样式。此外，可以根据链接处于什么状态来设置链接的不同样式。

### 2. 四种链接状态

- `a:link` —— 正常的、未访问的链接
- `a:visited` —— 用户访问过的链接
- `a:hover` —— 用户将鼠标悬停在链接上时
- `a:active` —— 链接被点击时

如果为多个链接状态设置样式，请遵循如下顺序规则：

- `a:hover` 必须在 `a:link` 和 `a:visited` 之后
- `a:active` 必须在 `a:hover` 之后

### 3. 文本装饰

`text-decoration` 属性主要用于从链接中删除下划线。
