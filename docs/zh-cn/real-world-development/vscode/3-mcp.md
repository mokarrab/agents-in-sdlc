---
title: "练习 3 - 使用 Playwright MCP服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：智能体模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

你刚使用智能体模式构建了筛选功能。创建拉取请求前，应确认它在浏览器中确实有效。无需亲自逐步操作，可连接 **Playwright MCP服务器**，让 Copilot操作真实浏览器测试功能，然后发布分支并打开 PR。

本练习将介绍如何：

- 了解模型上下文协议 (MCP)及 MCP服务器如何通过新工具扩展 Copilot。
- 将 Playwright MCP服务器添加到工作区。
- 请 Copilot使用该服务器在浏览器中手动测试筛选功能。
- 发布分支并为筛选工作创建拉取请求。

## 什么是模型上下文协议 (MCP)？

智能体模式能够接触编辑器之外的资源后，其能力会大幅增强。模型上下文协议 (MCP)就是 Copilot实现这种能力的方式——它是智能体与外部工具和服务通信的标准方式。

![展示智能体模式内部工作方式及其如何与上下文、LLM和工具交互的示意图，包括 MCP服务器和 VS Code扩展提供的工具](../../../_images/ex1-mcp-diagram.png)

[模型上下文协议 (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)让 AI智能体能够与外部工具和服务通信。通过 MCP，AI智能体可以实时通信，以获取最新信息（使用资源）并代你执行操作（使用工具）。

这些工具和资源通过 MCP服务器访问；MCP服务器充当 AI智能体与外部工具和服务之间的桥梁。MCP服务器负责管理 AI智能体与外部工具（如现有 API或本地工具包）之间的通信。每个 MCP服务器代表一组 AI智能体可访问的工具和资源。

常见的现有 MCP服务器包括：

- **[GitHub MCP服务器](https://github.com/github/github-mcp-server)**：提供用于管理 GitHub存储库的 API，可执行创建存储库、更新现有存储库，以及管理议题和拉取请求等操作。
- **[Playwright MCP服务器](https://github.com/microsoft/playwright-mcp)**：使用 Playwright提供浏览器自动化能力，可执行打开网页、填写表单和选择按钮等操作。

还有许多其他 MCP服务器可提供不同工具和资源。GitHub提供 [MCP注册表](https://github.com/mcp)，帮助发现和贡献生态系统。

> [!CAUTION]
> 应像对待项目中的其他依赖项一样审慎使用 MCP服务器。使用前请仔细审查源代码、确认发布者并考虑安全影响。只使用可信的 MCP服务器，并谨慎授予对敏感资源或操作的访问权限。

## 查看 MCP配置

`.vscode/mcp.json`文件配置了此 VS Code工作区可用的 MCP服务器。

1. 在 codespace中打开 `.vscode/mcp.json`。
2. 应能看到已为你配置的 `github`服务器：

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

项目模板已提供此 `github`条目，因此 Copilot可以读取上一练习中的议题待办事项。它使用[远程 GitHub MCP服务器][remote-github-mcp-server]，无需在本地安装；VS Code通过 HTTP连接服务器，Copilot首次使用其中工具时会要求通过 GitHub进行身份验证。

## 添加 Playwright MCP服务器

现在添加第二个服务器。[Playwright MCP服务器][playwright-mcp-server]可以让 Copilot控制浏览器，正是测试功能所需的能力。

1. 在 `.vscode/mcp.json`中，紧邻 `github`添加 `playwright`条目，使文件如下：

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

与远程 `github`服务器不同，`playwright`是**本地**服务器：VS Code通过运行 `npx @playwright/mcp@latest`在你的机器上启动它。`--headless`标志让 Playwright在没有可见窗口的情况下运行浏览器；codespace没有桌面环境时必须使用该标志。

> [!NOTE]
> Tailspin Toys项目已使用 Playwright进行端到端测试，因此通常已安装 Playwright所需浏览器。如果 Copilot报告缺少浏览器，请让它运行 `npx playwright install chromium`后重试。

## 启动并信任服务器

VS Code会**按需**启动 MCP服务器：Copilot首次需要某服务器的工具时，VS Code会启动它并询问是否信任。

1. 在 `.vscode/mcp.json`中，`playwright`条目上方会出现 **Start**操作。现在选择它以启动服务器并确认配置正确。
2. 如果 VS Code询问是否信任服务器，请审查配置并选择信任，以便服务器启动。

手动启动是可选的；若跳过此步骤，下一步 Copilot首次需要工具时，VS Code会启动服务器并提示信任。

## 测试筛选功能

[Playwright MCP服务器][playwright-mcp-server]让 Copilot能够操控真实浏览器。智能体可打开页面、导航、应用筛选并读取结果，不必由你亲自逐步操作。无需离开对话即可确认功能符合预期，是最快捷的方法。

内部机制上，Playwright MCP服务器依据页面的[无障碍树][playwright-mcp-server]而不是截图工作。这意味着智能体会像辅助技术一样根据结构化、带标签的元素（按钮、链接、列表项）进行推理，因此快速功能检查也兼具轻量级无障碍性检查。

服务器已连接且应用正在运行后，请 Copilot运行筛选功能：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot会通过 Playwright MCP服务器启动浏览器、逐步执行操作，并报告结果。请将摘要与议题中的验收标准对照；若有异常，请提出后续问题或要求修复代码，再创建拉取请求。

> [!NOTE]
> 此测试要求应用运行在 `http://localhost:4321`。如果已停止开发服务器，请先重新启动，再发送提示词。Copilot首次使用 Playwright MCP服务器时可能需要下载浏览器；若报告缺少浏览器，请让它运行 `npx playwright install chromium`后重试。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## 发布分支并创建拉取请求

确认功能正常后，便可创建拉取请求 (PR)，供团队审查。第一步是发布 `filtering-vscode`分支。

1. 在 codespace中打开 **Source Control**面板并审查 Copilot修改的内容。
2. 选择 **+**图标暂存更改。
3. 使用 **Sparkle**按钮生成提交消息。

   ![显示已修改内容的 Source Control面板截图](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish**将分支推送到存储库。

## 创建拉取请求

创建拉取请求的方法有多种，包括 github.com和 GitHub CLI。既然已经使用 GitHub Copilot，就让它代为创建 PR。它可以找到相关议题，并关联到 PR。

1. 打开 Copilot Chat面板并选择 **New Chat**以开始新会话。
2. 确保智能体下拉菜单中选择了 **Agent**，以让 Copilot使用 GitHub工具。
3. 请 Copilot创建 PR：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 根据提示选择 **Continue**，允许 Copilot执行收集信息和操作所需的任务。首次使用 GitHub工具时可能会要求通过 GitHub进行身份验证；按照提示允许即可。
5. 注意 Copilot如何搜索议题、找到正确议题并创建 PR。
6. 选择 Copilot生成的链接审查拉取请求，但请暂时不要合并。

## 总结与后续步骤

恭喜！本练习中，你：

- 了解了模型上下文协议 (MCP)以及 MCP服务器如何通过新工具扩展 Copilot。
- 将 Playwright MCP服务器添加到工作区。
- 使用它在交付前通过浏览器手动测试筛选功能。
- 发布分支并为筛选工作创建拉取请求。

你使用 MCP服务器测试了功能，但 MCP只是扩展 Copilot的方式之一。接下来，[创建一个自定义智能体][next-lesson]，用于简化无障碍审查等专门任务。

## 资源

- [MCP是什么，为什么大家都在讨论？][mcp-blog-post]
- [Microsoft Playwright MCP服务器][playwright-mcp-server]
- [GitHub MCP服务器][github-mcp-server]
- [GitHub MCP注册表][mcp-registry]
- [VS Code中的 MCP服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
