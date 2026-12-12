---
title: "第 3 课 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 确定方案，使用 Autopilot 根据议题构建筛选功能，并使用 Interactive 模式审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们已在项目中添加了一项小功能，但更复杂的更改需要更完善的流程。GitHub Copilot CLI 能够融入组织现有的流程，帮助团队以合适的方法构建所需内容。在本课及后续课程中，你将遵循典型的智能体驱动开发流程：先从议题生成新功能，确认代码有效且功能行为符合预期，最后成功合并。

> [!NOTE]
> 后续功能工作流中会沿用同一个对话和分支。通常，不同类型的文件会使用不同分支或 PR，但这里会采取简化方式，以便专注核心概念。

本课将介绍如何：

- 从 GitHub议题启动新的 Copilot 对话。
- 在 Plan 模式中定义需求。
- 使用 Autopilot 模式实现新功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

继续完成该功能时，你将更新存储库指令、自定义现有的 `quality-checks` 技能、添加 MCP验证、创建 QA 智能体，并创建功能 PR。

## 场景

Tailspin Toys 的游戏目录不断扩充，访客需要按类别和发行商筛选游戏。待办议题已经描述功能，但类别组合方式等细节需要在编码前达成共识。你将使用 Plan 模式确定这些决策，再授权 Autopilot 在明确范围内实现功能。

## 背景

AI 编码智能体进入开发流程不会改变基本原则，反而会让这些原则更加重要。大多数开发人员遵循类似以下流程：

1. 从描述待办工作的议题开始。
2. 制定需要构建的计划。
3. 构建并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求 (PR)。
7. 代码通过审查且持续集成流程成功后，合并代码。

> [!NOTE]
> 具体流程会因团队和组织而异，但大多数都是以上主题的变体。

坚持这种标准方法，可确保 AI 生成的代码满足要求，并经历与手写代码相同的审查流程。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>循环切换模式：

- **Interactive**：你与智能体协同工作。智能体提出更改并等待输入后再继续。
- **Plan**：智能体先创建计划，但不能编辑项目文件。
- **Autopilot**：智能体自主工作，包括编写代码、运行测试和迭代，直至任务完成。

先在 Plan 模式中启动并审查计划，再使用 Autopilot 实现。

## 从议题开始

开始筛选功能前，请返回 Codespace，并确认存储库和终端已准备就绪。

1. 返回 Codespace；如果已停止，请先重新启动。
2. 确认星级评分 PR 已合并。
3. 如果终端未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，再为筛选功能创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd>两次打开 **Issues** 标签页。
7. 按 <kbd>A</kbd>显示所有议题。
8. 使用方向键选择标题为 **Allow users to filter games by category and publisher** 的议题。
9. 按 <kbd>C</kbd>将议题添加到提示词，并返回 **Session** 标签页。

此时，提示词开头会显示 `#7`（或相近编号）。使用 `#`可将 GitHub议题或拉取请求 (PR) 引入上下文。

## 规划筛选功能

规划可以让你在交给 Copilot 前明确实现功能或执行任务的方法。对于复杂工作，花一点时间制定计划通常是好做法。接下来切换到 Plan 模式，请 Copilot 创建计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换到 Plan 模式。确认提示符下方的模式指示器显示 **Plan**。
2. 在已添加议题引用后，输入以下提示词：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 开始构建计划！它会先探索项目，再确定最佳方法。

3. Copilot 可能会询问筛选能力应如何工作。根据你的偏好回答；此处没有固定答案。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动并审查计划。
6. 如果计划的某些部分不符合你的决策，请要求 Copilot 修改。

## 批准 Autopilot

计划已经编写并审查完毕，现在可以开始实现。让 Copilot 使用 Autopilot 完成工作。

Autopilot 会迭代解决问题，直至它认为任务已经完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或已安装版本中含义相近的选项。
2. 确认提示符下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 按既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准后可能立即开始实现，因此应先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决环境问题，再认为检查已完成。

## 审查并验证实现

代码生成后，应在合并前审查，就像审查任何其他代码一样。接下来审查代码并运行站点，确认一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`并检查筛选实现及测试。
3. 对照议题以及规划期间的决策比较结果。
4. 代码审查完成后，按 <kbd>Esc</kbd>退出差异视图。
5. 审查项目检查的输出，并请 Copilot解决任何失败项。

## 探索新功能

代码看起来没问题，但能否运行？像之前一样启动应用，并通过 Codespaces 转发的端口打开站点。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试类别筛选、发行商筛选以及计划中确定的组合筛选。
4. 确认重置和空结果行为符合议题及你的决策。
5. 返回 Codespace，并请 Copilot停止其启动的开发服务器。

## 总结与后续步骤

你已使用不同对话模式构建并审查了一项功能。本课中你：

- 从 GitHub议题启动了新的 Copilot 对话。
- 在 Plan 模式中定义了需求。
- 使用 Autopilot 模式实现了新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来，深入了解代码生成方式，并确保代码遵循已记录的实践：[使用自定义指令][next-lesson]。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
