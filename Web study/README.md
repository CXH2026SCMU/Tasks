# 前端学习笔记与实战（HTML / CSS / JavaScript）

大一阶段的前端学习记录：四份由 Word 整理的笔记（HTML、CSS、JavaScript 两份），加一篇华为商城静态页面的实践感想与配套源码。

## 内容索引

| 文档 | 主要内容 | 源文件 |
| --- | --- | --- |
| [HTML 学习笔记](HTML学习笔记.md) | 文档结构、元素与属性、标题段落、文本格式化、注释、颜色表示 | `HTML的学习笔记.docx` |
| [CSS 学习笔记](CSS学习笔记.md) | 语法与规则集、选择器、引入方式与层叠顺序、背景、边框、轮廓、链接 | `CSS的学习笔记.docx` |
| [JavaScript 学习笔记（一）](JavaScript学习笔记-1.md) | 基本语法、数据类型与变量、字符串、数组、对象、条件判断、循环、Map/Set、Iterable | `JavaScript 学习笔记.docx` |
| [JavaScript 学习笔记（二）](JavaScript学习笔记-2.md) | 函数、调用与定义、变量作用域、解构赋值、方法（`this`、`apply`/`call`） | `JavaScript学习笔记（2）.docx` |
| [华为商城网页制作学习感想](华为商城网页制作学习感想.md) | 一次静态页面复刻的踩坑记录：图片加载异常的排查与解决 | `华为商城网页制作学习感想.docx` |
| [华为商城静态页面](huawei-shop/README.md) | 页面源码与三张商品配图，含运行方式 | `huawei-shop/` |

## 仓库结构

```text
.
├── README.md                       # 本文件
├── HTML学习笔记.md
├── CSS学习笔记.md
├── JavaScript学习笔记-1.md
├── JavaScript学习笔记-2.md
├── 华为商城网页制作学习感想.md
└── huawei-shop/                    # 静态页面作业
    ├── index.html                  # 单文件页面（结构 + 内联样式）
    ├── README.md                   # 项目说明、技术点、运行方式
    └── images/
        ├── phone.jpeg              # 手机   956×771
        ├── tablet.jpeg             # 平板   915×715
        └── watch.jpeg              # 手表   990×775
```

## 实战：华为商城静态页面

用 HTML + CSS 复刻华为商城首页的商品展示区：顶部标题栏、导航栏（首页 / 手机 / 平板 / 配件）、“热门商品”三张卡片（图片 + 名称 + 价格）。无 JavaScript、无框架、无外部依赖。

## 知识点速览

**HTML**

- 文档骨架：`<!DOCTYPE html>` → `<html>` → `<head>` / `<body>`；
- 元素 = 开始标签 + 内容 + 结束标签；`<br>` 这类空元素没有结束标签；
- 属性写在开始标签里，常用 `href`、`src`、`alt`、`style`、`lang`、`title`；
- 文本格式化：`<strong>`、`<em>`、`<mark>`、`<del>`、`<ins>`、`<sub>`、`<sup>` 等

**CSS**

- 规则集 = 选择器 + 声明块（`属性: 值;`）；
- 五类选择器：简单、组合器、伪类、伪元素、属性；
- 三种引入：外部 `<link>`、内部 `<style>`、行内 `style`；
- 层叠顺序：行内 > 内部/外部样式表 > 浏览器默认；

**JavaScript**

- 数据类型：Number、String、Boolean、null、undefined、Array、Object，以及 ES6 的 Map / Set / Iterable；
- 比较一律用 `===`，避免 `==` 的隐式类型转换；
- 常用方法：字符串 `indexOf`/`substring`、数组 `slice`/`splice`/`concat`/`join`；
- 函数是一等公民；注意 `var` 的变量提升，优先用 `let` / `const`；
- 方法里的 `this` 指向调用者，可用 `that = this` 或 `apply`/`call` 控制；


