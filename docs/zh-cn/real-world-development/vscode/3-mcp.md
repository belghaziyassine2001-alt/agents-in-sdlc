---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：智能体模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

你刚刚使用智能体模式构建了筛选功能。创建拉取请求之前，应该确认该功能确实能在浏览器中正常使用。无需亲自逐个操作应用，可以连接 **Playwright MCP 服务器**，让 Copilot 驱动真实浏览器测试功能；之后发布分支并创建 PR。

本练习将学习如何：

- 了解模型上下文协议（MCP），以及 MCP 服务器如何为 Copilot 扩展工具。
- 将 Playwright MCP 服务器添加到工作区。
- 让 Copilot 使用该服务器在浏览器中手动测试筛选功能。
- 发布分支并为筛选功能创建拉取请求。

## 什么是模型上下文协议（MCP）？

当智能体模式可以访问编辑器以外的工具时，功能会强大得多。MCP 是 Copilot 用来连接外部工具的标准方式，智能体可以通过它与外部工具和服务通信。

![智能体模式内部工作原理示意图，以及它与上下文、LLM 和工具的交互，包括由 MCP 服务器和 VS Code 扩展提供的工具](../../../_images/ex1-mcp-diagram.png)

[模型上下文协议（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)使 AI 智能体能够与外部工具和服务通信。使用 MCP 后，AI 智能体可以实时访问外部工具和服务，从而获取最新信息（使用资源）并代表你执行操作（使用工具）。

这些工具和资源通过 MCP 服务器访问。MCP 服务器充当 AI 智能体与外部工具和服务之间的桥梁，负责管理双方之间的通信，例如现有 API 或 npm 包等本地工具。每个 MCP 服务器都提供一组 AI 智能体可以访问的工具和资源。

以下是几个常见的 MCP 服务器：

- **[GitHub MCP 服务器](https://github.com/github/github-mcp-server)**：提供一组用于管理 GitHub 存储库的 API。AI 智能体可以使用这些 API 创建存储库、更新现有存储库，以及管理 issue 和拉取请求。
- **[Playwright MCP 服务器](https://github.com/microsoft/playwright-mcp)**：使用 Playwright 提供浏览器自动化功能。AI 智能体可以使用它浏览网页、填写表单和选择按钮。

还有许多其他 MCP 服务器提供不同的工具和资源。GitHub 提供 [MCP 注册表](https://github.com/mcp)，方便用户查找并为生态系统做出贡献。

> [!CAUTION]
> 使用 MCP 服务器时，应像对待项目中的其他依赖项一样谨慎。使用前请仔细审查其源代码、验证发布者，并考虑安全影响。只使用信任的 MCP 服务器，并谨慎授予其访问敏感资源或执行操作的权限。

## 审查 MCP 配置

`.vscode/mcp.json` 文件用于配置 VS Code 工作区可使用的 MCP 服务器。

1. 在 Codespace 中打开 `.vscode/mcp.json`。
2. 你应该会看到已经配置好的 `github` 服务器：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

`github` 条目来自项目模板，因此 Copilot 才能在上一课中读取你的待办 issue。它使用[远程 GitHub MCP 服务器][remote-github-mcp-server]，无需在本地安装任何内容。VS Code 会通过 HTTP 连接到服务器，并在 Copilot 首次使用其工具时使用 GitHub 完成身份验证。

## 添加 Playwright MCP 服务器

接下来添加第二个服务器。[Playwright MCP 服务器][playwright-mcp-server]为 Copilot 提供可控的浏览器，正好可以用于测试功能。

1. 在 `.vscode/mcp.json` 中添加 `playwright` 条目，与 `github` 并列，使文件内容如下：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. 保存文件。

与远程 `github` 服务器不同，`playwright` 是一个**本地**服务器：VS Code 会在你的计算机上运行 `npx @playwright/mcp@latest` 来启动它。`--headless` 标记让 Playwright 在后台运行浏览器，不显示浏览器窗口。在没有桌面环境的 Codespace 中必须使用此设置。

> [!NOTE]
> Tailspin Toys 项目已在端到端测试中使用 Playwright，因此通常已经安装运行浏览器所需的组件。如果 Copilot 之后报告缺少浏览器，请让它运行 `npx playwright install chromium`，然后重试。

## 启动并信任服务器

VS Code 会**按需**启动 MCP 服务器：Copilot 首次需要使用服务器工具时，VS Code 会启动服务器，并询问你是否信任它。

1. 在 `.vscode/mcp.json` 中，`playwright` 条目上方会出现 **Start** 操作。选择该操作以立即启动服务器，并确认配置正确。
2. 如果 VS Code 询问是否信任服务器，请审查配置并选择信任，以便启动服务器。

手动启动是可选步骤。如果跳过，VS Code 会在下一步中 Copilot 首次需要 Playwright 工具时启动服务器，并提示你信任它。

## 测试筛选功能

[Playwright MCP 服务器][playwright-mcp-server]为 Copilot 提供可控的真实浏览器。无需亲自逐个操作应用来检查更改，智能体可以打开页面、浏览网站、应用筛选条件并读取结果，然后向你总结观察到的行为。无需离开对话即可快速确认功能是否符合预期。

Playwright MCP 服务器在底层使用页面的[无障碍访问树][playwright-mcp-server]，而不是截图。因此，智能体依据带标签的结构化元素（按钮、链接和列表项）进行推理，与辅助技术的工作方式相同；快速的功能检查也能顺便完成基础的无障碍访问检查。

连接服务器并启动应用后，提示 Copilot 测试刚刚构建的筛选功能：

```text
使用 Playwright MCP 服务器打开正在运行的应用（http://localhost:4321），并验证新的游戏筛选功能：

1. 打开游戏页面并记录列表中的游戏数量。
2. 应用类别筛选，并确认列表只显示该类别的游戏。
3. 清除筛选条件，然后应用出版商筛选，并确认列表只显示该出版商的游戏。
4. 同时应用类别和出版商筛选，并确认结果同时符合两个条件。

报告每个步骤中的观察结果，并指出任何未按预期运行的内容。
```

Copilot 会通过 Playwright MCP 服务器启动浏览器并执行每个步骤，然后报告结果。根据 issue 中的验收标准审查其总结；如果发现问题，可以继续询问，或让 Copilot 在创建拉取请求前修复代码。

> [!NOTE]
> 此测试需要应用运行在 `http://localhost:4321`。如果开发服务器已经停止，请在发送提示前重新启动。Copilot 首次使用 Playwright MCP 服务器时可能需要下载浏览器；如果它报告浏览器缺失，请让它运行 `npx playwright install chromium`，然后重试。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## 发布分支并创建拉取请求

确认功能正常后，就可以创建拉取请求（PR），让团队审查。首先发布 `filtering-vscode` 分支。

1. 在 Codespace 中打开 **Source Control** 面板，审查 Copilot 所做的更改。
2. 选择 **+** 图标暂存更改。
3. 使用 **Sparkle** 按钮生成提交消息。

   ![显示 Copilot 更改的 Source Control 面板截图](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish**，将分支推送到存储库。

## 创建拉取请求

创建拉取请求有几种方式，例如使用 github.com 或 GitHub 命令行界面（CLI）。既然已经在使用 GitHub Copilot，不妨让它代为创建 PR。它可以查找相关 issue，并将 PR 与其关联。

1. 打开 Copilot Chat 面板并选择 **New Chat**，启动新会话。
2. 确认在智能体下拉菜单中选中 **Agent**，以便 Copilot 使用 GitHub 工具。
3. 发送以下提示，让 Copilot 创建 PR：

   ```plaintext
   找到存储库中关于按类别和出版商筛选的 issue。根据当前分支创建新的拉取请求，并将其关联到正确的 issue。
   ```

4. 根据需要选择 **Continue**，允许 Copilot 执行收集信息和操作所需的任务。首次使用 GitHub 工具时，系统可能会要求你进行 GitHub 身份验证，请按照提示操作。
5. 留意 Copilot 如何搜索 issue、找到相关 issue 并创建 PR。
6. 选择 Copilot 生成的链接，审查拉取请求，但**暂时不要合并**。

## 总结和后续步骤

恭喜你！本练习中，你：

- 了解了模型上下文协议（MCP），以及 MCP 服务器如何为 Copilot 扩展工具。
- 将 Playwright MCP 服务器添加到工作区。
- 使用该服务器在发布功能前通过浏览器手动测试。
- 发布分支并为筛选功能创建拉取请求。

你使用 MCP 服务器测试了一项功能，但 MCP 只是扩展 Copilot 的一种方式。接下来[创建自定义智能体][next-lesson]，简化无障碍访问审查等专门任务。

## 资源

- [MCP 到底是什么，为什么大家都在讨论？][mcp-blog-post]
- [Microsoft Playwright MCP 服务器][playwright-mcp-server]
- [GitHub MCP 服务器][github-mcp-server]
- [GitHub MCP 注册表][mcp-registry]
- [VS Code 中的 MCP 服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
