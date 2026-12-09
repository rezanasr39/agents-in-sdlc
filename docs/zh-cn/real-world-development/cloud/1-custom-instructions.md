---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：GitHub Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务必须以特定方式完成，或 Copilot 需要了解一些背景信息，就应确保它能访问这些上下文。[指令文件][instruction-files]可提供相关指导，让 Copilot 不仅理解你要做什么，也理解应该如何完成。

本练习将学习如何：

- 通过存储库自定义指令和按路径限定的指令文件，将项目上下文、编码指南和文档规范传递给 Copilot。
- 在 `.github/copilot-instructions.md` 中添加一条适用于整个存储库的新规范。

> [!NOTE]
> 与 VS Code 和 CLI 系列不同，本系列不会在这里使用“更新前后”的提示进行比较。Copilot 云智能体会异步处理 GitHub 议题，因此难以实时并排展示指令的影响。稍后审查云智能体创建的拉取请求时，你会看到这些指令发挥的作用。

## 指令文件

### 场景

Tailspin Toys 有一套开发实践指南和要求，包括：

- 数据层必须始终有单元测试。
- 用户界面应采用深色模式并具有现代风格。
- 应通过 TSDoc 文档注释为代码添加说明。
- 每个文件开头都应添加一段注释，说明该文件的用途。

通过指令文件，你可以确保 Copilot 了解这些要求，并按团队的实践完成任务。

### 自定义指令

自定义指令可以向 Copilot 提供上下文和偏好，帮助它理解你的编码风格和要求。你可以通过指令引导它生成更贴切的建议和代码片段，指定编码规范、库以及注释风格。指令既可以适用于整个存储库，也可以针对特定文件类型或任务。

指令文件有两种：

- `.github/copilot-instructions.md` 是单个指令文件，会随存储库中的**每个**请求发送给 Copilot。此文件应包含适用于大多数 Copilot Chat 或 CLI 请求的项目级信息，例如技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md` 文件可以针对特定任务或文件类型提供指导，例如 TypeScript、Astro、UI 组件或单元测试。

> [!NOTE]
> 在 IDE 中，指令文件仅用于 Copilot Chat 代码生成，不会用于代码补全或下一个编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体都会使用存储库级指令文件，以及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还[支持其他规范的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

深入介绍如何创建指令文件超出了本练习的范围。示例项目展示了具代表性的做法：

- 将 `copilot-instructions.md` 用于项目级指导，例如项目内容、项目结构和全局编码规范。
- 使用 `*.instructions.md` 为特定文件类型（例如单元测试、Astro 组件或数据层）或任务提供指导。
- 使用自然语言，确保指导清晰，并提供代码应如何编写或不应如何编写的示例。

指令文件没有唯一正确的写法，AI 的使用方式也是如此。通过实践，找到最适合项目的做法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应具备可靠的指令文件集合。浏览本项目中的文件时，你可能会看到针对 [UI 更新][ui-instructions]和 [Astro][astro-instructions]等任务的指令。
>
> Copilot 也可以帮助生成指令文件。不同界面提供的方式不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。对应环境的课程会在相关处说明。
>
> 需要模板或起点？可以查看 [awesome-copilot][awesome-copilot]，其中包含大量指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索项目中的自定义指令文件

先阅读存储库中已有的指令文件：包括一个核心 `copilot-instructions.md` 和多个用于不同任务的 `*.instructions.md` 文件。可在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。留意 **Code standards** 中的 **GitHub Actions Workflows** 子部分。这些内容适用于你与 Copilot 的所有交互。
3. 打开 `.github/instructions` 文件夹并浏览其中内容。这里有针对 Astro、Drizzle 数据层、测试等内容的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意文件顶部的 `applyTo` 字段，它设置了相对于存储库根目录的 glob，用于确定适用文件；例如，符合 `**/*.test.ts` 的 TypeScript 测试文件会匹配。
5. 阅读专门用于创建单元测试的指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md` 并滚动至底部。留意它链接到其他指令文件（例如 `unit-tests.instructions.md`）和项目现有文件。路径相对于指令文件，而非存储库根目录。这样可以将较大的指令拆分成可复用的小文件，并提供示例供 Copilot 参考。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码规范，但目前还没有规定代码文档要求。接下来会添加 TSDoc 注释和文件头注释规范。

## 添加存储库级规范

接下来要编辑一次文件：添加一条项目级规则，要求代码使用 TSDoc 文档注释和文件头注释。云智能体稍后处理本系列中的议题时会读取这条规范。

编辑前先创建分支（云智能体会读取议题目标分支中的指令，但仍建议单独提交这些更改）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前面介绍过，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在添加编码规范，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到靠近第 27 行的 **Code formatting requirements** 部分。它记录了项目编码规范，但尚未包含代码文档要求，这也是前面生成的 helper 没有文档注释的原因。
3. 在现有规范下方添加以下 Markdown 内容，要求 Copilot 添加文件头注释和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如前一课所述，指令文件可以放在存储库级别的 `.github/copilot-instructions.md` 中，为所有请求提供指导；也可以使用 `*.instructions.md` 文件针对特定语言、文件类型或任务提供指导。存储库级文件适合放置添加文档注释之类的项目级规范。

## 提交、推送并合并指令更新

云智能体会读取议题目标分支中的指令。下一练习中，你会将议题分配给从 `main` 分支创建的 Copilot 分支，因此必须先将指令更新合并到 `main`，云智能体才能读取。

1. 暂存并提交更改：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 合并到 `main` 的拉取请求并将其合并。这样，云智能体处理下一练习中的议题时就能读取这些指令。

> [!TIP]
> 如果想直接在 `main` 分支上完成本工作坊，可以跳过创建分支的步骤，直接提交到 `main`。此处采用分支，是为了演示真实项目中的常见工作方式。

## 总结与后续步骤

你探索了 Copilot 如何读取指令文件中的上下文，并在 `.github/copilot-instructions.md` 中添加了新的存储库级规范。接下来可以在云智能体创建的拉取请求中查看这条规范的效果。

下一步，将[第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot：指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
