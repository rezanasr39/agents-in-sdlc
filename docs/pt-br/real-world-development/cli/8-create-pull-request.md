---
title: "Lição 8 - Criar e mesclar a PR do recurso"
description: "Revise juntas a filtragem, as instruções, a atualização da habilidade, o perfil de QA e os testes; depois, crie uma PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

A implementação da filtragem, as atualizações das instruções, a atualização da habilidade, o perfil de garantia de qualidade (QA) e os testes foram salvos em uma única branch. Agora é hora de revisá-los juntos e abrir uma pull request. Você mesclou a pull request (PR) da classificação por estrelas manualmente; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, separaríamos o recurso, as atualizações das instruções, a atualização da habilidade e o agente de QA em algumas PRs diferentes. Para simplificar o workshop, você manteve o fluxo completo de filtragem e qualidade em uma única conversa e branch, com todo esse trabalho incluído nesta PR.

Nesta lição, você vai:

- aprender o que é o Agent Merge e como ele automatiza o ciclo de vida da mesclagem;
- inspecionar a alteração completa do recurso e as evidências de verificação;
- criar a PR da filtragem;
- habilitar o Agent Merge somente depois da revisão e confirmar a mesclagem da PR.

## Cenário

Ao longo do fluxo de filtragem, você usou o Copilot para planejar, implementar e verificar um recurso. Agora, a Tailspin Toys deseja automatizar o restante do trabalho da PR, mantendo a autorização da mesclagem sob o controle da pessoa desenvolvedora.

## Introdução ao Agent Merge

O **Agent Merge** automatiza o trabalho restante necessário para integrar uma pull request. Quando você o habilita, o Copilot resolve o que está bloqueando a PR — corrigindo verificações de integração contínua (CI) que falharam, respondendo a comentários de revisão e fazendo rebase quando necessário — e, então, habilita o auto-marge do GitHub quando o repositório permitir.

Até este ponto, você selecionou **Merge pull request** manualmente. O Agent Merge pode assumir essa responsabilidade. Revise o trabalho e confirme que ele está pronto antes de habilitar o Agent Merge.

## Usar o Agent Merge para gerenciar a PR

Com todo o código criado, vamos revisar o conjunto, criar a PR e permitir que o Agent Merge gerencie o restante do processo.

1. Retorne ao Codespace.
2. Abra a caixa de diálogo do agente digitando `/agent`.
3. Selecione **Default** na lista de opções e pressione <kbd>Enter</kbd>.
4. Crie uma nova PR usando o comando `/pr create`.
5. Ative o Agent Merge usando `/pr agentmerge`.
6. O Copilot acompanhará o processo de integração contínua da PR. Quando tudo estiver concluído com sucesso, ele realizará a mesclagem.
7. Confirme que você recebeu uma mensagem do Copilot semelhante a “PR #14 was squash-merged successfully.”

> [!IMPORTANT]
> O Agent Merge não contorna aprovações obrigatórias, proteção de branch, filas de mesclagem, configurações do repositório ou permissões ausentes. Se estiver bloqueado, leia o motivo informado e conclua a mesclagem revisada manualmente, desde que seu repositório permita.

## Resumo e próximos passos

Você automatizou várias partes do processo de desenvolvimento, incluindo geração de código, teste e validação do código e, agora, o processo de pull request. Você:

- aprendeu o que é o Agent Merge e como ele automatiza o ciclo de vida da mesclagem;
- inspecionou a alteração completa do recurso e as evidências de verificação;
- criou a PR da filtragem;
- habilitou o Agent Merge somente depois da revisão e confirmou a mesclagem da PR.

Em seguida, você [explorará outros comandos de barra úteis do Copilot CLI][next-lesson] para contexto, modelos, compartilhamento e delegação opcional para a nuvem.

## Recursos

- [Gerenciar pull requests com o Copilot CLI][manage-prs]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
