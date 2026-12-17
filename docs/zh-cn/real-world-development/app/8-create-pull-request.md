---
title: "第 8 课 - 创建并合并功能 PR"
description: "一起审查筛选功能、说明、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

筛选功能实现、说明更新、技能更新、质量保证（QA）配置文件和测试都已保存在同一个分支中。现在应一起审查这些更改并创建拉取请求。你已经亲自合并了星级评分 PR；这次将使用 **Agent Merge** 管理合并流程。

> [!NOTE]
> 在常规项目中，通常会将功能、说明更新、技能更新和 QA 智能体拆分成几个独立的 PR。为了简化本研讨会，我们将完整的筛选功能和质量工作流保留在同一个会话和分支中，并通过一个 PR 提交所有更改。

本课将学习如何：

- 了解 Agent Merge 以及它如何自动管理合并流程。
- 检查完整的功能 PR 和验证证据。
- 完成审查后授权 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选功能工作流中，你使用 Copilot 规划、实现并验证了一项功能。Tailspin Toys 现在希望自动化剩余的 PR 工作，同时让开发人员掌握合并授权权。

## 介绍 Agent Merge

**Agent Merge** 会自动处理在 GitHub Copilot app 中合并拉取请求所需的剩余工作。启用后，app 会话会读取 PR 并解决阻止合并的问题，例如修复失败的持续集成（CI）检查、回复审查评论，以及在需要时变基；GitHub 允许合并后，app 就会合并 PR。该流程在后台运行，即使 app 重启也会继续，并会在 PR 合并后自动关闭。

到目前为止，你都是自行选择 **Merge pull request**。Agent Merge 可以代为处理，但修改代码和合并仍然需要你明确授权。授予合并权限前，请先审查其允许执行的操作和相关工作。

## 使用 Agent Merge 管理 PR

代码已全部创建并审查，现在可以让 Agent Merge 管理 PR 流程。

1. 在智能体选择器中选择 **Default agent**。
2. 选择 **Create PR** 旁边的下拉菜单。
3. 选择 **Agent Merge**。按钮会更改为 **Agent Merge**。
4. 选择 **Agent Merge** 按钮以启动流程。只选择下拉菜单选项并不会启动该流程。

Agent Merge 会开始工作，并执行以下操作：

- 创建标题和说明完整的拉取请求。
- 如果会话从 issue 开始，则在 PR 正文中引用相关 issue。
- 变基，或解决与目标分支之间可能发生的合并冲突。
- 监控 CI 流程，确保所有检查均已通过。
- 监控其他开发人员或 Copilot 代码审查的反馈，并更新代码以处理相关意见。
- 视需要在所有检查通过后自动合并 PR。

让 Agent Merge 在所有检查通过后合并 PR。

5. 授予合并权限前，请先审查 PR 差异和验证证据。
6. 选择 **Agent Merge** 旁边的下拉菜单。
7. 确认 **Merge pull request** 旁边已选中复选标记。
8. 明确要求智能体合并：

    ```plaintext
    所有必需的检查和批准均通过后，合并 PR。不要绕过存储库保护措施。
    ```

9. 跟进智能体进度并解决报告的阻碍因素。继续之前，确认 PR 状态为 **Merged**；仅启用了合并权限或智能体仍在运行，并不代表 PR 已完成合并。

> [!IMPORTANT]
> Agent Merge 不会绕过存储库保护或权限限制。继续前，请先解决这些阻碍因素。

## 总结和后续步骤

你已自动化开发流程中的多个部分，包括生成代码、测试和验证代码，以及管理拉取请求。本课中，你：

- 了解了 Agent Merge 及其如何自动管理合并流程。
- 检查了完整的功能 PR 和验证证据。
- 在审查后授权 Agent Merge，并确认 PR 已合并。

接下来[使用现有 Canvas 并创建分类 Canvas][next-lesson]，探索使用智能体检查、规划和可视化工作的更多方式。

## 资源

- [使用 GitHub Copilot app 管理 issue 和拉取请求][managing-issues-prs]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
