---
title: "第 2 课 - 添加星级评分：快速改进"
description: "在 GitHub Copilot app 中开始第一个智能体会话，为游戏卡片添加小幅更改，并将其作为你的第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

熟悉工作区并尝试快速聊天后，现在可以开始**智能体会话**，首次修改项目了。我们会从小处着手：游戏数据中已经包含星级评分，但主页的游戏卡片还没有显示它。接下来让智能体显示评分、审查更改，并将其作为你的第一个拉取请求合并。

本课将学习如何：

- 开始智能体会话并了解会话结构。
- 让智能体对项目进行小幅且范围明确的修改。
- 在工作区差异视图中审查更改。
- 在本地运行应用，并在浏览器中确认更改。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都可以设置星级评分，详情页已经显示此评分。不过，主页的游戏卡片只显示标题、类别、出版商和说明。作为热身练习，让智能体在每张卡片上显示现有评分。这项更改范围小且独立，非常适合作为你的第一个会话任务。

## 会话的组成

**会话**是与智能体进行的对话，并在独立的隔离工作区中运行。每个会话都拥有专用的 **Git 工作树和分支**，因此可以同时运行多个会话（例如一个添加功能，另一个修复 bug），而不会发生更改冲突。会话按存储库分组显示在侧边栏中。选择任意会话即可切换到该会话。

会话中包含三项内容：与智能体的**对话**、智能体探索和编辑文件时执行的**工具操作**，以及显示更改文件和差异的列表。

## 开始会话并请求更改

开始新的会话，探索项目并实现功能。设置 [app][prior-lesson] 时，你已从 GitHub 存储库添加了项目。接下来为该存储库创建新会话并请求更改。

1. 返回或打开 GitHub Copilot app。
2. 选择侧边栏顶部的 **+**，开始会话。
3. 选择存储库 `tailspin-toys`。
4. 在提示框下方选择**新工作树**和 **Interactive** 模式，然后发送以下提示：

    ```plaintext
    在列表页的游戏卡片上显示每款游戏的 starRating（满分为 5 分）。如果评分为 null，则显示“No rating yet”。保持卡片布局不变，添加测试并运行相关检查。
    ```

5. 按 <kbd>Enter</kbd> 将提示发送给 Copilot。

Copilot app 会先创建新的工作树，也就是项目的隔离副本。然后，它会探索项目并找到需要更新的文件，以添加新功能，随后生成所需代码。现在你已使用 Copilot app 添加了新功能。

## 审查差异

所有 AI 生成的更改在合并前都需要审查，即使更改很小也是如此。现在直接在 Copilot app 中查看更改。

1. 在 app 右上角选择 **Toggle review panel**。在打开的面板中选择 **Changes**，查看更改文件及其差异。

    ![GitHub Copilot app 顶部工具栏截图，箭头指向 Create PR 右侧的 Toggle review panel 按钮](../../../_images/app-2-review-panel.png)

2. 你应该会看到 `GameCard.astro` 中添加了代码，该文件用于显示游戏详情。更改应该与以下内容相似：如果有评分就显示评分；当 `starRating` 为 `null` 时，显示 `No rating yet`：

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 的输出具有非确定性，因此你的代码可能与上面的示例不同，但整体应该比较相似。

## 检查更改

打开浏览器前，先审查智能体自动检查的结果。确认测试覆盖数字类型的 `starRating` 和 `null` 回退情况。缺少先决条件或跳过的检查都不算通过；批准任何安装请求前，请先审查请求内容。

不能只阅读代码就假定它能正常运行。让 Copilot 打开网站，然后在浏览器 Canvas 中检查更新后的 UI。

> [!TIP]
> Canvas 是 Copilot app 中的交互式小组件。稍后会探索自定义 Canvas，甚至创建自己的 Canvas；现在先使用内置的浏览器 Canvas。

1. 发送以下提示，让 Copilot 启动应用并在浏览器 Canvas 中打开页面：

    ```plaintext
    启动应用并在浏览器 Canvas 中打开。
    ```

2. 稍等片刻，应用会启动，Copilot app 内也会打开浏览器窗口。
3. 确认有评分的游戏卡片显示了满分为 5 分的评分。
4. 完成后，使用以下提示要求 Copilot 停止此会话启动的开发服务器：

    ```plaintext
    停止开发服务器并关闭浏览器 Canvas。
    ```

## 创建并合并第一个拉取请求

功能已完成，现在可以创建拉取请求（PR），将新代码合并到现有代码库。

1. 选择右上角的 **Create PR**。
2. 如果系统提示，请选择 **Sign in with your browser** 并按照提示完成身份验证。
3. 如果 Copilot 说明存储库策略要求先关联 issue 才能创建 PR，请确认让它遵循此流程。
4. Copilot 会开始创建 PR。
5. 选择聊天上方的 **PR** 气泡，在审查面板中打开拉取请求。可以按需审查 PR。
6. 准备就绪后，选择 **Ready to merge**。
7. 在新对话框中选择 **Merge pull request**，合并拉取请求。

## 总结和后续步骤

恭喜你！你已使用 GitHub Copilot app 发布了第一个更改。具体来说，你：

- 开始智能体会话并了解了会话结构。
- 指示智能体对游戏卡片进行小幅且范围明确的修改。
- 在工作区差异视图中审查了更改。
- 在本地运行应用，并在浏览器中确认了星级评分。
- 创建并合并了第一个 PR，并审查了检查结果。

接下来[从筛选 issue 开始，使用 Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [在 GitHub Copilot app 中使用智能体会话][agent-sessions]
- [关于 GitHub Copilot app][about-copilot-app]
- [使用 GitHub Copilot app 管理 issue 和拉取请求][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#安装并配置-github-copilot-app
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
