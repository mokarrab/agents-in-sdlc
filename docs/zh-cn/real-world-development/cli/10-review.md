---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 CLI 工作流、星级评分和筛选功能两次里程碑，以及可复用的质量实践，再探索更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已在一套连续的 Tailspin Toys 工作流中使用 GitHub Copilot CLI。具体而言，你：

- 安装并验证了 Copilot CLI，然后从代码库创建了聚焦的智能体会话。
- 通过 `/diff` 审查星级评分更改，并将第一个拉取请求合入 `main`。
- 从筛选功能议题启动会话，在 Plan 模式中确定方案，在 Autopilot 模式中构建，再在 Interactive 模式中审查。
- 更新了存储库指令，自定义了现有的 `quality-checks` 技能，并用它运行 lint、单元测试和类型检查。
- 添加了 Playwright MCP服务器，并在真实浏览器中验证筛选行为。
- 创建了专门的 QA 智能体，用需求、覆盖范围、技能输出和浏览器证据评估更改。
- 审查了筛选功能的完整差异，并创建第二个拉取请求。
- 在可选练习中探索了斜杠命令、上下文、模型、会话共享、工作树和异步委派。

## 交付的内容

本研讨会包含两个 PR里程碑，各自都从更新后的 `main` 创建独立分支：

1. **星级评分**：在游戏卡片上显示现有的 `starRating`，并明确处理未评分状态。
2. **筛选功能及质量工作流**：实现筛选功能，更新并应用指令，自定义质量检查，创建 QA 智能体，并包含相关测试。

从规划筛选功能到创建 PR，你一直沿用同一分支和相应的会话工作流。为简化研讨会步骤，你将筛选功能与质量工作流合并到一个 PR 中。

## 不同类型的验证

你通过自动化测试、手动浏览器检查以及 Copilot 使用 MCP 进行的浏览器探索等多种方式验证了代码。`quality-checks` 技能运行 lint、单元测试和类型检查，并按指定格式报告结果。创建 PR 前，QA 会将这些结果与需求和测试覆盖范围的审查结合起来。

新增测试应填补真实的验证缺口；不需要新增测试的 QA 棡查仍可能完全正确。缺少工具、跳过检查和失败都属于需要明确报告的阻塞项，不应被视为通过。合并前应审查代码和证据，并在改动后更新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响其工作。在本研讨会中，你更新了指令、自定义了技能、创建了 QA 智能体，并配置了 MCP服务器。应在不同会话中复用这些自定义内容，并随团队需求变化进行调整。指令规定标准，技能描述可重复执行的任务，自定义智能体定义专门角色，MCP服务器连接外部工具。

根据任务选择合适的**模式和模型**。使用 **Plan** 在构建前梳理方案，使用 **Interactive** 配合范围明确的改动，仅对边界清晰且彼此隔离的任务使用 **Autopilot**。日常编辑可选择更快的模型，复杂工作可选择推理能力更强的模型并提高推理强度。

上下文与基础设施同样重要。清楚说明要构建*什么*、*为什么*构建以及*如何*构建，会显著改善输出。通过 `/context` 了解当前上下文；不再需要时使用 `/compact` 或 `/clear`；切换到不相关任务时使用 `/new`。

## 更多探索内容

你已经掌握核心工作流。以下内容值得继续探索：

- 斜杠命令：使用 `/help` 查看已安装版本支持的其他命令。
- 会话共享：使用 `/share` 导出或共享会话，发布前先审查可能包含的提示词和项目细节。
- 工作树：使用 `/worktree` 隔离独立任务，并在合并前审查结果。
- 异步委派：使用 `/delegate` 将范围明确的任务交给 Copilot cloud agent。

如果希望深入了解异步智能体工作，请继续学习 [cloud agent 工作坊][cloud-workshop]。

## 后续步骤

熟练使用任何工具的关键是持续实践。将 Copilot CLI 用于生产代码、业余项目，或构思已久却一直没有动手的小应用。与团队分享经验，也向团队学习。始终继续探索文档。

要了解 GitHub Copilot 生态系统的更多内容，请查看 [VS Code 学习路径][vscode-harness]、[Copilot app 学习路径][app-harness] 和 [cloud agent 学习路径][cloud-harness]。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 上下文管理][context-management]
- [关于 Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../9-cli-power-tools/
[vscode-harness]: ../../vscode/
[app-harness]: ../../app/
[cloud-harness]: ../../cloud/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
