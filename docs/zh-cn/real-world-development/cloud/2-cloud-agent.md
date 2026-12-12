---
title: "练习 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎没有组织完全没有技术债务。问题可能包括未解决的安全问题、需要更新的遗留代码，或因没有时间实现而长期搁置在待办事项中的功能请求。GitHub Copilot cloud agent旨在执行更新代码、添加功能等任务，而且是以自主方式完成。智能体完成工作后，会生成供人类开发人员审查的草稿 PR。这样可以卸载繁琐任务、加快开发流程，并让开发人员专注于更宏观的工作。

使用 Copilot cloud agent时，你将探索：

- 自定义代码生成环境。
- 确保操作安全。
- 明确限定任务范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 希望处理一些技术债务。最初创建网站第一版的承包商留下了不理想的文档，实际上文档几乎完全缺失。团队希望先在应用中所有导出函数上添加 TSDoc文档注释。

此外，设计团队也准备改善游戏发现体验，希望每款游戏的详情页显示相关游戏，也就是同一类别下的其他游戏，方便访客继续浏览。团队暂时不要求完整实现，只需要能用于用户体验验收测试的版本。该功能目前是阻塞项，但还有其他优先级更高的议题。

这两项都是很容易被延后的任务，也很适合分配给 Copilot cloud agent。cloud agent会异步处理任务，让开发人员先处理其他工作，完成后再回来审查 Copilot的工作并确认结果符合预期。

## GitHub Copilot cloud agent 简介

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以在后台执行任务，方式与人类开发人员类似。与人类协作一样，云智能体可通过多种方式工作，例如[将 GitHub议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot会创建草稿拉取请求跟踪进度、设置环境并开始处理任务。任务运行期间或完成后，你都可以查看 Copilot的会话。解决方案准备好供你审查时，Copilot会在拉取请求中提及你！

## 明确限定指令范围的重要性

GitHub Copilot中没有魔法，也不能跳过思考。即使看似简单的操作，在深入分析后也可能很复杂，因此[为 Copilot cloud agent限定任务范围时应谨慎][cloud-agent-best-practices]。应像与 AI结对程序员协作一样分阶段工作、学习、实验并随时调整。生成式 AI不会改变软件开发的基本原理。

## 本存储库中的自定义指令

前面的练习已介绍自定义指令及其对 Copilot的引导作用。如果已完成自定义指令实践，你已经看到 `.github/copilot-instructions.md`的效果；否则，现在可以快速查看。将工作分配给 Copilot cloud agent前，请只读查看存储库中已有的指令文件，以便稍后观察其效果。

在存储库的 GitHub网页界面或正在运行的 codespace中打开以下文件：

- `.github/copilot-instructions.md`：审查 **Code standards**部分，尤其是 TypeScript约定和 TSDoc文档注释的要求。
- `.github/instructions/unit-tests.instructions.md`：注意限定这些指令适用于 `**/*.test.ts`文件的 `applyTo`frontmatter。

下一节将 `Code lacks documentation`议题分配给 cloud agent时，观察生成的拉取请求中的 TSDoc文档注释、TypeScript约定和注释头部；这些内容都来自指令文件。后面的练习审查 PR时会再次说明。

## 为 Copilot cloud agent设置开发环境

无论由谁编写代码，开发工作通常都需要特定环境，并运行一些设置脚本，确保环境处于可用状态。将任务分配给 Copilot时也是如此，Copilot采用与软件工程师相似的方式执行任务。

cloud agent使用 [GitHub Actions][github-actions]创建工作环境。可通过位于 `.github/workflows/copilot-setup-steps.yml`的[专用设置工作流][setup-workflow]自定义环境，使 Copilot开始工作前先运行所需准备步骤。实验已预先配置该环境，以保证工作坊流程顺畅，并提供学习机会。它确保 Copilot能够访问 Node.js、项目依赖项、用于端到端测试的浏览器二进制文件，以及为单个 Astro应用迁移并初始化的 SQLite数据库：

```yaml
name: "Copilot Setup Steps"

# 可在存储库的“Actions”标签页中测试这些设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限设置为步骤所需的最低权限。Copilot的操作会使用其自身令牌。
    permissions:
      # 如果设置步骤中需要克隆存储库，例如安装依赖项，请授予 `contents: read`权限。如果设置步骤不克隆存储库，Copilot会在步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端 / 应用设置 - Node.js（整个应用现已使用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并初始化本地 SQLite数据库，以便构建和测试拥有数据。
      - name: Set up the database
        run: npm run db:setup
```

该文件看起来和其他 GitHub工作流相似，但有几个关键点：

- 它包含名为 `copilot-setup-steps`的单个作业。Copilot开始处理拉取请求前，GitHub Actions会执行此作业。
- `workflow_dispatch`触发器允许你从存储库的 **Actions**标签页手动运行工作流。这有助于测试工作流能否成功运行，而不必等待 Copilot运行它。

## 添加文档

大家都理解文档的重要性，但大多数项目要么文档过期，要么完全缺失。这类技术债务常常得不到处理，既会降低生产力，也会让维护代码库或让新开发人员融入团队变得更加困难。幸运的是，Copilot擅长创建文档，适合分配给 Copilot cloud agent。它会在后台生成所需文档；后面的练习将审查其工作。

1. 在新浏览器标签页中打开 github.com上的存储库。
2. 选择 **Issues**标签页。
3. 选择 **New issue**打开新议题对话框。
4. 选择 **Blank issue**创建议题。
5. 将标题设为 `Code lacks documentation`。
6. 将说明设为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create**创建议题。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。

  ![将 Copilot分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

  ![Copilot 分配详情](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests**标签页。
11. 打开新生成的拉取请求 (PR)，标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中没有新 PR，请稍等片刻再刷新浏览器。
12. 几分钟后，Copilot应已创建待办事项列表。

> [!NOTE]
> Copilot的待办事项列表可能需要几分钟才会显示。它正在创建环境（运行前述工作流）、分析项目，并确定解决问题的最佳方法。

13. 审查列表及将要完成的任务。
14. 在拉取请求时间线中向下滚动，应会看到 Copilot已开始处理议题的更新。
15. 选择 **View session**。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 如果看不到最新状态提示，可刷新页面。

16. 注意可以滚动查看实时会话，以及 Copilot如何解决问题，包括探索代码、理解现状、暂停思考并决定适当方案，还包括创建代码。

此过程可能需要几分钟。Copilot cloud agent的主要目标之一是异步执行任务，让你专注于其他工作。接下来将利用这一特性：一方面分配另一项任务，另一方面开始编写代码，为应用添加功能。

## 将相关游戏添加到游戏详情页

如前所述，Copilot cloud agent的一大优势是可以分担工作：你可以专注于一组任务，而它专注于另一组。为设计团队添加相关游戏区块未必耗时很久，但节省出的时间仍可用于其他任务。现在将它分配给 Copilot cloud agent！

1. 返回 github.com上的存储库。
2. 选择 **Issues**标签页。
3. 选择 **New issue**打开新议题对话框。
4. 选择 **Blank issue**使用空白模板。
5. 将标题设为：`Show related games on the game details page`
6. 将说明设为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **Create**创建议题。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。

  ![将 Copilot分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

片刻之后，议题的第一条评论旁会出现一组眼睛表情 👀，表示 Copilot正在处理！

![Copilot使用眼睛表情表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot现在正在认真处理你的第二项请求！Copilot cloud agent的工作方式与软件工程师类似，不需要主动监控，完成后再审查即可。接下来将注意力转向创建和使用自定义智能体。

## 总结与后续步骤

本课探索了 [GitHub Copilot cloud agent][copilot-agents]。通过 cloud agent，可将议题异步分配给 Copilot执行。可以用它处理技术债务、创建新功能或迁移框架代码。

本课涵盖：

- 自定义代码生成环境。
- 确保操作安全。
- 明确限定议题范围的重要性。
- 将议题分配给 Copilot。

cloud agent在后台工作时，你可以转而创建和使用自定义智能体。[Copilot cloud agent还可使用 MCP服务器][cloud-agent-mcp]，并能读取前面练习中配置的自定义指令。

## 资源

- [关于 Copilot cloud agent][copilot-agents]
- [将 GitHub议题分配给 Copilot][assign-issue]
- [Copilot cloud agent设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
