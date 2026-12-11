---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

使用 GitHub Copilot 智能体模式时，它会自主探索代码库、提出更改、编辑文件并运行命令。由于这些工作会实时发生在本机，VS Code 中的 Copilot Chat 会持续显示每次工具调用和文件编辑。你可以直接在编辑器中检查差异、接受或撤销单项更改，并通过后续提示引导对话。

本练习将：

- 实时监控无障碍智能体的工作。
- 审查并接受提议的文件更改。
- 在会话进行时引导智能体，添加浅色模式切换功能。

## 场景

[练习 4][previous-lesson]中的无障碍自定义智能体正在实现高对比度模式。工作期间，设计团队又提出要添加浅色模式切换，供认为默认主题过暗的用户使用。无需重新开始对话，直接引导现有会话扩展功能。

## 监控 Copilot 的进度

Copilot Chat 会显示智能体执行的每个步骤，包括探索的文件、运行的命令和提出的编辑。每项文件编辑都会在聊天中显示差异和 **Keep** / **Undo** 控件。

1. 返回练习 4 中打开的 Copilot Chat 视图。
2. 智能体工作时，滚动聊天内容，查看工具调用、文件读取、文件编辑以及需要运行的终端命令。
3. 智能体提出文件编辑时，差异会显示在聊天中：
   - 选择 **Keep** 接受更改。
   - 选择 **Undo** 撤销更改，让智能体重新尝试。
4. 也可以打开聊天顶部的 **Files changed** 指示器，查看本次会话中所有已修改文件。

> [!NOTE]
> 如果工具调用需要权限（例如运行终端命令），智能体会暂停并显示 **Allow** 提示。只批准你信任的命令。

5. 等待智能体完成高对比度模式实现。完成时会显示更改摘要。

## 引导智能体添加浅色模式

高对比度模式已完成，现在在同一对话中添加浅色模式切换。由于继续使用同一会话，智能体会保留之前的上下文，包括涉及的组件、样式方案和本地存储模式。

1. 在 Copilot Chat 输入以下后续提示：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 智能体会检查已有更改，并提出浅色模式相关修改。
3. 像审查高对比度模式一样检查每项新更改，使用 **Keep** 或 **Undo**。
4. 如果智能体的方向不符合预期，例如试图以不希望的方式重构切换 UI，可选择输入框旁的 **Stop** 按钮停止任务，然后发送澄清提示。

> [!TIP]
> 引导正在进行的会话比从头开始更快。可使用后续提示要求调整（例如“简化 CSS，改用 CSS 变量，避免重复选择器”）、纠正方向（例如“不要添加第三个切换项，把浅色模式集成到现有设置面板”）或扩展范围（例如“为两个切换项添加键盘快捷键”）。

## 审查工作集

提交前快速审查智能体修改的所有内容：

1. 在 VS Code 中打开 **Source Control** 视图。
2. 检查更改文件列表。应该能看到 Astro 组件、样式和相关测试的更新。
3. 打开若干更改文件并审查差异，确认包含无障碍智能体要求的模式，例如 ARIA 属性、键盘导航、语义化 HTML 和本地存储持久化。
4. 确认无误后，在 Source Control 面板暂存并提交更改。下一课会发布这些更改。

## 总结和后续步骤

你已使用 Copilot Chat 智能体模式监控并引导正在进行的会话：审查每项文件更改、接受或撤销更改，并发送后续提示扩展工作，同时保留上下文。

本课介绍了如何实时监控智能体工作、接受或撤销单项文件更改，以及在会话进行中通过后续提示引导工作。

在[下一课][next-lesson]中，将无障碍功能作为拉取请求发布，并审查本练习系列中本地自定义智能体创建的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
