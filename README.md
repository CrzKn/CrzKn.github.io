# CrzKn.github.io

Hugo 静态站点，部署在 GitHub Pages。`main` 分支 push 后由 GitHub Actions 自动构建发布。

- 站点地址：https://crzkn.github.io/
- 仓库：https://github.com/CrzKn/CrzKn.github.io
- 主题：hugo-theme-spectra（git submodule，位于 `themes/hugo-theme-spectra`）
- 构建：Hugo extended `0.168.0` + Dart Sass `1.97.3`（见 `.github/workflows/deploy.yml`）
- 部署：GitHub Pages（Actions 构建源）

## 目录结构

```text
.
├─ archetypes/default.md          # hugo new 使用的默认 frontmatter
├─ content/
│  ├─ posts/                      # 「灵机札记」AI 日更，扁平 Markdown 文件
│  ├─ code/                       # 「故码集」代码笔记，每篇一个 page bundle
│  ├─ about.md                    # 关于页
│  └─ archives.md                 # 归档页入口（layout: archives）
├─ layouts/                       # 覆盖主题模板
│  ├─ code/single.html            # 故码集文章详情
│  ├─ _default/                   # 归档、标签总览、搜索索引
│  └─ partials/                   # head、脚本、侧边栏页脚等局部模板
├─ i18n/zh.toml                   # 中文界面文案
├─ static/css/custom.css          # 站点自定义样式
├─ themes/hugo-theme-spectra/     # 主题子模块
├─ hugo.yaml                      # 站点配置（菜单、侧边栏、字体、统计）
└─ .github/workflows/deploy.yml   # 构建与部署工作流
```

`public/`、`resources/` 为构建产物，已在 `.gitignore` 中忽略，不提交。

## 内容栏目

| 栏目 | 路径 | 文章形式 |
| --- | --- | --- |
| 灵机札记 | `content/posts/` | 单个 `*.md` 文件 |
| 故码集 | `content/code/` | `目录/index.md`，图片放在同一目录 |

标签、归档与站内搜索同时覆盖 `posts` 和 `code` 两个栏目。

## 写文章

### 灵机札记（posts）

```bash
hugo new content/posts/my-post.md
```

frontmatter 固定四字段：

```yaml
---
title: "标题"
date: 2026-10-27T21:00:00+08:00
tags: ["tag1", "tag2"]
author: "CrzKn"
---
```

### 故码集（code）

```bash
hugo new content/code/my-note/index.md
```

会生成 `content/code/my-note/index.md`。图片放在同一目录，正文用相对路径引用：

```markdown
![](img-01.png)
```

代码文章通常额外记录原文来源：

```yaml
---
title: "标题"
date: 2022-06-21T09:05:38+08:00
tags: ["Java", "Spring"]
source: "https://example.com/article"
---
```

## 本地预览

```bash
git clone --recurse-submodules https://github.com/CrzKn/CrzKn.github.io.git
cd CrzKn.github.io
hugo server -D
```

本地需要 Hugo extended `0.168.0` 和 Dart Sass。已有仓库但缺少主题时执行：

```bash
git submodule update --init --recursive
```

## 发布流程

```bash
git checkout -b post/my-post
git add content/posts/my-post.md
git commit -m "post: 新增文章 my-post"
git push origin post/my-post
gh pr create --fill        # 或用网页发 PR
```

提交信息使用 `类型: 中文描述`，常用类型：`feat`、`fix`、`docs`、`refactor`、`style`、`chore`。

PR 合并到 `main` 后 Actions 自动构建并部署，无需手动操作。

## 常用配置

- 菜单、侧边栏、字体、分页、GoatCounter：`hugo.yaml`
- 中文界面文案：`i18n/zh.toml`
- 正文排版与归档样式：`static/css/custom.css`
- 模板覆盖：`layouts/`；其中 `layouts/_default/index.json` 生成同时包含 `posts` 与 `code` 的搜索索引

## 手动触发部署

Actions 页面选 `Deploy Hugo site to GitHub Pages` → Run workflow（`workflow_dispatch`），可不动代码重新部署。
