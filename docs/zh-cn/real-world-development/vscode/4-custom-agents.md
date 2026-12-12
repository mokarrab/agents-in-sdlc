---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot中的[自定义智能体][custom-agents-concept]可为开发工作流中的特定任务或领域创建专门的 AI助手。通过在存储库的 `.github/agents`目录中使用 Markdown文件定义智能体，可以为 Copilot提供聚焦的指令、最佳实践、编码模式和领域知识，引导它更有效地完成特定工作。团队可将专业经验编入可复用智能体，例如强制遵守 [WCAG][wcag]的无障碍智能体、遵循安全编码实践的安全智能体，或维护一致测试模式的测试智能体。

自定义智能体由项目的 `.github/agents`目录中的 Markdown文件定义，也可在 `~/.copilot/agents`中全局定义。每个文件至少包含 `name`和 `description`的 YAMLfrontmatter，后接用于定义智能体行为、专业能力和指令的 Markdown提示词。

### 自定义智能体与智能体技能的区别

自定义智能体和[智能体技能][agent-skills-concept]在逻辑上有所重叠；两者主要通过 Markdown文件定义，并告诉 AI如何执行操作。最清晰的区分是：**自定义智能体是执行者，技能是工具**。

自定义智能体拥有自己的上下文窗口，并可在工作中编排技能乃至其他智能体。本实验中，无障碍自定义智能体会根据无障碍指南审查并更新站点；它可能调用拉取请求工作流技能或运行测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一“正确”方式。与所有 AI应用一样，需要测试和迭代，才能找到适合环境和场景的方法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 致力于确保其众筹平台对所有用户开放，无论用户的视觉能力或偏好如何。最近的用户反馈表明，由于文字与背景之间的对比度不足，一些用户觉得当前深色主题难以阅读。为解决这一无障碍问题，设计团队要求实现可开关的高对比度模式。

由于无障碍性至关重要，应尽快实现该功能。接下来将使用自定义智能体生成相关功能。

本练习将介绍如何：

- 审查现有无障碍自定义智能体。
- 在 Copilot Chat中使用无障碍智能体实现高对比度模式。

## 审查无障碍自定义智能体

本实验已为你创建了一个无障碍自定义智能体。下面审查其内容，了解它如何引导 Copilot。

返回 codespace，打开终端，并从 `main`创建一个新分支用于无障碍工作（练习 3中的筛选 PR应保持独立）：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 注意其中包含 `name`和 `description`字段的 YAMLfrontmatter。

> [!CAUTION]
> 自定义智能体的 frontmatter必须包含 `name`和 `description`。

3. 浏览并审查后续章节，包括：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript代码示例。
   - 常见陷阱和错误列表。

## 在 Copilot Chat中使用自定义智能体

VS Code会在 Copilot Chat视图底部的智能体下拉菜单中显示 `.github/agents`中定义的每个自定义智能体。可选择一个自定义智能体，以将聊天会话限定在该智能体的指令和工具范围内。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，请返回 codespace，打开 Copilot Chat面板并选择 **New Chat**以开始干净的对话。模式和模型选择因练习而异，后续步骤会说明。

1. 如果尚未选择，请在 Chat视图的智能体下拉菜单中选择 **Agent**。

   ![显示 Chat视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 选择聊天视图底部的智能体下拉菜单（它显示当前智能体，默认为 **default**）。
3. 从可用智能体列表中选择 **Accessibility agent**。
4. 向无障碍智能体发送以下提示词：

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat会开始工作：探索代码库、提出更改并应用到项目文件。每处编辑都会在聊天中以内联方式显示，并附带文件路径和可审查的差异。
6. 编辑落地后，顶部的 **Files changed**指示器会更新，以便查看智能体修改的工作集。

> [!NOTE]
> 此过程可能需要几分钟。Copilot会真正修改存储库，包括编辑 Astro组件、CSS和相关测试。

将在下一练习审查并引导正在进行的工作。

## 总结与后续步骤

本课探索了 GitHub Copilot中的[自定义智能体][custom-agents]——它们是针对特定任务和领域定制的专门 AI助手。通过自定义智能体，可将团队的专业经验和标准编入可复用智能体，引导 Copilot更有效地执行特定工作。

你已了解：

- 如何定义自定义智能体。
- 如何在 Copilot Chat智能体模式中使用自定义智能体。

接下来，[监控并引导智能体的工作][next-lesson]：审查实时更改，并在同一会话中添加浅色模式切换。

## 资源

- [关于自定义智能体][custom-agents]
- [在 IDE中创建自定义智能体][creating-custom-agents-ide]
- [VS Code中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]
- [awesome-copilot中的自定义智能体][awesome-copilot-agents]

---

| [← 上一课：使用 Playwright MCP服务器测试功能][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
