# GitHub Learning Resources

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](./LICENSE)
[![Link Check](https://github.com/luckliu2007/github-learning-resources/actions/workflows/link-check.yml/badge.svg)](https://github.com/luckliu2007/github-learning-resources/actions/workflows/link-check.yml)
[![Last Commit](https://img.shields.io/github/last-commit/luckliu2007/github-learning-resources.svg)](https://github.com/luckliu2007/github-learning-resources/commits)

**简体中文** · [English](README.en.md)

一份按学习目标分类的高质量 GitHub 学习资源导航。

本仓库只整理公开项目链接、学习顺序和使用建议，不复制原项目内容。

> **English**: A curated, opinionated navigator of high-quality learning resources on GitHub, organized by learning goal rather than by tech stack. Each category ships with a suggested learning order and concrete deliverables. Curation over collection — we keep the few resources worth returning to, not everything that exists.

## 目录

- [入选标准](#入选标准)
- [AI 时代怎么学](#ai-时代怎么学)
- [快速学习路线](#快速学习路线)
- [分类目录](#分类目录)
- [贡献](#贡献)
- [许可](#许可)

## 入选标准

- 资源有明确学习价值，不只是工具清单。
- 项目或社区长期被开发者引用，内容结构清楚。
- 优先选择免费、开源、可自学的材料。
- 中英文资源兼收，中文学习路径单独整理。
- 避免堆数量，保留适合长期学习的核心项目。

## AI 时代怎么学

AI 编程助手已经是日常工具，但研究显示：让 AI 直接写代码，任务完成得差不多快，学到的却明显更少，调试能力差距最大。开始之前先读 **[AI 时代怎么学（2026）](ai-era-learning.md)**：研究证据、七条学习规则、各分类怎么配合 AI 学，以及一周节奏示例。

## 快速学习路线

```mermaid
flowchart LR
    A["1 新手起步<br/>AI 时代怎么学 · Git 与 GitHub · 第一次贡献"] --> B["2 计算机基础<br/>CS50x · OSSU"]
    B --> C["3 编程和项目实践<br/>freeCodeCamp · build-your-own-x"]
    C -->|"准备求职"| D["4 面试和系统设计<br/>coding-interview-university · system-design-primer"]
    C -->|"选定方向"| E["5 Web、AI、数据方向<br/>微软 For Beginners 系列 · CS336"]
```

### 1. 新手起步

1. [AI 时代怎么学](ai-era-learning.md)
2. [GitHub Skills: Introduction to GitHub](https://github.com/skills/introduction-to-github)
3. [first-contributions](https://github.com/firstcontributions/first-contributions)
4. [free-programming-books](https://github.com/EbookFoundation/free-programming-books)
5. [developer-roadmap](https://github.com/nilbuild/developer-roadmap)

### 2. 计算机基础

1. [CS50x（哈佛）](https://cs50.harvard.edu/x/)
2. [OSSU Computer Science](https://github.com/ossu/computer-science)
3. [CS-Notes](https://github.com/CyC2018/CS-Notes)
4. [every-programmer-should-know](https://github.com/mtdvio/every-programmer-should-know)
5. [papers-we-love](https://github.com/papers-we-love/papers-we-love)

### 3. 编程和项目实践

1. [freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp)
2. [project-based-learning](https://github.com/practical-tutorials/project-based-learning)
3. [build-your-own-x](https://github.com/codecrafters-io/build-your-own-x)
4. [The Algorithms - Python](https://github.com/TheAlgorithms/Python)

### 4. 面试和系统设计

1. [coding-interview-university](https://github.com/jwasham/coding-interview-university)
2. [system-design-primer](https://github.com/donnemartin/system-design-primer)
3. [javascript-algorithms](https://github.com/trekhleb/javascript-algorithms)
4. [labuladong 的算法笔记](https://github.com/labuladong/fucking-algorithm)

### 5. Web、AI、数据方向

1. [Web Dev For Beginners](https://github.com/microsoft/Web-Dev-For-Beginners)
2. [ML For Beginners](https://github.com/microsoft/ML-For-Beginners)
3. [Generative AI For Beginners](https://github.com/microsoft/generative-ai-for-beginners)
4. [AI Agents For Beginners](https://github.com/microsoft/ai-agents-for-beginners)
5. [Stanford CS336：Language Modeling from Scratch](https://cs336.stanford.edu/)（进阶）

## 分类目录

- [Git 和 GitHub](categories/01-git-github.md)
- [计算机科学基础](categories/02-computer-science.md)
- [编程语言和项目实践](categories/03-programming-projects.md)
- [算法、数据结构和面试](categories/04-algorithms-interviews.md)
- [Web、后端和工程能力](categories/05-web-backend-engineering.md)
- [AI、机器学习和数据科学](categories/06-ai-ml-data.md)（应用构建者 / 管理者路线见独立仓库 [ai-ml-data-roadmap](https://github.com/luckliu2007/ai-ml-data-roadmap)）
- [中文优质资源](categories/07-chinese-resources.md)
- [工具、资料库和长期收藏](categories/08-reference-libraries.md)
- [网络安全](categories/09-security.md)
- [数据工程、云计算与 DevOps](categories/10-data-cloud-devops.md)
- [移动开发](categories/11-mobile.md)
- [游戏开发与图形学](categories/12-game-graphics.md)

## 路线图

下一步的补强方向和维护机制见 [ROADMAP.md](ROADMAP.md)。

## 贡献

欢迎推荐资源、报告失效链接、指出描述有误。用 Issue 表单最快：[推荐资源](https://github.com/luckliu2007/github-learning-resources/issues/new?template=resource-suggestion.yml)、[报告失效链接](https://github.com/luckliu2007/github-learning-resources/issues/new?template=broken-link.yml)、[内容勘误](https://github.com/luckliu2007/github-learning-resources/issues/new?template=content-error.yml)；也可以直接发 PR。收录标准和条目格式见 [贡献指南](CONTRIBUTING.md)，参与前请读 [行为准则](CODE_OF_CONDUCT.md)。

## 许可

本仓库内容（资源整理、说明文字）采用 [CC0-1.0](./LICENSE) 释出到公有领域，你可以自由复制、修改、再分发，无需署名。外部链接指向的第三方项目各自遵循其原始许可。
