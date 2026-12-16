---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Copilot CLI のモード、カスタマイズ、MCP ツール、プルリクエストの自動化を学びながら、Tailspin Toys に 2 つの変更を加え、検証して公開します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** を使うと、エージェント型コーディング アシスタントとして GitHub Copilot をターミナルで利用できます。コードベースを調査し、コードを生成し、コマンドを実行し、外部ツールに接続できます。

Tailspin Toys の一連の作業を通じて、プロジェクトの準備、星評価の追加、フィルタリング機能の計画と実装、指示とスキルの適用、Playwright MCP によるテスト、QA エージェントによるレビュー、変更のマージを行います。PR は星評価とフィルタリングの 2 つ作成します。

## レッスン

| レッスン | トピック | 説明 |
| ------ | ----- | ----------- |
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストールして認証します |
| [2. 星評価を追加する][ex2] | 最初の変更 | 評価を表示し、最初の PR をマージします |
| [3. エージェント モード: Plan と Autopilot][ex3] | エージェント モード | 機能を計画、実装、レビューします |
| [4. カスタム指示][ex4] | コンテキスト | 指示を更新して適用します |
| [5. 品質チェック スキル][ex5] | チェック | スキルをカスタマイズして実行します |
| [6. Playwright MCP による検証][ex6] | ブラウザー | MCP でフィルタリングを確認します |
| [7. QA エージェント][ex7] | 要件とカバレッジ | 検証の証拠を集めます |
| [8. 機能 PR の作成とマージ][ex8] | レビュー | 変更を確認して Agent Merge を使います |
| [9. スラッシュ コマンド][ex9] | CLI | コマンドと任意の委任を試します |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフローと参考資料を確認します |
| [任意: Foundry の導入][foundry] | ホスト型エージェント | エージェントをデプロイしてサイトに接続します |

## 前提条件

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] リポジトリと codespace を作成する権限
- [ ] ターミナルの基本的な知識

> [!TIP]
> 認証済みの学生は [GitHub Education][student-plan] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** にはこのワークショップで使うエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれます。

> [!NOTE]
> Copilot Business または Enterprise では、管理者が Copilot CLI を有効にしていることを確認してください。

## はじめに

**[前提条件から開始 →][ex0]**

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
