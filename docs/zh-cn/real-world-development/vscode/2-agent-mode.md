---
title: "练习 2 - 使用 Copilot 智能体模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并执行测试等操作。开发人员的工作流程一般包括查找所有相关文件、进行更改、运行测试、调试、找出遗漏的文件并继续修改……往往还会遇到更多步骤。

Copilot 智能体模式可以帮助处理这些工作。

Copilot 智能体模式可以在 IDE 中更自主地工作。它的行为类似开发人员：先探索现有项目结构，进行必要更新，运行测试等任务，并自动修复发现的问题。接下来了解如何使用智能体模式为网站添加新功能。

> [!NOTE]
> 智能体模式和云智能体的名称相似，但适用于不同的体验。智能体模式在 IDE 中执行任务，支持快速反馈和交互。云智能体则像团队成员一样异步工作，通过 issue 和拉取请求与你协作。

本练习将学习如何：

- 使用 Copilot 智能体模式探索项目、查找相关文件并协调更改。
- 使用 GitHub Copilot 智能体模式跨 UI 和数据层实现新功能。
- 在将代码合并到代码库之前，审查 Copilot 智能体模式生成的更改和测试。

## 场景

游戏列表不断增加，因此需要让用户按类别和出版商筛选。上一课已经添加了出版商辅助函数；现在将使用 Copilot 智能体模式完成数据层、UI 和测试的其余工作。

## 运行 Tailspin Toys 网站

进行任何更改前，先查看 Tailspin Toys 网站，了解其当前功能。

该网站是一个以开发者为主题的桌游众筹平台。用户可以浏览游戏列表和详情。网站是一个单体 Astro 应用，会在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在前置内容中直接查询本地 SQLite 数据库，没有单独的后端 API 或客户端 UI 框架。可重复使用的数据访问辅助函数放在 `src/lib/` 中；交互功能通过标准 DOM API 和范围有限的 Astro `<script>` 实现。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动单体 Astro 开发服务器。可以按照以下步骤在 GitHub Codespace 中运行：

1. 返回 Codespace。上一课结束后，你应该已切回 `main`。
2. 在 Codespace 中按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新的终端窗口。
3. 创建并切换到用于筛选功能的新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器准备就绪后，会显示类似以下内容的横幅：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出对话框，询问是否打开 `http://localhost:4321` 的浏览器窗口，请选择 **x** 将其关闭。

5. 在终端中按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 Codespace 中选择终端里的 localhost URL 时，系统会自动将其重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是连接到 Codespace 的专用隧道，网站服务器现在就在 Codespace 中运行。

### 浏览网站

网站启动后，可以浏览其当前功能。主要功能包括：

- **主页**：显示桌游列表、标题、图片和说明。
- **游戏详情页**：选择游戏后会打开详情页，其中包含游戏标题、说明、出版商和类别等信息。

## 使用 Copilot 查看待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，以启动全新的对话。不同练习所用模式和模型可能不同，相关步骤会在适用时说明。

网站的初始实现已经可以正常使用，但我们希望添加新功能。先查看待办事项。使用模板设置项目时，系统会自动创建一组 issue；请让 GitHub Copilot 显示这些 issue。

1. 在 Chat 视图的智能体下拉菜单中选择 **Agent**。**Agent** 智能体会自主规划并跨文件实现更改、运行终端命令和调用工具。

   ![Chat 视图中智能体选择器的截图。](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会作者并未偏好某一种模型。制作本研讨会时使用了 Claude Sonnet 4.5，因此将其列入说明。这样做是希望代码建议相对一致，从而提供良好的体验。不过，由于 LLM 的输出具有非确定性，你看到的建议可能与示例不同，这是正常且预期的情况。

> [!NOTE]
> 由于 LLM 的输出具有非确定性，Copilot 可能使用不同的 MCP 命令，但仍应能完成任务。

3. 向 Copilot 发送以下提示，询问待办事项列表：

   ```plaintext
   请显示我 GitHub 存储库中的待办事项列表，并根据对用户最有用的程度帮助我确定优先级。
   ```

4. 选择 **Continue** 以运行列出所有 issue 的命令。
5. 查看生成的 issue 列表。

留意 Copilot 还根据它认为对用户最有用的内容为 issue 排定了优先级。

## 审查说明文件

让智能体生成代码之前，先查看将用于向 Copilot 提供上下文的说明文件。接下来会使用[用户界面（UI）说明文件](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)，其中包含向网站添加功能时的指导。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 留意添加功能时的总体指导，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍访问原则。
   - 指向各类文件专用说明的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 说明文件可以引用其他说明文件和项目中的文件。路径相对于说明文件所在位置。这样可以重复使用内容，将较大的说明集拆分成更容易管理的小文件，并为 Copilot 提供示例和模板。

## 实现筛选功能

完成筛选功能至少需要更新三个部分：

- 在数据层 (`src/lib/`) 添加或完善筛选逻辑。
- 为筛选行为添加或更新测试。
- 更新游戏列表页面，加入筛选 UI。

此外，在将更改合并到代码库之前，测试必须运行并通过。Copilot 智能体模式可以完成这些任务，接下来开始实现功能。

1. 可以继续当前 Copilot 对话，也可以选择 **New Chat** 启动新对话。
2. 选择 **Add Context**、**Instructions** 和 **ui**，添加 UI 说明文件。

   ![选择 UI 说明文件的示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的智能体下拉菜单中仍选中 **Agent**。

   ![Chat 视图中智能体选择器的截图。](../../../_images/shared-chat-mode-selector.png)

4. 确认仍选择 **Claude Sonnet 4.5** 模型。
5. 使用以下提示，让 Copilot 根据待办列表中的相关 issue 实现功能：

   ```plaintext
   请根据待办列表中相关 GitHub issue 的要求，为网站添加按出版商和类别筛选的功能。上一课已经添加出版商辅助函数；完成其余的数据层、UI 和测试工作时，请保留并视需要完善现有成果。完成前确保所有测试均已通过。服务器已经在运行，无需再次启动。
   ```

6. 观察 Copilot 如何先探索项目并查找与功能有关的文件。你会看到它找到数据层辅助函数、UI 和测试，然后开始修改文件并运行测试。

   ![Copilot 正在探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多个任务，例如探索项目、修改文件和运行测试。根据任务和代码库的复杂程度，整个过程可能需要几分钟。在此期间，代码编辑器中可能会显示 **Keep** 和 **Undo** 按钮。Copilot 完成后，所有更改都会显示相应的 **Keep** 或 **Undo** 按钮，因此无需在工作进行期间操作。

7. Copilot 提示时，选择 **Continue** 运行测试。

   ![Copilot Chat 窗格中提示用户确认是否运行测试的对话框截图](../../../_images/ex3-agent-mode-run-tests.png)

8. Copilot 可能会暂停一段时间，整个过程中也可能有测试失败。这没有关系！Copilot 会在生成代码和运行测试之间反复迭代，直到完成任务且未检测到错误。

   ![Copilot 智能体模式完整 Chat 会话的截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，查找潜在问题。

> [!CAUTION]
> 始终需要审查 Copilot 或任何 AI 工具生成的代码。

10. 返回运行网站的浏览器，体验新功能。
11. 确认功能正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜你！本练习介绍了如何使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加新功能。你了解到：

- GitHub Copilot 智能体模式可以跨 UI 和数据层实现新功能。
- Copilot 智能体模式可以探索项目、查找相关文件并协调更改。
- 将代码合并到代码库之前，应审查 Copilot 智能体模式生成的更改和测试。

接下来使用 [Playwright MCP 服务器测试功能][next-lesson]，并为其创建拉取请求。

### 额外探索练习 – 实现分页

随着游戏列表不断增加，网站需要支持分页。使用本练习学到的技能，提示 Copilot 为网站添加分页。编写提示时可以考虑：

- 遵循现有最佳实践，包括使用已有的说明文件。
- 考虑分页方式：允许用户选择每页大小，还是使用固定值。
- 为了按预期实现功能，在提示中向 Copilot 提供必要的指导。
- 可能需要与 GitHub Copilot 多次交互，要求修改并补充上下文。这是使用 Copilot 时的正常工作流程。

## 资源

- [Copilot 的 ask、edit 和 agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
