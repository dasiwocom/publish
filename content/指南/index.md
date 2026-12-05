---
title: 指南
description: 安装、配置与命令行使用
permalink: guide
aliases:
  - 使用指南
tags:
  - 指南
---

# 指南

从零跑起一个站点的三步：

1. [[快速开始]] —— 安装依赖、放好 `content/`、第一次构建
2. [[配置]] —— `publish.config.yaml` 字段说明
3. [[命令行]] —— `build` / `serve` 的参数

> [!important] 上线方式
> 推送到 `main` 后 GitHub Actions 会自动 `npm ci && npm run build` 并部署 Pages。日常写笔记只需要用 Obsidian Git 插件 commit + push，不用手动构建。

```bash
npm ci
npm run build            # 产出 public/
npm run serve -- --port 4173
```

配置好之后，语法细节看 [[语法]]，站点能力看 [[功能]]，后续计划看 [[路线图]]。
