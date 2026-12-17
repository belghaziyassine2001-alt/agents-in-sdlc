---
title: "第 10 课 - 总结和后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可重复使用的自定义项和后续资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在 Tailspin Toys 的连续工作流中使用 GitHub Copilot CLI。你：

- 准备了 Codespace、安装 Copilot CLI、探索项目并找到预先创建的筛选 issue。
- 为游戏卡片添加星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求（PR）。
- 从筛选 issue 开始，在 Plan 模式下确定方案，在 Autopilot 模式下实现功能，并在 Interactive 模式下审查代码。
- 使用自定义说明引导智能体，随后自定义现有 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查。
- 添加 Playwright 模型上下文协议（MCP）服务器，并在真实浏览器中探索筛选功能。
- 创建并选择质量保证（QA）自定义智能体，检查需求、测试覆盖率、技能结果和浏览器证据。
- 审查完整的筛选更改，并授权 Agent Merge 处理筛选功能 PR。
- 探索用于管理上下文、模型、共享会话和可选云委派的斜杠命令。

## 你交付的内容

本研讨会包含两个 PR 里程碑，每项更改都在从最新 `main` 创建的独立分支中完成：

1. **星级评分：**在游戏卡片上显示现有 `starRating`，并明确显示未评分状态。
2. **筛选功能和质量工作流：**实现筛选功能、更新说明并将其应用到功能、定制 `quality-checks` 报告、创建 QA 配置文件并添加相关测试。

从规划筛选功能到创建 PR，你一直使用同一个对话和分支。为了简化研讨会流程，这些工作都合并在一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自在浏览器中检查，以及通过 MCP 让 Copilot 在浏览器中探索。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按新格式报告结果。QA 智能体在 PR 创建前综合检查这些结果、需求和测试覆盖率。

新增测试应解决实际覆盖缺口；如果 QA 检查后无需添加测试，也可能是合理结果。授权合并前，请审查代码和证据，并在更改后重新运行受影响的验证。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本研讨会中，你更新了说明、自定义技能、创建 QA 配置文件并设置 MCP 服务器。可以在多个会话中重复使用这些自定义项，并根据团队需求调整。说明用于设定标准，技能用于描述可重复执行的任务，自定义智能体用于定义专用角色，MCP 服务器用于连接外部工具。请审查实际更改和工具结果，而不只是智能体的总结。

根据任务选择合适的**模式和模型**。使用 **Plan** 在开始构建前梳理方案，使用 **Interactive** 对专注的小型更改保持掌控，使用 **Autopilot** 处理范围明确的任务。日常修改可选择速度较快的模型，复杂工作则选择能力更强的模型。

上下文依然和基础设施同样重要。清晰说明要构建**什么**、**为什么**需要它以及**如何**实现，可以显著改变输出结果。

## 继续探索

核心工作流已经介绍完毕。还可以探索以下 Copilot CLI 功能：

- 使用 `/review` 让代码审查智能体分析更改。
- 使用 `/rubber-duck` 讨论问题并获得另一种观点。
- 使用 `/fleet` 并行协调独立子任务。
- 使用 `/worktree` 隔离单独任务。
- 使用 `/delegate` 将任务发送给 Copilot 云智能体。

## 后续步骤

要提升工具使用能力，最好的办法就是持续实践。将 Copilot 用于生产代码、个人项目，或一直想开发却尚未着手的小应用。与团队分享经验，也向团队成员学习。最后，继续探索文档。

如果想通过终端扩展 Tailspin Toys，可以继续学习可选的 [Foundry Backer Concierge 系列][foundry]。若想比较其他工作环境，可以探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
