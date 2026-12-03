# 个人技术成长仓库

> 新同学入职/新人考核仓库。记录学习过程、练习产出和问题排查。
> 本 README 是全站索引，点击任意条目即可跳转到对应文件。

## 快速导航

| 我想看 | 点这里 |
| --- | --- |
| 阶段二 Git 提交练习文档 | [hello.md](./hello.md) |
| 阶段二 Git 学习笔记 | [Git 学习笔记](./notes/Git学习笔记.md) |
| 阶段二 Git 进阶笔记（版本回滚与冲突） | [Git 进阶笔记](./notes/Git进阶笔记.md) |
| 问题解决记录 | [问题解决记录](./notes/问题解决记录.md) |
| 我的 Git 学习感想（提 PR 用） | [tech-assessment/stage1/git-idea](./tech-assessment/stage1/git-idea/) |
| 前端学习笔记与实战（HTML / CSS / JavaScript） | [前端学习笔记与实战](#前端学习笔记与实战html--css--javascript) |
| 华为商城静态页面 | [华为商城静态页面](#实战华为商城静态页面) |

## 目录结构

```text
.
├── README.md                    # 本索引
├── hello.md                     # Git 提交练习文档
├── notes/                       # 学习笔记
│   ├── Git学习笔记.md
│   ├── Git进阶笔记.md
│   └── 问题解决记录.md
├── tech-assessment/             # 考核任务
│   └── stage1/
│       └── git-idea/            # 各人 Git 感想，提 PR 到这里
├── HTML学习笔记.md
├── CSS学习笔记.md
├── JavaScript学习笔记-1.md
├── JavaScript学习笔记-2.md
├── 华为商城网页制作学习感想.md
└── huawei-shop/                 # 静态页面作业
    ├── index.html               # 单文件页面（结构 + 内联样式）
    ├── README.md                # 项目说明、技术点、运行方式
    └── images/
        ├── phone.jpeg           # 手机   956×771
        ├── tablet.jpeg          # 平板   915×715
        └── watch.jpeg           # 手表   990×775
实战：华为商城静态页面
用 HTML + CSS 复刻华为商城首页的商品展示区：顶部标题栏、导航栏（首页 / 手机 / 平板 / 配件）、“热门商品”三张卡片（图片 + 名称 + 价格）。无 JavaScript、无框架、无外部依赖。

知识点速览
HTML

文档骨架：<!DOCTYPE html> → <html> → <head> / <body>；
元素 = 开始标签 + 内容 + 结束标签；<br> 这类空元素没有结束标签；
属性写在开始标签里，常用 href、src、alt、style、lang、title；
文本格式化：<strong>、<em>、<mark>、<del>、<ins>、<sub>、<sup> 等
CSS

规则集 = 选择器 + 声明块（属性: 值;）；
五类选择器：简单、组合器、伪类、伪元素、属性；
三种引入：外部 <link>、内部 <style>、行内 style；
层叠顺序：行内 > 内部/外部样式表 > 浏览器默认；
JavaScript

数据类型：Number、String、Boolean、null、undefined、Array、Object，以及 ES6 的 Map / Set / Iterable；
比较一律用 ===，避免 == 的隐式类型转换；
常用方法：字符串 indexOf/substring、数组 slice/splice/concat/join；
函数是一等公民；注意 var 的变量提升，优先用 let / const；
方法里的 this 指向调用者，可用 that = this 或 apply/call 控制；
