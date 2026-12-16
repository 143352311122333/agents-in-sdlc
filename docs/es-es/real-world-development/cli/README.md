---
slug: es-es/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Crea, verifica y entrega dos cambios de Tailspin Toys mientras aprendes los modos, las personalizaciones, las herramientas MCP y la automatización de solicitudes de incorporación de cambios de Copilot CLI."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** lleva GitHub Copilot al terminal como asistente de programación con agentes. Explora bases de código, genera código, ejecuta comandos y se conecta a herramientas externas desde la línea de comandos.

El taller sigue un flujo continuo de Tailspin Toys: preparar el proyecto, añadir valoraciones con estrellas, planificar y crear una funcionalidad de filtrado, aplicar instrucciones y habilidades, probar con Playwright MCP, revisar con un agente de QA y combinar los cambios. Crearás dos PR: una para las valoraciones y otra para el filtrado y sus mejoras de calidad.

## Lecciones

| Lección | Tema | Descripción |
| ------ | ----- | ----------- |
| [0. Requisitos previos][ex0] | Configuración | Crea el repositorio y el codespace |
| [1. Instalar Copilot CLI][ex1] | Instalación | Instala y autentica Copilot CLI |
| [2. Añadir valoraciones con estrellas][ex2] | Primer cambio | Muestra las valoraciones y combina tu primera PR |
| [3. Modos de agente: Plan y Autopilot][ex3] | Modos de agente | Planifica, implementa y revisa la funcionalidad |
| [4. Instrucciones personalizadas][ex4] | Contexto | Actualiza y aplica las instrucciones |
| [5. Habilidad de comprobación de calidad][ex5] | Comprobaciones | Personaliza y ejecuta la habilidad |
| [6. Validar con Playwright MCP][ex6] | Navegador | Comprueba el filtrado con MCP |
| [7. Agente de QA][ex7] | Requisitos y cobertura | Reúne pruebas de verificación |
| [8. Crear y combinar la PR][ex8] | Revisión | Revisa el cambio y usa Agent Merge |
| [9. Comandos de barra][ex9] | CLI | Explora comandos y delegación opcional |
| [10. Cierre y siguientes pasos][ex10] | Resumen | Repasa el flujo y otros recursos |
| [Opcional: Incorporar Foundry][foundry] | Agentes alojados | Implementa un agente y conéctalo al sitio |

## Requisitos previos

- [ ] Una cuenta de GitHub con un plan **Copilot Student, Pro, Pro+, Business o Enterprise** activo
- [ ] Permiso para crear un repositorio y un codespace
- [ ] Conocimientos básicos del terminal

> [!TIP]
> Los estudiantes verificados pueden obtener GitHub Copilot gratis a través de [GitHub Education][student-plan]. El plan **Copilot Student** incluye el agente, MCP, la revisión de código y Copilot CLI que se usan en este taller.

> [!NOTE]
> En Copilot Business o Enterprise, confirma que el administrador haya habilitado Copilot CLI.

## Empezar

**[Empieza con los requisitos previos →][ex0]**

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
