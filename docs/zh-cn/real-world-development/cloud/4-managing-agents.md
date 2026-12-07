---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几节练习中，你让 Copilot cloud agent 处理了三项任务，目标都是改善用户体验并添加功能。Cloud agent 虽然可以异步自主工作，但监控任务仍然很重要。

你可以使用多种工具管理分配给 cloud agent 的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，可以查看有未关闭拉取请求 (PR) 的所有智能体任务、查看它们执行的操作，还可以引导正在进行的会话。

本课将介绍如何：

- 使用智能体页面监控 cloud agent 任务。
- 引导正在进行的会话，要求添加功能。

## 场景

将高对比度模式分配给智能体后，团队意识到也应该添加浅色模式。由于智能体已经在更新网站样式并添加切换功能，因此顺便实现浅色模式合乎情理。你将引导智能体，同时添加浅色模式和高对比度模式。

## 查看 Copilot cloud agent 任务

先查看分配给 Copilot cloud agent 的任务状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。应能看到你分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，检查 Copilot 已执行的工作。可能包括：
    - 从存储库检出代码。
    - 为 Copilot 创建环境。
    - 设置 MCP 服务器。
    - 执行完成任务所需的其他步骤。

> [!NOTE]
> 具体步骤会根据 Copilot 的工作状态和采用的方法而有所不同。

4. 还可以查看右侧显示的 PR 面板，以便监控 PR 和已更改的文件。

## 引导 cloud agent

了解正在运行的任务后，在 Copilot 实现高对比度模式期间要求它同时添加浅色模式切换开关。

1. 选择描述添加高对比度模式的会话。确切标题会因 Copilot 选择的名称和当前进度而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 等待几分钟，直到会话显示初始化已完成并开始工作。出现类似下方的消息时，就表明已进入工作阶段。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中突出显示 Steer active session while copilot is working 对话框的截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 会确认收到提示，并将其纳入任务流程。

## 等待 Copilot 完成

和之前一样，Copilot 会继续处理更新后的任务。在收到新消息时，它会先完成当前步骤，然后将新要求纳入工作流程。

和之前一样，这可能需要几分钟。可以利用这段时间回顾到目前为止的学习内容。

## 总结与后续步骤

本课介绍了 Copilot agents 页面，它是监控和引导 GitHub Copilot cloud agent 任务的中心位置。通过任务控制中心，你可以跟踪所有进行中和已完成的任务、审查正在执行的工作，还能重定向进行中的任务，调整范围或补充指导。

本课介绍了以下概念：

- 使用任务控制中心和智能体页面监控 cloud agent 任务。
- 重定向正在进行的会话，要求添加功能。

Copilot 正在完成功能实现。接下来，[迭代完善 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代完善 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
