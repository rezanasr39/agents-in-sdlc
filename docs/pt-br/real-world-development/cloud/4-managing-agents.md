---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos exercícios anteriores, você pediu ao agente de nuvem do Copilot que assumisse três tarefas separadas voltadas à melhoria da experiência do usuário e à adição de funcionalidades. Embora o agente de nuvem tenha sido criado para operar de forma assíncrona e autônoma, monitorar essas tarefas continua importante.

No GitHub.com, a [página de agentes][agents-page] oferece diversas ferramentas para gerenciar tarefas atribuídas ao agente de nuvem. Nesse Mission Control, você pode ver todas as tarefas que têm pull requests abertas, explorar as operações realizadas e até direcionar uma sessão em andamento.

Nesta lição, você vai:

- explorar a página de agentes para monitorar tarefas do agente de nuvem;
- direcionar uma sessão em andamento para solicitar funcionalidades adicionais.

## Cenário

Depois de pedir ao agente que criasse o modo de alto contraste, a equipe percebeu que seria útil adicionar também um modo claro. Como o trabalho já envolvia atualizar o estilo do site e adicionar controles de alternância, incluí-lo parecia lógico. Você quer direcionar o trabalho do agente para que ele adicione o modo claro junto ao modo de alto contraste.

## Revisar as tarefas do agente de nuvem do Copilot

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel esquerdo. Ela incluirá tarefas atribuídas a você, como atualizar documentação, gerar APIs para modificar jogos e adicionar um modo de alto contraste ao site.
3. Selecione uma tarefa em execução e revise as operações realizadas pelo Copilot, como verificar o código, criar o ambiente, configurar servidores MCP e concluir as etapas da tarefa.

> [!NOTE]
> As etapas exatas variam conforme o estado do trabalho e a abordagem usada pelo Copilot.

4. Observe o painel da pull request à direita. Ele permite acompanhar a PR e os arquivos alterados.

## Direcionar o agente de nuvem

Agora que você viu as tarefas ativas, peça ao Copilot que inclua o modo claro enquanto ele trabalha no modo de alto contraste.

1. Selecione a sessão relacionada ao modo de alto contraste.

2. Observe a sessão por alguns minutos, até ela indicar que concluiu a configuração e iniciou o trabalho.

3. Na caixa de diálogo **Steer active session while Copilot is working**, informe:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece o prompt e o incorpora ao fluxo de trabalho.

## Deixar o Copilot executar o trabalho

Como antes, o Copilot trabalhará na tarefa atualizada e incorporará a nova solicitação depois de concluir a etapa em andamento.

## Resumo e próximos passos

Nesta lição, você explorou a página de agentes do Copilot, o hub central para monitorar e orientar tarefas do agente de nuvem do GitHub Copilot. Com o Mission Control, você pode acompanhar tarefas ativas e concluídas, revisar o trabalho realizado e redirecionar sessões em andamento.

Você praticou:

- o monitoramento de tarefas do agente de nuvem;
- o redirecionamento de uma sessão em andamento para solicitar funcionalidades adicionais.

Com o Copilot concluindo o trabalho dos recursos de acessibilidade, agora você pode [iterar nas pull requests criadas pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
