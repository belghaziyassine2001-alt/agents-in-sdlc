---
title: "Lição 5 - Personalize e use uma habilidade quality-checks"
description: "Explore a habilidade quality-checks existente, personalize o formato do relatório e use-a para validar a filtragem."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Escrever código envolve mais do que apenas escrever código. Conseguimos validar manualmente se o código funciona e usamos arquivos de instruções para garantir que ele siga nossos padrões. Mas e quanto aos testes, ao lint e a outras partes da integração contínua (CI)?

Para esses tipos de tarefa, as **habilidades de agente** são a melhor opção! As habilidades ajudam o Copilot a entender como executar operações como essas.

Nesta lição, você vai:

- explorar a habilidade `quality-checks` existente;
- personalizar o formato dos resultados;
- recarregar e executar a habilidade.

## Cenário

A Tailspin Toys usa a habilidade `quality-checks` para testes unitários, lint e verificações de tipos. A equipe quer melhorar o relatório para facilitar a leitura dos resultados.

## Instruções, scripts e recursos

As habilidades de agente reúnem instruções reutilizáveis para tarefas, scripts executáveis e recursos de apoio que o agente carrega sob demanda. Em essência, são pastas com o nome da habilidade que contêm um arquivo Markdown chamado `SKILL.md`. O Markdown inclui um frontmatter com os campos `name` e `description`, que definem a habilidade, além de uma visão geral do que ela faz e orientações sobre quando deve ser usada. A pasta também pode conter subpastas com scripts e outros recursos usados pela habilidade.

> [!NOTE]
> Uma habilidade não precisa conter arquivos ou pastas adicionais. A habilidade `quality-checks` da Tailspin Toys contém somente `SKILL.md`, pois usa os comandos existentes do projeto.

As habilidades podem ficar na pasta `.github/skills` do projeto para se tornarem recursos do repositório, compartilhados e reutilizados pela equipe, ou na pasta de habilidades do usuário em `~/.copilot/skills`.

## Explore a habilidade

Vamos explorar a habilidade criada pela equipe da Tailspin Toys para executar testes unitários, lint e verificações de tipos: `quality-checks`.

1. Volte ao Codespace. No editor do Codespaces, abra `.github/skills/quality-checks/SKILL.md`.
2. Leia os campos `name` e `description` na parte superior. A descrição ajuda o Copilot a entender quando deve chamar a habilidade.
3. Leia as instruções e observe como elas orientam o Copilot no processo de testes e lint.
4. Observe que a habilidade ainda não tem uma seção **Results output formatting**.

## Execute a habilidade antes de fazer alterações

As habilidades podem ser chamadas diretamente no Copilot CLI ou usando linguagem natural. Vamos pedir ao Copilot que execute as três verificações da habilidade.

1. Volte à conversa de filtragem no modo Interactive.
2. Use o seguinte prompt:

   ```plaintext
   Execute a habilidade quality-checks para testes unitários, lint e verificações de tipos.
   ```

3. Observe o relatório final.

## Personalize o relatório

Vamos aprimorar o relatório para que ele informe o que foi executado, se houve sucesso e o que as ferramentas relataram. Vamos atualizar a habilidade para produzir esse relatório!

1. Volte para `.github/skills/quality-checks/SKILL.md`.
2. Adicione a seção a seguir ao final do arquivo:

   ```markdown
   ## Formato dos resultados

   Ao concluir, informe cada comando executado e se ele foi aprovado, reprovado ou bloqueado. Inclua contagens de testes, durações, erros, avisos e outras métricas somente quando forem informadas pela ferramenta. Identifique a próxima ação necessária para qualquer falha ou bloqueio e nunca descreva uma verificação ignorada ou incompleta como aprovada.
   ```

3. O arquivo será salvo automaticamente.

## Execute a habilidade atualizada

Com a alteração pronta, vamos ver a habilidade em ação! O Copilot CLI pode recarregar habilidades editadas sem reiniciar a conversa.

1. Digite:

   ```plaintext
   /skills reload
   ```

2. Use exatamente o mesmo prompt de antes:

   ```plaintext
   Execute a habilidade quality-checks para testes unitários, lint e verificações de tipos.
   ```

3. Observe o relatório final e compare-o com o primeiro.

## Resumo e próximas etapas

Você personalizou e usou uma habilidade de agente existente. Nesta lição, você:

- explorou a habilidade `quality-checks` para testes unitários, lint e verificações de tipos;
- personalizou o formato dos resultados;
- recarregou e executou a habilidade.

Essa alteração acompanhará a filtragem no PR da funcionalidade. Em seguida, você permitirá que o Copilot interaja diretamente com o site [usando o servidor MCP do Playwright][next-lesson].

## Mais exemplos de habilidades

Estes exemplos da comunidade servem como referência, não como tarefas adicionais:

- [Especificação de Agent Skills][skill-spec]
- [Fluxo de contribuição: `make-repo-contribution`][contribution-example]
- [Documentos de requisitos: `prd`][prd-example]
- [Diagramas e script de exportação incluído: `drawio`][drawio-example]
- [Teste de navegador: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
