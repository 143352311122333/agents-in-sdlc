---
slug: ja-jp/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** を使うと、使い慣れたコード エディターで GitHub Copilot を利用できます。エージェント モード、MCP による外部ツールへの接続、カスタム エージェントを IDE から離れずに使います。

カスタム指示を追加し、UI、データ層、テストにまたがるフィルタリング機能を作成します。Playwright MCP サーバーでブラウザー テストを行い、プルリクエストを作成する前に機能を確認します。最後にアクセシビリティ向けのカスタム エージェントを使い、Copilot の変更を監視して改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと codespace を作成します |
| [1. カスタム指示][ex1] | コンテキスト | VS Code で指示を追加して確認します |
| [2. エージェント モード][ex2] | コード生成 | フィルタリング機能を作成します |
| [3. Playwright を使った MCP][ex3] | 外部ツール | ブラウザーで機能をテストします |
| [4. カスタム エージェント][ex4] | 専門エージェント | カスタム エージェントを確認して使用します |
| [5. エージェントの管理][ex5] | モニタリング | セッションを監視して誘導します |
| [6. 反復][ex6] | レビュー | 作業を確認して次のステップを選びます |
| [任意: Foundry の導入][foundry-toolkit] | AI エージェント | エージェントをデプロイしてサイトに接続します |

## 前提条件

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] GitHub Codespaces へのアクセス

> [!TIP]
> 認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** にはこのワークショップで使うエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれます。

[callout-student-plan-education]: https://github.com/education/students

## はじめに

**[演習 0: 前提条件から開始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
