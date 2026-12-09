---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Há poucas organizações — ou nenhuma — que não tenham dívidas técnicas. Elas podem incluir problemas de segurança não resolvidos, código legado que precisa ser atualizado ou solicitações de recursos que ficaram no backlog por falta de tempo para implementá-las. O agente de nuvem do GitHub Copilot foi criado para executar tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Quando o agente conclui o trabalho, gera uma pull request em rascunho para revisão humana. Isso permite delegar tarefas repetitivas, acelerar o desenvolvimento e liberar a equipe para se concentrar em itens de maior alcance.

Com o agente de nuvem do Copilot, você explorará:

- a personalização do ambiente usado para gerar código;
- a segurança das operações;
- a importância de definir problemas com um escopo claro;
- a atribuição de problemas ao Copilot.

## Cenários

A Tailspin Toys quer reduzir parte de sua dívida técnica. Os contratados que criaram a primeira versão do site deixaram a documentação em estado insatisfatório — na prática, ela quase não existe. Como primeiro passo, a equipe deseja adicionar comentários TSDoc a todas as funções exportadas do aplicativo.

A equipe de design também quer melhorar a descoberta de jogos. A página de detalhes de cada jogo deve mostrar títulos relacionados da mesma categoria, permitindo que as pessoas continuem navegando. A equipe não exige uma implementação totalmente aprimorada; precisa de uma versão utilizável para testes de aceitação da experiência de usuário.

Ambos são exemplos de tarefas que podem ser adiadas facilmente e são boas candidatas ao agente de nuvem do Copilot. Ele pode trabalhar nelas de forma assíncrona, permitindo que a pessoa desenvolvedora atenda a outras tarefas e, depois, revise o trabalho do Copilot.

## Apresentação do agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, de maneira semelhante à de uma pessoa desenvolvedora. Assim como em uma colaboração humana, isso pode ser feito de várias formas, inclusive pela [atribuição de um problema do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Após a atribuição, o Copilot cria uma pull request em rascunho para acompanhar o progresso, configura um ambiente e começa a trabalhar. Você pode acompanhar a sessão enquanto ela está em execução ou depois que ela terminar. Quando estiver pronta para sua revisão, o Copilot o marcará na pull request.

## A importância de instruções bem delimitadas

Não há mágica no GitHub Copilot — você não pode pular a etapa de pensar. Mesmo operações aparentemente simples carregam complexidade quando suas camadas são examinadas. Portanto, [delimite com cuidado as tarefas do agente de nuvem do Copilot][cloud-agent-best-practices]. Trate-o como uma pessoa parceira de programação com IA: trabalhe em etapas, aprenda, experimente e adapte-se ao longo do processo.

## Instruções personalizadas neste repositório

Os exercícios anteriores apresentaram instruções personalizadas e como elas orientam o Copilot. Antes de atribuir trabalho ao agente de nuvem, faça uma leitura dos arquivos de instruções já incluídos no repositório para observar seus efeitos depois.

1. Abra `.github/copilot-instructions.md` e revise a seção **Code standards**, especialmente as convenções de TypeScript e os comentários TSDoc.
2. Abra `.github/instructions/unit-tests.instructions.md` e observe o frontmatter `applyTo`, que limita essas instruções a arquivos `**/*.test.ts`.

Ao atribuir o problema `Code lacks documentation` na próxima seção, observe na pull request os comentários TSDoc, as convenções de TypeScript e os cabeçalhos de comentário provenientes desses arquivos.

## Configurar o ambiente de desenvolvimento do agente de nuvem

A criação de código exige um ambiente específico e scripts de configuração que garantam que tudo esteja pronto. O mesmo vale ao atribuir tarefas ao Copilot. O agente de nuvem usa o [GitHub Actions][github-actions] como ambiente. Você pode personalizá-lo criando um [fluxo de trabalho de configuração especial][setup-workflow] em `.github/workflows/copilot-setup-steps.yml`.

O ambiente já foi preparado para este laboratório e permite ao Copilot acessar Node.js, dependências do projeto, navegadores do Playwright para testes de ponta a ponta e o banco SQLite migrado e populado.

O fluxo de trabalho executa um único job chamado `copilot-setup-steps` antes que o Copilot comece a trabalhar na pull request. O gatilho `workflow_dispatch` permite executá-lo manualmente pela aba **Actions** para testar a configuração.

## Adicionar documentação

A documentação desatualizada ou ausente reduz a produtividade e dificulta manter o código ou integrar novas pessoas à equipe. O Copilot pode ajudar a gerar documentação, tornando esta uma tarefa adequada ao agente de nuvem.

1. Acesse seu repositório no github.com.
2. Selecione **Issues** e depois **New issue**.
3. Selecione **Blank issue**.
4. Defina o título como `Code lacks documentation`.
5. Defina a descrição como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Selecione **Create**.
7. À direita, selecione **Assign to Copilot**.
8. Selecione **Assign**.
9. Abra a pull request criada, que terá um título semelhante a `[WIP]: Code lacks documentation`.
10. Aguarde até que o Copilot crie uma lista de tarefas e apresente as etapas planejadas.
11. Acompanhe a sessão pela opção **View session**.

## Adicionar uma seção de jogos relacionados

Uma das vantagens do agente de nuvem é permitir que o trabalho seja dividido: você pode se concentrar em um conjunto de tarefas enquanto ele trabalha em outro.

1. Retorne ao repositório no github.com.
2. Crie um novo problema em branco.
3. Defina o título como `Show related games on the game details page`.
4. Defina a descrição como:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

5. Selecione **Create** e depois **Assign to Copilot**.

Em seguida, o Copilot indicará que está trabalhando no problema. Você não precisa monitorar a tarefa continuamente; revise o resultado quando ela estiver concluída.

## Resumo e próximos passos

Nesta lição, você explorou o [agente de nuvem do GitHub Copilot][copilot-agents], incluindo:

- personalização do ambiente de geração de código;
- restrições de segurança;
- importância de problemas com escopo claro;
- atribuição de problemas ao Copilot.

Agora você pode continuar com [agentes personalizados][next-lesson].

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuir problemas do GitHub ao Copilot][assign-issue]
- [Boas práticas para o fluxo de configuração do agente de nuvem][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
