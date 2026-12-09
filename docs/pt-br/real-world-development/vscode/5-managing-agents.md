---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

Quando o GitHub Copilot está no modo agente, ele trabalha de forma autônoma: explora o código, propõe alterações, edita arquivos e executa comandos. Como esse trabalho acontece no seu computador em tempo real, o Copilot Chat no VS Code mostra cada chamada de ferramenta e edição à medida que elas acontecem. Você pode revisar cada diff, aceitar ou rejeitar alterações individuais e direcionar a conversa com prompts de acompanhamento.

Neste exercício, você vai:

- monitorar o trabalho do agente de acessibilidade em tempo real;
- revisar e aceitar as alterações propostas;
- direcionar o agente no meio da sessão para adicionar um modo claro.

## Cenário

O agente personalizado usado no [Exercício 4][previous-lesson] está implementando o modo de alto contraste. Enquanto o trabalho avança, a equipe de design solicita também um modo claro para pessoas que consideram o tema padrão muito escuro.

## Monitorar o progresso do Copilot

O Copilot Chat mostra cada etapa: arquivos explorados, comandos executados e alterações propostas.

1. Retorne ao Copilot Chat do Exercício 4.
2. Observe as leituras e edições de arquivos e os comandos executados.
3. Quando o agente propor uma edição, revise o diff:
   - selecione **Keep** para aceitar;
   - selecione **Undo** para reverter e permitir outra tentativa.
4. Abra o indicador **Files changed** para ver todo o conjunto de arquivos modificado.

> [!NOTE]
> Se uma chamada de ferramenta exigir permissão, o agente solicitará confirmação. Aprove somente comandos que você considera seguros.

## Direcionar o agente para adicionar o modo claro

Com o modo de alto contraste implementado, continue a conversa para adicionar o modo claro. Como a sessão é a mesma, o agente mantém o contexto dos componentes, estilos e armazenamento local já utilizados.

1. Informe no campo do Copilot Chat:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. O agente retomará o trabalho e proporá as adições necessárias.
3. Revise cada edição com **Keep** ou **Undo**.
4. Se ele seguir uma direção indesejada, use **Stop** e envie uma instrução esclarecedora.

> [!TIP]
> Direcionar uma sessão em andamento é mais rápido do que começar do zero. Use prompts de acompanhamento para simplificar CSS, corrigir a direção ou ampliar o escopo.

## Revisar o conjunto de alterações

Antes de confirmar o trabalho:

1. Abra a visualização **Source Control** no VS Code.
2. Revise todos os arquivos alterados.
3. Confira componentes Astro, estilos, testes, atributos ARIA, navegação por teclado e armazenamento local.
4. Quando estiver satisfeito, prepare e confirme as alterações.

## Resumo e próximos passos

Você usou o modo agente do Copilot Chat para monitorar e direcionar uma sessão em andamento, revisando edições, aceitando ou rejeitando alterações e enviando prompts de acompanhamento.

Nesta lição, você explorou:

- o monitoramento em tempo real do trabalho de um agente;
- a aceitação ou rejeição de edições individuais;
- o direcionamento de uma sessão com prompts de acompanhamento.

Na [próxima lição][next-lesson], você publicará o trabalho de acessibilidade em uma pull request e revisará as alterações produzidas pelo agente personalizado.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Uso do modo agente][agent-mode]

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
