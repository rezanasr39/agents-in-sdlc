---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] no GitHub Copilot permitem criar assistentes de IA especializados para tarefas ou áreas específicas do fluxo de desenvolvimento. Ao definir agentes por meio de arquivos Markdown na pasta `.github/agents` do repositório, você pode fornecer ao Copilot instruções específicas, boas práticas, padrões de código e conhecimento de domínio que o orientam a executar determinados tipos de trabalho com mais eficácia. A equipe pode transformar conhecimento em agentes reutilizáveis — como um agente de acessibilidade que aplica as diretrizes [WCAG][wcag], um agente de segurança que segue práticas de programação segura ou um agente de testes que mantém padrões consistentes.

Os agentes personalizados são definidos por arquivos Markdown em `.github/agents` no projeto ou globalmente em `~/.copilot/agents`. Cada arquivo possui frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento, a especialidade e as instruções do agente.

### Agentes personalizados comparados a habilidades de agentes

Há certa sobreposição entre agentes personalizados e [habilidades de agentes][agent-skills-concept]. Ambos são definidos principalmente por arquivos Markdown e instruem uma IA sobre como executar operações. Uma separação clara é: o **agente personalizado** é o trabalhador, e as **habilidades** são ferramentas.

Os agentes personalizados têm sua própria janela de contexto e foram criados para orquestrar habilidades — e até outros agentes — enquanto realizam o trabalho. Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site conforme as diretrizes de acessibilidade.

> [!NOTE]
> Não existe uma única maneira “correta” de criar um agente personalizado. Como ocorre em qualquer aplicação de IA, teste e itere até encontrar o que funciona para seus ambientes e cenários.

Nesta lição, você explorará:

- como os agentes personalizados são definidos;
- como atribuir uma tarefa a um agente personalizado.

## Cenário

A Tailspin Toys quer garantir que sua plataforma de crowdfunding seja acessível a todas as pessoas, independentemente das capacidades ou preferências visuais. Os comentários recentes indicaram que algumas pessoas acham o tema escuro atual difícil de ler devido ao contraste insuficiente entre texto e fundo. Para resolver essa questão, a equipe de design solicitou a implementação de um modo de alto contraste que possa ser ativado e desativado.

Como a acessibilidade é essencial, a equipe deseja implementar a melhoria rapidamente. Para isso, você usará um agente personalizado.

## Revisar o agente personalizado de acessibilidade

Um agente personalizado de acessibilidade já foi criado para você.

1. Retorne ao Codespace e abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.

> [!CAUTION]
> O frontmatter com `name` e `description` é obrigatório para agentes personalizados.

3. Leia as seções seguintes, que destacam:
   - responsabilidades principais ao gerar código para um site acessível;
   - boas práticas de acessibilidade;
   - exemplos de código em HTML, CSS e JavaScript;
   - erros comuns e armadilhas frequentes.

## Criar e atribuir um problema

O Mission Control é o local central para trabalhar com todos os agentes do ambiente. Você pode atribuir tarefas ao agente de nuvem do Copilot, acompanhar tarefas e redirecionar ou fornecer orientação adicional.

1. Acesse seu repositório.
2. Selecione a aba **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Defina o título como `Add high contrast mode to website`.
6. Defina a descrição como:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. Selecione **Create**.
8. À direita, selecione **Assign to Copilot**.
9. Selecione **Accessibility agent** na lista de agentes personalizados.
10. Selecione **Assign**.
11. Aguarde enquanto o Copilot trabalha no problema em segundo plano.

## Resumo e próximos passos

Nesta lição, você explorou os [agentes personalizados][custom-agents] do GitHub Copilot, que são assistentes especializados adaptados a tarefas e áreas específicas. Com agentes personalizados, sua equipe pode transformar conhecimentos e padrões em agentes reutilizáveis que orientam o Copilot.

Com o Copilot implementando o modo de alto contraste, agora você pode [monitorar e direcionar a sessão do agente][next-lesson] pelo Mission Control.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparar o uso de agentes personalizados na organização][org-custom-agents]
- [Preparar o uso de agentes personalizados na empresa][enterprise-custom-agents]

| [← Lição anterior: Agente de nuvem do Copilot][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
