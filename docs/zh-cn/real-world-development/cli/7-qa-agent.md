---
title: "第 7 课 - 创建并使用 QA 智能体"
description: "创建一个 QA 自定义智能体，将议题需求、quality-checks 技能和 Playwright MCP组合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 在浏览器中观察筛选体验。现在，将这些能力整合到具有明确 QA 流程的自定义智能体中。

本课将介绍如何：

- 了解自定义智能体如何结合指令、技能和 MCP工具。
- 创建并检查可复用的质量保证配置。
- 选择 QA智能体，并对照筛选议题审查其发现。

## 场景

创建拉取请求 (PR) 前，Tailspin Toys 希望统一审查需求、代码质量、自动检查、测试覆盖率和浏览器行为。自定义智能体可以协调 QA流程并提供可复用报告。

## 什么是自定义智能体？

自定义智能体是通过 Markdown配置文件定义的专门 Copilot版本。配置描述智能体的用途、指令和可用工具。本工作坊将在 `.github/agents/qa.agent.md`中定义 QA角色，并在 Copilot CLI中选择它。

你使用过的自定义项承担不同职责：存储库指令描述团队标准，`quality-checks` 技能打包可重复执行的检查，Playwright MCP提供浏览器工具，QA配置告诉 Copilot 如何使用这些能力评估需求并报告发现。它不会取代这些能力，也不要求另开会话。

## 创建 QA配置

在创建功能 PR之前，请 Copilot 创建可复用的 QA配置。该配置将定义 QA执行哪些检查以及必须遵守哪些边界。

1. 返回 Codespace，并确认筛选对话处于 Interactive 模式。
2. 请默认智能体创建新的自定义智能体：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置

使用新智能体前，先审查其配置，确认 Copilot 已捕获预期的 QA工作流和边界。这样可以防止不完整或范围过大的智能体在你只想验证功能时修改实现。

1. 输入 `/diff`并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description` 是必需字段；`name`为可选字段，但添加它可提供清晰的显示名称。
3. 阅读配置指令，确认 QA会从需求出发、遵循存储库指令、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA会提供支持证据，修改实现代码前会先询问，且不会提交更改或创建拉取请求。
5. 如果生成的配置缺少任何职责或边界，请先请默认智能体修改，再继续。

## 针对议题运行 QA

对话开始时，Copilot CLI会加载项目智能体。创建配置后恢复同一个筛选对话，再选择 QA，让它使用议题和已在上下文中的规划决策。

1. 使用以下提示词启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 由于刚创建该智能体，它可能不会出现在可用智能体列表中。但它确实存在，上面的命令会激活它。

2. 使用以下提示词，请 QA智能体审查该功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA智能体开始工作！
4. 完成后，阅读它提供的报告。

## 总结与后续步骤

你已在工作流中添加了可复用的专业角色，并审查了其工作。本课中你：

- 了解了自定义智能体如何结合指令、技能和 MCP工具。
- 创建并检查了可复用的质量保证配置。
- 选择了 QA智能体，并对照筛选议题审查了其发现。

现在，实现、技能更新、QA配置、测试和验证报告都已准备好接受审查。接下来，[将它们整合到功能 PR中，并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
