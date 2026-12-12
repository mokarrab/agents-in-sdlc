---
title: "练习 1 - 自定义指令（cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot cloud agent →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务必须以特定方式完成，或者 Copilot需要了解背景信息，就应确保这些上下文可被获取。[指令文件][instruction-files]正是用于提供此类指导，让 Copilot不仅理解你希望它做*什么*，也理解*如何*完成。

本练习将介绍如何：

- 了解项目上下文、编码准则和文档标准如何通过存储库级自定义指令及路径限定指令文件传递给 Copilot。
- 在 `.github/copilot-instructions.md`中添加新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI学习路径不同，本练习不会运行前后对比提示词；Copilot cloud agent 会在 GitHub议题上异步工作，因此无法实时并排展示效果。稍后审查 cloud agent生成的拉取请求时，将能看到指令文件的影响。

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

- `.github/copilot-instructions.md`：每次向存储库中的 Copilot发出请求时都会发送的单个指令文件。该文件应包含适用于大多数 Copilot Chat 或 CLI 请求的项目级信息，例如技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可用于特定任务或文件类型的指令文件。可为 TypeScript 或 Astro等特定语言、创建 UI组件或新增单元测试等任务提供指导。

> [!NOTE]
> 在 IDE中工作时，指令文件仅用于 Copilot Chat中的代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot cloud agent在生成代码时都会使用存储库级指令和带 `applyTo`frontmatter 的 `*.instructions.md`。
>
> 此外，Copilot还支持 AGENTS.md 和 CLAUDE.md 等[其他指令文件标准][custom-instructions-support]。

### 管理指令文件的最佳实践

创建指令文件的完整讨论超出本工作坊范围；示例项目展示了具有代表性的写法。总体而言：

- 将项目级指导（例如项目概述、项目结构和全局编码标准）集中在 `copilot-instructions.md`中。
- 使用 `*.instructions.md`为文件类型（如单元测试、Astro组件、数据层）或特定任务提供明确指令。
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
2. 查看项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。在 **Code standards**下查看嵌套的 **GitHub Actions Workflows**指导。这些内容适用于所有 Copilot交互。
3. 打开 `.github/instructions`文件夹并浏览。你会看到 Astro文件、Drizzle数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它使用相对存储库根目录的 glob确定指令适用的文件。例如，所有匹配 `**/*.test.ts`的 TypeScript测试文件都会应用这些指令。
5. 查看本项目创建单元测试所需的专门指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md`并滚动到文件末尾。注意它链接到其他指令文件（例如 `unit-tests.instructions.md`）和项目中的现有文件。这样可以拆分大型指令集，并在生成代码时让 Copilot参考具体示例；其中的路径相对于指令文件，而不是存储库根目录。

> [!NOTE]
> `copilot-instructions.md`中的 **Code formatting requirements**说明了项目编码标准，但尚未要求代码内文档。下一步将添加 TSDoc文档注释和文件注释头部规则。

## 添加新的存储库标准

接下来是本练习唯一一次编辑：添加一条项目级规则，要求文档以 TSDoc文档注释和文件级注释头部的形式保留在代码中。稍后将议题分配给 cloud agent时，它会读取该规则。

编辑前，先创建一个分支（cloud agent会从议题指向的分支读取指令，但此处仍可保持更改整洁）：

1. 在 codespace终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md`用于向 Copilot提供项目级信息。接下来确保仓库编码标准已记录，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements**部分，通常位于第 27 行附近。注意该部分记录了项目编码标准，但没有代码内文档规则，这正是生成的助手缺少文档注释的原因。
3. 在现有标准下方添加以下 Markdown内容，要求 Copilot添加文件注释头部和 TSDoc文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 与上一课一样，可在存储库级使用 `.github/copilot-instructions.md`提供全局指导，也可使用 `*.instructions.md`为特定语言、文件类型或任务提供指导。刚添加的文档注释规则属于项目级标准，应放在存储库级文件中。

## 提交、推送并合并指令更新

cloud agent会从议题指向的分支读取指令文件。下一练习将议题分配给 Copilot时，Copilot会从 `main`创建分支，因此指令更改必须进入 `main`，cloud agent才能读取。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud`到 `main`的拉取请求并合并。这样，下一练习分配议题时，cloud agent就能读取这些指令。

> [!TIP]
> 如果希望在本工作坊中直接在 `main`上操作，可以跳过分支，直接提交到 `main`。此处保留分支步骤，是为了让工作坊贴近真实项目的处理方式。

## 总结与后续步骤

你已了解 Copilot如何通过本项目的指令文件获取上下文，并在 `.github/copilot-instructions.md`中新增了存储库级标准。接下来的拉取请求中，cloud agent会应用这一标准。

下一步，[将第一个议题分配给 Copilot cloud agent][next-lesson]。

## 资源

- [GitHub Copilot自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot自定义指令的五个技巧][copilot-instructions-five-tips]
- [Awesome Copilot：指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
