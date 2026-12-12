---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "探索存储库指令，添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务必须以特定方式完成，应让 Copilot 获得相应指导。[指令文件][instruction-files]不仅描述你希望编写*什么*代码，也说明代码应*如何*组织。现在筛选功能已经构建完成，接下来将探索 Copilot 使用的指令、添加文档标准，并将它应用于现有代码。

本课将介绍如何：

- 探索存储库指令及路径限定指令文件如何传递给智能体。
- 更新指令文件，确保遵循编码标准。
- 查看指令文件对代码的影响。

## 场景

作为一个优秀的开发团队，Tailspin Toys 为开发实践制定了一套准则和要求，包括：

- 注释应说明意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中的导出函数应使用 TSDoc/JSDoc说明用途、参数和返回值，并在存在时说明可注入的 `db` 参数。
- 可复用的 Astro组件应说明其 `Props` 协议；相关代码变化时，注释应同步更新。
- 保留现有的格式化和 lint 指导。

通过指令文件，可确保 Copilot 获得必要信息，并按照团队实践执行任务。

## 指令文件

自定义指令可以向 Copilot提供上下文和偏好，帮助它理解编码风格和需求。借助此功能，可以引导 Copilot 给出更相关的建议和代码片段；可以指定首选编码约定、库以及希望使用的注释类型。指令既可用于整个存储库，也可用于特定文件类型，以提供任务级上下文。

指令文件有两种：

- `.github/copilot-instructions.md`：单个指令文件，每次向 Copilot 发出存储库请求时都会发送。该文件应包含适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：针对特定语言、文件类型或任务提供指导。

> [!NOTE]
> 不同环境支持的指令格式可能有所差异。在依赖特定格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 探索本项目中的自定义指令文件

起始项目中已经包含了一组指令文件。先了解现有内容，再修改并观察效果。

1. 返回 Codespace。
2. 在 Codespaces编辑器中打开 `.github/copilot-instructions.md`，不要在终端中打开。
3. 查看项目简介和编码指导。该指令适用于此存储库中的每一次 Copilot交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。你会看到 Astro 文件、Drizzle 数据层、测试等方面的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，该字段通过 glob确定指令适用的文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，注意它如何链接到其他指令文件和现有项目文件。这样可以将大型指令集拆分为可复用的小文件，并让 Copilot 参照具体示例。

## 更新指令文件以符合团队指导

现有文件已经是良好的起点，但仍有一处缺口。接下来修改核心的 `copilot-instructions.md`，确保新生成的 TypeScript包含 TSDoc注释。

1. 在 `.github/copilot-instructions.md`中找到标题为 **Code formatting guidance** 的部分，大约位于第 35 行。
2. 将以下内容作为最后一个项目符号添加：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

保存后，文件会自动保存！

## 使用更新后的指导

对话开始时，Copilot CLI 会加载存储库指令。保存更新后的指令后，退出并恢复筛选功能对话，让 Copilot 在保留功能上下文的同时使用新指导。

1. 如果筛选功能对话仍在运行，输入 `/exit`关闭它。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支的存储库根目录恢复保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选功能对话，并确认已检出 `game-filters-cli` 分支。
3. 请 Copilot应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`并浏览更改后的 TypeScript文件。注意新生成的 TSDoc注释，并确认其准确说明了代码。

## 总结与后续步骤

你已了解 Copilot CLI 如何通过指令文件获取上下文，并将新标准应用于功能。具体而言，你：

- 探索了存储库指令及路径限定指令文件如何传递给智能体。
- 更新了指令文件，确保遵循编码标准。
- 查看了指令文件对代码的影响。

接下来，你将[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保持续运行 lint 和测试。

## 资源

- [为 Copilot CLI添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot：指令文件及其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
