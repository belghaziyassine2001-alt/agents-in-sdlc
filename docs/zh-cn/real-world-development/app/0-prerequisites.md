---
title: "第 0 课 - 先决条件"
description: "为 GitHub Copilot app 课程做好准备：为 Tailspin Toys 项目安装 Node.js，并从模板创建自己的存储库副本。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

GitHub Copilot app 是一款桌面应用，也是 GitHub Copilot 和 GitHub 的中心工作区。在这里可以快速访问 issue 和拉取请求，当然也可以使用 GitHub Copilot 编写代码。本研讨会中，你将在本地使用 GitHub Copilot app 更新基于 Astro 构建的 Tailspin Toys 应用。开始前，先确认本地已安装 Node.js，然后安装 Copilot app。

本课将学习如何：

- 安装 Node.js，以便在本机运行项目测试。
- 根据模板创建自己的 Tailspin Toys 项目副本。

## 安装 Node.js

有些课程会让智能体在本地构建功能并运行 Tailspin Toys 测试套件，这需要 **[Node.js][nodejs]**。这是项目唯一需要的运行时。请安装当前的 **LTS** 版本。

所有平台上最简单的方式都是使用官方安装程序：

1. 在操作系统中打开终端窗口，例如 Windows Terminal、macOS 终端或日常使用的终端。
2. 运行以下命令，检查已安装的 Node.js 版本：

    ```shell
    node --version
    npm --version
    ```

3. 如果两条命令都成功运行，并且 Node.js 版本符合项目 README 和 `package.json` 中的要求，可以跳到下一节。

> [!TIP]
> 只有在尚未安装 Node.js 或需要更新时，才需要完成这些步骤。

4. 打开 [Node.js 下载页面][node-download]。
5. 下载适用于操作系统的 **LTS** 版本。
6. 运行安装程序并接受默认设置。在 Windows 上，保持选中 **Add to PATH** 选项。
7. 安装完成后，打开新的终端窗口。
8. 在新终端窗口中运行以下命令，确认安装成功：

    ```bash
    node --version
    npm --version
    ```

9. 你应该会看到已安装的 Node.js 和 npm 版本。

> [!IMPORTANT]
> Copilot app 中的智能体也必须能够运行 `node --version` 和 `npm --version`。常用终端中运行成功，并不代表应用也能访问这些命令。安装 Node.js 或更改 PATH 后，请完全退出并重新打开应用。如果会话中仍无法运行其中任一命令，请按照[会话环境故障排除步骤][session-environment]操作后再继续。

> [!IMPORTANT]
> 每个工作树也都需要项目依赖项和 Playwright Chromium 才能运行端到端检查。准备工作树时请遵循 Tailspin Toys 存储库 README，并在批准任何安装请求前先审查请求内容。

## 设置实验存储库

你将在自己的 Tailspin Toys 项目副本中工作。现在从[模板存储库][template-repository]创建副本。新存储库包含实验所需的全部文件，并会在安装 app 时连接到应用。

1. 在新的浏览器窗口中打开此实验的 GitHub 存储库：`https://github.com/github-samples/tailspin-toys`。
2. 在实验存储库页面选择**使用此模板**按钮，然后选择**创建新存储库**。

    ![“使用此模板”按钮及从下拉菜单中选中的“创建新存储库”选项](../../../_images/app-0-use-template.png)

3. 如果你正在参加由 GitHub 或 Microsoft 举办的活动，请遵循导师提供的说明。否则，可以在你有权使用 GitHub Copilot 的组织中创建新存储库。

    ![“创建新存储库”表单，其中将 github-samples/tailspin-toys 设为模板并已填写存储库名称](../../../_images/app-0-create-repository.png)

4. 记下创建的存储库路径（**organization-or-user-name/repository-name**），后续实验会用到它。

> [!NOTE]
> 从模板创建存储库时，系统会自动为你创建一组 GitHub issue。整个研讨会都会使用这些 issue，无需自行创建。

请使用全新的研讨会模板副本。模板包含存储库说明、应用代码、测试、quality-checks 技能和现有 Canvas 扩展。研讨会期间会自定义该技能并创建 QA 智能体。如果使用较旧的副本，请向讲师确认它包含所需文件。

## 总结和后续步骤

准备工作已完成！本课中，你：

- 安装了 Node.js，以便在本机构建和测试项目。
- 根据模板创建了自己的 Tailspin Toys 存储库副本。

接下来[安装 GitHub Copilot app][next-lesson]，连接刚创建的存储库，并熟悉工作区。

## 资源

- [下载 Node.js][node-download]
- [从模板创建存储库][template-repository]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../1-install-copilot-app/
[nodejs]: https://nodejs.org/
[node-download]: https://nodejs.org/en/download
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[session-environment]: ../3-agent-modes/#从-issue-开始会话
