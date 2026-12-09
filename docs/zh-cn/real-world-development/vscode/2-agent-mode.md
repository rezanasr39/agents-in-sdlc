---
title: "练习 2 - 使用 Copilot 智能体模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是看似简单的应用更新，通常也需要修改多个文件并执行测试等操作。开发人员的工作流程往往是：找出所有相关文件、进行修改、运行测试、调试、发现遗漏的文件，再次修改……后续步骤还有很多。

Copilot 智能体模式正适用于这类工作。

智能体模式可以在 IDE 中更自主地工作，方式类似开发人员：先探索现有项目结构，再协调更新相关文件、运行测试，并自动修复发现的问题。现在看看如何使用智能体模式为网站添加新功能。

> [!NOTE]
> 智能体模式和云智能体的名称相似，但适用于两种不同的体验。智能体模式在 IDE 中执行任务，便于快速反馈和交互。云智能体则像团队成员一样异步工作，通过议题和拉取请求与你协作。

本练习将学习如何：

- 使用 Copilot 智能体模式探索项目、查找相关文件并协调多文件更改。
- 使用 GitHub Copilot 智能体模式跨 UI 和数据层实现新功能。
- 在合并到代码库前审查 Copilot 智能体模式生成的更改和测试。

## 场景

游戏列表不断增长，你希望允许用户按类别和发行商筛选。上一练习已添加发行商 helper；现在使用 Copilot 智能体模式完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

修改代码前，先查看 Tailspin Toys 网站，了解现有功能。

该网站是一个以开发者为主题的棋盘游戏众筹平台，用户可以浏览游戏列表和详情。网站是单体 Astro 应用，页面在构建时渲染为静态 HTML。页面通过 frontmatter 使用 Drizzle ORM 直接查询本地 SQLite 数据库，没有单独的后端 API 或客户端 UI 框架。可复用的数据访问 helper 位于 `src/lib/`，交互功能由使用标准 DOM API 的小型 Astro `<script>` 实现。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动单体 Astro 开发服务器。请在 GitHub Codespace 中按以下步骤运行：

1. 返回 Codespace。上一练习结束后，你应该已切回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新的 Codespace 终端。
3. 创建并切换到筛选功能分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器准备就绪后，会显示类似以下的横幅：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出提示框，询问是否打开 `http://localhost:4321` 的浏览器窗口，请选择 **x** 将其关闭。

5. 在终端中按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Astro 服务器地址 `http://localhost:4321` 打开网站。

> [!NOTE]
> 在 Codespace 中从终端选择 localhost URL 时，系统会自动将其转发到 `https://<your-codespace-name>-4321.app.github.dev/`。这是连接到 Codespace 网站服务器的私有隧道。

### 浏览网站

网站启动后，可以浏览现有功能：

- **主页**：显示游戏列表，包括标题、图片和描述。
- **游戏详情页**：选择游戏后会打开详情页，展示游戏标题、描述、发行商和类别等信息。

## 让 Copilot 探索待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始干净的新对话。模式和模型会因练习而异；需要时会在相应步骤中说明。

网站目前已可正常使用，但我们希望添加新功能。先查看项目待办事项。使用模板创建项目时，系统已自动创建一组议题；现在让 GitHub Copilot 显示这些项目。

1. 在 Chat 视图的智能体下拉列表中选择 **Agent**。该智能体可以自主规划并跨文件实现更改、运行终端命令和调用工具。

   ![Chat 视图中智能体选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并非推荐某个模型。编写本工作坊时使用的是 Claude Sonnet 4.5，因此将其列入说明，以便获得较一致的体验。不过，大型语言模型具有概率性，你可能会看到与示例不同的建议。这完全正常。

> [!NOTE]
> 由于模型行为具有概率性，Copilot 可能使用不同的 MCP 命令，但仍应能完成任务。

3. 向 Copilot 发送以下提示，询问存储库中的待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**，运行命令以列出所有议题。
5. 查看生成的议题列表。

留意 Copilot 还根据对用户的帮助程度为事项排定了优先级。

## 查看指令文件

让智能体生成代码前，先查看将用于提供上下文的指令文件。本练习将使用[用户界面 (UI) 指令文件](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)，其中介绍了如何为网站添加功能。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 留意其中的整体指导，包括：
   - 应用架构概述。
   - 组件设计、可测试性和无障碍原则。
   - 针对不同文件类型的特定指令链接，包括 Astro、Tailwind CSS 和 Drizzle。

> [!TIP]
> 指令文件可以引用其他指令文件和项目文件。路径相对于指令文件所在位置，因此可以复用内容、拆分大型指令集，并提供示例和模板。

## 实现筛选功能

完成筛选至少需要对应用进行以下三项更改：

- 在数据层 (`src/lib/`) 添加或完善剩余筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页，添加筛选 UI。

此外，合并前还必须运行测试并确认全部通过。Copilot 智能体模式可以协助完成这些工作。

1. 继续当前 Copilot 对话，或选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions**，然后选择 `ui` 指令文件。

   ![选择 UI 指令文件的示例屏幕截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的智能体下拉列表中仍选择了 **Agent**。

   ![Chat 视图中智能体选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

4. 确认模型仍为 **Claude Sonnet 4.5**。
5. 使用与待办事项中相关议题对应的提示，让 Copilot 实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 如何探索项目并查找相关文件。它会定位数据层 helper、UI 和测试，随后修改文件并运行测试。

   ![Copilot 正在探索项目文件的屏幕截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多个任务，例如探索项目、修改文件和运行测试。根据任务复杂度和代码库大小，这可能需要几分钟。过程中编辑器可能会显示 **Keep** 和 **Undo** 按钮。Copilot 完成后，所有更改都会显示相应的 **Keep** 或 **Undo** 按钮，因此无需在工作过程中立即选择。

7. Copilot 提示时选择 **Continue** 运行测试。

   ![Copilot Chat 面板中请求用户确认运行测试的对话框截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 处理中可能出现暂停，甚至有测试暂时失败。这是正常的。Copilot 会在生成代码和运行测试之间迭代，直至任务完成且未发现错误。

   ![Copilot 智能体模式完整 Chat 会话的屏幕截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码是否存在潜在问题。

> [!CAUTION]
> 务必审查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行网站的浏览器，体验新功能。
11. 确认功能正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结与后续步骤

恭喜！本练习中，你使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加了新功能。你了解到：

- GitHub Copilot 智能体模式可以跨 UI 和数据层实现新功能。
- Copilot 智能体模式可以探索项目、查找相关文件并协调更改。
- 合并前应审查 Copilot 智能体模式生成的更改和测试。

接下来使用 [Playwright MCP 服务器][next-lesson]测试功能，并为其创建拉取请求。

### 加分探索练习 — 实现分页

随着游戏列表不断增长，网站将需要分页功能。使用本练习中学到的技能，让 Copilot 为网站添加分页。考虑：

- 遵循现有最佳实践，包括使用已有指令文件。
- 确定分页方式，例如是否允许用户选择每页项目数，还是使用固定数量。
- 编写提示时提供足够指导，让 Copilot 按照你的设想实现功能。
- 你可能需要与 GitHub Copilot 多次交互，补充上下文并要求修改。这是正常的协作流程。

## 资源

- [Copilot 的 ask、edit 和 agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
