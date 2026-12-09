---
title: "Exercício 3 - Testar o recurso com o servidor Playwright MCP"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Modo agente][previous-lesson] · [Próxima lição: Agentes personalizados →][next-lesson]

Você acabou de criar o recurso de filtragem no modo agente. Antes de abrir uma pull request, deve confirmar que ele funciona no navegador. Em vez de percorrer o aplicativo manualmente, você conectará o **servidor Playwright MCP** e permitirá que o Copilot controle um navegador real para testar o recurso.

Neste exercício, você vai:

- aprender o que é o Model Context Protocol (MCP) e como servidores MCP ampliam o Copilot;
- adicionar o servidor Playwright MCP ao workspace;
- pedir ao Copilot que use o servidor para testar manualmente a filtragem;
- publicar a branch e abrir uma pull request.

## O que é o Model Context Protocol (MCP)?

O modo agente fica muito mais poderoso quando pode ir além do editor. O Model Context Protocol (MCP) permite ao Copilot conversar com ferramentas e serviços externos por meio de uma interface padrão.

O [Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) oferece aos agentes de IA uma maneira de se comunicar com ferramentas e serviços externos em tempo real. Assim, eles podem acessar informações atualizadas e executar ações em seu nome.

- **[Servidor MCP do GitHub](https://github.com/github/github-mcp-server)** fornece APIs para gerenciar repositórios, problemas e pull requests.
- **[Servidor MCP do Playwright](https://github.com/microsoft/playwright-mcp)** fornece automação de navegador.

> [!CAUTION]
> Trate servidores MCP como outras dependências do projeto. Antes de usar um deles, revise o código-fonte, confirme o fornecedor e considere as implicações de segurança.

## Revisar a configuração MCP

O arquivo `.vscode/mcp.json` configura os servidores MCP disponíveis neste workspace do VS Code.

1. Abra `.vscode/mcp.json`.
2. Confirme que o servidor `github` já está configurado:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

O servidor remoto do GitHub não exige instalação local; o VS Code se conecta por HTTP e solicita autenticação na primeira utilização.

## Adicionar o servidor Playwright MCP

1. Em `.vscode/mcp.json`, adicione o servidor `playwright`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. Salve o arquivo.

Diferentemente do servidor remoto do GitHub, o Playwright é um servidor local iniciado pelo VS Code por meio de `npx`. A opção `--headless` executa o navegador sem interface gráfica, necessária em um Codespace.

## Iniciar e confiar no servidor

1. Selecione a ação **Start** exibida acima da entrada `playwright`.
2. Se o VS Code pedir para confirmar confiança no servidor, revise a configuração e confirme.

Iniciar o servidor manualmente é opcional. O VS Code também pode iniciá-lo na primeira utilização.

## Testar o recurso de filtragem

Com o servidor conectado e o aplicativo em execução, peça ao Copilot que exercite o recurso:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Leia o relatório contra os critérios de aceitação do problema. Se algo estiver incorreto, peça ao agente que ajuste o código antes de abrir a PR.

## Publicar a branch e criar uma pull request

1. Abra o painel **Source Control**.
2. Prepare as alterações com o botão **+**.
3. Gere uma mensagem de commit com o botão **Sparkle**.
4. Selecione **Publish** para enviar a branch.
5. No Copilot Chat, abra uma conversa nova e confirme que **Agent** está selecionado.
6. Peça ao Copilot:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

7. Se solicitado, autentique-se no GitHub e permita o uso da ferramenta.
8. Abra a PR criada pelo Copilot, mas não a mescle ainda.

## Resumo e próximos passos

Nesta lição, você:

- aprendeu o que é MCP e como servidores MCP ampliam o Copilot;
- adicionou o servidor Playwright MCP;
- testou a filtragem em um navegador real;
- publicou a branch e abriu uma pull request.

Em seguida, [crie um agente personalizado][next-lesson] para simplificar tarefas específicas, como revisões de acessibilidade.

## Recursos

- [O que é MCP e por que todos estão falando dele?][mcp-blog-post]
- [Servidor Microsoft Playwright MCP][playwright-mcp-server]
- [Servidor MCP do GitHub][github-mcp-server]
- [Registro MCP do GitHub][mcp-registry]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
