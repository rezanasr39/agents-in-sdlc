---
title: "Lição 7 - Criar e usar um agente de QA"
description: "Crie um agente personalizado de QA que combine requisitos do problema, a habilidade quality-checks e o Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Você usou a habilidade `quality-checks` para executar verificações automatizadas e o Playwright MCP para observar a experiência de filtragem em um navegador. Agora, reunirá esses recursos em um agente personalizado com um processo de QA claramente definido.

Nesta lição, você vai:

- explorar como um agente personalizado trabalha com instruções, habilidades e ferramentas MCP;
- criar e revisar um perfil reutilizável de garantia de qualidade;
- selecionar o agente de QA e revisar suas descobertas em relação ao problema de filtragem.

## Cenário

A Tailspin Toys deseja uma revisão consistente de requisitos, qualidade do código, verificações automatizadas, cobertura de testes e comportamento no navegador antes de abrir uma pull request (PR). Um agente personalizado pode coordenar esse processo de QA e fornecer um relatório reutilizável.

## O que é um agente personalizado?

Um agente personalizado é uma versão especializada do Copilot definida em um perfil Markdown. O perfil descreve o propósito do agente, suas instruções e as ferramentas disponíveis. Neste workshop, você definirá uma função de QA em `.github/agents/qa.agent.md` e a selecionará no Copilot CLI.

As personalizações usadas até aqui têm funções diferentes. As instruções do repositório descrevem os padrões da equipe. A habilidade `quality-checks` reúne verificações repetíveis. O Playwright MCP fornece ferramentas de navegador. O perfil de QA informa ao Copilot como usar esses recursos para avaliar os requisitos e informar as descobertas. Ele não substitui essas capacidades nem exige outra conversa.

## Criar o perfil de QA

Antes de abrir a PR do recurso, você pedirá ao Copilot que crie um perfil reutilizável de QA. O perfil definirá tanto as verificações executadas pelo QA quanto os limites que ele deve respeitar.

1. Retorne ao Codespace e confirme que a conversa de filtragem está no modo Interativo.
2. Peça ao agente padrão que crie o novo agente personalizado:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspecionar o perfil

Antes de usar o novo agente, revise o perfil para confirmar que o Copilot registrou o fluxo de QA e os limites pretendidos. Isso evita que um agente incompleto ou excessivamente amplo altere o recurso quando você deseja apenas verificá-lo.

1. Digite `/diff` e abra `.github/agents/qa.agent.md`.
2. Leia o frontmatter. A `description` é obrigatória; `name` é opcional, mas incluí-lo dá ao agente um nome de exibição claro.
3. Leia as instruções do perfil e confirme que o QA começa pelos requisitos, segue as instruções do repositório, executa a habilidade `quality-checks` e usa o Playwright MCP.
4. Confirme que o QA informa evidências de apoio, pede autorização antes de alterar o código de implementação e não confirma alterações nem abre pull requests.
5. Se o perfil gerado não incluir alguma dessas responsabilidades ou limites, peça ao agente padrão que o revise antes de continuar.

## Executar o QA contra o problema

O Copilot CLI carrega os agentes do projeto quando uma conversa é iniciada. Retome a mesma conversa de filtragem depois de criar o perfil e selecione o QA para que ele use o problema e as decisões de planejamento já presentes no contexto.

1. Habilite o agente usando o seguinte prompt:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como você acabou de criar o agente, ele pode não aparecer na lista de agentes disponíveis. Ele está presente, e o comando acima o ativará.

2. Use o prompt a seguir para pedir ao agente de QA que revise o recurso:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. O agente de QA começa a trabalhar!
4. Leia o relatório fornecido quando ele terminar!

## Resumo e próximos passos

Você adicionou uma função especializada reutilizável ao fluxo de trabalho e revisou o trabalho dela. Nesta lição, você:

- explorou como um agente personalizado trabalha com instruções, habilidades e ferramentas MCP;
- criou e inspecionou um perfil reutilizável de garantia de qualidade;
- selecionou o agente de QA e revisou suas descobertas em relação ao problema de filtragem.

Agora a implementação, a atualização da habilidade, o perfil de QA, os testes e o relatório de verificação estão prontos para revisão. Em seguida, você [os reunirá em uma PR de recurso e usará o Agent Merge][next-lesson].

## Recursos

- [Criar agentes personalizados para o Copilot CLI][create-agents]
- [Configuração de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
