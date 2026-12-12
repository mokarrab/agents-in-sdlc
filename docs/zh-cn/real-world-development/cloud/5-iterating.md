---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在本实验中，你已让 GitHub Copilot处理多个任务，以改善用户体验并添加功能，包括为代码添加文档、为设计团队构建相关游戏功能，以及实现高对比度和浅色模式切换等无障碍功能。接下来审查代码更改，并在必要时向 Copilot提供反馈以改进工作。

### 场景

生成式 AI不会改变软件设计和 DevOps的基本原理。我们始终应审查生成的代码，并按正常的 DevOps流程推进。基于这一点，先审查 GitHub Copilot为文档、相关游戏功能和无障碍功能生成的建议，再开放团队审查。

## 安全与 Copilot cloud agent

由于 Copilot cloud agent异步且无需人工监督地执行任务，系统设置了若干安全限制：

- Copilot对存储库只有读取权限，只能写入它用于代码的分支。
- cloud agent运行在 GitHub Actions中，并创建独立、临时的工作环境。
- 所有 GitHub Actions工作流都需要人工批准才能运行。
- 默认情况下，[对外部资源的访问受到限制][agent-firewall]，包括 MCP服务器。

## 审查生成的文档

先查看 GitHub Copilot cloud agent生成的第一个拉取请求 (PR)，即为代码添加文档。使用 github.com上的标准 PR界面完成此任务。

> [!NOTE]
> 查看 PR时可能会看到 Copilot被防火墙阻止的警告。这是预期行为，因为 Copilot默认只能有限访问外部资源，包括外部 MCP服务器。如需，可以[自定义或禁用 Copilot cloud agent防火墙][agent-firewall]。

1. 返回 github.com上的存储库。
2. 选择 **Pull Requests**打开拉取请求列表。
3. 打开标题类似于 **Add missing documentation**或更完善标题的拉取请求。

> [!NOTE]
> 如果 Copilot仍在处理任务，PR会包含 **[WIP]**标记。此时请等待 Copilot完成，可能需要几分钟。

4. PR准备就绪后，选择 **Files changed**标签页并审查更改。

    ![Files changed 标签页](../../../_images/shared-pr-files-changed.png)

5. 查看更新后的代码，其中应包含新创建的 TSDoc文档注释和其他文档。具体更改可能有所不同。

   检查时应留意 TSDoc文档注释、TypeScript约定和文件注释头部；这些内容来自练习 2开始时审查的自定义指令文件。

6. 更新内容审查无误后，返回 **Conversation**标签页并向下滚动。
7. 应能看到某些工作流正在等待批准。
8. 如果工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流会进入 PR检查队列。正常情况下，单个 Astro应用的项目检查应能通过，整个过程可能需要几分钟。

## 向 GitHub Copilot请求更改

在 PR中与 Copilot协作不只是一条单向流程。也可像提及团队其他成员一样，在 PR的评论或代码行内评论中提及 Copilot；Copilot会启动新会话处理反馈。由于结果具有非确定性，无法给出固定提示词。可请求 Copilot更新的内容包括：

- 在每个代码文件顶部添加简要说明用途的注释头部。
- 在 TypeScript 和 Astro文件中添加 TSDoc文档注释。
- 创建 README，说明 Astro应用的结构。

1. 添加一条评论，请求修改生成的文档，并像提及其他用户一样使用 **@copilot**提及智能体。可使用上述建议之一，或提出其他希望在代码库中看到的文档改进。
2. 选择 **View Session**查看 Copilot执行工作。注意它会启动新会话进行更新。
3. 可选择 **Back to pull request**返回拉取请求。

    ![返回拉取请求](../../../_images/ex7-back-to-pr.png)

4. Copilot完成更改后，PR中会出现新提交。
5. 选择 **Files changed**标签页审查更改。

可继续迭代，直至满意。满意后，将 PR从草稿状态转换为就绪状态，并合并到 `main`分支。

![将 PR转换为就绪状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

下面回到 Copilot为解决游戏详情页显示相关游戏议题而生成的 PR。

1. 在 GitHub.com上返回存储库。
2. 选择 **Pull Requests**标签页。
3. 选择标题类似于 **Show related games on the game details page**或更完善标题的 PR。
4. 选择 **Files changed**标签页审查生成的代码。
5. 更新审查无误后，返回 **Conversation**标签页并向下滚动。
6. 应能看到某些工作流正在等待批准。
7. 如果工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 工作流会进入 PR检查队列。正常情况下，单个 Astro应用的项目检查应能通过，整个过程可能需要几分钟。
9. **可选：**可在 Codespace中切换到该分支，手动测试相关游戏功能。打开 Codespace和终端，并运行以下命令（将 `<branch-name>`替换为 Copilot创建的分支名，例如 `copilot/fix-8`）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot已构建相关游戏功能！与之前一样，可与 Copilot cloud agent迭代请求更新。例如，可以要求调整显示的相关游戏数量，或确保添加注释头部和 TSDoc文档注释（请注意，此议题分配时，你尚未更新自定义指令！）。与之前一样，可在 **Conversation**标签页添加评论提出请求，Copilot会启动新会话。

## 审查无障碍功能

最后审查使用自定义无障碍智能体实现的功能。该 PR应同时包含练习 3中分配的高对比度模式，以及练习 4在 Mission control中请求的浅色模式。

1. 在 GitHub.com上返回存储库。
2. 选择 **Pull Requests**标签页。
3. 选择标题类似于 **Add high contrast mode to website**或更完善标题的 PR。

> [!NOTE]
> 如果 Copilot仍在处理任务，拉取请求会包含 **[WIP]**标记。此时请等待 Copilot完成，可能需要几分钟。

4. 选择 **Files changed**标签页审查生成的代码。
5. 特别审查以下实现：
   - 用于切换模式的切换界面组件
   - 用于持久保存用户偏好的本地存储
   - 高对比度和浅色模式的 CSS或样式更改
   - 无障碍属性（ARIA标签、键盘导航等）
   - 管理模式切换的 JavaScript/TypeScript代码

6. 更新审查无误后，返回 **Conversation**标签页并向下滚动。
7. 应能看到某些工作流正在等待批准。
8. 如果工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流会进入 PR检查队列。正常情况下，单个 Astro应用的项目检查应能通过，整个过程可能需要几分钟。
10. **可选：**可切换到此分支，在 Codespace中手动测试无障碍功能。打开 Codespace和终端，并运行以下命令（将 `<branch-name>`替换为 Copilot创建的分支名）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，在浏览器中测试高对比度和浅色模式切换，确认它们能正常工作，并在页面重新加载后继续保持。

无障碍自定义智能体已帮助引导 Copilot按照无障碍最佳实践实现这些功能。如果发现无障碍问题或改进空间，可像在之前的 PR中一样，在评论中提及 **@copilot**请求更新。

## 可选练习：继续委派

能够将真实待办事项交给 cloud agent并转向其他工作时，它的效果最好。养成习惯后，可在存储库中再创建几个议题并分配给 Copilot。示例包括：

- 在游戏详情页创建支持者兴趣表单。
- 在游戏列表页实现分页。
- 为数据访问助手添加输入验证和错误处理。

## 总结

你已完成 cloud agent学习路径。在这些课程中，你：

- **检查了本存储库提供的自定义指令文件**，了解它们如何影响 cloud agent的输出。
- **将议题分配给 Copilot cloud agent**，观察其设置环境、制定计划并异步执行。
- **创建并使用了无障碍自定义智能体**，添加高对比度和浅色模式切换。
- **使用 Copilot智能体页面作为 Mission control**，监控并在执行期间引导无障碍会话。
- **审查并迭代了 cloud agent的拉取请求**，通过提及 `@copilot`请求更改并批准工作流。

## 回顾与后续步骤

你已完成 cloud agent学习路径。如果希望继续探索，其他学习路径可以补充此处所练习的内容：

- 🖥️ **[VS Code学习路径](../../vscode/)**：直接在 IDE中探索 Copilot Chat智能体模式和 MCP集成。
- 💻 **[CLI学习路径](../../cli/)**：使用 Plan 和 Autopilot模式、智能体技能、QA自定义智能体、Playwright MCP和 Agent Merge，从终端交付两个已审查的更改，并可通过可选 `/delegate`桥接到 cloud agent。

在自己的存储库中，可尝试以下后续任务：

- 将重构或测试覆盖率议题分配给 cloud agent。
- 为其他领域创建自定义智能体。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot智能体][copilot-agents]
- [将 GitHub议题分配给 Copilot][assign-issue]
- [Copilot cloud agent设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot cloud agent防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
