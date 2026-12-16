---
slug: zh-cn/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code 中的 **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** 将 GitHub Copilot 集成到你常用的代码编辑器中。在 Visual Studio Code 和 GitHub Codespaces 中，你将使用智能体模式、通过 MCP 连接外部工具并使用自定义智能体，无需离开 IDE。

添加自定义指令，构建跨 UI、数据层和测试的筛选功能，并通过 Playwright MCP 在浏览器中测试。然后使用无障碍自定义智能体，并在编辑器中监控和改进 Copilot 的更改。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 codespace |
| [1. 自定义指令][ex1] | 上下文 | 在 VS Code 中添加并验证指令 |
| [2. 智能体模式][ex2] | 代码生成 | 使用智能体模式构建筛选功能 |
| [3. 使用 Playwright 的 MCP][ex3] | 外部工具 | 在浏览器中测试功能 |
| [4. 自定义智能体][ex4] | 专用智能体 | 审查和使用自定义智能体 |
| [5. 管理智能体][ex5] | 监控 | 监控并指导会话 |
| [6. 迭代][ex6] | 审查 | 在本地审查工作并选择下一步 |
| [可选：集成 Foundry][foundry-toolkit] | AI 智能体 | 部署智能体并连接到网站 |

## 先决条件

- [ ] 拥有有效的 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划的 GitHub 帐户
- [ ] 可以访问 GitHub Codespaces

> [!TIP]
> 通过验证的学生可以从 [GitHub Education][callout-student-plan-education] 免费获取 GitHub Copilot。**Copilot Student** 计划包含本研讨会使用的智能体、MCP、代码审查和 Copilot CLI 功能。

[callout-student-plan-education]: https://github.com/education/students

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
