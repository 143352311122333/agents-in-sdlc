---
slug: pt-br/real-world-development/cloud
title: "Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O **[agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** trabalha de forma assíncrona na nuvem. Atribua uma tarefa no GitHub e o agente explorará o repositório, fará mudanças e abrirá um pull request em segundo plano.

## Exercícios

| Exercício | Tópico | Descrição |
|----------|-------|-------------|
| [0. Pré-requisitos][ex0] | Configuração | Crie o repositório e o codespace |
| [1. Instruções personalizadas][ex1] | Contexto | Adicione instruções para o agente seguir |
| [2. Agente de nuvem][ex2] | Agente assíncrono | Atribua issues ao agente de nuvem |
| [3. Agentes personalizados][ex3] | Agentes especializados | Revise e use agentes personalizados |
| [4. Gerenciamento de agentes][ex4] | Monitoramento | Monitore e direcione sessões |
| [5. Iteração][ex5] | Revisão | Revise PRs e aprimore o trabalho do Copilot |

## Pré-requisitos

- [ ] Uma conta do GitHub com um plano **Copilot Student, Pro, Pro+, Business ou Enterprise** ativo
- [ ] O agente de nuvem habilitado para sua conta ou organização

> [!TIP]
> Estudantes verificados podem obter o GitHub Copilot gratuitamente pelo [GitHub Education][callout-student-plan-education]. O plano **Copilot Student** inclui o agente, MCP, revisão de código e Copilot CLI usados neste workshop.

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> O agente de nuvem está disponível nos planos **Copilot Student, Pro, Pro+, Business e Enterprise**, mas não no Copilot Free. Nos planos Business ou Enterprise, um administrador precisa habilitá-lo.

> [!NOTE]
> Este workshop não aborda MCP. Consulte o [workshop de CLI][cli] ou o [workshop de VS Code][vscode] para saber mais.

## Comece

**[Comece pelo exercício 0: Pré-requisitos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
[cli]: ../cli/
[vscode]: ../vscode/
