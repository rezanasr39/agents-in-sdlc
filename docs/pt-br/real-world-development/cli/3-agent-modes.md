---
title: "Lição 3 - Modos de agente: Plan e Autopilot"
description: "Use o modo Plan para concordar com uma abordagem, o modo Autopilot para criar a filtragem a partir de um problema e o modo Interativo para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Começamos adicionando um recurso pequeno ao projeto. Alterações maiores exigem um processo mais robusto. Felizmente, o GitHub Copilot CLI foi criado para funcionar com o fluxo existente de uma organização, garantindo que construamos as coisas certas da maneira correta. Esta é a primeira de várias lições nas quais você seguirá um fluxo típico de desenvolvimento orientado por agentes, começando pelo uso de um problema para gerar um novo recurso, garantindo que o código seja válido, que o recurso se comporte como esperado e que, por fim, seja mesclado com sucesso ao projeto.

> [!NOTE]
> Você usará a mesma conversa e a mesma branch enquanto avança pelo fluxo de trabalho do recurso. Normalmente, haveria branches ou PRs diferentes para os diferentes tipos de arquivo em que você trabalharia, mas usaremos um atalho para nos concentrarmos nos conceitos principais.

Nesta lição, você vai:

- iniciar uma nova conversa do Copilot a partir de um problema do GitHub;
- definir os requisitos no modo Plan;
- implementar o novo recurso no modo Autopilot;
- revisar o código;
- validar o recurso manualmente em um navegador encaminhado.

Enquanto avança neste recurso, você atualizará as instruções do repositório, personalizará a habilidade existente `quality-checks`, adicionará validação MCP, criará um agente de QA e abrirá a PR do recurso.

## Cenário

O catálogo da Tailspin Toys está crescendo, e os visitantes precisam restringir os jogos por categoria e editora. O problema do backlog descreve o recurso, mas detalhes como a combinação de categorias precisam ser acordados antes da programação. Você usará o modo Plan para resolver essas decisões e, em seguida, autorizará uma implementação limitada com o Autopilot.

## Contexto

Introduzir agentes de programação com IA ao fluxo de desenvolvimento não altera os fundamentos. Na verdade, eles se tornam ainda mais importantes! A maioria das pessoas desenvolvedoras segue um fluxo semelhante a este:

1. Começar por um problema registrado que descreva o que precisa ser feito.
2. Criar um plano do que deve ser construído.
3. Construir e revisar o código.
4. Executar os testes para validar o código.
5. Validar manualmente a nova funcionalidade.
6. Criar uma pull request (PR).
7. Depois que o código for revisado e o processo de integração contínua for concluído com sucesso, mesclar o código.

> [!NOTE]
> Dependendo da sua equipe e organização, os detalhes exatos podem variar. Contudo, a maioria seguirá uma variação do tema apresentado acima.

Ao seguir essa abordagem padrão, você garante que o código gerado por IA atenda aos requisitos definidos e passe pelo mesmo processo de validação do código escrito manualmente.

## Modos de conversa

O **modo de conversa** controla o grau de autonomia do agente. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre os modos:

- **Interactive**: você e o agente trabalham juntos. O agente sugere alterações e aguarda sua entrada antes de continuar.
- **Plan**: o agente cria primeiro um plano e fica impedido de editar arquivos do projeto.
- **Autopilot**: o agente trabalha de forma autônoma, escrevendo código, executando testes e iterando até concluir a tarefa.

Comece no modo Plan, revise o plano e use o Autopilot para implementá-lo.

## Começar pelo problema

Antes de iniciar o trabalho de filtragem, retorne ao Codespace e confirme que o repositório e o terminal estão prontos.

1. Retorne ao Codespace. Se ele estiver parado, reinicie-o antes de continuar.
2. Confirme que a PR da classificação por estrelas foi mesclada.
3. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Atualize a `main` e crie uma branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicie o Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pressione <kbd>Tab</kbd> duas vezes para abrir a aba **Issues**.
7. Pressione <kbd>A</kbd> para mostrar todos os problemas.
8. Use as teclas de direção para destacar o problema chamado **Allow users to filter games by category and publisher**.
9. Pressione <kbd>C</kbd> para adicionar o problema ao prompt e retornar à aba **Session**.

Observe que o prompt agora começa com `#7` (ou um número semelhante). O `#` permite trazer um problema ou pull request (PR) do GitHub para o contexto.

## Planejar o recurso de filtragem

O planejamento permite definir a abordagem para implementar um recurso ou executar tarefas antes de entregá-lo ao Copilot. É sempre uma boa ideia dedicar um pouco de tempo ao planejamento de tarefas complexas. Vamos mudar para o modo Plan e pedir ao Copilot que crie o plano.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para mudar para o modo Plan. Confirme que o indicador de modo abaixo do prompt mostra **Plan**.
2. Depois da referência ao problema adicionada na etapa anterior, informe o seguinte prompt:

   ```plaintext
   Create a plan for implementing this feature.
   ```

O Copilot começará a montar o plano. Primeiro, ele explorará o projeto e, depois, determinará a melhor abordagem.

3. Durante o processo, o Copilot pode fazer perguntas sobre o funcionamento dos recursos de filtragem. Responda com base em suas preferências. Não há respostas erradas aqui!
4. Quando o plano estiver concluído, pressione <kbd>Control</kbd>+<kbd>E</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandir o plano.
5. Role para cima e para baixo para revisar o plano.
6. Peça ao Copilot que revise qualquer parte do plano que não corresponda às suas decisões.

## Aprovar o Autopilot

Com o plano escrito e revisado, é hora de implementá-lo! Vamos permitir que o Copilot trabalhe usando o Autopilot.

O Autopilot permitirá que o Copilot itere sobre o problema até acreditar que ele está concluído.

1. Selecione **Accept plan and build on autopilot (recommended)** ou a opção com rótulo semelhante na versão instalada.
2. Confirme que o indicador de modo abaixo do prompt mostra **Autopilot**.
3. Observe enquanto o Copilot percorre o plano estabelecido, gera código e executa testes.

> [!NOTE]
> A aprovação pode iniciar a implementação imediatamente, portanto revise o plano primeiro. Se o Copilot informar dependências ausentes ou conflito de porta, resolva o problema de configuração antes de considerar as verificações concluídas.

## Revisar e verificar a implementação

Depois que o código é gerado, ele precisa ser revisado antes da mesclagem, assim como qualquer outro código. Vamos revisar o código e executar o site para confirmar que tudo está correto.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Interativo. Confirme que o indicador de modo não mostra mais **Plan** nem **Autopilot**.
2. Digite `/diff` e inspecione a implementação da filtragem e os testes.
3. Compare o resultado com o problema e as decisões tomadas durante o planejamento.
4. Depois de revisar o código, pressione <kbd>Esc</kbd> para sair da visualização de diff.
5. Revise a saída das verificações do projeto e peça ao Copilot que resolva qualquer falha.

## Explorar a nova funcionalidade

Tudo bem, o código parece bom — mas ele é executado? Vamos iniciar o aplicativo como fizemos antes e abrir o site pela porta encaminhada do Codespaces.

1. Peça ao Copilot que inicie o aplicativo:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Quando o Codespaces informar que a porta `4321` está disponível, selecione **Open in Browser**.
3. Teste a filtragem por categoria, a filtragem por editora e as combinações acordadas no plano.
4. Confirme que o comportamento de redefinição e de resultados vazios corresponde ao problema e às suas decisões.
5. Retorne ao Codespace e peça ao Copilot que pare o servidor de desenvolvimento iniciado.

## Resumo e próximos passos

Você usou diferentes modos de conversa para criar e revisar um recurso. Nesta lição, você:

- iniciou uma nova conversa do Copilot a partir de um problema do GitHub;
- definiu requisitos no modo Plan;
- implementou o novo recurso usando o modo Autopilot;
- revisou o código;
- validou o recurso manualmente em um navegador encaminhado.

Em seguida, vamos analisar com mais profundidade como o código é gerado para garantir que siga as práticas documentadas, [usando instruções personalizadas][next-lesson].

## Recursos

- [Autopilot no GitHub Copilot CLI][autopilot]
- [Referência de comandos do Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
