---
title: "第 8 课 - 创建并合并功能 PR"
description: "将筛选功能、指令、技能更新、QA配置和测试放在一起审查，再创建 PR并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、指令更新、技能更新、质量保证 (QA)配置和测试都已保存在同一个分支上。现在将它们放在一起审查并创建拉取请求。星级评分的拉取请求 (PR)由你亲自合并；这次让 **Agent Merge**管理流程。

> [!NOTE]
> 通常应将功能、指令更新、技能更新和 QA智能体拆分成几个独立 PR。为简化工作坊，你已将完整的筛选和质量工作流放在一个对话和分支中，所有工作都进入此 PR。

本课将介绍如何：

- 了解 Agent Merge及其如何自动化合并生命周期。
- 检查完整功能更改和验证证据。
- 创建筛选功能 PR。
- 审查后启用 Agent Merge，并确认 PR已合并。

## 场景

在筛选功能工作流中，你使用 Copilot规划、实现和验证了功能。Tailspin Toys 希望自动化剩余的 PR工作，同时将合并授权交由开发人员控制。

## Agent Merge 简介

**Agent Merge**会自动化完成拉取请求所需的剩余工作。启用后，Copilot 会处理阻碍 PR合并的问题，包括修复失败的持续集成 (CI)检查、响应审查意见，以及在必要时变基；随后只要存储库允许，就会启用 GitHub自动合并。

到目前为止，你一直亲自选择 **Merge pull request**。Agent Merge可以承担此职责。启用前，请审查工作并确认它已准备就绪。

## 使用 Agent Merge管理 PR

代码已全部生成，接下来一起审查、创建 PR，并让 Agent Merge管理剩余流程。

1. 返回 Codespace。
2. 输入 `/agent`打开智能体对话框。
3. 从选项中选择 **Default**，再按 <kbd>Enter</kbd>。
4. 使用 `/pr create`创建新的 PR。
5. 使用 `/pr agentmerge`激活 Agent Merge。
6. Copilot 会监控 PR上的持续集成流程。全部成功后，它会执行合并。
7. 确认看到类似 “PR #14 was squash-merged successfully.” 的 Copilot消息。

> [!IMPORTANT]
> Agent Merge不会绕过必需批准、分支保护、合并队列、存储库设置或权限。如果被阻止，请阅读报告原因，并在存储库允许时手动完成已审查的合并。

## 总结与后续步骤

你已自动化开发过程中的多个环节，包括生成代码、测试和验证代码，以及拉取请求流程。具体而言，你：

- 了解了 Agent Merge及其如何自动化合并生命周期。
- 检查了完整功能更改和验证证据。
- 创建了筛选功能 PR。
- 仅在审查后启用 Agent Merge，并确认 PR已合并。

接下来，[探索更多实用的 Copilot CLI斜杠命令][next-lesson]，了解上下文、模型、共享和可选的云委派。

## 资源

- [使用 Copilot CLI管理拉取请求][manage-prs]
- [Copilot CLI命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
