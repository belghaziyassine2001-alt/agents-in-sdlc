---
title: "练习 1 - 自定义说明（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：GitHub Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务必须以特定方式完成，或 Copilot 需要了解一些背景信息，就应确保它能够获取这些上下文。[说明文件][instruction-files]可提供相关指导，帮助 Copilot 理解你想做什么，以及应该如何完成。

本练习将学习如何：

- 通过存储库自定义说明和按路径指定的说明文件，将项目上下文、编码指南和文档标准提供给 Copilot。
- 在 `.github/copilot-instructions.md` 中添加一项适用于整个存储库的新标准。

> [!NOTE]
> 与 VS Code 和 CLI 练习环境不同，这里不会运行“前后对比”提示。Copilot 云智能体会在 GitHub issue 中异步工作，因此较难实时并排展示效果。稍后的练习中，你可以在审查云智能体创建的拉取请求时看到说明文件的影响。

## 说明文件

### 场景

每家优秀的软件公司都会为开发实践制定指南和要求。Tailspin Toys 的要求包括：

- 数据层始终需要单元测试。
- UI 应采用暗色模式并具有现代感。
- 应通过 TSDoc 文档注释为代码添加文档。
- 每个文件开头都应添加一段注释，说明文件的用途。

使用说明文件可以确保 Copilot 了解这些实践，并据此完成任务。

### 自定义说明

自定义说明可以为 Copilot 提供上下文和偏好设置，帮助它更好地理解你的编码风格和要求。借助这项功能，可以引导 Copilot 提供更符合需求的建议和代码片段。你可以指定偏好的编码规范、库，甚至希望代码包含哪类注释。说明既可以适用于整个存储库，也可以针对特定任务或文件类型。

说明文件有两种：

- `.github/copilot-instructions.md`：每次针对该存储库的请求都会发送给 Copilot 的单个说明文件。该文件应包含适用于大多数 Copilot Chat 或 CLI 请求的项目级信息，例如所用技术栈、项目概况、最佳实践和总体指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建的说明文件。例如，可以为 TypeScript 或 Astro 文件制定指南，也可以为创建 UI 组件或一组单元测试制定指南。

> [!NOTE]
> 在 IDE 中，说明文件只用于 Copilot Chat 生成代码，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时，都会使用存储库级说明文件以及带有 `applyTo` 前置内容的 `*.instructions.md` 文件。
>
> 此外，Copilot [还支持其他标准的说明文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理说明文件的最佳实践

关于如何创建说明文件的完整讨论超出了本练习的范围。不过，示例项目展示了一种有代表性的方法。总体而言：

- 将 `copilot-instructions.md` 中的说明聚焦于项目级指导，例如项目概况、结构和全局编码标准。
- 使用 `*.instructions.md` 为文件类型（例如单元测试、Astro 组件和数据层）或特定任务提供专门说明。
- 使用自然语言，让指导清晰易懂，并提供正反示例。

创建说明文件并没有唯一正确的方法，使用 AI 也是如此。通过实践，你会逐渐找到适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有一套完善的说明文件。浏览此项目中的文件时，你会看到它们涵盖多种任务，例如 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮你生成说明文件。不同产品界面的操作方式各不相同，例如 VS Code 中的**配置 Chat → 生成智能体说明**，或 Copilot CLI 中的 `/init`。相关课程会在适用时介绍具体操作。
>
> 若要寻找模板或起点，请浏览 [awesome-copilot][awesome-copilot]，其中收录了说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 浏览项目中的自定义说明文件

请花些时间阅读此存储库附带的说明文件：一个核心 `copilot-instructions.md`，以及一组面向不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub 网页界面中打开它们。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，留意项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。在 **Code standards** 下方还可以看到嵌套的 **GitHub Actions Workflows** 指南。这些内容适用于你与 Copilot 的任何交互。
3. 打开 `.github/instructions` 文件夹并浏览其中的文件。你会看到有关 Astro 文件、Drizzle 数据层、测试等内容的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它指定了一个相对于存储库根目录的 glob，用于确定说明文件适用的文件。此处会匹配任何 TypeScript 测试文件，例如符合 `**/*.test.ts` 的文件。
5. 留意此项目中有关创建单元测试的说明。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到文件底部。留意它指向其他说明文件（例如 `unit-tests.instructions.md`）以及项目现有文件的链接。通过这种方式，可以将较大的说明集拆分成更小且可重复使用的文件，也能为 Copilot 提供可参考的示例。（其中的路径相对于说明文件所在位置，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分介绍了项目的编码标准，但目前尚未要求在代码中添加文档注释。接下来的步骤会添加 TSDoc 文档注释和文件头注释的要求。

## 添加存储库级标准

接下来需要编辑一处内容：添加一项项目级规则，要求在代码中使用 TSDoc 文档注释和文件头注释。稍后分配给云智能体的 issue 会让它应用这项规则。

开始编辑前，先创建并切换到新分支。云智能体会读取 issue 目标分支中的说明，不过仍应将自己的更改整洁地提交：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。接下来为项目补充编码标准，改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，它应该位于第 27 行附近。此处记录了项目的编码标准，但尚未规定代码注释要求，这正是生成的辅助函数没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown 内容，要求 Copilot 添加文件头注释和 TSDoc 文档注释：

   ```markdown
   - 每个导出函数都应包含 TSDoc 注释，说明其用途、参数和返回值。
   - 在导入语句或任何代码之前，为文件添加注释块，说明其用途。
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所示，可以在存储库级别（`.github/copilot-instructions.md`）创建全局说明，也可以使用 `*.instructions.md` 为特定语言、文件类型或任务提供说明。存储库级说明文件适合放置文档注释规则等全局标准。

## 提交、推送并合并说明更新

云智能体会读取 issue 目标分支中的说明。下一课将 issue 分配给 Copilot 时，它会从 `main` 创建分支，因此必须先将说明更改合并到 `main`，云智能体才能使用。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 合并到 `main` 的拉取请求并将其合并。下一课将 issue 分配给 Copilot 时，云智能体就会读取这些说明。

> [!TIP]
> 如果希望在本次研讨会中直接使用 `main`，可以跳过分支步骤并直接提交到 `main`。此处创建分支是为了模拟实际项目中的工作方式。

## 总结和后续步骤

你已了解 Copilot 如何读取项目中的说明文件，并在 `.github/copilot-instructions.md` 中添加了一项存储库级标准。接下来几个练习中，云智能体创建的拉取请求将展示这项标准的应用效果。

接下来，将[第一个 issue 分配给 Copilot 云智能体][next-lesson]。

## 资源

- [为 GitHub Copilot 自定义说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 说明文件及其他资源集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
