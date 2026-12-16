---
slug: pt-br/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** no VS Code leva o GitHub Copilot ao editor de código. No Visual Studio Code e no GitHub Codespaces, você usará o modo de agente, conectará ferramentas pelo MCP e trabalhará com agentes personalizados sem sair do IDE.

Adicione instruções personalizadas e crie um recurso de filtragem na interface, na camada de dados e nos testes. Use o servidor MCP do Playwright para testar a funcionalidade no navegador antes de abrir um pull request. Depois, use um agente personalizado para acessibilidade e monitore e aprimore as mudanças do Copilot.

## Exercícios

| Exercício | Tópico | Descrição |
|----------|-------|-------------|
| [0. Pré-requisitos][ex0] | Configuração | Crie o repositório e o codespace |
| [1. Instruções personalizadas][ex1] | Contexto | Adicione e verifique instruções |
| [2. Modo de agente][ex2] | Código | Crie um recurso de filtragem |
| [3. MCP com Playwright][ex3] | Ferramentas externas | Teste o recurso no navegador |
| [4. Agentes personalizados][ex4] | Agentes especializados | Revise e use agentes personalizados |
| [5. Gerenciar agentes][ex5] | Monitoramento | Monitore e direcione sessões |
| [6. Iteração][ex6] | Revisão | Revise o trabalho e escolha os próximos passos |
| [Opcional: Incorporar o Foundry][foundry-toolkit] | Agentes de IA | Implante um agente e conecte-o ao site |

## Pré-requisitos

- [ ] Uma conta do GitHub com um plano **Copilot Student, Pro, Pro+, Business ou Enterprise** ativo
- [ ] Acesso ao GitHub Codespaces

> [!TIP]
> Estudantes verificados podem obter o GitHub Copilot gratuitamente pelo [GitHub Education][callout-student-plan-education]. O plano **Copilot Student** inclui o agente, MCP, revisão de código e Copilot CLI usados neste workshop.

[callout-student-plan-education]: https://github.com/education/students

## Comece

**[Comece pelo exercício 0: Pré-requisitos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
