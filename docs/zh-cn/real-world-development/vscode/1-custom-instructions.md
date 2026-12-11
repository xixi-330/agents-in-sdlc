---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务有特定要求，或 Copilot 需要了解背景信息，就要确保它能获取这些上下文。[指令文件][instruction-files]可以为代码生成提供指导。

本练习将：

- 探索项目上下文、编码指南和文档规范如何通过存储库自定义指令及按路径限定的指令文件提供给 Copilot。
- 使用当前指令生成筛选功能的第一个数据切片（发行商辅助函数）。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。
- 再次运行相同提示，观察生成的代码如何采用新标准。
- 将指令更新和筛选功能切片提交到 `main`，供下一练习使用。

> [!CAUTION]
> 生成的代码可能不完全遵循你设置的标准，因为 Copilot 具有非确定性。本练习旨在观察更新指令前后的行为变化趋势，而不是逐字匹配某种输出。

## 指令文件

### 场景

Tailspin Toys 有一套开发实践规范，包括：数据层始终需要单元测试；UI 应采用暗色模式并具有现代感；代码应使用 TSDoc 注释；每个文件开头应有说明其用途的注释块。通过指令文件，可确保 Copilot 遵循这些规范。

### 自定义指令

自定义指令可提供上下文和偏好，帮助 Copilot 理解编码风格和需求。可以指定编码约定、库以及注释风格。指令既可以适用于整个存储库，也可以针对特定文件类型提供任务级指导。

指令文件有两种：

- `.github/copilot-instructions.md`：每次针对该存储库的请求都会发送给 Copilot，应包含适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：针对特定语言、文件类型或任务提供指导，例如 TypeScript、Astro、UI 组件和单元测试。

> [!NOTE]
> 在 IDE 中，指令文件仅用于 Copilot Chat 的代码生成，不用于代码补全或下一步编辑建议。Copilot Chat、Copilot CLI 和云智能体会在生成代码时使用存储库级指令和带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。Copilot 还支持 AGENTS.md、CLAUDE.md 等其他标准。

### 管理指令文件的最佳实践

- 将 `copilot-instructions.md` 用于项目级指导，例如项目内容、结构和全局编码标准。
- 使用 `*.instructions.md` 为文件类型（单元测试、Astro 组件、数据层）或特定任务提供指导。
- 使用清晰的自然语言，并提供代码示例。

没有唯一的指令文件编写方式，可通过试验找到适合项目的方法。

> [!TIP]
> 项目可以维护多种指令文件，例如 [UI 更新][ui-instructions]和 [Astro][astro-instructions]指令。Copilot 也能帮助生成指令文件：VS Code 中可使用 **Configure Chat → Generate Agent Instructions**，Copilot CLI 中可使用 `/init`。如需模板，可探索包含指令文件、自定义智能体和其他资源的 [awesome-copilot][awesome-copilot]。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索项目中的自定义指令文件

1. 打开 `.github/copilot-instructions.md`，查看 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。
2. 打开 `.github/instructions` 文件夹，查看适用于 Astro 文件、Drizzle 数据层、测试等内容的指令。
3. 打开 `.github/instructions/unit-tests.instructions.md`，查看顶部的 `applyTo` 字段，以及它如何匹配 `**/*.test.ts` 等文件。
4. 查看单元测试指令。
5. 打开 `.github/instructions/drizzle.instructions.md`，查看它对其他指令文件和项目现有文件的引用。路径相对于指令文件所在位置。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分介绍了项目编码标准，但尚未要求代码内文档。接下来会添加 TSDoc 注释和文件注释头规则。

## 创建更改分支

1. 返回前一练习使用的 codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始练习前，返回 codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始干净的新对话。不同练习使用的模式和模型可能不同，相关步骤会注明。

先使用现有指令发送提示，之后更新指令并再次发送相同提示，比较结果。

1. 关闭之前练习留下的编辑器选项卡，只保留所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应放在哪里。
3. 在 Chat 视图的智能体下拉列表中选择 **Agent**。

   ![Chat 视图中的智能体选择器截图](../../../_images/shared-chat-mode-selector.png)
4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更改，通常包括辅助函数和测试。
6. 查看辅助函数是否为类型化函数，以 `db` 客户端为第一个参数，并返回类型化的发行商数组。这来自适用于 `src/lib/*.ts` 的 `.github/instructions/drizzle.instructions.md`。
7. 注意生成的代码可能没有 TSDoc 注释和文件级注释头。

> [!CAUTION]
> Copilot 具有非确定性，因此即使未明确要求，也可能添加文档注释。如果出现这种情况也没关系，本练习重点是观察更新指令后的一致性改进。

## 添加新的存储库标准

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分（大约第 27 行），确认其中还没有代码文档规则。
3. 在现有标准下方添加以下内容，要求 Copilot 添加文件注释头和 TSDoc 注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> `.github/copilot-instructions.md` 适合放置项目级标准；`*.instructions.md` 则适合语言、文件类型或特定任务的指导。

## 重新运行提示并观察变化

1. 返回 Copilot Chat 并选择 **New Chat** 清除对话内容。
2. 再次打开 `src/lib/publishers.ts`。
3. 发送与之前相同的提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 查看新文件是否包含类似以下内容的文件注释头：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 查看函数是否包含类似以下内容的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你已引导 Copilot 遵循新的项目标准，并将其应用于真实代码。下一练习将在此基础上继续。

## 提交指令并推送分支

指令文件与存储库中的其他资源一样，需要通过源代码管理进行维护。

1. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开终端。
2. 运行以下命令，确认指令和辅助函数更改已存在：

   ```bash
   git status
   ```

3. 暂存并提交指令更新和 Copilot 为辅助函数修改的所有文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示还有其他相关更改（例如测试），也将这些文件加入暂存区。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 推送分支：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支已推送，现在创建拉取请求并关联待办议题。Copilot 可以使用已连接到项目的 GitHub 工具查找议题、创建 PR 并关闭议题。

> [!NOTE]
> 这是第一次让 Copilot 代表你操作 GitHub。项目模板已配置 GitHub 工具，无需额外设置。Copilot 首次使用工具时，VS Code 可能会提示你登录 GitHub。稍后的练习将介绍此连接的工作方式（Model Context Protocol）。

1. 在 codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确保智能体选择器显示 **Agent**。
3. 请 Copilot 查找与更新指令文件相关的议题，并从当前分支创建 PR：

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 会开始查找议题并创建 PR。
5. 若 Copilot 请求你允许执行 GitHub 操作，请审查命令并酌情选择 **Allow**。
6. 创建 PR 后，使用以下提示请求 Copilot 合并 PR 并切回 main：

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 若 Copilot 请求执行 GitHub 操作或 shell 命令，请审查命令并酌情选择 **Allow**。

现在已借助 GitHub Copilot 创建并合并拉取请求！

## 总结和后续步骤

你已探索 Copilot 如何读取指令文件中的上下文，并在 VS Code Copilot Chat 中：

- 发送代码生成提示，观察 Copilot 如何使用现有指令生成代码。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。
- 再次发送相同提示，观察代码如何遵循新标准。
- 将指令更新和辅助函数基础提交到 `main`，供下一练习继续使用。

接下来，在[智能体模式][next-lesson]中应用这些指令，让 Copilot 跨代码库添加新功能。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义指令][personal-instructions]
- [Awesome Copilot：指令文件合集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
