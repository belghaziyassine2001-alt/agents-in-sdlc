---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前面的几次练习中，你让 Copilot 云智能体处理了三项任务，目标是改善用户体验并添加功能。云智能体可以异步自主工作，但监控这些任务仍然很重要。

可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个控制中心，可以查看所有拥有未关闭拉取请求的智能体任务，了解它们执行的操作，甚至可以引导正在进行的会话。

本课将学习如何：

- 浏览智能体页面，监控云智能体任务。
- 引导正在进行的会话，请求添加其他功能。

## 场景

将任务分配给智能体以实现高对比度模式后，团队意识到也可以顺便添加浅色模式。既然正在更新网站样式并添加切换功能，将其一并实现就很合理。现在需要引导智能体，让它同时添加浅色模式和高对比度模式。

## 审查 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务的状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。列表中应包含分配给 Copilot 的任务，例如：
    - 为代码库更新文档。
    - 为游戏修改功能生成 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的工作。这些操作可能包括：
    - 从存储库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 显示的具体步骤会因 Copilot 当前的工作状态和采用的方法而异。

4. 同时留意右侧的拉取请求面板。可以通过它查看 PR 和更改的文件，以便进一步监控。

## 引导云智能体

现在已经了解当前正在执行的任务，接下来请 Copilot 在实现高对比度模式时也添加浅色模式切换开关。

1. 选择与添加高对比度模式有关的会话。确切的标题会因 Copilot 使用的名称和当前工作状态而异。

    ![控制中心中的无障碍访问会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示设置已完成并开始执行任务。出现类似以下内容的消息时，就说明已开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

    ```plaintext
    添加高对比度模式的同时，也添加浅色模式。浅色模式也应该有一个开关，供用户选择所需的显示模式。
    ```

    ![智能体页面中的云智能体任务截图，其中高亮显示“Steer active session while Copilot is working”对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认提示并将其纳入工作流程。

## 等待 Copilot 完成

与之前一样，Copilot 会继续处理更新后的任务！它会先完成发送消息时正在执行的步骤，然后再将新请求加入工作流程。

此过程可能需要几分钟，可以借此机会回顾迄今为止学到的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，也就是监控和引导 GitHub Copilot 云智能体任务的中心。在这里可以跟踪所有正在进行和已完成的任务、审查当前工作，甚至重定向正在进行的任务以调整范围或提供额外指导。

本课介绍了以下概念：

- 使用控制中心和智能体页面监控云智能体任务。
- 重定向正在进行的会话，以请求添加其他功能。

Copilot 正在完成无障碍功能的工作，接下来可以[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的成果 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
