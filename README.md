个人技术成长仓库

> 新同学入职 / 新人考核仓库，记录学习过程、练习产出和问题排查。
> 本 README 是全站索引，点击任意条目即可跳转到对应文件。

## 快速导航

### 阶段二：Git 与 GitHub

| 我想看 | 点这里 |
| --- | --- |
| Git 提交练习文档 | [hello.md](./hello.md) |
| Git 学习笔记 | [Geek 与 GitHub 入门学习笔记.md](<./Geek 与 GitHub 入门学习笔记.md>) |
| GitHub-markdown-note | [GitHub-markdown-note.md](<./GitHub-markdown-note.md>) |
| 问题解决记录 | [问题解决记录 .md](<./问题解决记录 .md>) |

### 阶段三：前端学习与实战

| 文档 | 主要内容 | 源文件 / 预览 |
| --- | --- | --- |
| HTML 学习笔记 | [HTML 学习笔记](<Web study/HTML学习笔记.md>) | — |
| CSS 学习笔记 | [CSS 学习笔记](<Web study/CSS学习笔记.md>) | — |
| JavaScript 学习笔记（一） | [JavaScript 学习笔记（一）](<Web study/JavaScript学习笔记-1.md>) | — |
| JavaScript 学习笔记（二） | [JavaScript 学习笔记（二）](<Web study/JavaScript学习笔记-2.md>) | — |
| 华为商城网页制作学习感想 | [华为商城网页制作学习感想](<Web study/华为商城网页制作学习感想.md>) | — |
| Geek 组招新网页（复刻版 · 当前主页） | 单文件页面：固定导航 + 滚动进度 / 方向卡片图文交替 / Contact 复制邮箱 / Q&A 点击展开；装饰图形全部内联 SVG，配图以 base64 内嵌，不依赖外部素材。源码：`index.html` | [在线预览](https://cxh2026scmu.github.io/Tasks/) |
| 华为商城动态版 | 商品列表 + 分类筛选 + 点击卡片跳详情页；`detail.html` 靠地址栏 `?id=` 取对应商品渲染。源码：[shop.html](<./shop.html>)、[detail.html](<./detail.html>)；代码说明见 [华为商城动态版代码.md](<./华为商城动态版代码.md>) | [商城首页](https://cxh2026scmu.github.io/Tasks/shop.html) · [详情页](https://cxh2026scmu.github.io/Tasks/detail.html?id=phone) |
| 华为商城静态版（早期练习） | 纯 HTML + CSS 三卡片商品页，无 JavaScript、无外部依赖 | [静态版预览](https://cxh2026scmu.github.io/Tasks/Web%20study/) |
| Geek 组招新网页制作学习感想 | [Geek 招新网页制作学习感想](<./Geek招新网页制作学习感想.md>) | — |

## 目录结构

```text
.
├── README.md                          # 本索引
├── hello.md                           # Git 提交练习文档
├── Geek 与 GitHub 入门学习笔记.md
├── GitHub-markdown-note.md
├── 问题解决记录 .md
├── Geek招新网页制作学习感想.md
├── index.html                         # 华为商城动态版·首页（商品列表 + 分类筛选）
├── detail.html                        # 华为商城动态版·详情页（?id= 取商品渲染）
├── 华为商城动态版代码.md              # 动态版代码说明与完整源码
├── images/                            # 动态版商品图（9 张 jpeg）
└── Web study/                         # 前端学习笔记与早期静态练习
    ├── HTML学习笔记.md
    ├── CSS学习笔记.md
    ├── JavaScript学习笔记-1.md
    ├── JavaScript学习笔记-2.md
    ├── 华为商城网页制作学习感想.md
    ├── index.html                     # 华为商城静态版（早期三卡片练习）
    ├── README.md
    └── images/                        # 静态版配图
```

## 学习路径索引

- **阶段一** —— 环境配置、Markdown 基础
- **阶段二 —— Geek 的出厂设置：GitHub 进阶与 Git 学习**
  - [hello.md](./hello.md) —— 用 Git Bash 完成的第一次完整提交
  - [Geek 与 GitHub 入门学习笔记.md](<./Geek 与 GitHub 入门学习笔记.md>) —— 工作区 / 暂存区 / 仓库模型、完整提交流程
  - [GitHub-markdown-note.md](<./GitHub-markdown-note.md>) —— Markdown 常用写法整理
  - [问题解决记录 .md](<./问题解决记录 .md>) —— 提交回滚、冲突解决与踩坑记录
- **阶段三 —— 前端学习实战（HTML / CSS / JavaScript）**

  大一阶段的前端学习记录：四份由 Word 整理的笔记（HTML、CSS、JavaScript 两份），加两篇页面实践的感想与配套源码。

  **实战一：华为商城动态版（当前主页）**

  在静态版基础上加入 JavaScript：导航分类筛选、卡片点击跳转详情页；详情页用一个 `PRODUCTS` 数据对象存放全部商品，靠地址栏 `?id=` 取对应商品渲染，后续加商品只需在数据对象里补一条记录，不用新建页面。

  - 首页 `index.html`：每张卡片带 `data-id`，点击后跳 `detail.html?id=商品编号`；
  - 详情页 `detail.html`：面包屑、商品图、卖点、价格、规格参数表；未整理参数的商品显示「参数整理中」；
  - 配图统一放 `images/`，用相对路径引用，源码与 `images/` 必须放在同一目录。

  **实战二：华为商城静态版（早期练习）**

  用 HTML + CSS 复刻华为商城首页商品展示区：顶部标题栏、导航栏（首页 / 手机 / 平板 / 配件）、三张商品卡片（图片 + 名称 + 价格），无 JavaScript、无框架、无外部依赖，源码见 `Web study/index.html`。

  **Geek 组招新网页复刻**

  复刻中南民族大学「新思路 · GEEK 组」2023 招新页：固定导航栏、中央 logo、方向介绍卡片图文左右交替、About US 三卡、Contact Us（复制邮箱 + 跳转链接 + 二维码）、Q&A 点击展开。实践感想见 [Geek招新网页制作学习感想.md](<./Geek招新网页制作学习感想.md>)。

  **实现要点速览**

  - 交替布局：`.row` 用 `display: flex`，`.row:nth-child(even) { flex-direction: row-reverse; }` 让偶数行图片跑到左边；
  - 问答折叠：`<details>` / `<summary>` 浏览器原生展开，不用写 JS；
  - 复制邮箱：优先 `navigator.clipboard.writeText()`，不支持时回退 `document.execCommand('copy')`；
  - 导航固定：`position: sticky; top: 0`，配合 `href="#intro"` 这类锚点做页内跳转；
  - 图片路径：写成 `images/xxx.jpeg` 相对路径，源码与 `images/` 必须放在同一目录，否则整页裂图；
  - 窄屏适配：一个 `@media (max-width: 768px)`，把横向排列统一压成单列。

  **知识点速览**

  *HTML*

  - 文档骨架：`<!DOCTYPE html>` → `<html>` → `<head>` / `<body>`；
  - 元素 = 开始标签 + 内容 + 结束标签；`<br>` 这类空元素没有结束标签；
  - 属性写在开始标签里，常用 `href`、`src`、`alt`、`style`、`lang`、`title`；
  - 文本格式化：`<strong>`、`<em>`、`<mark>`、`<del>`、`<ins>`、`<sub>`、`<sup>` 等。

  *CSS*

  - 规则集 = 选择器 + 声明块（`属性: 值;`）；
  - 五类选择器：简单、组合器、伪类、伪元素、属性；
  - 三种引入：外部 `<link>`、内部 `<style>`、行内 `style`；
  - 层叠顺序：行内 > 内部 / 外部样式表 > 浏览器默认。

  *JavaScript*

  - 数据类型：Number、String、Boolean、null、undefined、Array、Object，以及 ES6 的 Map / Set / Iterable；
  - 比较一律用 `===`，避免 `==` 的隐式类型转换；
  - 常用方法：字符串 `indexOf` / `substring`、数组 `slice` / `splice` / `concat` / `join`；
  - 函数是一等公民；注意 `var` 的变量提升，优先用 `let` / `const`；
  - 方法里的 `this` 指向调用者，可用 `that = this` 或 `apply` / `call` 控制。
- **阶段四及以后** —— 待补充

## 问题排查

踩过的坑都记在 [问题解决记录 .md](<./问题解决记录 .md>) 里，按「现象 → 原因 → 解法」三段式书写，遇到相同报错可以先在这里搜一遍。
