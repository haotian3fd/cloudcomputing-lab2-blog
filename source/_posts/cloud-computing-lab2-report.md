---
title: 云计算技术实验二：基于 GitHub Pages 的个人博客搭建
date: 2026-03-20 19:50:00
categories:
  - 云计算技术
tags:
  - Hexo
  - NexT
  - GitHub Pages
  - WSL
---

# 实验步骤与内容

本次实验以 WSL2 中的 Ubuntu 环境为基础，选择 `Hexo + NexT + GitHub Pages` 方案构建课程实验博客。站点仓库创建在 GitHub 账号 `haotian3fd` 下，仓库名为 `cloudcomputing-lab2-blog`，地址为 `https://haotian3fd.github.io/cloudcomputing-lab2-blog/`。

首先对本地环境进行了检查。发现当前 WSL 会优先调用 Windows 安装目录中的 `npm`，而 `node` 命令并未在 Linux 环境中直接可用。这种混用方式在运行 `npx hexo-cli` 时会出现 `\\wsl.localhost` 路径警告，因而并不稳定。因此本实验在 WSL 中启用 Linux 原生 Node.js 运行环境，并将 `node`、`npm`、`npx` 解析到 Linux 路径，确保后续 Hexo 命令均在 WSL 内部执行。

完成环境准备后，开始初始化博客。初始化完成后，项目包含 Hexo 基础配置文件、`source` 内容目录、`scaffolds` 模板目录以及 `package.json` 依赖管理文件。随后通过 `npm install hexo-theme-next` 安装 NexT 主题，并在站点配置中将主题切换为 `next`。

接着对博客站点进行了基础配置。为适配 GitHub Pages 的项目仓库子路径发布模式，配置 `url` 为 `https://haotian3fd.github.io/cloudcomputing-lab2-blog`，并将 `root` 设置为 `/cloudcomputing-lab2-blog/`。同时新增 `_config.next.yml` 作为 NexT 的独立配置文件，并保留简洁的默认风格。

在项目根目录编写本实验报告文件 `lab2.md`，并在 `source/_posts/` 下新增实验博文 `cloud-computing-lab2-report.md`。该博文包含标题、日期、分类和标签信息，并将实验报告中的“实验步骤与内容”“结论分析与体会”两部分整理为可直接发布的博客文章。

完成站点内容后，开始配置 Git 与 GitHub 发布链路。首先在实验目录执行 `git init -b main` 初始化 Git 仓库，并使用 `gh repo create cloudcomputing-lab2-blog --public --source=. --remote=origin` 创建远程仓库并绑定 `origin`。随后新增 GitHub Actions 工作流 `.github/workflows/pages.yml`，工作流包括检出仓库、安装 Node.js、安装依赖、执行 `npx hexo generate` 生成静态页面、上传 `public/` 目录并部署到 GitHub Pages。

本地验证阶段，先后执行 `npm run clean` 与 `npm run build`。Hexo 对配置进行校验后能够成功生成站点，About 页面、样式文件、脚本文件以及主题静态资源均生成到 `public/` 目录中，说明站点基础结构和主题接入正确。随后将代码推送到 GitHub 主分支，由 GitHub Actions 自动完成 Pages 构建与部署。首次工作流成功完成后，站点已经能够通过 `https://haotian3fd.github.io/cloudcomputing-lab2-blog/` 正常访问，首页、归档页、关于页和实验博文页均可打开。

# 结论分析与体会

通过本次实验，我体会到了基于 GitHub Pages 搭建个人博客/网站是一种成本低、操作清晰的实现方式。GitHub 提供免费的静态站点托管能力，而 Hexo 负责本地内容组织与静态页面生成，NexT 主题则提供了较为成熟的博客界面，因此整体方案既满足实验要求，也便于后续扩展。

本次实验完成了从环境搭建、博客初始化、主题配置、本地生成、仓库创建到 GitHub Pages 发布的完整流程。这个过程不仅加深了我对静态网站构建方式的理解，也让我更直观地认识到 Git、GitHub Actions 和 GitHub Pages 在实际项目交付中的协同作用。
