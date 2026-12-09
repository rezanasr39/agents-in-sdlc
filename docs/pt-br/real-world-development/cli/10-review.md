---
title: "Lição 10 - Encerramento e próximos passos"
description: "Recapitule o fluxo de trabalho da Copilot CLI, duas pull requests, personalizações reutilizáveis e outros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Você usou o GitHub Copilot CLI em um fluxo de trabalho contínuo da Tailspin Toys. Você:

- preparou um Codespace, instalou o Copilot CLI, explorou o projeto e encontrou o problema de filtragem preparado;
- adicionou classificações por estrelas, revisou o resultado em um navegador encaminhado e mesclou manualmente sua primeira pull request (PR);
- começou pelo problema de filtragem, definiu a abordagem no modo Plan, criou a solução no modo Autopilot e a revisou no modo Interativo;
- orientou o agente com instruções personalizadas, personalizou a habilidade existente `quality-checks` e a usou para executar testes unitários, lint e verificações de tipos;
- adicionou o servidor Model Context Protocol (MCP) do Playwright e o usou para explorar a filtragem em um navegador real;
- criou e selecionou um agente personalizado de garantia de qualidade (QA) para avaliar requisitos, cobertura, resultados de habilidades e evidências do navegador;
- revisou a alteração completa de filtragem e autorizou o Agent Merge da PR de filtragem;
- explorou comandos de barra para contexto, modelos, compartilhamento e delegação opcional para a nuvem.

## O que você entregou

O workshop tem dois marcos de PR, cada um em sua própria branch criada a partir da `main` atualizada:

1. **Classificações por estrelas:** exiba a `starRating` existente e um estado explícito de sem classificação nos cards dos jogos.
2. **Fluxo de trabalho de filtragem e qualidade:** implemente a filtragem, atualize as instruções e aplique-as ao recurso, personalize o relatório da `quality-checks`, crie um perfil de QA e inclua os testes associados.

Da fase de planejamento da filtragem até a abertura da PR, você usou a mesma conversa e branch. Combinamos esse trabalho em uma única PR para simplificar o workshop.

## Diferentes tipos de verificação

Você verificou o código de várias maneiras: testes automatizados, sua própria inspeção no navegador e exploração do navegador pelo Copilot por meio do MCP. A habilidade `quality-checks` executou testes unitários, lint e verificações de tipos e informou os resultados em seu novo formato. O QA reuniu esses resultados com uma revisão dos requisitos e da cobertura dos testes antes da PR.

Os testes adicionados devem fechar lacunas reais; uma execução de QA que não precise de novos testes pode estar correta. Revise o código e as evidências antes de autorizar a mesclagem e atualize as evidências afetadas depois das alterações.

## Boas práticas

O contexto e as ferramentas fornecidas ao Copilot moldam o trabalho dele. Neste workshop, você atualizou instruções, personalizou uma habilidade, criou um perfil de QA e configurou um servidor MCP. Reutilize essas personalizações entre conversas e ajuste-as conforme as necessidades da sua equipe. As instruções definem padrões, as habilidades descrevem tarefas repetíveis, os agentes personalizados definem funções especialistas e os servidores MCP conectam ferramentas externas. Revise as alterações reais e os resultados das ferramentas, não apenas o resumo do agente.

Associe o **modo e o modelo** à tarefa. Use o **Plan** para pensar em uma abordagem antes da implementação, o **Interactive** para acompanhar alterações específicas e o **Autopilot** para tarefas bem delimitadas. Escolha um modelo mais rápido para edições rotineiras e um modelo mais capaz para trabalhos complexos.

O contexto continua tão importante quanto a infraestrutura. Descrever claramente *o que* você quer criar, *por que* e *como* altera significativamente o resultado.

## Outros recursos para explorar

Você já viu o fluxo de trabalho principal. Veja mais alguns recursos da CLI que valem a pena explorar:

- `/review` para pedir ao agente de revisão de código que analise as alterações;
- `/rubber-duck` para conversar sobre um problema e obter outra perspectiva;
- `/fleet` para orquestrar subtarefas independentes em paralelo;
- `/worktree` para isolar uma tarefa separada;
- `/delegate` para enviar uma tarefa ao agente de nuvem do Copilot.

## Próximos passos

A melhor maneira de melhorar com qualquer ferramenta é continuar usando-a! Use-a para código de produção, projetos pessoais e aquele pequeno aplicativo que você planeja criar há anos. Compartilhe o que aprendeu com sua equipe e aprenda com ela. E, como sempre, explore a documentação.

Se quiser ampliar a Tailspin Toys pelo terminal, continue com a série opcional [Foundry Backer Concierge][foundry]. Para comparar outros ambientes, explore o [workshop do VS Code][vscode], o [workshop do aplicativo GitHub Copilot][app] ou o [workshop do agente de nuvem do Copilot][cloud].

## Recursos

- [Sobre o GitHub Copilot CLI][about-cli]
- [Referência de comandos do Copilot CLI][cli-reference]
- [Personalizar o Copilot CLI][customize-cli]
- [Gerenciar pull requests com o Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
