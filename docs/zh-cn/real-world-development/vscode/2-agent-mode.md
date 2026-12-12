---
title: "练习 2 - 使用 Copilot 智能体模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

应用中即使是最简单的更新，通常也需要修改多个文件并执行测试。开发人员通常需要找出所有相关文件、进行修改、运行测试、调试、确定遗漏的文件，再继续更新，流程会不断重复。

这正是 Copilot智能体模式的用途。

Copilot智能体模式在 IDE中更自主地工作。它与开发人员的工作方式相似：先探索现有项目结构，执行必要更新，运行测试等任务，并自动修复发现的问题。接下来了解如何使用智能体模式为站点添加新功能。

> [!NOTE]
> 虽然名称相似，智能体模式和 cloud agent面向两种不同体验。智能体模式在 IDE中执行任务，可快速反馈和交互；cloud agent是异构的同行程序员，通过议题和拉取请求异步协作。

本练习将学习：

- Copilot智能体模式如何探索项目、定位相关文件并协调更改。
- GitHub Copilot智能体模式如何跨用户界面和数据层实现新功能。
- 如何在合并到代码库前审查 Copilot智能体模式生成的更改和测试。

## 场景

随着游戏列表不断扩大，用户需要按类别和发行商筛选。上一练习已添加发布者助手，现在将使用 Copilot智能体模式完成剩余的数据层、UI和测试工作。

## 运行 Tailspin Toys网站

修改前，先探索 Tailspin Toys网站并了解当前功能。

该网站是一个以开发者为主题的桌面游戏众筹平台，允许用户查看游戏列表并显示游戏详情。网站是单个 Astro应用，构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM直接在 frontmatter中查询本地 SQLite数据库；没有独立后端 API或客户端 UI框架。可复用的数据访问助手位于 `src/lib/`，交互则通过使用标准 DOM API的少量作用域限定 Astro `<script>`实现。

### 启动网站

为简化运行，项目提供了 `npm run dev`任务，可启动单个 Astro开发服务器。在 GitHub Codespace中按以下步骤运行：

1. 返回 codespace。上一练习后应已返回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）在 Codespace中打开新终端。
3. 为筛选功能创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro开发服务器准备就绪后，应看到类似以下横幅：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果出现对话框提示打开 `http://localhost:4321`，请选择 **x**关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择终端中的 Astro服务器地址 `http://localhost:4321`，即可打开网站。

> [!NOTE]
> 在 Codespace中，选择终端中的 localhost链接会自动重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是指向托管网页服务器的 Codespace私有隧道。

### 探索网站

网站运行后，可探索其功能。主要功能包括：

- **主页**：显示带标题、图片和说明的桌面游戏列表。
- **游戏详情页**：选择游戏后进入详情页，可查看标题、说明、发行商和类别等信息。

## 使用 Copilot探索待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，请返回 codespace，打开 Copilot Chat面板并选择 **New Chat**以开始干净的对话。模式和模型选择因练习而异，后续步骤会说明。

网站初始实现已可运行，但我们希望添加更多功能。先从查看待办事项开始。从模板设置项目时，系统已自动创建议题待办事项；请 GitHub Copilot列出这些议题。

1. 在 Chat视图的智能体下拉菜单中选择 **Agent**。**Agent**智能体可自主规划并实现跨文件更改、运行终端命令和调用工具。

   ![显示 Chat视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并未表示偏好某个模型。编写工作坊时使用了 Claude Sonnet 4.5，因此示例包含该选择。希望收到的代码建议保持足够一致，以提供良好体验。但由于大语言模型具有概率性，建议可能与工作坊描述有所不同，属于正常现象。

> [!NOTE]
> 由于大语言模型具有概率性，Copilot使用的 MCP命令可能不同，但仍应能完成任务。

3. 在以下提示词中，请 Copilot查看 GitHub存储库中的议题待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**运行列出所有议题的命令。
5. 审查生成的议题列表。

注意 Copilot会根据对用户最有帮助的议题进行优先级排序。

## 审查指令文件

在启动智能体生成代码前，应先审查将用于提供上下文的指令文件。接下来使用[用户界面 (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)指令文件，其中包含如何为网站添加功能的上下文。

1. 在 codespace中打开 `.github/instructions/ui.instructions.md`。
2. 注意其中关于添加功能的总体指导，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍性原则。
   - 指向多种文件类型专门指令的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 指令文件可引用其他指令文件和项目中的文件。路径相对于指令文件的位置，可用于复用、拆分复杂指令并提供示例和模板。

## 实现筛选功能

要完成筛选功能，至少需要对应用进行三处修改：

- 在数据层（`src/lib/`）添加或完善剩余筛选逻辑。
- 为筛选行为添加或更新测试。
- 更新游戏列表页以引入筛选 UI。

合并到代码库前，测试必须运行且通过。Copilot智能体模式可以执行这些任务。接下来添加功能。

1. 可继续使用当前 Copilot对话，也可选择 **New Chat**开始新对话。
2. 选择 **Add Context**、**Instructions**，再选择 `ui`指令文件。

   ![显示选择 UI指令文件示例的截图](../../../_images/ex3-select-instructions-file.png)

3. 确保 Chat视图的智能体下拉菜单仍选择 **Agent**。

   ![显示 Chat视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 确保仍选择 **Claude Sonnet 4.5**模型。
5. 使用以下提示词，请 Copilot根据待办事项中的相关议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot如何先探索项目、定位与功能相关的文件。它会找到数据层助手、UI和测试，然后开始修改文件并运行测试。

   ![显示 Copilot探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot会执行探索项目、修改文件和运行测试等任务。根据任务复杂度和代码库规模，此过程可能需要几分钟。过程中可能会出现 **Keep**和 **Undo**按钮。Copilot完成后，可以对所有更改选择 **Keep**或 **Undo**，无需在工作进行时逐一操作。

7. 根据 Copilot提示，选择 **Continue**运行测试。

   ![显示 Copilot Chat窗格中确认运行测试对话框的截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能出现暂停，甚至看到测试失败。这是正常现象！Copilot会在代码生成和测试之间来回迭代，直至完成任务且未检测到错误。

   ![显示 Copilot智能体模式完整 Chat会话的截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 审查生成的代码，检查潜在问题。

> [!CAUTION]
> 始终应审查 Copilot或其他 AI工具生成的代码。

10. 返回正在运行的网站浏览器，探索新功能！
11. 确认一切正常并审查代码后，在 Copilot Chat窗口中选择 **Keep**。

## 总结与后续步骤

恭喜！本练习中，你了解了如何使用 GitHub Copilot智能体模式为 Tailspin Toys网站添加新能力。你学到了：

- GitHub Copilot智能体模式可跨用户界面和数据层实现新功能。
- Copilot智能体模式可探索项目、定位相关文件并协调更改。
- 合并到代码库前，应审查 Copilot智能体模式生成的更改和测试。

现在[使用 Playwright MCP服务器测试功能][next-lesson]并为它创建拉取请求。

### 奖励探索练习：实现分页

随着游戏列表不断扩大，需要启用分页。使用本练习所学技能，请 Copilot更新站点以实现分页。代码方面可考虑：

- 遵循现有最佳实践，包括使用现有指令文件。
- 确定分页实现方式，以及是允许用户选择页面大小还是固定页面大小。
- 编写提示词时，应提供必要指导，以生成符合需求的实现。
- 可能需要与 GitHub Copilot多次迭代、请求更改并补充上下文。这是使用 Copilot的常规工作流程！

## 资源

- [Copilot ask、edit 和 agent 模式：作用与适用场景][choose-mode]
- [VS Code中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
