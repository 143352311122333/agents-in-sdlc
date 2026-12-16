---
slug: pt-br/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Crie, verifique e entregue duas mudanças na Tailspin Toys enquanto aprende os modos, as personalizações, as ferramentas MCP e a automação de pull requests do Copilot CLI."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O **[GitHub Copilot CLI][about-copilot-cli]** leva o GitHub Copilot ao terminal como assistente de programação agêntico. Ele explora bases de código, gera código, executa comandos e se conecta a ferramentas externas pela linha de comando.

O workshop acompanha um fluxo contínuo na Tailspin Toys: preparar o projeto, adicionar avaliações por estrelas, planejar e implementar a filtragem, aplicar instruções e skills, testar com Playwright MCP, revisar com um agente de QA e mesclar as mudanças. Você criará dois PRs: um para as avaliações e outro para a filtragem e as melhorias de qualidade.

## Lições

| Lição | Tópico | Descrição |
| ------ | ----- | ----------- |
| [0. Pré-requisitos][ex0] | Configuração | Crie o repositório e o Codespace |
| [1. Instalar o Copilot CLI][ex1] | Instalação | Instale e autentique o Copilot CLI |
| [2. Adicionar avaliações por estrelas][ex2] | Primeira mudança | Exiba as avaliações e mescle seu primeiro PR |
| [3. Modos de agente: Plan e Autopilot][ex3] | Modos de agente | Planeje, desenvolva e revise o recurso |
| [4. Instruções personalizadas][ex4] | Contexto | Atualize e aplique as instruções |
| [5. Skill de verificação de qualidade][ex5] | Verificações | Personalize e execute a skill |
| [6. Validar com Playwright MCP][ex6] | Navegador | Inspecione a filtragem com MCP |
| [7. Agente de QA][ex7] | Requisitos e cobertura | Reúna evidências de verificação |
| [8. Criar e mesclar o PR][ex8] | Revisão | Revise a mudança e use o Agent Merge |
| [9. Comandos de barra][ex9] | CLI | Explore comandos e delegação opcional |
| [10. Encerramento e próximos passos][ex10] | Resumo | Revise o fluxo e outros recursos |
| [Opcional: Incorporar o Foundry][foundry] | Agentes hospedados | Implante um agente e conecte-o ao site |

## Pré-requisitos

- [ ] Uma conta do GitHub com um plano **Copilot Student, Pro, Pro+, Business ou Enterprise** ativo
- [ ] Permissão para criar um repositório e um codespace
- [ ] Familiaridade básica com terminal

> [!TIP]
> Estudantes verificados podem obter o GitHub Copilot gratuitamente pelo [GitHub Education][student-plan]. O plano **Copilot Student** inclui o agente, MCP, revisão de código e Copilot CLI usados neste workshop.

> [!NOTE]
> No Copilot Business ou Enterprise, confirme se o administrador habilitou o Copilot CLI.

## Comece

**[Comece pelos pré-requisitos →][ex0]**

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
