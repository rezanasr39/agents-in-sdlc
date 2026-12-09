---
title: "Exercício 2 - Adicionar novas funcionalidades com o modo agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até uma atualização simples em um aplicativo pode exigir alterações em vários arquivos e a execução de testes. O fluxo normal inclui localizar os arquivos necessários, fazer alterações, executar testes, depurar erros, descobrir outro arquivo esquecido e repetir o ciclo.

É aí que entra o modo agente do Copilot.

O modo agente foi criado para agir com mais autonomia no IDE. Ele se comporta de maneira semelhante à de uma pessoa desenvolvedora: começa explorando a estrutura do projeto, realiza as alterações necessárias, executa tarefas como testes e corrige erros encontrados.

> [!NOTE]
> Embora os nomes sejam semelhantes, o modo agente e o agente de nuvem oferecem experiências diferentes. O modo agente executa tarefas no IDE para obter ciclos rápidos de feedback. O agente de nuvem trabalha de forma assíncrona como um membro da equipe, usando problemas e pull requests.

Neste exercício, você aprenderá como:

- o modo agente do Copilot explora o projeto, identifica arquivos relevantes e faz alterações coordenadas;
- o GitHub Copilot Agent Mode implementa novos recursos na interface e na camada de dados;
- revisar alterações e testes gerados pelo modo agente antes da mesclagem.

## Cenário

À medida que a lista de jogos cresce, você deseja permitir a filtragem por categoria e editora. Você já adicionou o helper de editoras no exercício anterior e agora concluirá o restante da camada de dados, da interface e dos testes com o modo agente.

## Executar o site da Tailspin Toys

Antes de fazer alterações, explore o site para entender a funcionalidade atual.

O site é uma plataforma de crowdfunding para jogos de tabuleiro com tema de desenvolvimento. Ele permite listar jogos e exibir detalhes. O aplicativo único usa Astro e renderiza páginas como HTML estático durante a compilação. As páginas consultam um banco SQLite local diretamente no frontmatter, por meio do Drizzle ORM. Não há uma API de backend separada nem uma estrutura de interface no cliente. Os helpers reutilizáveis ficam em `src/lib/`, e toda interatividade usa scripts Astro pequenos e limitados com APIs DOM padrão.

1. Retorne ao Codespace e confirme que voltou à `main`.
2. Crie uma branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. Inicie o site:

   ```bash
   npm run dev
   ```

4. Abra a URL `http://localhost:4321` informada pelo servidor Astro.

> [!NOTE]
> Em um Codespace, ao selecionar o endereço localhost no terminal, o Codespaces redirecionará para uma URL privada como `https://<nome-do-codespace>-4321.app.github.dev/`.

## Explorar o backlog com o Copilot

> [!TIP]
> Abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa.

1. Selecione **Agent** no seletor de agentes da visualização de Chat.
2. Selecione o modelo disponível indicado pelo workshop ou o modelo preferido pela equipe.
3. Peça ao Copilot que liste e priorize os problemas do repositório:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Revise a lista e as prioridades geradas.

## Revisar os arquivos de instruções

Antes de iniciar o agente, revise o arquivo de instruções usado para fornecer contexto ao trabalho. O arquivo de interface do usuário em `.github/instructions/ui.instructions.md` contém orientação sobre como adicionar funcionalidades ao site.

## Implementar a funcionalidade de filtragem

São necessários pelo menos três tipos de atualização:

- adicionar ou aprimorar a lógica de filtragem na camada de dados em `src/lib/`;
- adicionar ou atualizar testes do comportamento de filtragem;
- atualizar a página da lista de jogos com a interface de filtragem.

1. Inicie uma nova conversa ou continue a atual.
2. Selecione **Add Context**, depois **Instructions** e o arquivo **ui**.
3. Confirme que **Agent** está selecionado.
4. Envie o prompt:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. Observe o agente localizar os helpers, a interface e os testes, fazer alterações e executar os testes.
6. Quando solicitado, selecione **Continue** para permitir a execução dos testes.
7. Revise o código gerado e quaisquer falhas corrigidas pelo agente.
8. Retorne ao navegador e teste a nova funcionalidade.
9. Depois da revisão, selecione **Keep** no Copilot Chat.

> [!CAUTION]
> É sempre importante revisar o código gerado pelo Copilot ou por outras ferramentas de IA.

## Resumo e próximos passos

Nesta lição, você aprendeu como:

- o modo agente do Copilot implementa recursos na interface e na camada de dados;
- o agente explora o projeto, identifica arquivos relevantes e coordena alterações;
- revisar alterações e testes antes da mesclagem.

Em seguida, [teste o recurso com o servidor Playwright MCP][next-lesson] e abra uma pull request.

## Recursos

- [Modos Ask, Edit e Agent do Copilot: quando usar cada um][choose-mode]
- [Modo agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
