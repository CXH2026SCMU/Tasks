个人技术成长仓库

> 新同学入职 / 新人考核仓库，记录学习过程、练习产出和问题排查。
> 本 README 是全站索引，点击任意条目即可跳转到对应文件。

## 快速导航

### 阶段二：Git 与 GitHub

| 我想看 | 点这里 |
| --- | --- |
| Git 提交练习文档 | [hello.md](./hello.md) |
| Git 学习笔记 |[Geek 与 GitHub 入门学习笔记.md](<./Geek 与 GitHub 入门学习笔记.md>)|
|GitHub-markdown-note|[GitHub-markdown-note.md](<./GitHub-markdown-note.md>)|
| 问题解决记录 |[问题解决记录.md](<./问题解决记录.md>)|
## 仓库结构
### 阶段三：前端学习与实战

| 文档 | 主要内容 | 源文件 |
| --- | --- | --- |
| HTML 学习笔记 | [HTML 学习笔记](<Web study/HTML学习笔记.md>) |
| CSS 学习笔记 | [CSS 学习笔记](<Web study/CSS学习笔记.md>) |
| JavaScript 学习笔记（一） | [JavaScript 学习笔记（一）](<Web study/JavaScript学习笔记-1.md>) |
| JavaScript 学习笔记（二） | [JavaScript 学习笔记（二）](<Web study/JavaScript学习笔记-2.md>) |
| 华为商城网页制作学习感想 | [华为商城网页制作学习感想](<Web study/华为商城网页制作学习感想.md>) |
| 华为商城静态页面 | 页面源码与三张商品配图，含运行方式 | [华为商城静态页面](https://cxh2026scmu.github.io/Tasks/Web%20study/) |
| Geek 组招新网页复刻学习感想 | [Geek 招新网页制作学习感想](<./Geek招新网页制作学习感想.md>) |
| Geek 组招新网页（复刻版） | 单文件页面，内联全部 SVG 装饰，不依赖外部图片 | [在线预览](https://cxh2026scmu.github.io/Tasks/index.html) ｜ [源文件](./index.html) |

## 目录结构

```text
.
├── README.md                       # 本索引
├── hello.md                        # Git 提交练习文档
├── notes/                          # 学习笔记
│   ├── Git学习笔记.md
│   ├── Git进阶笔记.md
│   └── 问题解决记录.md
├── tech-assessment/                # 考核任务
│   └── stage1/
│       └── git-idea/               # 各人 Git 感想，提 PR 到这里
├── HTML学习笔记.md
├── CSS学习笔记.md
├── JavaScript学习笔记-1.md
├── JavaScript学习笔记-2.md
├── 华为商城网页制作学习感想.md
├── huawei-shop/                    # 静态页面作业
│   ├── index.html                  # 单文件页面（结构 + 内联样式）
│   ├── README.md                   # 项目说明、技术点、运行方式
│   └── images/
│       ├── phone.jpeg              # 手机   956×771
│       ├── tablet.jpeg             # 平板   915×715
│       └── watch.jpeg              # 手表   990×775
└── geek-recruit/                   # Geek 组招新网页复刻
    ├── index.html                  # 单文件页面（结构 + 内联样式 + 复制脚本）
    ├── Geek组招新网页制作学习感想.md  # 实践感想
    └── images/                     # 11 张配图：logo、实验室插画、四张方向图、三张 About 图标、二维码
        ├── decoration_Geek.png
        ├── hero-lab.png
        ├── chameleon.png
        ├── Geek_Programmer.png
        ├── Geek_PM.png
        ├── Geek_Game.png
        ├── Geek_security.png
        ├── about_Speech.png
        ├── about_Diversity.png
        ├── about_Time.png
        └── qr.png
```

## 学习路径索引

- **阶段一** —— 环境配置、Markdown 基础（产出见仓库根目录与 `tech-assessment/stage1/`）
- **阶段二 —— Geek 的出厂设置：GitHub 进阶与 Git 学习**
  - [Git 学习笔记](./notes/Git学习笔记.md) —— 工作区 / 暂存区 / 仓库模型、完整提交流程
  - [hello.md](./hello.md) —— 用 Git Bash 完成的第一次完整提交
  - [更高效提交方式调研](./notes/Git学习笔记.md#五用-git-bash-提交麻烦吗有没有更高效的方式)
  - [Git 进阶笔记](./notes/Git进阶笔记.md) —— 提交错了怎么回滚、冲突怎么解
  - [README 索引改造记录](./notes/Git学习笔记.md#六给仓库做一个readme索引)
- **阶段三 —— 前端学习实战（HTML / CSS / JavaScript）**

  大一阶段的前端学习记录：四份由 Word 整理的笔记（HTML、CSS、JavaScript 两份），加两篇静态页面的实践感想与配套源码（华为商城、Geek 组招新页）。

  **实战一：华为商城静态页面**

  用 HTML + CSS 复刻华为商城首页的商品展示区：顶部标题栏、导航栏（首页 / 手机 / 平板 / 配件）、“热门商品”三张卡片（图片 + 名称 + 价格）。无 JavaScript、无框架、无外部依赖。

  **实战二：Geek 组招新网页复刻**

  复刻中南民族大学「新思路 · GEEK 组」2023 招新页：固定导航栏、中央 logo、四张方向介绍卡片（图文左右交替）、About US 三卡、Contact Us（复制邮箱 + 跳转链接 + 招新二维码）、Q&A 点击展开。单文件 `index.html` 加 `images/` 素材目录，纯 HTML / CSS / JavaScript，无框架、无外部依赖。

  **任务要求点**

  | 模块 | 要求 |
  | --- | --- |
  | 导航栏 | 页面内跳转 + 站外链接跳转，位置固定 |
  | 中央 logo | 还原视频中展示的效果 |
  | 介绍卡片 | 图文左右交替布局（基本要求） |
  | Contact Us | 复制邮箱地址到剪贴板、跳转链接 |
  | 问答部分 | 点击问题出现下拉回答内容 |
  | 样式 | 不要求完全一致，圆角、阴影等做不到时接近或舍去即可 |
  | 优先级 | 先保证结构与布局基本一致，再考虑其余样式 |
  | 加分项 | 视频中展示的其余功能点做出来视作加分 |

  额外的两处改动：2022 年招新二维码换成 2023 年版；原「游戏美术」方向换成「安全」方向（文案与图片由资料提供）。

  **实现要点速览**

  - 交替布局：`.row` 用 `display: flex`，`.row:nth-child(even) { flex-direction: row-reverse; }` 让偶数行图片跑到左边；
  - 问答折叠：`<details>` / `<summary>` 浏览器原生展开，不用写 JS；
  - 复制邮箱：优先 `navigator.clipboard.writeText()`，不支持时回退 `document.execCommand('copy')`；
  - 导航固定：`position: sticky; top: 0`，配合 `href="#intro"` 这类锚点做页内跳转；
  - 图片路径：全部写成 `images/xxx.png` 相对路径，源码与 `images/` 必须放在同一目录，否则整页裂图；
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

踩过的坑都记在 [问题解决记录](./notes/问题解决记录.md) 里，按「现象 → 原因 → 解法」三段式书写，遇到相同报错可以先在这里搜一遍。

## 关于仓库内图片显示不出来

Markdown 里用绝对路径（如 `![](C:\Users\...\截图.png)`）引用本地图片，推到 GitHub 后必然裂图，因为服务器上没有你的硬盘。可行方案见
[问题解决记录 · 仓库内图片显示不出来](./notes/问题解决记录.md#问题-5仓库里插入的图片在-github-页面显示不出来)，推荐图床 + 外链。
