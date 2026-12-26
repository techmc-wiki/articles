---
skip: true
---

<!-- prettier-ignore -->
<div align="center">

# GTMC Articles

**[Graduate Texts in Minecraft](https://techmc.wiki) 的文章存储仓库。**

GTMC 网站章节、待审草稿与翻译的数据源。

[![Website](https://img.shields.io/badge/site-techmc.wiki-60708F?style=flat-square&labelColor=4A5A78)](https://techmc.wiki) [![Articles](https://img.shields.io/badge/license-CC--BY--NC--SA%204.0-lightgrey?style=flat-square)](LICENSE) [![Markdown](https://img.shields.io/badge/Markdown-GFM-000?style=flat-square&logo=markdown&logoColor=white)](https://github.github.com/gfm/) [![Languages](https://img.shields.io/badge/lang-zh%20%7C%20en-60708F?style=flat-square&labelColor=4A5A78)](#翻译)

[在网站上阅读](https://techmc.wiki) · [贡献指南](CONTRIBUTING_CN.md) · [路线图](ROADMAP.md) · [评审者](REVIEWERS_CN.zh.md)

<!-- README-I18N:START -->

[English](./README.md) | **中文**

<!-- README-I18N:END -->

</div>

---

## 关于

本仓库存放 GTMC 教科书的全部文章。它是一个**内容仓库**——纯 Markdown 加 YAML frontmatter，按章节目录组织。[网站仓库](https://github.com/techmc-wiki/gtmc)以 Git 子模块的方式引入本仓库，并通过其内容流水线进行渲染。

> [!NOTE]
> 网站代码和文章阅读器见 [`techmc-wiki/gtmc`](https://github.com/techmc-wiki/gtmc)。

## 投稿

1. 登录 GitHub，在 [github.dev 中打开文章仓库](https://github.dev/techmc-wiki/articles)，或用 Git 克隆到本地。在自己的 fork 中从 `main` 新建分支。有写入权限也可以直接在本仓库新建分支。
2. 编辑 Markdown，把图片放到文章同级的 `img/` 目录。想边写边预览，可以安装 [GTMC Authoring Tools](https://marketplace.visualstudio.com/items?itemName=techmcwiki.authoring)（`techmcwiki.authoring`）扩展，不安装也能投稿。
3. 一起提交文章和图片，再推送到你的分支。**推送后，提交记录即公开**，即使是在公开的 fork 中或只创建了草稿 PR。
4. 用自己的 GitHub 账号向 `techmc-wiki/articles:main` 发起 Pull Request（PR）。在[网站预览页](https://www.techmc.wiki/zh/preview/pr)输入 PR 链接或编号。根据评审意见修改后，推送到同一分支。PR 合并且网站部署后，文章才会上线。

> [!TIP]
> 完整的投稿流程、frontmatter Schema、slug 规则，以及我们的 Markdown 扩展（callout、彩色文本、`:hidden[...]`、`[@name]` 提及、`:advanced` 标题、`::litematica{...}` 原理图）均记录在 [`CONTRIBUTING_CN.md`](CONTRIBUTING_CN.md) 中。首次投稿前请先阅读。

## 仓库结构

每个一级目录是一个**章节**。章节内的文章是普通 Markdown 文件；子目录则是子章节（最多嵌套 **3 级**）。每个目录都有 `README.zh.md`（源语言）与 `README.en.md`（译文）来描述章节本身。

完整的课程蓝图与 Beta 之后的计划，见 [`ROADMAP.md`](ROADMAP.md)。

## 源文与译文模型

每篇文章包含一个**源文件**（目前是 `*.zh.md`）以及可选的**译文**（`*.en.md`）。两者的 frontmatter 形态不同：

- **源文件** 拥有文章本体——`slug`、`title`、`index`、`is-advanced`、`banner`。
- **译文** 通过 `translates`、`translated-from-revision` 字段链回源文件，并可覆盖译文版本的 `title` / `description` / `banner`。

源文件的最小化 frontmatter：

```yaml
---
slug: basics-and-structure
title: 前置知识与树场的基本结构
index: 1
is-advanced: false
banner:
  src: img/banner.png
  alt: A descriptive alt text
---
```

译文的最小化 frontmatter：

```yaml
---
translates: ./前置知识与树场的基本结构.zh.md
translated-from-revision: 20ad46927f7ac8db7b9c875504c9a899209214af
title: Basics and Structure
---
```

作者与时间信息**由网站流水线从 Git 历史中推导**——请勿添加 `author`、`date`、`lastmod` 等字段。完整 Schema、slug 规则、章节 `README.*.md` 形态见 [`CONTRIBUTING_CN.md`](CONTRIBUTING_CN.md)。

## Markdown 扩展

在 GFM 之上，我们为技术写作提供少量扩展：

| 功能         | 语法                                                                  |
| ------------ | --------------------------------------------------------------------- |
| 彩色文本     | `:red[text]`、`:bright-blue[text]`                                    |
| 进阶段落标记 | `## 标题 :advanced`                                                   |
| Callout      | `> [!WARNING]`、`[!TIP]`、`[!IMPORTANT]`、`[!CRASH]`、`[!CORRUPTION]` |
| 隐藏文本     | `:hidden[spoiler]`                                                    |
| 原理图查看器 | `::litematica{url="https://..."}`                                     |
| 人物提及     | `[@BFladderbean]`（在网站上根据 `data/people.json` 解析）             |
| 数学公式     | `$inline$`、`$$display$$`（KaTeX）                                    |
| 代码高亮     | 标准代码栅栏（站内由 Shiki 渲染）                                     |

这些语法在网站上会被渲染，同时仍保持在 GitHub 上的可读性。

## 角色与评审

GTMC 采用扁平结构：只有**评审者**与**作者**两类角色。评审者从作者团队中轮值产生，负责把控写作规范、事实核查并合并 PR。外部贡献者与作者享受同等待遇。

当前评审者名单见 [`REVIEWERS_CN.zh.md`](REVIEWERS_CN.zh.md)，社区行为准则见 [`CODE_OF_CONDUCT.zh.md`](CODE_OF_CONDUCT.zh.md)。

## Git 规范

无论使用 github.dev 还是本地 Git，请遵循以下规范：

- **遵循 Conventional 风格的提交信息** —— `scope: subject`。例：`entity-ai: add pathfinding walkthrough`。`Update` 之类的笼统信息不被接受。
- **默认 squash 合并** —— 让 `main` 保持线性历史。Rebase 合并仅在分支具备格式优良且有价值的历史时才考虑。
- **禁止 merge commit** —— 贡献者分支严格禁止 merge commit。出现的话评审者会替你移除。

完整的 Git 规范见 [`CONTRIBUTING_CN.md`](CONTRIBUTING_CN.md)。

## 翻译

**2026 年 5 月 17 日**之前，所有源文均以中文撰写，再经 Claude Sonnet 4.5 通过 [`techmc-wiki/translation`](https://github.com/techmc-wiki/translation) 工作流机器翻译为英文，并由 MiMo-V2-Pro 进行语气润色。最近一批译文对齐的源文提交为 `b881ea81265ca498947f135afd049f52ebd8440b`。

此日期之后的译文仍通过 `translated-from-revision` 字段绑定到具体的源文提交——当源文已变化时，网站会提示读者「译文可能已过时」。

## 另见

- [`techmc-wiki/gtmc`](https://github.com/techmc-wiki/gtmc) —— 渲染本内容的网站。
- [`techmc-wiki/translation`](https://github.com/techmc-wiki/translation) —— 翻译工作流。
- [其他 GTMC 仓库](https://github.com/orgs/techmc-wiki/repositories)。

---

<div align="center">

<sub>
文章：<a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">CC BY-NC-SA 4.0</a>
</sub>

</div>
