---
title: "第 1 课 - 安装 GitHub Copilot app"
description: "安装 GitHub Copilot app，从模板连接创建的存储库，熟悉工作区并尝试快速聊天。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** 是一款用于智能体驱动开发的桌面应用。它基于 GitHub Copilot CLI 构建，并与 GitHub 原生集成，因此存储库、分支和 CI 管道都可以开箱即用。它面向需要并行指挥多个智能体、自动完成重复任务的工作流：每个智能体都有独立的隔离工作区，而不是让你亲自完成所有工作。Node.js 已安装，项目副本也已准备就绪，现在可以安装 app 并连接该存储库。

本课将学习如何：

- 安装 GitHub Copilot app 并登录。
- 从 GitHub 存储库将项目添加到 app。
- 熟悉工作区，包括模板自动创建的待办事项。
- 尝试快速聊天，了解 app 本身。

## 场景

团队正准备使用 AI 智能体处理不断增加的待办事项。Copilot app 提供一个统一位置来指挥这些工作：领取 issue、运行智能体、审查更改并合并拉取请求。本课会指导你完成安装和连接，并练习如何开始讨论项目。

> [!NOTE]
> 需要符合条件的 Copilot 计划：Copilot Free、Copilot Student 或任何付费计划（Pro、Pro+、Business 或 Enterprise）。如果使用 Copilot Business 或 Copilot Enterprise，管理员必须启用 **GitHub Copilot app** 策略。

## 安装并配置 GitHub Copilot app

开始使用 GitHub Copilot app，第一步当然是安装。Windows、macOS 和 Linux 都提供相应版本。现在安装 app、完成身份验证，并将 Tailspin Toys 存储库添加到 app。

1. 在浏览器中打开 [GitHub Copilot app 下载页面][download-app]。
2. 下载适用于当前平台的 app，并按照下载页面上的说明安装。
3. 安装完成后打开 app。
4. 选择 **Sign in to GitHub**，并按照提示使用 GitHub.com 或 GHE.com 帐户登录。如果使用具有数据驻留功能的 GitHub Enterprise Cloud，请选择 **GitHub Enterprise Cloud**，并在提示时输入 `*.ghe.com` 主机名。

   如果使用 GitHub Enterprise Server，请先使用云帐户完成新手引导。然后打开 **Settings**，依次选择 **Accounts**、**Add account** 和 **GitHub Enterprise Server**。按照[企业服务器登录指南][ghes-sign-in]中的说明，在浏览器中授权 app。

5. 如果新手引导中提供了存储库选择界面，请选择从模板创建的 Tailspin Toys 存储库。也可以跳过存储库选择，在新手引导完成后再添加项目。
6. 按提示选择主题，然后完成新手引导。
7. 查看侧边栏 **Sessions** 下方的存储库。如果已经列出，就不需要再次添加。
8. 如果尚未连接存储库，请选择 **Sessions** 旁边的 **+** 创建新会话，然后选择 **Add GitHub repository**。输入先决条件课程中记录的所有者和存储库名称。
9. 确认存储库显示在侧边栏中。此处采用的布局会将 `tailspin-toys` 等存储库文件夹归在 **Sessions** 下方，每个存储库下面再列出各个会话。

## 熟悉工作区

连接项目后，花些时间熟悉界面。侧边栏将功能划分为几个区域：

- **New**：在此处开始与 Copilot 的新聊天会话。
- **Pull requests**：通过 app 的 GitHub 原生集成显示拉取请求。在这里可以浏览和筛选 PR、查看 CI 状态并审查 PR，无需离开 app。
- **Issues**：通过同样的方式显示 issue。在这里可以浏览和筛选 issue，并从 issue 开始会话。
- **Automations**：保存按计划或按需运行的智能体任务。非常适合管理待办列表、定期项目维护，或委派其他繁琐工作。总结课程会将其作为后续学习内容，而不是本研讨会的另一项练习。
- **Customize**：通过 MCP 服务器、插件、技能和其他组件为 Copilot app 添加功能。后续会使用此功能配置 Playwright MCP。
- **Chats**：用于提问和头脑风暴的轻量级对话，无需单独创建分支或工作区。开始第一个聊天后，此区域才会显示。如果未显示，请选择 **Sessions** 旁边的 **+**，开始第一个聊天。
- **Sessions**：按存储库分组显示文件夹和智能体会话。选择存储库名称（例如 `tailspin-toys`）可打开存储库视图；选择存储库下方的会话即可返回相应对话。每个会话都在独立的隔离工作区中运行，因此可以同时运行多个会话而不会发生更改冲突。添加星级评分时会开始第一个会话。

在接下来的研讨会中，你会逐步了解整个工作区。

> [!TIP]
> 不确定如何操作时，可以询问 Copilot！如果不清楚某项功能是否可用，或不知道如何执行操作，可以直接向 Copilot 提问，它会提供指导。

### 查找预先创建的待办事项

几乎所有项目都有待办事项，Tailspin Toys 也不例外。现在查看从模板创建项目时自动生成的待办列表。

1. 在侧边栏的 **Sessions** 下方，选择 Tailspin Toys 存储库文件夹，而不是其下方的单个会话。然后在存储库顶部导航中选择 **Issues**。
2. 根据标题查找以下 issue，不要假定其编号：

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. 选择一个 issue 并阅读详情。每个 issue 也都可以作为启动智能体会话的入口。完成第一个简单更改后，将从筛选 issue 开始工作。

> [!NOTE]
> **Issues** 和 **Pull requests** 中的列表会自动筛选，只显示已添加到 Copilot app 的存储库中的项目。若要查看其他存储库中的工作项，请将这些存储库也添加到 app。

## 尝试快速聊天

熟悉 app 的一种好方法是让它介绍**自己的功能**，而**快速聊天**正适合此用途。快速聊天可用于提问或头脑风暴，无需创建分支或工作树，因此非常适合快速、一次性的问题，无需创建会话。

1. 在侧边栏中选择 **Chats** 旁边的 **+**，打开新聊天。如果尚未显示 **Chats**，请先选择 **Sessions** 旁边的 **+**，开始第一个聊天；之后 **Chats** 就会显示。
2. 询问 app 自身的会话如何工作：

   ```plaintext
   GitHub Copilot app 如何使用工作树？
   ```

3. 阅读对话视图中的回复。你会看到每个会话都在自己的隔离 Git 工作树中运行，这正是多个智能体可以并行工作且不会相互冲突的原因。你可以随时继续对话或开始新聊天。

## 总结和后续步骤

恭喜你！你已安装 GitHub Copilot app、连接项目并熟悉工作区。你还了解了如何：

- 安装 app 并登录 GitHub。
- 从 GitHub 存储库添加项目。
- 熟悉工作区，并在 **Issues** 中查找预先创建的待办事项。
- 使用快速聊天提出快速、一次性的问题。

接下来[开始第一个智能体会话][next-lesson]，在游戏卡片上显示星级评分。

## 资源

- [关于 GitHub Copilot app][about-copilot-app]
- [GitHub Copilot app 入门][getting-started]
- [在 GitHub Copilot app 中使用智能体会话][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
