---
title: "第 5 课 - 自定义并使用 quality-checks 技能"
description: "浏览现有的 quality-checks 技能、自定义报告格式，并用它验证筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

编写代码不只是写代码。我们已经手动验证了代码是否正常运行，并使用说明文件确保代码符合标准。接下来还要考虑测试、lint 和持续集成 (CI) 中的其他步骤。

**智能体技能**最适合处理这类任务！技能可以帮助 Copilot 了解如何正确执行这些操作。

本课将学习如何：

- 浏览现有的 `quality-checks` 技能。
- 自定义技能结果的报告格式。
- 重新加载并运行技能。

## 场景

Tailspin Toys 使用 `quality-checks` 技能运行单元测试、lint 和类型检查。团队希望改进报告，让结果更容易阅读。

## 说明、脚本和资源

智能体技能将可重复使用的任务说明、可执行脚本和支持资源打包在一起，由智能体按需加载。技能本质上是一个以技能名称命名、包含 Markdown 文件 `SKILL.md` 的文件夹。Markdown 文件中包含 `name` 和 `description` 前置内容，用于定义技能内容，并提供技能功能概述和何时调用技能的指导。该文件夹还可以包含供技能调用时使用的脚本和其他资源子文件夹。

> [!NOTE]
> 技能不一定需要额外文件夹或文件。Tailspin Toys 的 `quality-checks` 技能只包含 `SKILL.md`，因为它会使用项目现有命令。

技能可以放在项目的 `.github/skills` 文件夹中，成为团队共享和重复使用的存储库资源；也可以放在用户的技能文件夹 `~/.copilot/skills` 中。

## 浏览技能

查看 Tailspin Toys 团队用于运行单元测试、lint 和类型检查的技能：`quality-checks`。

1. 返回 Codespace。在 Codespaces 编辑器中打开 `.github/skills/quality-checks/SKILL.md`。
2. 阅读顶部的 `name` 和 `description`。说明内容可帮助 Copilot 确定何时调用技能。
3. 阅读说明，了解它如何引导 Copilot 执行测试和 lint 流程。
4. 留意技能中尚无 **Results output formatting** 部分。

## 修改前先运行技能

可以直接通过 Copilot CLI 调用技能，也可以使用自然语言请求。现在让 Copilot 运行该技能中的三项检查。

1. 返回处于 Interactive 模式的筛选对话。
2. 使用以下提示：

   ```plaintext
   运行 quality-checks 技能，执行单元测试、lint 和类型检查。
   ```

3. 查看最终报告。

## 自定义报告

希望报告能说明运行了什么、是否成功，以及工具实际报告的结果。现在修改技能，让它生成这样的报告。

1. 返回 `.github/skills/quality-checks/SKILL.md`。
2. 在文件末尾添加以下部分：

   ```markdown
   ## Results output formatting

   完成后，报告运行过的每条命令，并说明其通过、失败或受阻。只有工具实际报告了相关信息时，才包含测试数量、持续时间、错误、警告和其他指标。指出每个失败项或阻碍因素的后续操作，绝不要将跳过或未完成的检查描述为已通过。
   ```

3. 文件会自动保存。

## 运行更新后的技能

修改完成后，看看效果如何。Copilot CLI 可以在不重启对话的情况下重新加载已编辑的技能。

1. 输入：

   ```plaintext
   /skills reload
   ```

2. 使用与之前完全相同的提示：

   ```plaintext
   运行 quality-checks 技能，执行单元测试、lint 和类型检查。
   ```

3. 查看最终报告，并与第一次的报告比较。

## 总结和后续步骤

你已自定义并使用现有智能体技能。本课中，你：

- 浏览了用于单元测试、lint 和类型检查的 `quality-checks` 技能。
- 自定义了技能结果的报告格式。
- 重新加载并运行了技能。

这项更改会与筛选功能一起包含在功能 PR 中。接下来使用 [Playwright MCP 服务器][next-lesson]让 Copilot 直接与网站交互。

## 更多技能示例

以下社区示例仅供参考，不是额外的必做任务：

- [智能体技能规范][skill-spec]
- [贡献工作流：`make-repo-contribution`][contribution-example]
- [需求文档：`prd`][prd-example]
- [图表和内置导出脚本：`drawio`][drawio-example]
- [浏览器测试：`webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
