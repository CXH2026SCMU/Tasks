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
| Geek 组招新网页（复刻版 · 当前主页） | 单文件页面：固定导航 + 滚动进度 / 方向卡片图文交替 / Contact 复制邮箱 / Q&A 点击展开；装饰图形全部内联 SVG，配图放在 `images/geek-*.png` 外链加载（HTML 仅 60 KB，快速打开）。源码：`index.html` | [在线预览](https://cxh2026scmu.github.io/Tasks/) |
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
├── index.html                         # Geek 组招新网页（复刻版）· 当前主页
├── shop.html                          # 华为商城动态版·首页（商品列表 + 分类筛选）
├── detail.html                        # 华为商城动态版·详情页（?id= 取商品渲染）
├── 华为商城动态版代码.md              # 动态版代码说明与完整源码
├── images/                            # 商品图 9 张 jpeg + Geek 页配图 geek-*.png（7 张）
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

  **实战一：Geek 组招新网页复刻（当前主页）**

  复刻中南民族大学「新思路 · GEEK 组」2023 招新页：固定导航栏、中央 logo、四张方向介绍卡片（图文左右交替）、About US 三卡、Contact Us（复制邮箱 + 跳转链接 + 招新二维码）、Q&A 点击展开。部署在仓库根目录，直接作为 Pages 主页。实践感想见 [Geek招新网页制作学习感想.md](<./Geek招新网页制作学习感想.md>)。

  - **装饰图形**：GEEK 标志、三角、菱形、波浪线、胶带角、树、瓢虫、变色龙都写在 `<symbol>` 里，正文用 `<use href="#id">` 复用，不额外请求图片；
  - **图文交替**：方向卡片用 flex 排列，`.flip` 那一张 `flex-direction: row-reverse`，纯 CSS 让图跑到左边；
  - **图片位兜底**：每个 `.slot` 带 `data-img` / `data-art`，脚本监听 `load` / `error`，加载失败时回退到内联 SVG 插画，整页不会裂图；配图统一放 `images/geek-*.png` 外链，避免把 2 MB 图片塞进 HTML 导致首屏之后迟迟加载不出来；
  - **问答折叠**：FAQ 存在 JS 数组里遍历生成 DOM，点击用 `maxHeight` 过渡展开收起，另带「全部展开 / 全部收起」；
  - **复制邮箱**：优先 `navigator.clipboard.writeText()`，600 ms 内没成功就回退 `document.execCommand('copy')`，成功后 toast 提示；
  - **入场动画**：`IntersectionObserver` 给 `.reveal` 加 `.in`，元素滚到视口才播动画，不支持的浏览器直接显示；
  - **窄屏适配**：`@media (max-width: 768px)` 把横向排列压成单列，导航收进汉堡菜单。

  **实战二：华为商城动态版**

  在静态版基础上加入 JavaScript：导航分类筛选、卡片点击跳转详情页；详情页用一个 `PRODUCTS` 数据对象存放全部商品，靠地址栏 `?id=` 取对应商品渲染，后续加商品只需在数据对象里补一条记录，不用新建页面。仓库根目录的 `index.html` 已用作 Geek 招新页，所以商城首页存为 `shop.html`，与 `detail.html` 放在同一层、共用 `images/`。代码见 [华为商城动态版代码.md](<./华为商城动态版代码.md>)。

  - 首页 `shop.html`：每张卡片带 `data-id`，点击后跳 `detail.html?id=商品编号`；
  - 详情页 `detail.html`：面包屑、商品图、卖点、价格、规格参数表；未整理参数的商品显示「参数整理中」；
  - 配图统一放 `images/`，用相对路径引用，源码与 `images/` 必须放在同一目录。

  **实战三：华为商城静态版（早期练习）**

  用 HTML + CSS 复刻华为商城首页商品展示区：顶部标题栏、导航栏（首页 / 手机 / 平板 / 配件）、三张商品卡片（图片 + 名称 + 价格），无 JavaScript、无框架、无外部依赖，源码见 `Web study/index.html`。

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
