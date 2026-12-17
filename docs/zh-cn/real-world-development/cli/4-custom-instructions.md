---
title: "第 4 课 - 使用自定义说明引导 Copilot"
description: "浏览存储库说明、添加文档标准，并将其应用到筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务必须以特定方式完成，就应确保 Copilot 能获取相应指导。[说明文件][instruction-files]不仅描述想要什么代码，也说明代码应该如何组织。现在已经构建了筛选功能，接下来将查看 Copilot 使用的说明、添加文档标准，并将其应用到代码中。

本课将学习如何：

- 了解存储库说明和按路径指定的说明文件如何提供给智能体。
- 更新说明文件，确保遵循编码标准。
- 了解说明文件对代码的影响。

## 场景

每家优秀的软件公司都会为开发实践制定指南和要求。Tailspin Toys 的要求包括：

- 注释应解释意图和不明显的决策，而不是重述代码。
- `db/` 和 `src/lib/` 中的导出函数应通过 TSDoc/JSDoc 说明用途、参数和返回值（如有可注入的 `db` 参数也应说明）。
- 可重复使用的 Astro 组件应说明其 `Props` 接口；相关代码更改时，注释也应保持更新。
- 应保留现有格式和 lint 指南。

使用说明文件可以确保 Copilot 了解这些实践，并据此完成任务。

## 说明文件

自定义说明可以为 Copilot 提供上下文和偏好设置，帮助它更好地理解你的编码风格和要求。借助这项功能，可以引导 Copilot 提供更符合需求的建议和代码片段。你可以指定偏好的编码规范、库，甚至希望代码包含哪类注释。说明既可以适用于整个存储库，也可以针对特定任务或文件类型。

说明文件有两种：

- `.github/copilot-instructions.md`：每次针对该存储库的请求都会发送给 Copilot 的单个说明文件。它应包含适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指南的文件。

> [!NOTE]
> 其他说明格式及其支持情况会因环境而异。依赖特定格式前，请参阅[自定义说明支持参考][custom-instructions-support]。

[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 浏览项目中的自定义说明文件

起始项目已经附带了一组说明文件。先浏览这些文件，了解现状，然后再进行修改并观察效果。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（不是终端）中打开 `.github/copilot-instructions.md`。
3. 浏览文件，留意项目简介和编码指南。这些说明适用于你在此存储库中与 Copilot 的每次交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。你会看到有关 Astro 文件、Drizzle 数据层、测试等内容的说明。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它指定了此说明适用文件的 glob。
6. 打开 `.github/instructions/drizzle.instructions.md`，留意它指向其他说明文件和项目现有文件的链接。通过这种方式，可以将较大的说明集拆分成更小且可重复使用的文件，也能为 Copilot 提供示例。

## 更新说明以符合团队指南

现有文件已经提供了良好的起点，但仍有缺漏。接下来修改核心 `copilot-instructions.md` 文件，确保新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，应该位于第 35 行附近。
2. 在该部分末尾添加以下项目符号：

   ```markdown
   - 所有新编写的 TypeScript 都应包含用于说明代码的 TSDoc 注释。
   ```

文件会自动保存。

## 使用更新后的指导

Copilot CLI 会在每次对话开始时加载存储库说明。保存说明更新后，退出并恢复筛选会话，这样 Copilot 就能在保留功能上下文的同时加载新指导。

1. 如果筛选对话仍处于打开状态，请输入 `/exit` 关闭。Copilot CLI 会自动保存对话。
2. 在存储库根目录的 `game-filters-cli` 分支中恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选会话并确认当前检出的是 `game-filters-cli` 分支。
3. 提示 Copilot 应用更新后的指导：

   ```plaintext
   我们刚刚更新了说明文件和代码规范。请根据新规范更新你生成的代码。
   ```

4. 输入 `/diff`，检查已更改的 TypeScript 文件。留意新添加的 TSDoc 注释，并确认其准确说明了代码。

## 总结和后续步骤

你已了解 Copilot CLI 如何读取说明文件，并为筛选功能应用了新标准。具体来说，你：

- 浏览了存储库说明和按路径指定的说明文件如何提供给智能体。
- 更新说明文件，确保遵循编码标准。
- 观察了说明文件对代码的影响。

接下来[自定义并运行可重复使用的 quality-checks 技能][next-lesson]，确保一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义说明][instruction-files]
- [自定义说明支持][custom-instructions-support]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [Awesome Copilot — 说明文件及其他资源集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
