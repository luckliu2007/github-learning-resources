# GitHub Learning Resources

[简体中文](README.md) · **English**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](./LICENSE)
[![Link Check](https://github.com/luckliu2007/github-learning-resources/actions/workflows/link-check.yml/badge.svg)](https://github.com/luckliu2007/github-learning-resources/actions/workflows/link-check.yml)
[![Last Commit](https://img.shields.io/github/last-commit/luckliu2007/github-learning-resources.svg)](https://github.com/luckliu2007/github-learning-resources/commits)

A curated navigator of high-quality learning resources on GitHub, **organized by learning goal rather than by tech stack**. Each category comes with a suggested order and advice on how to use the resources. This repo only collects links and learning advice; it does not copy the original projects' content.

> The notes are written in Chinese, but most linked resources are in English. One category collects the best Chinese-language material.

## Contents

- [Selection criteria](#selection-criteria)
- [Learning in the AI era](#learning-in-the-ai-era)
- [Quick learning path](#quick-learning-path)
- [Categories](#categories)
- [Contributing](#contributing)
- [License](#license)

## Selection criteria

- Clear learning value, not just a list of tools.
- Long cited by developers, with a clear structure.
- Free, open and self-study friendly material first.
- Both English and Chinese resources; Chinese learning paths are collected separately.
- No piling up: keep the core projects that are worth long-term study.

## Learning in the AI era

AI coding assistants are everyday tools now, but research shows that when the AI writes the code, you finish about as fast yet learn markedly less, and the gap is largest in debugging. Before you start, read **[Learning in the AI era (2026)](ai-era-learning.md)** (in Chinese): the research evidence, seven learning rules, how to pair each category with AI, and a sample weekly rhythm.

## Quick learning path

```mermaid
flowchart LR
    A["1 Getting started<br/>Learning in the AI era · Git and GitHub · first contribution"] --> B["2 CS fundamentals<br/>CS50x · OSSU"]
    B --> C["3 Programming and projects<br/>freeCodeCamp · build-your-own-x"]
    C -->|"job hunting"| D["4 Interviews and system design<br/>coding-interview-university · system-design-primer"]
    C -->|"pick a direction"| E["5 Web, AI and data<br/>Microsoft For Beginners series · CS336"]
```

### 1. Getting started

1. [Learning in the AI era](ai-era-learning.md)
2. [GitHub Skills: Introduction to GitHub](https://github.com/skills/introduction-to-github)
3. [first-contributions](https://github.com/firstcontributions/first-contributions)
4. [free-programming-books](https://github.com/EbookFoundation/free-programming-books)
5. [developer-roadmap](https://github.com/nilbuild/developer-roadmap)

### 2. Computer science fundamentals

1. [CS50x (Harvard)](https://cs50.harvard.edu/x/)
2. [OSSU Computer Science](https://github.com/ossu/computer-science)
3. [CS-Notes](https://github.com/CyC2018/CS-Notes) (Chinese)
4. [every-programmer-should-know](https://github.com/mtdvio/every-programmer-should-know)
5. [papers-we-love](https://github.com/papers-we-love/papers-we-love)

### 3. Programming and projects

1. [freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp)
2. [project-based-learning](https://github.com/practical-tutorials/project-based-learning)
3. [build-your-own-x](https://github.com/codecrafters-io/build-your-own-x)
4. [The Algorithms - Python](https://github.com/TheAlgorithms/Python)

### 4. Interviews and system design

1. [coding-interview-university](https://github.com/jwasham/coding-interview-university)
2. [system-design-primer](https://github.com/donnemartin/system-design-primer)
3. [javascript-algorithms](https://github.com/trekhleb/javascript-algorithms)
4. [labuladong's algorithm notes](https://github.com/labuladong/fucking-algorithm) (Chinese)

### 5. Web, AI and data

1. [Web Dev For Beginners](https://github.com/microsoft/Web-Dev-For-Beginners)
2. [ML For Beginners](https://github.com/microsoft/ML-For-Beginners)
3. [Generative AI For Beginners](https://github.com/microsoft/generative-ai-for-beginners)
4. [AI Agents For Beginners](https://github.com/microsoft/ai-agents-for-beginners)
5. [Stanford CS336: Language Modeling from Scratch](https://cs336.stanford.edu/) (advanced)

## Categories

- [Git and GitHub](categories/01-git-github.md)
- [Computer science fundamentals](categories/02-computer-science.md)
- [Programming languages and projects](categories/03-programming-projects.md)
- [Algorithms, data structures and interviews](categories/04-algorithms-interviews.md)
- [Web, backend and engineering](categories/05-web-backend-engineering.md)
- [AI, machine learning and data science](categories/06-ai-ml-data.md) (the builder and leader tracks live in the separate repo [ai-ml-data-roadmap](https://github.com/luckliu2007/ai-ml-data-roadmap))
- [Chinese-language resources](categories/07-chinese-resources.md)
- [Tools, reference libraries and long-term bookmarks](categories/08-reference-libraries.md)
- [Cybersecurity](categories/09-security.md)
- [Data engineering, cloud and DevOps](categories/10-data-cloud-devops.md)
- [Mobile development](categories/11-mobile.md)
- [Game development and graphics](categories/12-game-graphics.md)

## Contributing

Suggestions, broken-link reports and corrections are welcome, in English too. The issue forms are in Chinese, but answers in English are fine: [suggest a resource](https://github.com/luckliu2007/github-learning-resources/issues/new?template=resource-suggestion.yml), [report a broken link](https://github.com/luckliu2007/github-learning-resources/issues/new?template=broken-link.yml), [report a factual error](https://github.com/luckliu2007/github-learning-resources/issues/new?template=content-error.yml). Inclusion rules are in [CONTRIBUTING.md](CONTRIBUTING.md); AI coding agents should read [AGENTS.md](AGENTS.md) first. Next steps for the repo are in [ROADMAP.md](ROADMAP.md).

## License

The curation and notes in this repo are released into the public domain under [CC0-1.0](./LICENSE): copy, modify and redistribute freely, no attribution required. Linked third-party projects keep their own licenses.
