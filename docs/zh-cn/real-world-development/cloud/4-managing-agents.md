---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前面的练习中，你要求 Copilot cloud agent处理三项独立任务，分别用于改善用户体验和添加功能。虽然 cloud agent可以异步、自主管理任务，但监控这些任务仍然很重要。

GitHub.com上的[智能体页面][agents-page]等工具可帮助你管理分配给 cloud agent的任务。在此 Mission control中，可以查看所有存在开放拉取请求 (PR)的智能体任务，浏览已执行操作，甚至引导进行中的会话。

本课将介绍如何：

- 浏览智能体页面以监控 cloud agent任务。
- 引导进行中的会话以请求其他功能。

## 场景

分配智能体创建高对比度模式后，团队认为此时也适合添加浅色模式。既然已经在更新站点样式并添加切换功能，自然应同时实现浅色模式。你希望引导智能体，使其同时添加浅色模式和高对比度模式。

## 查看 Copilot cloud agent任务

查看当前分配给 Copilot cloud agent的所有任务状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 注意主面板和左侧面板中的任务列表；应能看到已分配给 Copilot的任务，包括：
    - 更新代码库文档。
    - 为修改游戏数据生成 API。
    - 为网站添加高对比度模式。
3. 选择其中一个正在运行的任务，审查 Copilot已执行的操作。这些操作可能包括：
    - 从存储库检出代码。
    - 为 Copilot创建工作环境。
    - 设置 MCP服务器。
    - 执行完成任务所需的各步骤。

> [!NOTE]
> 列出的具体步骤取决于 Copilot的工作状态及所采用的方法。

4. 注意右侧出现的拉取请求 (PR)面板，可用于查看 PR及已更改的文件。

## 引导 cloud agent

既然已经看到正在进行的任务，接下来请 Copilot在实现高对比度模式的同时添加浅色模式切换。

1. 选择与添加高对比度模式相关的会话。标题会因 Copilot使用的名称及当前工作状态而异。

    ![Mission control中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直至它表示已完成设置并开始工作。看到类似以下的消息时，即表示已进入工作阶段。
3. 在 **Steer active session while Copilot is working**对话框中输入以下提示词：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的 cloud agent任务，以及突出显示的引导进行中会话对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd>发送提示词。
5. 注意 Copilot如何确认提示词并将其纳入工作流程。

## 让 Copilot完成工作

与之前一样，Copilot会继续处理更新后的任务！发送消息后，它会先完成当前步骤，再将新请求纳入流程。

与之前一样，此过程需要几分钟，可利用这段时间回顾迄今学到的内容。

## 总结与后续步骤

本课介绍了 Copilot智能体页面，即监控和引导 GitHub Copilot cloud agent任务的中央枢纽。通过此 Mission control，可跟踪所有进行中和已完成任务，审查执行工作，并重定向进行中的任务以调整范围或提供更多指导。

你已了解：

- 如何使用 Mission control和智能体页面监控 cloud agent任务。
- 如何重定向进行中的会话以请求其他功能。

Copilot正在完成无障碍功能的工作，接下来将注意力转向[迭代审查 Copilot创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
