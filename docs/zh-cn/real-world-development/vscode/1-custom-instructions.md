---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI时，上下文至关重要。如果任务必须以特定方式完成，或者 Copilot需要了解背景信息，就应确保这些上下文可被获取。向 Copilot提供特定上下文的方法有多种，其中关键方式是[指令文件][instruction-files]，它能指导代码生成。

本练习将介绍如何：

- 了解项目上下文、编码准则和文档标准如何通过存储库自定义指令及路径限定指令文件传递给 Copilot。
- 在当前指令下生成筛选功能的第一个数据切片（发布者助手）。
- 在 `.github/copilot-instructions.md`中添加新的存储库级标准。
- 重复相同提示词，观察生成代码如何采用新标准。
- 提交指令更新和筛选切片到 `main`，让 Copilot在下一练习中使用更新后的指导。

> [!CAUTION]
> 生成的代码可能不会完全符合设定标准。Copilot具有概率性。本练习的重点是观察更新指令后行为趋势的变化，而不是逐字符匹配输出。

## 指令文件

### 场景

作为一个优秀的开发团队，Tailspin Toys 为开发实践制定了一套准则和要求，包括：

- 数据层始终需要单元测试。
- 用户界面应采用深色模式并呈现现代风格。
- 应通过 TSDoc文档注释在代码中添加文档。
- 每个文件头部应添加说明文件用途的注释块。

通过指令文件，可确保 Copilot获得正确上下文，并按照上述实践执行任务。

### 自定义指令

自定义指令可向 Copilot提供上下文和偏好，帮助它理解编码风格和需求。借助此功能，可以引导 Copilot给出更相关的建议和代码片段；可以指定首选编码约定、库以及希望使用的注释类型。指令既可用于整个存储库，也可用于特定文件类型，以提供任务级上下文。

指令文件有两种：

- `.github/copilot-instructions.md`：每次向存储库中的 Copilot发出请求时都会发送的单个指令文件。该文件应包含适用于大多数聊天或 CLI请求的项目级信息，例如技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可用于特定任务或文件类型的指令文件，可为特定语言（如 TypeScript 或 Astro）或创建 UI组件、单元测试等任务提供指导。

> [!NOTE]
> 在 IDE中工作时，指令文件仅用于 Copilot Chat中的代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot cloud agent在生成代码时都会使用存储库级指令和带 `applyTo`frontmatter 的 `*.instructions.md`。
>
> 此外，Copilot支持[使用其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

创建指令文件的完整讨论超出本工作坊范围；示例项目展示了具有代表性的写法。总体而言：

- 将项目级指导（例如项目概述、项目结构和全局编码标准）集中在 `copilot-instructions.md`中。
- 使用 `*.instructions.md`为文件类型（例如单元测试、Astro组件、数据层）或特定任务提供明确指令。
- 使用自然语言保持指导清晰，并提供代码应当和不应当采用的示例。

创建指令文件没有唯一方式，使用 AI也没有唯一方式。通过实验，你会找到最适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot的项目都应维护完善的指令文件集合。浏览本项目时，你会看到用于多种任务的文件，包括 [UI更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot还可以帮助生成指令文件；不同交互界面方式不同，例如 VS Code中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI中的 `/init`。
>
> 想寻找模板或起点？可浏览 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索本项目中的自定义指令文件

花一点时间阅读此存储库提供的指令文件：它包含一个核心的 `copilot-instructions.md`，以及用于各类任务的 `*.instructions.md`集合。可在编辑器或 GitHub网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure**等部分。在 **Code standards**下查看嵌套的 **GitHub Actions Workflows**指导。这些内容适用于所有 Copilot交互。
3. 打开 `.github/instructions`文件夹并浏览。你会看到 Astro文件、Drizzle数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo`字段，它使用相对存储库根目录的 glob确定指令适用的文件。例如，匹配 `**/*.test.ts`的 TypeScript测试文件都会应用这些指令。
5. 查看本项目创建单元测试所需的专门指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md`并滚动到文件末尾。注意它链接到其他指令文件（例如 `unit-tests.instructions.md`）和项目中的现有文件。这样可以拆分大型指令集，并让 Copilot在生成代码时参考具体示例；其中的路径相对于指令文件，而不是存储库根目录。

> [!NOTE]
> `copilot-instructions.md`中的 **Code formatting requirements**说明了项目编码标准，但尚未要求代码内文档。下一步将添加 TSDoc文档注释和文件注释头部规则。

## 为更改创建分支

现在遵循最佳实践，为更改创建分支。

1. 从上一练习返回 codespace。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，请返回 codespace，打开 Copilot Chat面板并选择 **New Chat**以开始干净的对话。模式和模型选择因练习而异，后续步骤会在需要时说明。

要了解自定义指令的影响，请先在现有指令下发送提示词。稍后更新指令并重新发送相同提示词，以观察差异。

1. 关闭上一练习打开的编辑器标签页，让 Copilot只获取所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot知道助手应放在哪里。
3. 在 Chat视图的智能体下拉菜单中选择 **Agent**，以让 Copilot应用文件更改。

   ![显示 Chat视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot会探索项目并应用代码更新，通常涉及助手文件及其测试。
6. 注意提议的助手是一个类型化函数，它以 `db`客户端作为第一个参数，并返回类型化的发布者数组；这来自 `.github/instructions/drizzle.instructions.md`中的数据层约定（适用于 `src/lib/*.ts`）。
7. 注意提议的代码缺少 TSDoc文档注释和文件级注释头部。

> [!CAUTION]
> 由于 Copilot具有概率性，即使未明确要求，它也可能添加文档注释。若发生这种情况也属正常；更新指令后的一致性改善仍是本练习重点。

## 添加新的存储库标准

如前所述，`.github/copilot-instructions.md`用于向 Copilot提供项目级信息。接下来确保仓库编码标准已记录，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements**部分，通常位于第 27 行附近。注意该部分记录了项目编码标准，但尚无代码内文档规则，这正是生成的助手缺少文档注释的原因。
3. 在现有标准下方添加以下 Markdown内容，要求 Copilot添加文件注释头部和 TSDoc文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

## 重新运行提示词并观察变化

1. 返回 Copilot Chat并选择 **New Chat**清空对话。
2. 回到 `src/lib/publishers.ts`，让 Copilot聚焦正确文件。
3. 发送与之前相同的提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 注意提议的文件现在以类似以下的注释块开头：

   ```typescript
   /**
    * Tailspin Toys 众筹平台的发布者数据访问助手。
    * 提供从数据库检索发布者信息的函数。
    */
   ```

5. 注意提议的函数现在包含类似以下的 TSDoc注释：

   ```typescript
   /**
    * 返回包含 ID 和名称的所有发布者列表。
    *
    * @param db - Drizzle 数据库客户端。
    * @returns 一个解析为发布者对象数组的 Promise。
    */
   ```

你已引导 Copilot遵循新的项目标准，并将该标准应用于下一练习将继续使用的真实代码。

## 提交指令并推送分支

指令文件与存储库中的其他资产一样，应使用相同的源代码管理方式管理。接下来提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端窗口。
2. 在终端中运行以下命令，确认指令更新和助手更改已存在：

   ```bash
   git status
   ```

3. 暂存并提交指令更新以及 Copilot为助手基础更改的每个文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示其他支持性更新（例如测试），也将这些文件添加到暂存区。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 推送分支：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支已推送，接下来创建拉取请求，并关联待办事项中的文档标准议题。虽然可手动操作，但既然项目已连接 GitHub工具，也可让 Copilot代为完成。

> [!NOTE]
> 这是本练习中第一次让 Copilot代为操作 GitHub。项目模板已在工作区连接 GitHub工具，无需额外设置；首次使用工具时，VS Code可能提示登录 GitHub。按照提示允许即可。后面的练习会介绍此连接如何通过模型上下文协议 (MCP)工作。

1. 在 codespace中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat，并确保智能体选择器中选择了 **Agent**。
3. 请 Copilot查找与更新指令文件相关的议题，并从当前分支创建 PR，说明指令更新及发布者助手基础：

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot会开始查找议题并创建 PR。
5. 当系统提示 **Allow** Copilot代你执行 GitHub操作时，请审查命令并酌情允许。
6. PR创建后，请 Copilot合并 PR，并将本地分支切回 `main`：

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 当系统提示允许 Copilot执行 GitHub操作和 shell命令时，请审查命令并酌情允许。

现在，你已在 GitHub Copilot的帮助下创建并合并了一个拉取请求！

## 总结与后续步骤

你已了解 Copilot如何通过本项目的指令文件获取上下文，并使用 VS Code中的 Copilot Chat：

- 发送代码生成提示词，并观察现有指令下的输出。
- 在 `.github/copilot-instructions.md`中添加存储库级标准。
- 重复相同提示词，观察提议代码如何采用新标准。
- 将指令更新和助手基础提交到 `main`，供下一练习使用。

接下来，你将在[智能体模式][next-lesson]中应用这些指令，让 Copilot在整个代码库中添加新功能。

## 资源

- [GitHub Copilot自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot自定义指令的五个技巧][copilot-instructions-five-tips]
- [GitHub Copilot个人自定义指令][personal-instructions]
- [Awesome Copilot：指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
