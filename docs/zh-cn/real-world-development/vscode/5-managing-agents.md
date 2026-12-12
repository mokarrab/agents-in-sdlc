---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

将 GitHub Copilot置于智能体模式后，它会自主探索代码库、提出更改、编辑文件并运行命令。由于这些工作正在你的机器上实时发生，VS Code中的 Copilot Chat会即时显示每次工具调用和文件编辑。你可以内联审查每处差异，接受或拒绝单个更改，并通过后续提示词引导对话，以在不离开编辑器的情况下完善或扩展工作。

本练习将介绍如何：

- 实时监控无障碍智能体的工作。
- 审查并接受提议的文件编辑。
- 在会话中途引导智能体，在高对比度模式旁添加浅色模式切换。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义智能体正在实现高对比度模式。工作进行期间，设计团队提出了附加需求：希望添加浅色模式切换，以便不喜欢默认深色主题的用户使用。无需从头启动新对话，可继续引导现有会话扩展功能。

## 监控 Copilot的进度

Copilot Chat视图会实时显示智能体执行的每一步，包括探索的文件、运行的命令和提议的编辑。每处文件编辑都会以内联方式显示差异，并提供 **Keep** / **Undo**控件。

1. 返回练习 4中的 Copilot Chat视图。
2. 智能体工作时，滚动查看聊天中的工具调用；可以看到读取、编辑和终端命令。
3. 智能体提议文件编辑时，差异会内联显示：
    - 选择 **Keep**接受更改。
    - 选择 **Undo**撤销更改，让智能体重新尝试。
4. 可打开聊天顶部的 **Files changed**指示器，查看本次会话中智能体修改的完整工作集。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），智能体会暂停并显示 **Allow**提示。请只批准你认可的命令。

5. 等待智能体完成高对比度模式实现，应能看到总结所作更改的最终消息。

## 引导智能体添加浅色模式

高对比度模式已就位后，继续使用同一对话添加浅色模式切换。由于保留同一聊天会话，智能体会保留之前工作的全部上下文，包括修改的组件、使用的样式方式和设置的本地存储模式。

1. 在 Copilot Chat输入框中发送以下后续提示词：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 智能体会从当前进度继续，查看已修改的内容并为浅色模式提出新增更改。
3. 与审查高对比度模式一样，逐一审查新增编辑。对每个差异使用 **Keep**或 **Undo**。
4. 如果智能体朝你不希望的方向修改，例如尝试以不符合预期的方式重构切换 UI，可选择聊天输入框旁的 **Stop**按钮停止，并发送澄清性的后续消息。

> [!TIP]
> 引导进行中的会话比从头重来更快。可使用后续提示词请求调整（例如“简化 CSS，使用 CSS变量而不是重复选择器”）、纠正方向（例如“不添加第三个切换，将浅色模式集成到现有设置面板中”），或扩展范围（例如“同时为两个切换添加键盘快捷键”）。

## 审查工作集

提交工作前，快速检查智能体修改的所有内容。

1. 在 VS Code中打开 **Source Control**视图。
2. 审查完整的已更改文件列表，应能看到 Astro组件、样式及相关测试的更新。
3. 打开几个已更改的文件并浏览差异。确认自定义智能体要求的无障碍模式已体现，包括 ARIA属性、键盘导航、语义化 HTML以及通过本地存储持久化。
4. 满意后，在 Source Control面板中暂存并提交更改；将在[下一课][next-lesson]发布。

## 总结与后续步骤

你已使用 Copilot Chat智能体模式监控并引导进行中的会话：审查每处文件编辑，接受或拒绝更改，并通过后续提示词在不丢失上下文的情况下扩展工作。

本课中你已了解：

- 实时监控智能体的工作。
- 接受或拒绝单个文件编辑。
- 使用后续提示词在会话中途引导智能体。

在[下一课][next-lesson]中，将把无障碍工作作为拉取请求发布，并审查本地自定义智能体在实验中生成的更改。

## 资源

- [VS Code中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
