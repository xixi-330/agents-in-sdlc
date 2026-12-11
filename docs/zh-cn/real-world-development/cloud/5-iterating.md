---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在本研讨会中，你使用 GitHub Copilot 处理了多个任务，以改善用户体验并添加功能：为代码添加文档、为设计团队实现相关游戏功能，以及实现包括高对比度和浅色模式切换在内的无障碍功能。现在检查代码更改；必要时向 Copilot 提供反馈，改进其工作。

### 场景

生成式 AI 并不会改变软件设计和 DevOps 的基本原则。始终需要审查生成的代码，并遵循常规 DevOps 流程。接下来，在为其他团队成员启用审查前，先检查 Copilot 创建文档、实现相关游戏功能和无障碍功能的 PR。

## GitHub Copilot 云智能体的安全机制

云智能体会异步且自主地执行任务，因此设有安全限制：

- Copilot 对存储库只有读取权限，对工作分支才有写入权限。
- 云智能体在 GitHub Actions 中运行，并在独立、临时的环境中工作。
- GitHub Actions 工作流必须经过人工批准后才能运行。
- [默认情况下，外部资源访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

先查看 GitHub Copilot 云智能体创建的第一个 PR：为代码添加文档。使用 GitHub.com 上的标准 PR 界面审查。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器。如有需要，可以[自定义或禁用 Copilot 云智能体防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests** 查看 PR 列表。
3. 打开标题类似于 **Add missing documentation** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题会带有 **[WIP]** 标记。请等待 Copilot 完成工作，这可能需要几分钟。

4. PR 准备就绪后，选择 **Files changed** 选项卡并审查更改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 检查新增的 TSDoc 注释和其他文档。具体更改可能不同。留意 TSDoc 注释、TypeScript 约定和文件注释头；它们来自练习 2 中查看的自定义指令文件。
6. 审查完毕后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有等待批准的工作流。
8. 如果有，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流会出现在 PR 的检查区域。等待单体 Astro 应用的项目检查通过，这可能需要几分钟。

## 请 GitHub Copilot 修改内容

你可以像在 PR 中评论其他团队成员一样，标记 Copilot 并提出修改请求。Copilot 会读取评论并启动新会话来处理。由于结果具有非确定性，无法规定固定提示；可以要求 Copilot：

- 在每个代码文件顶部添加简短的文件注释头。
- 为 TypeScript 和 Astro 文件添加 TSDoc 注释。
- 创建 README，介绍 Astro 应用结构。

1. 添加评论并标记 **@copilot**，提出文档修改请求。
2. 选择 **View Session** 观察 Copilot 开始新会话并更新内容。
3. 选择 **Back to pull request** 返回 PR。

    ![返回拉取请求](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，PR 中会出现新提交。
5. 选择 **Files changed** 选项卡，审查更改。

可以继续迭代，直到满意为止。完成后，可将 PR 从草稿转换为准备审查状态，再合并到主分支。

![将 PR 转为准备审查状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

现在检查 Copilot 为“在游戏详情页显示相关游戏”议题创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Show related games on the game details page** 的 PR。
4. 选择 **Files changed** 选项卡审查代码。
5. 如果更改符合预期，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有等待批准的工作流。
7. 如果有，选择 **Approve and run workflows**。
   
   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

8. 等待 PR 检查通过，这可能需要几分钟。
9. **可选：**在 Codespace 中手动测试相关游戏功能。打开终端，将 `<branch-name>` 替换为 Copilot 创建的分支名称（例如 **copilot/fix-8**），然后运行：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已实现相关游戏功能！你可以像之前一样继续迭代，例如调整显示数量，或要求添加文件注释头和 TSDoc 注释。注意：分配此任务时，你还没有更新自定义指令。可在 **Conversation** 选项卡中发表评论，要求 Copilot 更新。

## 审查无障碍功能

最后，审查通过无障碍自定义智能体实现的功能。PR 应包含练习 3 中分配的高对比度模式，以及练习 4 中在任务控制中心要求添加的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 打开标题类似 **Add high contrast mode to website** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题会带有 **[WIP]** 标记。请等待任务完成。

4. 选择 **Files changed** 选项卡审查生成的代码。
5. 检查实现，重点关注：
   - 用于切换模式的 UI 组件。
   - 使用本地存储保存用户偏好。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 更改符合预期后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有等待批准的工作流。
8. 如果有，选择 **Approve and run workflows**。
   
   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 等待单体 Astro 应用的项目检查通过。
10. **可选：**在 Codespace 中手动测试无障碍功能。打开终端，将 `<branch-name>` 替换为 Copilot 创建的分支名称，然后运行：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    启动应用，在浏览器中测试高对比度和浅色模式切换，并确认页面重新加载后仍保留设置。

请注意，无障碍自定义智能体如何引导 Copilot 遵循无障碍最佳实践。如果发现问题或改进点，可像审查其他 PR 一样发表评论并标记 **@copilot**。

## 可选练习——继续委托任务

云智能体最适合处理真实的待办事项，让你能转而完成其他工作。可以在存储库中创建更多议题并分配给 Copilot，例如：

- 在游戏详情页创建支持者意向表单。
- 为游戏列表添加分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云智能体练习系列。本系列中，你：

- **检查了存储库随附的自定义指令文件**，以便稍后查看它们对云智能体输出的影响。
- **将议题分配给 Copilot 云智能体**，观察它准备环境、规划并异步执行任务。
- **创建并使用无障碍自定义智能体**，添加高对比度和浅色模式切换。
- **通过 Copilot agents 页面作为任务控制中心**，监控并引导无障碍会话。
- **审查并迭代云智能体创建的 PR**，通过标记 `@copilot` 请求修改并批准工作流。

## 回顾和后续步骤

云智能体练习系列已完成。其他练习系列可以补充本系列所学内容：

- 🖥️ **[VS Code 练习系列](../../vscode/)**——在 IDE 中探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 练习系列](../../cli/)**——在终端中交付两项经过审查的更改，体验 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体工作流。

也可以在自己的存储库中尝试：

- 将重构或测试覆盖率议题分配给云智能体。
- 为其他领域创建自定义智能体。
- 为其他技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
