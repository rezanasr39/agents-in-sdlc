---
title: "Exercício 1 - Instruções personalizadas (Agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Agente de nuvem do Copilot →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Quando uma tarefa precisa ser executada de uma maneira específica — ou há informações de contexto que o Copilot deve conhecer — você precisa garantir que esse contexto esteja acessível. [Arquivos de instruções][instruction-files] são a forma de fornecer essa orientação, para que o Copilot compreenda não apenas *o que* fazer, mas *como* fazê-lo.

Neste exercício, você vai:

- explorar como contexto específico do projeto, diretrizes de programação e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções com escopo por caminho;
- adicionar um novo padrão válido para todo o repositório em `.github/copilot-instructions.md`.

> [!NOTE]
> Diferentemente dos workshops de VS Code e CLI, você não executará um teste do tipo *antes/depois* aqui — o agente de nuvem do Copilot trabalha de forma assíncrona em problemas do GitHub, portanto o impacto é mais difícil de demonstrar em tempo real. Você verá a influência do arquivo de instruções mais adiante neste workshop, ao revisar as pull requests criadas pelo agente de nuvem.

## Arquivos de instruções

### Cenário

Como toda boa equipe de desenvolvimento, a Tailspin Toys tem um conjunto de diretrizes e requisitos para as práticas de desenvolvimento. Entre eles:

- A camada de dados sempre precisa de testes unitários.
- A interface do usuário deve usar modo escuro e ter uma aparência moderna.
- A documentação deve ser adicionada ao código na forma de comentários TSDoc.
- Um bloco de comentários deve ser adicionado ao início de cada arquivo para explicar o que ele faz.

Com o uso de arquivos de instruções, você garantirá que o Copilot tenha as informações corretas para realizar as tarefas de acordo com as práticas destacadas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele entenda melhor seu estilo de programação e seus requisitos. Esse recurso pode orientar o Copilot a produzir sugestões e trechos de código mais relevantes. Você pode especificar convenções de programação, bibliotecas e até os tipos de comentários que deseja incluir no código. É possível criar instruções para todo o repositório ou para tipos específicos de arquivo.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo enviado ao Copilot em **cada** solicitação feita ao repositório. Ele deve conter informações no nível do projeto relevantes para a maioria das solicitações.
- Arquivos `.github/instructions/*.instructions.md`, criados para tarefas ou tipos de arquivo específicos. Eles podem fornecer diretrizes para linguagens como TypeScript ou Astro ou para tarefas como criar um componente de interface ou testes unitários.

> [!NOTE]
> Quando você trabalha no IDE, os arquivos de instruções são usados para geração de código no Copilot Chat — não para concluir código automaticamente nem sugerir a próxima edição.
>
> O Copilot Chat, o Copilot CLI e o agente de nuvem do Copilot usam arquivos no nível do repositório e arquivos `*.instructions.md` com frontmatter `applyTo` ao gerar código.

## Explorar os arquivos de instruções deste projeto

Reserve um momento para ler os arquivos de instruções fornecidos por este repositório. Há um arquivo central `.github/copilot-instructions.md` e uma coleção de arquivos `*.instructions.md` para várias tarefas.

1. Abra `.github/copilot-instructions.md`.
2. Explore o arquivo e observe a descrição breve do projeto, além de seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra a pasta `.github/instructions` e explore seu conteúdo. Observe as instruções para arquivos Astro, para a camada de dados do Drizzle, para testes e muito mais.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início: ele define um glob relativo à raiz do repositório e determina quais arquivos recebem essas instruções.
5. Por fim, abra `.github/instructions/drizzle.instructions.md` e role até o final. Observe os links para outros arquivos de instruções e arquivos existentes no projeto.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de programação do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de comentário no nível do arquivo.

## Adicionar um novo padrão ao repositório

1. Em seu terminal do Codespace, crie e mude para uma nova branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Abra novamente `.github/copilot-instructions.md`.
3. Localize a seção **Code formatting requirements**, que deve ficar próxima da linha 27.
4. Adicione as linhas Markdown a seguir logo abaixo dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. Salve `copilot-instructions.md`.

## Confirmar, enviar e mesclar a atualização das instruções

O agente de nuvem lê os arquivos de instruções da branch escolhida pelo problema. Quando você atribuir um problema ao Copilot no próximo exercício, ele criará uma branch a partir da `main`, portanto suas alterações devem estar em `main`.

1. Prepare e confirme a alteração:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abra uma pull request de `custom-instructions-cloud` para `main` no github.com e mescle-a.

> [!TIP]
> Para simplificar este workshop, você pode confirmar diretamente na `main`. A etapa da branch mostra como isso seria feito em um projeto real.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções deste projeto e adicionou um novo padrão válido para todo o repositório em `.github/copilot-instructions.md`. Esse padrão será aplicado nas pull requests geradas pelo agente de nuvem ao longo deste workshop.

Em seguida, você [atribuirá seu primeiro problema ao agente de nuvem do Copilot][next-lesson].

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Boas práticas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas para o Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — uma coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
