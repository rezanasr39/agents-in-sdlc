---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前几项练习中，你让 Copilot 云智能体处理了三个不同任务，以改进用户体验并添加功能。云智能体会异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个 mission control 中，你可以查看所有具有未关闭拉取请求 (PR) 的智能体任务、探索智能体执行的操作，并在会话进行时提供指导。

本课将学习如何：

- 查看智能体页面，监控云智能体任务。
- 在会话进行时引导智能体添加新功能。

## 场景

将任务分配给智能体以创建高对比度模式后，团队意识到也可以顺便添加浅色模式。由于智能体已经在更新网站样式并添加切换功能，将浅色模式一并纳入实现很合理。现在引导智能体，让它同时添加高对比度和浅色模式。

## 查看 Copilot 云智能体任务

先查看分配给 Copilot 云智能体的所有任务的当前状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。列表中应包含你分配给 Copilot 的任务，例如：
   - 更新代码文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 创建 Copilot 的工作环境。
   - 设置 MCP 服务器。
   - 执行完成任务所需的各项步骤。

> [!NOTE]
> 具体显示的步骤因 Copilot 工作进度和采用的方法而异。

4. 留意右侧显示的 PR 面板。你可以通过该面板查看 PR 和已更改的文件，以便进一步监控。

## 引导云智能体

查看当前任务后，让 Copilot 在实现高对比度模式的同时添加浅色模式切换开关。

1. 选择与创建高对比度模式有关的会话。确切的标题会因 Copilot 使用的名称和当前进度而异。

    ![mission control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到 Copilot 完成准备工作并开始执行任务。出现类似下方的消息时，表示它已经开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中，输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务截图，突出显示 Steer active session while copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认提示，并将其纳入后续工作。

## 等待 Copilot 完成工作

和之前一样，Copilot 会继续处理更新后的任务。在收到新消息时，它会先完成当前步骤，然后将新要求加入工作流程。

这通常需要几分钟。等待时，可以回顾并思考目前学到和探索的内容。

## 总结与后续步骤

本课介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云智能体任务的中心位置。你可以在此跟踪所有进行中和已完成的任务、审查正在执行的工作，也可以重定向正在运行的任务以调整范围或补充指导。

本课中，你：

- 使用 mission control 和智能体页面监控了云智能体任务。
- 重定向了一个正在运行的会话，为其增加功能要求。

Copilot 正在完成无障碍功能。接下来[迭代 Copilot 创建的拉取请求][next-lesson]。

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
