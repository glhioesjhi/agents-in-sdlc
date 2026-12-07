---
title: "练习 1 - 自定义指令（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：准备工作][previous-lesson] · [下一课：Copilot cloud agent →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 应该了解背景信息，就要确保这些信息可用。[指令文件][instruction-files]可以提供这些指导，让 Copilot 不仅了解要做*什么*，还了解应该*如何*完成。

本练习将介绍如何：

- 了解项目上下文、编码指南和文档标准如何通过存储库自定义指令及路径范围指令文件传递给 Copilot。
- 向 `.github/copilot-instructions.md` 添加新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 开发环境路径不同，本路径不会演示更新指令前后各运行一次提示。Copilot cloud agent 会在 GitHub 上异步处理议题，因此很难实时并排展示指令的影响。后续审查 cloud agent 创建的拉取请求时，可以看到这些指令的作用。

## 指令文件

### 场景

与优秀的开发团队一样，Tailspin Toys 也有一套开发实践准则和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 代码应使用 TSDoc 文档注释。
- 每个文件开头都应有一段注释，说明该文件的作用。

使用指令文件可以确保 Copilot 获得正确的信息，并按照这些实践要求完成任务。

### 自定义指令

自定义指令可向 Copilot 提供上下文和偏好，帮助它理解你的编码风格和需求。你可以指定编码约定、库以及希望包含的注释类型，从而引导 Copilot 提供更相关的建议和代码片段。可以为整个存储库创建指令，也可以针对特定文件类型创建指令，提供任务级上下文。

指令文件分为两类：

- `.github/copilot-instructions.md`：每次针对该存储库的请求都会发送给 Copilot 的单个指令文件。它应包含项目级信息，即与大多数请求相关的上下文，例如技术栈、项目概述、最佳实践和其他全局指南。
- `.github/instructions/*.instructions.md`：可用于特定任务或文件类型。你可以为 TypeScript 或 Astro 等特定语言提供指南，也可以为创建 UI 组件或一组新单元测试等任务提供指导。

> [!NOTE]
> 在 IDE 中工作时，指令文件只用于 Copilot Chat 的代码生成，不用于代码补全或下一次编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot cloud agent 在生成代码时都会使用存储库级指令文件，以及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot [还支持其他标准的指令文件][custom-instructions-support]，包括 `AGENTS.md` 和 `CLAUDE.md`。

### 管理指令文件的最佳实践

关于创建指令文件的完整讨论超出本工作坊范围。不过，示例项目中的文件展示了一种有代表性的做法。总体而言：

- 将 `copilot-instructions.md` 中的指令聚焦于项目级指南，例如项目概述、结构和全局编码标准。
- 使用 `*.instructions.md` 文件为特定文件类型（单元测试、Astro 组件、数据层）或任务提供具体指令。
- 使用自然语言，保持说明清楚，并提供代码应该和不应该采用的写法示例。

指令文件没有唯一的正确写法，正如 AI 也没有唯一的正确用法。通过不断尝试，可以找到最适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应该有一套完善的指令文件。查看本项目中的文件时，会发现它们覆盖了许多任务类型，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成指令文件。不同界面提供此功能的方式不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。当前路径的课程会在相关步骤说明。
>
> 想找模板或起点？可以查看 [awesome-copilot][awesome-copilot]，其中收集了指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 浏览本项目中的自定义指令文件

花些时间查看存储库附带的指令文件，包括一个核心 `copilot-instructions.md` 和一组面向不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub Web UI 中打开。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，注意项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。留意 **Code standards** 下嵌套的 **GitHub Actions Workflows** 指南。这些内容适用于与 Copilot 的所有交互。
3. 打开 `.github/instructions` 文件夹并浏览。其中有针对 Astro 文件、Drizzle 数据层、测试等内容的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它设置了相对于存储库根目录的 glob，用于确定哪些文件适用此指令。此处会匹配 TypeScript 测试文件，例如符合 `**/*.test.ts` 的文件。
5. 留意其中为本项目编写单元测试的专门说明。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到底部。注意它链接到其他指令文件（如 `unit-tests.instructions.md`）以及项目现有文件。这样可以将较大的指令集拆分成更小、可复用的文件，并为 Copilot 指出生成代码时可参考的示例。（这些路径相对于指令文件，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但尚未要求在代码中编写文档。接下来会添加 TSDoc 注释和文件注释头规则。

## 添加新的存储库级标准

这是本练习中唯一需要编辑的内容：添加一项项目级规则，要求在代码中使用 TSDoc 注释并在文件顶部添加注释头。后续将 cloud agent 分配给议题时，它会读取这项规则。

编辑前先创建工作分支。Cloud agent 会读取议题目标分支中的指令，但仍建议单独提交这项更改：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在补充存储库编码标准，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，应该在第 27 行附近。注意该部分记录了编码标准，但还没有规定代码文档要求，这就是生成的 helper 没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown 列表项，要求 Copilot 添加文件注释头和 TSDoc 注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所示，指令文件既可以创建在存储库级别（`.github/copilot-instructions.md`），为整个项目提供指南；也可以创建为 `*.instructions.md` 文件，针对特定语言、文件类型或任务提供指令。刚添加的文档注释规则属于项目级标准，应放在存储库级文件中。

## 提交、推送并合并指令更新

Cloud agent 会读取议题目标分支中的指令。下一练习将把议题分配给 Copilot，它会从 `main` 创建分支。因此，必须先将指令更新合并到 `main`，cloud agent 才能读取这些内容。

1. 暂存并提交更改：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 合并到 `main` 的拉取请求，并合并。这样下一练习中分配的议题就会使用这些指令。

> [!TIP]
> 如果希望在本工作坊中直接修改 `main`，可以跳过分支步骤并直接提交到 `main`。这里保留分支流程，是为了模拟真实项目中的工作方式。

## 总结与后续步骤

你探索了 Copilot 如何从项目指令文件中获取上下文，并向 `.github/copilot-instructions.md` 添加了新的存储库级标准。后续练习中，可以在 cloud agent 生成的拉取请求里看到这项标准的效果。

接下来，将[第一个议题分配给 Copilot cloud agent][next-lesson]。

## 资源

- [用于自定义 GitHub Copilot 的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [为 Copilot 编写更好的自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot：指令文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
