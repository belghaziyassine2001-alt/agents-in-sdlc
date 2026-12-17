---
title: "练习 1 - 自定义说明（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务必须以特定方式完成，或 Copilot 需要了解一些背景信息，就应确保它能够获取这些上下文。可以通过多种方式向 Copilot 提供具体上下文，其中一种关键方式是使用[说明文件][instruction-files]来指导代码生成。

本练习将学习如何：

- 通过存储库自定义说明和按路径指定的说明文件，将项目上下文、编码指南和文档标准提供给 Copilot。
- 在现有说明的指导下，生成用于筛选功能的第一个数据切片（出版商辅助函数）。
- 在 `.github/copilot-instructions.md` 中添加一项适用于整个存储库的新标准。
- 再次运行相同提示，观察生成的代码如何应用新标准。
- 将说明更新和筛选功能的数据切片提交到 `main`，供下一课使用。

> [!CAUTION]
> 生成的代码可能不会完全遵循设定的标准。Copilot 的输出具有非确定性。本练习的重点是观察更新说明后行为的整体变化，而不是要求输出与示例逐字一致。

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

- `.github/copilot-instructions.md`：每次针对该存储库的请求都会发送给 Copilot 的单个说明文件。该文件应包含适用于大多数 Copilot 请求的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指南的文件。

> [!NOTE]
> 其他说明格式及其支持情况会因环境而异。使用特定格式前，请参阅[自定义说明支持参考][custom-instructions-support]。

[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 浏览项目中的自定义说明文件

开始前，先浏览起始项目附带的说明文件，了解其现状，然后再进行更改并观察效果。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（不是终端）中打开 `.github/copilot-instructions.md`。
3. 浏览文件，留意项目简介和编码指南。这些说明适用于你在此存储库中与 Copilot 的每次交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。你会看到有关 Astro 文件、Drizzle 数据层、测试等内容的说明。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它指定了此说明适用文件的 glob。
6. 打开 `.github/instructions/drizzle.instructions.md`，留意它指向其他说明文件和项目现有文件的链接。通过这种方式，可以将较大的说明集拆分成更小且可重复使用的文件，也能为 Copilot 提供示例。

## 为更改创建分支

按照最佳实践为更改创建分支。

1. 返回上一个练习中打开的 Codespace。
2. 在 Codespaces 编辑器中按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新说明前先使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，以启动全新的对话。不同练习所用模式和模型可能不同，相关步骤会在适用时说明。

要查看自定义说明的影响，先在当前说明文件的指导下发送提示。之后更新说明文件，再发送相同提示并比较结果。

1. 关闭之前练习留下的编辑器选项卡，确保 Copilot 只获取所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应该放在哪里。
3. 在 Chat 视图的智能体下拉菜单中选择 **Agent**，以便 Copilot 应用文件更改。

   ![Chat 视图中智能体选择器的截图。](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   创建或更新 src/lib/publishers.ts，添加一个数据访问辅助函数，返回所有出版商的列表，并包含每个出版商的名称和 ID。应用文件更改。
   ```

5. Copilot 会探索项目并应用代码更新，通常会同时修改辅助函数文件和测试。
6. 留意生成的辅助函数是有类型的函数：第一个参数为 `db` 客户端，返回带类型的出版商数组。这些特点来自 `.github/instructions/drizzle.instructions.md` 中适用于 `src/lib/*.ts` 的数据层规范。
7. 留意生成的代码**缺少** TSDoc 文档注释和文件头注释。

> [!CAUTION]
> Copilot 的输出具有非确定性，因此即使没有说明，它也可能添加文档注释。如果出现这种情况也没有问题，本练习的重点仍是观察更新说明后行为是否更加一致。

## 添加存储库级标准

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

## 再次运行提示并观察变化

1. 返回 Copilot Chat 并选择 **New Chat**，清除当前对话内容。
2. 再次打开 `src/lib/publishers.ts`，让 Copilot 聚焦于正确的文件。
3. 发送与之前相同的提示：

   ```plaintext
   创建或更新 src/lib/publishers.ts，添加一个数据访问辅助函数，返回所有出版商的列表，并包含每个出版商的名称和 ID。应用文件更改。
   ```

4. 留意生成的文件现在会以类似以下内容的注释块开头：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 留意生成的函数现在会包含类似以下内容的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你刚刚引导 Copilot 遵循新的项目标准，并将其应用到真实代码中；下一课将在此基础上继续实现功能。

## 提交说明并推送分支

说明文件与存储库中的其他资源一样，需要通过源代码管理。接下来提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新的终端窗口。
2. 在终端中运行以下命令，确认说明更新和辅助函数更改均已保存：

   ```bash
   git status
   ```

3. 在终端中暂存并提交说明更新及 Copilot 为辅助函数基础所做的所有更改：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示还有其他相关更改（例如测试），也一并添加。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支已推送，现在需要创建拉取请求并将其关联到待办列表中的文档标准 issue。可以手动操作，不过也可以让已经连接到项目的 GitHub 工具帮助 Copilot 完成：提示它查找 issue，创建用于关闭该 issue 的 PR，然后合并 PR。

> [!NOTE]
> 这是第一个让 Copilot 代表你在 GitHub 上执行操作的练习。项目模板已经连接 GitHub 工具，无需额外设置。Copilot 首次使用其中一个工具时，VS Code 可能会提示你登录 GitHub。按照提示完成授权。后续练习会介绍此连接的工作方式（模型上下文协议）。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确保在智能体选择器中选中 **Agent**。
3. 提示 Copilot 查找与更新说明文件有关的 issue，并从当前分支创建 PR，同时说明 PR 会关闭该 issue，也包含新的出版商辅助函数基础：

   ```
   查找与更新说明文件有关的 issue。从当前分支创建一个新的 PR，说明该 PR 会关闭此 issue，并提及我们还添加了出版商辅助函数基础，以便后续实现筛选功能。
   ```

4. Copilot 会开始查找 issue 并创建 PR。
5. 如果系统提示你**允许** Copilot 代表你执行 GitHub 操作，请检查命令并酌情选择**允许**。
6. PR 创建完成后，提示 Copilot 合并 PR 并将本地分支切回 `main`：

   ```
   将 PR 合并到 main。然后在本地切回 main，并拉取最新代码以保持同步。
   ```

7. 如果系统提示你**允许** Copilot 代表你执行 GitHub 操作和 shell 命令，请检查命令并酌情选择**允许**。

现在，你已借助 GitHub Copilot 创建并合并拉取请求。

## 总结和后续步骤

你已了解 Copilot 如何读取项目中的说明文件，并使用 VS Code 中的 Copilot Chat：

- 发送代码生成提示，观察 Copilot 如何遵循**现有**说明。
- 在 `.github/copilot-instructions.md` 中添加一项适用于整个存储库的新标准。
- 再次发送相同提示，观察生成的代码如何应用新标准。
- 将说明更新和辅助函数基础提交到 `main`，供下一课使用。

接下来，让 Copilot 在[智能体模式][next-lesson]下跨代码库实现新功能，看看这些说明如何发挥作用。

## 资源

- [为 GitHub Copilot 自定义说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 的个人自定义说明][personal-instructions]
- [Awesome Copilot — 说明文件及其他资源集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://awesome-copilot.github.com/
