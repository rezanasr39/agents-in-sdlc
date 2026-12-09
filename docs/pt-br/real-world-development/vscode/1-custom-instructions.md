---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Quando uma tarefa precisa ser executada de uma maneira específica — ou há informações que o Copilot deve conhecer — esse contexto precisa estar acessível. Os [arquivos de instruções][instruction-files] fornecem essa orientação sobre a geração de código.

Neste exercício, você vai:

- explorar como contexto específico do projeto, diretrizes de programação e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos com escopo por caminho;
- gerar a primeira parte dos dados da filtragem, um helper de editoras, com as instruções atuais;
- adicionar um novo padrão válido para todo o repositório em `.github/copilot-instructions.md`;
- executar novamente o mesmo prompt e observar o código adotar o novo padrão;
- confirmar as atualizações das instruções e a parte da filtragem na `main`.

> [!CAUTION]
> O código gerado pode divergir de alguns padrões definidos. O Copilot não é determinístico. O objetivo deste exercício é observar a tendência de mudança de comportamento depois da atualização das instruções, não reproduzir a saída caractere por caractere.

## Arquivos de instruções

### Cenário

Como toda boa equipe de desenvolvimento, a Tailspin Toys tem diretrizes e requisitos para suas práticas de desenvolvimento:

- A camada de dados precisa de testes unitários.
- A interface deve usar modo escuro e ter uma aparência moderna.
- O código deve incluir comentários TSDoc.
- Cada arquivo deve começar com um bloco de comentários que descreva seu propósito.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot. É possível criar instruções para todo o repositório ou para tipos específicos de arquivo.

- `.github/copilot-instructions.md` é enviado ao Copilot em todas as solicitações feitas ao repositório.
- `.github/instructions/*.instructions.md` fornece orientações para linguagens, tipos de arquivo ou tarefas específicas.

> [!NOTE]
> Ao trabalhar no IDE, os arquivos de instruções são usados para geração de código no Copilot Chat, não para preenchimento automático ou sugestões da próxima edição.

## Explorar os arquivos de instruções

1. Abra `.github/copilot-instructions.md`.
2. Observe seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`, que limita as instruções a arquivos correspondentes ao glob.
4. Abra `.github/instructions/drizzle.instructions.md` e observe os links para outros arquivos de instruções e exemplos do projeto.

## Criar uma branch

1. Retorne ao Codespace.
2. Abra um novo terminal pressionando <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crie e mude para uma branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar o Copilot Chat antes da atualização

1. Feche as abas do editor abertas em exercícios anteriores.
2. Abra `src/lib/publishers.ts`.
3. Selecione **Agent** no seletor de agentes da visualização de Chat.
4. Envie o prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Revise o helper gerado. Ele deverá usar um cliente `db` e retornar uma matriz tipada de editoras conforme a instrução da camada de dados.
6. Observe que o código inicial não contém comentários TSDoc nem um cabeçalho no nível do arquivo.

## Adicionar um novo padrão ao repositório

1. Reabra `.github/copilot-instructions.md`.
2. Localize **Code formatting requirements**.
3. Adicione os itens a seguir abaixo dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

## Executar novamente o prompt e observar a mudança

1. Selecione **New Chat** no Copilot Chat.
2. Abra novamente `src/lib/publishers.ts`.
3. Envie o mesmo prompt usado antes.
4. Revise o novo código. Ele deve começar com um bloco de comentários semelhante a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Confirme que a função inclui um comentário TSDoc semelhante a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

## Confirmar e enviar a branch

1. Confira as alterações com `git status`.
2. Prepare o arquivo de instruções e o helper:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   git push -u origin custom-instructions
   ```

3. Crie uma pull request e mescle-a na `main`.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções, adicionou um padrão para comentários TSDoc e usou o Copilot Chat no VS Code para aplicar esse padrão ao código real.

Em seguida, você colocará essas instruções em prática no [modo agente][next-lesson], enquanto o Copilot adiciona um novo recurso ao código.

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Boas práticas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas para o Copilot][copilot-instructions-five-tips]
- [Instruções personalizadas pessoais para o GitHub Copilot][personal-instructions]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
