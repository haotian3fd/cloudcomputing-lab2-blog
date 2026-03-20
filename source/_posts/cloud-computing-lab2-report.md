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

本篇文章汇总记录《云计算技术》课程实验二的完成过程，内容包括博客/网站搭建步骤以及实验完成后的分析体会。

# 实验步骤与内容

本次实验以 WSL2 中的 Ubuntu 环境为基础，选择 `Hexo + NexT + GitHub Pages` 方案构建课程实验博客。站点仓库创建在 GitHub 账号 `haotian3fd` 下，仓库名为 `cloudcomputing-lab2-blog`，计划发布地址为 `https://haotian3fd.github.io/cloudcomputing-lab2-blog/`。

首先对本地环境进行了检查。工作目录位于 `/home/htsha_linux/CloudComputing/lab2`，目录中原有 `实验报告2.doc` 模板文件。继续检查后发现当前 WSL 会优先调用 Windows 安装目录中的 `npm`，而 `node` 命令并未在 Linux 环境中直接可用。这种混用方式在运行 `npx hexo-cli` 时会出现 `\\wsl.localhost` 路径告警，不适合作为稳定的实验环境。因此本实验先在 WSL 中启用 Linux 原生 Node.js 运行环境，并将 `node`、`npm`、`npx` 解析到用户目录下的 Linux 路径，确保后续 Hexo 命令均在 WSL 内部执行。

完成环境准备后，开始初始化博客。由于实验目录并非空目录，直接执行 `hexo init .` 会失败，因此先在临时目录中完成 Hexo 初始化，再将生成的站点文件同步回实验目录中。初始化完成后，项目包含 Hexo 基础配置文件、`source` 内容目录、`scaffolds` 模板目录以及 `package.json` 依赖管理文件。随后通过 `npm install hexo-theme-next` 安装 NexT 主题，并在站点配置中将主题切换为 `next`。

接着对博客站点进行了基础配置。站点标题设置为“云计算技术实验二”，副标题设置为“基于 GitHub Pages 的个人博客搭建实验”，站点描述设置为“云计算技术课程实验站点”，作者使用当前 GitHub 账号 `haotian3fd`，语言设置为 `zh-CN`，时区设置为 `Asia/Shanghai`。为适配 GitHub Pages 的项目仓库子路径发布模式，配置 `url` 为 `https://haotian3fd.github.io/cloudcomputing-lab2-blog`，并将 `root` 设置为 `/cloudcomputing-lab2-blog/`。同时新增 `_config.next.yml` 作为 NexT 的独立配置文件，启用首页、关于页、归档页导航，并保留简洁的默认风格。

在页面和内容组织方面，首先删除了 Hexo 自动生成的 `hello-world.md` 示例文章，避免无关内容出现在课程实验站点中。随后新增 About 页面，用于说明该站点是《云计算技术》课程实验二的实验站点。与此同时，在项目根目录编写本实验报告文件 `lab2.md`，并在 `source/_posts/` 下新增实验博文 `cloud-computing-lab2-report.md`。该博文包含标题、日期、分类和标签信息，并将实验报告中的“实验步骤与内容”“结论分析与体会”两部分整理为可直接发布的博客文章。

完成站点内容后，开始配置 Git 与 GitHub 发布链路。首先在实验目录执行 `git init -b main` 初始化 Git 仓库，并使用 `gh repo create cloudcomputing-lab2-blog --public --source=. --remote=origin` 创建远程仓库并绑定 `origin`。为避免提交无关文件，在 `.gitignore` 中加入 `node_modules/`、`public/`、临时部署目录及原始 `.doc` 文件的忽略规则。随后新增 GitHub Actions 工作流 `.github/workflows/pages.yml`，工作流包括检出仓库、安装 Node.js、安装依赖、执行 `npx hexo generate` 生成静态页面、上传 `public/` 目录并部署到 GitHub Pages。

本地验证阶段，先后执行 `npm run clean` 与 `npm run build`。Hexo 对配置进行校验后能够成功生成站点，About 页面、样式文件、脚本文件以及主题静态资源均生成到 `public/` 目录中，说明站点基础结构和主题接入正确。随后将代码推送到 GitHub 主分支，由 GitHub Actions 自动完成 Pages 构建与部署。首次工作流成功完成后，站点已经能够通过 `https://haotian3fd.github.io/cloudcomputing-lab2-blog/` 正常访问，首页、归档页、关于页和实验博文页均可打开。

# 结论分析与体会

通过本次实验，可以确认基于 GitHub Pages 搭建个人博客/网站是一种成本低、操作清晰、适合作为课程实验的实现方式。GitHub 提供免费的静态站点托管能力，而 Hexo 负责本地内容组织与静态页面生成，NexT 主题则提供了较为成熟的博客界面，因此整体方案既满足实验要求，也便于后续扩展。

本实验中最值得注意的问题是 WSL 环境下的工具链选择。如果直接在 WSL 中调用 Windows 版 `node.exe` 与 `npm`，虽然部分命令可以运行，但在涉及路径解析、脚本执行与依赖安装时容易出现兼容性问题。相比之下，使用 Linux 原生 Node.js 作为 WSL 中的 JavaScript 运行环境更稳定，也更符合实验步骤的可重复性要求。这一点说明在云计算和开发环境实验中，环境一致性往往比单纯“能够运行”更重要。

从网站构建过程来看，Hexo 的优点在于结构清晰、内容维护简单。博客文章使用 Markdown 编写，适合实验报告这类文字为主的内容；主题和配置分离，也便于根据课程要求快速调整页面布局。通过将实验报告整理成一篇正式博文发布到博客中，实验结果既以文档形式保存在仓库中，又以网页形式对外展示，较好地实现了“实验成果文档化”和“实验成果可发布化”的结合。

总体来看，本次实验完成了从环境搭建、博客初始化、主题配置、本地生成、仓库创建到 GitHub Pages 发布的完整流程。这个过程不仅加深了我对静态网站构建方式的理解，也让我更直观地认识到 Git、GitHub Actions 和 GitHub Pages 在实际项目交付中的协同作用。后续如果继续完善该站点，还可以进一步增加更多课程实验文章，使其发展为长期可维护的个人技术博客。
