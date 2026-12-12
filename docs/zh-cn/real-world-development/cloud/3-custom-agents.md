---
title: "练习 3 - 自定义智能体"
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

使用自定义智能体时，你将探索：

- 如何定义自定义智能体。
- 如何将任务分配给自定义智能体。

## 场景

Tailspin Toys 致力于确保其众筹平台对所有用户开放，无论用户的视觉能力或偏好如何。最近的用户反馈表明，由于文字与背景之间的对比度不足，一些用户觉得当前深色主题难以阅读。为解决这一无障碍问题，设计团队要求实现可开关的高对比度模式。

由于无障碍性至关重要，应尽快实现该功能。接下来将使用自定义智能体生成相关功能。

## 审查无障碍自定义智能体

本实验已为你创建了一个无障碍自定义智能体。下面审查其内容，了解它如何引导 Copilot。

返回 codespace，然后审查无障碍自定义智能体文件：

1. 打开 `.github/agents/accessibility.md`。
2. 注意其中包含 `name`和 `description`字段的 YAMLfrontmatter。

> [!CAUTION]
> 自定义智能体的 frontmatter必须包含 `name`和 `description`。

3. 浏览并审查后续章节，包括：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript代码示例。
   - 常见陷阱和错误列表。

## 创建并分配议题

Mission control是管理环境中所有智能体工作的中央位置。可将任务分配给 Copilot cloud agent、监控任务，甚至重定向并提供更多指导。现在先分配创建高对比度模式的任务。

1. 打开存储库。
2. 选择 **Issues**标签页。
3. 选择 **New issue**打开新议题对话框。
4. 选择 **Blank issue**创建议题。
5. 标题设为 `Add high contrast mode to website`。
6. 说明设为：

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. 选择 **Create**创建议题。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。
9. 从自定义智能体列表中选择 **Accessibility agent**。

    ![cloud agent分配界面，突出显示自定义智能体和 Accessibility](../../../_images/ex5-select-custom-agent.png)

10. 选择 **Assign**。
11. Copilot会在后台处理任务！

## 总结与后续步骤

本课探索了 GitHub Copilot中的[自定义智能体][custom-agents]——它们是针对特定任务和领域定制的专门 AI助手。通过自定义智能体，可将团队的专业经验和标准编入可复用智能体，引导 Copilot更有效地执行特定工作。

你已了解：

- 如何定义自定义智能体。
- 如何将任务分配给自定义智能体。

Copilot正在实现高对比度模式，接下来将从 Mission control[监控并引导智能体会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [在组织中准备使用自定义智能体][org-custom-agents]
- [在企业中准备使用自定义智能体][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot cloud agent][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
