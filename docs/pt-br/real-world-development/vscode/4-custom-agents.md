---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] no GitHub Copilot permitem criar assistentes de IA especializados para tarefas ou áreas específicas do fluxo de desenvolvimento. Ao definir agentes em arquivos Markdown na pasta `.github/agents` do repositório, você pode fornecer ao Copilot instruções específicas, boas práticas, padrões de código e conhecimento de domínio.

Os agentes personalizados são definidos por arquivos Markdown em `.github/agents` ou globalmente em `~/.copilot/agents`. Cada arquivo contém frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt que define o comportamento e as instruções do agente.

### Agentes personalizados comparados a habilidades de agentes

Agentes personalizados e [habilidades de agentes][agent-skills-concept] têm alguma sobreposição. Ambos são definidos por arquivos Markdown e instruem uma IA sobre como executar operações. De modo geral, o **agente personalizado** é o trabalhador e as **habilidades** são ferramentas.

> [!NOTE]
> Não existe uma única maneira correta de criar um agente personalizado. Teste e itere para encontrar o que funciona no seu ambiente.

Neste exercício, você vai:

- revisar um agente personalizado de acessibilidade existente;
- usar esse agente no Copilot Chat para implementar um modo de alto contraste.

## Cenário

A Tailspin Toys deseja garantir que sua plataforma seja acessível a todas as pessoas. O feedback recente destacou que algumas pessoas acham o tema escuro atual difícil de ler devido ao contraste insuficiente. A equipe de design solicitou um modo de alto contraste que possa ser ativado e desativado.

## Revisar o agente personalizado de acessibilidade

1. Retorne ao Codespace e crie uma branch nova a partir da `main`:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. Abra `.github/agents/accessibility.md`.
3. Observe o frontmatter YAML com `name` e `description`.

> [!CAUTION]
> O frontmatter com `name` e `description` é obrigatório.

4. Revise as seções seguintes sobre:
   - responsabilidades principais ao gerar código acessível;
   - boas práticas de acessibilidade;
   - exemplos em HTML, CSS e JavaScript;
   - erros e armadilhas comuns.

## Usar o agente personalizado no Copilot Chat

O VS Code mostra todos os agentes personalizados definidos em `.github/agents` no seletor de agentes do Copilot Chat.

1. Selecione **Agent** no seletor de agentes.
2. Selecione **Accessibility agent** na lista.
3. Envie o seguinte prompt:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. Aguarde o Copilot explorar o projeto, propor alterações e editá-los.
5. Observe o indicador **Files changed** e revise cada arquivo modificado.

> [!NOTE]
> Esse processo pode levar alguns minutos. O Copilot fará alterações reais em componentes Astro, CSS e testes relacionados.

## Resumo e próximos passos

Nesta lição, você explorou como agentes personalizados são definidos e como usar um agente especializado no modo agente do Copilot Chat.

Em seguida, você [monitorará e direcionará o trabalho do agente][next-lesson], incluindo a adição de um modo claro à mesma sessão.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Criar agentes personalizados no IDE][creating-custom-agents-ide]
- [Agentes personalizados no VS Code][custom-agents-vscode]
- [Configuração de agentes personalizados][custom-agents-config]
- [Agentes personalizados no awesome-copilot][awesome-copilot-agents]

| [← Lição anterior: Testar o recurso com o Playwright MCP][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
