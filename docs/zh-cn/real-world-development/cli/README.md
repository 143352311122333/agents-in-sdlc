---
slug: zh-cn/real-world-development/cli
title: "GitHub Copilot CLI"
description: "在 Tailspin Toys 中创建、验证并交付两项更改，同时了解 Copilot CLI 模式、自定义功能、MCP 工具和拉取请求自动化。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** 将 GitHub Copilot 作为智能体编程助手带入终端。它可以探索代码库、生成代码、运行命令并连接外部工具。

本研讨会将按照 Tailspin Toys 的连续工作流进行：准备项目、添加星级评分、规划和实现筛选功能、应用指令和技能、使用 Playwright MCP 测试、通过 QA 智能体审查并合并更改。你将创建两个 PR：一个用于评分，另一个用于筛选和质量改进。

## 课程

| 课程 | 主题 | 说明 |
| ------ | ----- | ----------- |
| [0. 先决条件][ex0] | 设置 | 创建存储库和 Codespace |
| [1. 安装 Copilot CLI][ex1] | 安装 | 安装并验证 Copilot CLI |
| [2. 添加星级评分][ex2] | 首次更改 | 显示评分并合并首个 PR |
| [3. 智能体模式：Plan 和 Autopilot][ex3] | 智能体模式 | 规划、构建并审查功能 |
| [4. 自定义指令][ex4] | 上下文 | 更新并应用指令 |
| [5. 质量检查技能][ex5] | 检查 | 自定义并运行技能 |
| [6. 使用 Playwright MCP 验证][ex6] | 浏览器 | 使用 MCP 检查筛选功能 |
| [7. QA 智能体][ex7] | 需求和覆盖范围 | 收集验证证据 |
| [8. 创建并合并功能 PR][ex8] | 审查 | 审查更改并使用 Agent Merge |
| [9. 斜杠命令][ex9] | CLI | 探索命令和可选委派 |
| [10. 总结和后续步骤][ex10] | 总结 | 回顾工作流和资源 |
| [可选：集成 Foundry][foundry] | 托管智能体 | 部署智能体并连接到网站 |

## 先决条件

- [ ] 拥有有效的 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划的 GitHub 帐户
- [ ] 有权创建存储库和 codespace
- [ ] 熟悉终端的基本操作

> [!TIP]
> 通过验证的学生可以从 [GitHub Education][student-plan] 免费获取 GitHub Copilot。**Copilot Student** 计划包含本研讨会使用的智能体、MCP、代码审查和 Copilot CLI 功能。

> [!NOTE]
> 使用 Copilot Business 或 Enterprise 时，请确认管理员已启用 Copilot CLI。

## 开始

**[从先决条件开始 →][ex0]**

[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[student-plan]: https://github.com/education/students
[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
