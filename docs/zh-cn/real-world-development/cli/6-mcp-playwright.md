---
title: "第 6 课 - 使用 Playwright MCP 验证功能"
description: "在 Copilot CLI 中查看或配置 Playwright MCP，并用它在浏览器中探索筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

编写代码只是工作的一部分。我们还需要处理数据、外部服务，并让 Copilot 可以使用更多自动化能力。这正是 MCP服务器的用途。MCP服务器让 Copilot 不再局限于 CLI 内置功能，能够使用更多工具和服务。

本课将介绍如何：

- 理解模型上下文协议 (MCP)及 Copilot CLI 如何使用它。
- 如果尚未配置，则添加 Playwright MCP服务器。
- 请智能体操作浏览器并探索筛选功能。

## 场景

单元测试和端到端测试固然重要，但验证用户界面更新时必须实际与界面交互。你希望 Copilot 能像用户一样使用正在开发的网站，以便进一步自动化变更验证，并提高更新符合预期的信心。

## 什么是模型上下文协议 (MCP)？

[模型上下文协议 (MCP)][mcp-blog-post]让 AI智能体能够与外部工具和服务通信。通过 MCP，AI智能体可以实时与外部工具和服务通信，从而获取最新信息并代你执行操作。

这些工具和资源通过 MCP服务器访问；MCP服务器充当 AI智能体与外部工具和服务之间的桥梁。每个 MCP服务器代表 AI智能体可以访问的不同工具和资源集合。

常见的现有 MCP服务器包括：

- **[GitHub MCP服务器][github-mcp]**：提供用于管理 GitHub存储库、议题和拉取请求的 API。
- **[Playwright MCP服务器][playwright-mcp-server]**：使用 Playwright 提供浏览器自动化能力。

MCP生态系统中还有许多服务器。GitHub 提供 [MCP 注册表][mcp-registry]，帮助发现和贡献生态系统内容。

> [!CAUTION]
> 应像对待项目中的其他依赖项一样审慎使用 MCP服务器。使用前请审查源代码、确认发布者，并考虑安全影响。

## 添加 Playwright MCP服务器

如果尚未提供 Playwright MCP服务器，请先添加，以便 Copilot 能像用户一样与网站交互。

> [!NOTE]
> 如果已在 Copilot CLI 中配置 Playwright MCP，请跳过以下设置步骤，继续下一节。

1. 返回 Codespace。
2. 在 Copilot CLI 中输入以下命令，打开添加 MCP服务器对话框：

   ```plaintext
   /mcp add
   ```

3. 在名称处输入 `playwright`，再按 <kbd>Tab</kbd>。
4. 按 <kbd>Enter</kbd>确认服务器类型为 **STDIO**，再按 <kbd>Tab</kbd>。
5. 在 **Command** 对话框中粘贴：

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. 按 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存新的 MCP服务器。
7. 按 <kbd>Esc</kbd>退出 MCP对话框。

## 请 Copilot通过 Playwright探索功能

此前你已手动确认功能符合预期。现在使用 Copilot提供的 Playwright MCP服务器执行相同验证！

1. 使用以下提示词，请 Copilot 使用 Playwright MCP验证功能：

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 实际上不必明确要求 Copilot 使用 MCP服务器，因为它通常会自行识别并使用。但既然知道应使用哪些工具，主动指引也无妨！这有助于获得更一致的结果，并节省一些令牌。

2. 查看 Copilot 在浏览器中执行的各项步骤，确认功能是否正常。
3. 阅读报告，并确保所有行为都符合预期。

Copilot 会启动服务器、使用 Playwright 与网站交互、停止服务器，并向你提供报告。

## 总结与后续步骤

恭喜，你已在 Copilot CLI 中使用 Playwright MCP服务器，通过真实浏览器探索功能！回顾一下，你：

- 了解了模型上下文协议 (MCP)及 Copilot CLI 如何使用它。
- 在尚未配置时添加了 Playwright MCP服务器。
- 请智能体操作浏览器并探索筛选功能。

接下来，你将[创建 QA 自定义智能体][next-lesson]，把技能和浏览器工具整合到专业角色中。

## 资源

- [MCP是什么，为什么大家都在讨论？][mcp-blog-post]
- [Microsoft Playwright MCP服务器][playwright-mcp-server]
- [为 Copilot CLI添加 MCP服务器][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
