---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot cloud agent 练习前，需要先完成准备。你将创建 Tailspin Toys 存储库的副本，并启动一个可用来编辑指令文件、审查 cloud agent 生成结果的 [codespace][codespaces]。

## 设置实验存储库

要创建用于编写代码的存储库副本，请根据[模板][template-repository]创建实例。新实例包含实验所需的全部文件；完成练习时将持续使用该实例。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验存储库页面选择 **Use this template**，创建自己的存储库副本，然后选择 **Create a new repository**。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果本研讨会由 GitHub 或 Microsoft 主持，请按照导师提供的说明操作。否则，请在你有权使用 GitHub Copilot 的组织中创建新存储库。

    ![输入存储库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下所创建的存储库路径（**organization-or-user-name/repository-name**），后续实验中会用到该路径。

## 创建 codespace

接下来使用 codespace 完成实验练习。

[GitHub Codespaces][codespaces] 是一种基于云的开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能完整的 IDE，并支持多种编程语言、扩展和工具。

1. 打开新创建的存储库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 标签页，再选择 **+** 按钮创建新的 Codespace。

    ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

创建 codespace 可能需要几分钟；但这仍然比手动安装所有服务快得多。创建期间，可以探索其他 GitHub Copilot 功能，我们下一步会介绍。

> [!CAUTION]
> 后续练习会再次使用此 codespace。目前，请将它留在浏览器标签页中。

> [!NOTE]
> 本工作坊可在 codespace 或本地 [开发容器][dev-containers]中运行。两者都会确保环境具备顺畅完成练习所需的前置条件。如果希望在本地运行，请在 VS Code 中打开克隆的存储库，并在提示时选择 **Reopen in Container**；VS Code 会构建与 codespace 相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

恭喜，你已创建实验存储库副本！现在也已开始创建 codespace；后续将使用它与 Copilot cloud agent 协作。

## 下一步

接下来添加 cloud agent 遵循的自定义指令。继续阅读[练习 1：自定义指令][next-lesson]。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建存储库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
