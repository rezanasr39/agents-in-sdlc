---
title: "Exercício 5: Iterar no trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Ao longo deste laboratório, você trabalhou com o GitHub Copilot em várias tarefas destinadas a melhorar a experiência do usuário e adicionar funcionalidades. Você pediu ao Copilot que adicionasse documentação ao código, criasse a seção de jogos relacionados para a equipe de design e implementasse recursos de acessibilidade, incluindo os modos de alto contraste e claro. Agora você vai revisar as alterações e, quando necessário, enviar comentários ao Copilot para melhorar o trabalho.

### Cenário

Os fundamentos de design de software e DevOps não mudam com a entrada da IA generativa. Você deve sempre revisar o código gerado e seguir o processo normal de DevOps. Revise as sugestões do GitHub Copilot para documentação, jogos relacionados e recursos de acessibilidade antes de solicitar revisão da equipe.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem executa tarefas de forma assíncrona e sem supervisão direta, existem restrições de segurança:

- o Copilot tem acesso somente leitura ao repositório e acesso de gravação somente à branch que usará;
- o agente de nuvem é executado dentro do GitHub Actions em um ambiente separado e temporário;
- os fluxos de trabalho do GitHub Actions exigem aprovação humana antes da execução;
- o acesso a recursos externos é limitado por padrão, inclusive o acesso a servidores MCP.

## Revisar a documentação gerada

Comece pela primeira pull request criada pelo agente de nuvem do Copilot.

1. Retorne ao repositório no github.com.
2. Selecione **Pull Requests**.
3. Abra a pull request chamada algo como **Add missing documentation**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, a PR conterá a marca **[WIP]**. Aguarde a conclusão; isso pode levar alguns minutos.

4. Selecione a aba **Files changed** e revise as alterações.
5. Procure comentários TSDoc, convenções de TypeScript e cabeçalhos de comentário.
6. Quando a revisão estiver concluída e o resultado parecer correto, volte à aba **Conversation**.
7. Aprove os fluxos de trabalho que estiverem aguardando aprovação.
8. Confirme que as verificações do projeto passaram no aplicativo Astro único.

## Solicitar alterações ao GitHub Copilot

Trabalhar com o Copilot em uma PR não precisa ser unidirecional. Você pode marcar o Copilot em comentários da conversa ou comentários internos no código. Ele iniciará uma nova sessão para tratar da solicitação.

Exemplos de solicitações:

- adicionar cabeçalhos de comentário ao início de cada arquivo;
- adicionar comentários TSDoc a arquivos TypeScript e Astro;
- criar um README com a descrição da estrutura do aplicativo Astro.

1. Adicione um comentário solicitando uma alteração e marque **@copilot**.
2. Selecione **View Session** para acompanhar o trabalho.
3. Quando o Copilot concluir as alterações, revise o novo commit na aba **Files changed**.
4. Continue iterando até ficar satisfeito. Depois, converta a PR de rascunho em PR pronta para revisão e mescle-a na branch principal.

## Revisar o recurso de jogos relacionados

1. Abra a PR chamada algo como **Show related games on the game details page**.
2. Revise o diff.
3. Confirme os testes e as verificações.
4. Opcionalmente, mude para a branch no Codespace e teste manualmente o recurso.

Você pode solicitar novos ajustes ao Copilot por meio de comentários na aba **Conversation**.

## Revisar os recursos de acessibilidade

Revise a PR que contém o modo de alto contraste atribuído no Exercício 3 e o modo claro solicitado no Exercício 4.

1. Abra a PR correspondente.
2. Revise os componentes da interface usados para alternar modos.
3. Confirme o uso de armazenamento local para persistir preferências.
4. Revise as alterações de CSS dos modos de alto contraste e claro.
5. Confira atributos de acessibilidade, como rótulos ARIA e navegação por teclado.
6. Revise o código que controla a troca de modos.
7. Aprove os fluxos de trabalho pendentes e confirme que as verificações passaram.

Se encontrar uma preocupação de acessibilidade, marque **@copilot** em um comentário para solicitar uma atualização.

## Exercício opcional — continuar delegando

O agente de nuvem funciona melhor quando recebe itens reais do backlog. Registre outros problemas e atribua-os ao Copilot:

- criar um formulário de interesse de apoiadores na página de detalhes do jogo;
- implementar paginação na página da lista de jogos;
- adicionar validação de entrada e tratamento de erros aos helpers de acesso a dados.

## Resumo

Você concluiu o workshop do agente de nuvem. Ao longo das lições, você:

- inspecionou os arquivos de instruções personalizados;
- atribuiu problemas ao agente de nuvem e acompanhou seu trabalho assíncrono;
- criou e usou um agente personalizado de acessibilidade;
- usou a página de agentes do Copilot para monitorar e direcionar uma sessão;
- revisou e iterou nas pull requests, marcando `@copilot` para solicitar alterações.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir problemas do GitHub ao Copilot][assign-issue]
- [Configurar o ambiente do agente de nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem][agent-firewall]

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
