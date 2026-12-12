---
title: "第 9 课 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话以及可选 cloud agent 委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

与优秀的 CLI 工具一样，GitHub Copilot CLI 提供了许多用于交互的斜杠命令。这些命令可以公开高级功能、后台信息和更多配置选项。你已经使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr` 等命令。下面再了解几个实用命令。

本课将介绍如何：

- 使用 `/context` 和 `/compact` 了解 Copilot 如何管理对话上下文。
- 使用 `/model` 查看可用模型。
- 了解 `/share` 如何导出或共享会话。
- 探索用于并行工作、工作树和委派给 cloud agent 的可选命令。

## 场景

你已经掌握了核心 CLI 工作流。接下来了解一些附加能力，包括上下文管理、模型切换、会话共享，以及可选的 [Copilot cloud agent][about-cloud-agent]委派。

## 探索 Copilot CLI 上下文

处理大型或复杂任务时，模型可能接近上下文窗口的上限。Copilot CLI 会在需要时自动压缩对话；你也可以使用斜杠命令自行检查或压缩。

1. 返回 Codespace；如果尚未打开，则从存储库根目录启动 Copilot CLI。
2. 输入：

   ```plaintext
   /context
   ```

3. 查看模型、当前令牌用量，以及系统指令、工具、消息和剩余空间如何划分上下文。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context` 并比较结果。如果对话本来就很短，变化可能不明显。

> [!NOTE]
> 上下文窗口填满时，Copilot CLI 会自动压缩上下文。需要自行选择压缩时机时使用 `/compact`；切换到无关任务并希望重新开始对话时使用 `/clear` 或 `/new`。

## 选择模型

不同模型擅长处理不同任务，开发人员也可能有不同偏好。Copilot CLI 可以列出并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 查看可用模型和使用信息。
3. 保留当前模型、选择其他模型，或按 <kbd>Esc</kbd> 关闭列表。

## 共享会话

团队协作和分享经验有助于每个人更好地使用 AI 工具。`/share` 可以将会话导出为 Markdown 或 HTML 文件、创建可分享链接或发布 GitHub gist。

1. 输入 `/help`，查看已安装版本中 `/share` 支持的选项。
2. 如果需要共享此会话，请选择适合的目标，例如使用 `/share file` 导出本地 Markdown 文件。
3. 在发送或发布之前审查导出的内容。会话导出可能包含提示词、响应和项目详细信息。

发布链接或 gist 为可选操作。不要发布团队无意共享的存储库或对话内容。

## 可选：横向扩展或委派

核心研讨会内容到此结束。Copilot CLI 还提供适用于大型任务的命令：

- `/fleet` 可将独立子任务分配给多个子智能体并行运行。
- `/worktree` 可为独立任务创建隔离的 Git 工作树。
- `/delegate` 可将任务发送给异步工作的 Copilot cloud agent；该智能体可能会创建拉取请求。

这些命令为可选功能，因为它们可能创建额外的工作树或远程工作。尝试前请先启动范围明确的新任务，并通过常规工作流审查结果。如果希望深入了解异步智能体工作，请继续学习 [cloud agent 工作坊][cloud-workshop]。

## 总结与后续步骤

在 Copilot CLI 中使用斜杠命令，可以配置工具、共享会话并查看后台运行情况。本课中你：

- 使用了 `/context` 和 `/compact`，了解 Copilot 如何管理对话上下文。
- 使用了 `/model`，了解可用模型。
- 学习了 `/share` 如何导出或共享会话。
- 探索了用于并行工作、工作树和委派给 cloud agent 的可选命令。

Copilot CLI 还有更多斜杠命令等待你探索！接下来，[回顾所学内容并了解继续学习的方向][next-lesson]，完成本次学习之旅。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 上下文管理][context-management]
- [关于 Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
