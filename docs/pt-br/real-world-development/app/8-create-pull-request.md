---
title: "Lição 8 - Crie e faça merge do PR da funcionalidade"
description: "Revise em conjunto a filtragem, as instruções, a atualização da habilidade, o perfil de QA e os testes; depois crie um PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

Sua implementação da filtragem, as atualizações nas instruções, a atualização da habilidade, o perfil de garantia de qualidade (QA) e os testes estão salvos em uma única branch. Agora é hora de revisar tudo em conjunto e abrir um pull request. Você fez merge manualmente do pull request (PR) das avaliações com estrelas; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, dividiríamos a funcionalidade, as atualizações nas instruções, a atualização da habilidade e o agente QA em alguns PRs separados. Para simplificar o workshop, mantivemos todo o fluxo de filtragem e qualidade em uma única sessão e branch, e incluiremos todo esse trabalho neste PR.

Nesta lição, você vai:

- aprender o que é o Agent Merge e como ele automatiza o ciclo de vida do merge;
- inspecionar todo o PR da funcionalidade e as evidências de verificação;
- autorizar o Agent Merge somente depois da revisão e confirmar se o PR foi integrado.

## Cenário

Ao longo do fluxo de filtragem, você usou o Copilot para planejar, implementar e verificar uma funcionalidade. Agora a Tailspin Toys quer automatizar o trabalho restante do PR, mantendo a autorização do merge sob o controle da pessoa desenvolvedora.

## Apresentação do Agent Merge

O **Agent Merge** automatiza o trabalho restante para integrar um pull request no aplicativo GitHub Copilot. Quando você o ativa, a sessão do aplicativo lê seu pull request e resolve os impedimentos — corrige verificações de integração contínua (CI) que falharam, responde a comentários de revisão e faz rebase quando necessário — e faz merge assim que o GitHub permitir. O processo é executado em segundo plano, continua após a reinicialização do aplicativo e é desativado quando o pull request é integrado.

Até agora, você selecionou **Merge pull request** manualmente. O Agent Merge pode assumir essa responsabilidade, mas ainda precisa de autorização explícita para editar o código e fazer merge. Revise as ações permitidas e o trabalho antes de conceder permissão para fazer merge.

## Use o Agent Merge para gerenciar o PR

Com todo o código criado e revisado, vamos permitir que o Agent Merge gerencie o processo do PR.

1. Use o seletor de agentes para selecionar **Default agent**.
2. Selecione o menu suspenso ao lado de **Create PR**.
3. Selecione **Agent Merge**. O botão mudará para **Agent Merge**.
4. Selecione o botão **Agent Merge** para iniciar o processo. Selecionar apenas a opção no menu suspenso não inicia o processo.

O processo do Agent Merge será iniciado. Ele:

- criará o pull request com título e descrição;
- se a sessão tiver começado com um issue, fará referência ao issue relacionado no corpo da descrição;
- fará rebase ou resolverá possíveis conflitos de merge com a branch de destino;
- acompanhará o processo de integração contínua para garantir que todas as verificações sejam aprovadas;
- monitorará o PR em busca de comentários de outras pessoas desenvolvedoras ou da revisão de código do Copilot e atualizará o código para atendê-los;
- poderá fazer merge do PR automaticamente quando todas as verificações forem aprovadas.

Vamos permitir que o Agent Merge também faça merge do PR quando todas as verificações forem concluídas!

5. Revise o diff do PR e as evidências de verificação antes de conceder permissão para fazer merge.
6. Selecione o menu suspenso ao lado de **Agent Merge**.
7. Confirme se a opção **Merge pull request** está marcada.
8. Peça explicitamente ao agente que faça merge:

    ```plaintext
    Faça merge do PR depois que todas as verificações e aprovações obrigatórias forem concluídas. Não ignore as proteções do repositório.
    ```

9. Acompanhe o progresso e resolva os impedimentos informados. Confirme se o status do PR é **Merged** antes de continuar; ativar a permissão de merge ou iniciar o agente não significa que o merge foi concluído.

> [!IMPORTANT]
> O Agent Merge não ignora as proteções do repositório nem a falta de permissões. Resolva esses impedimentos antes de continuar.

## Resumo e próximas etapas

Você automatizou várias partes do processo de desenvolvimento: geração de código, teste e validação do código e, agora, o processo do pull request. Você:

- aprendeu o que é o Agent Merge e como ele automatiza o ciclo de vida do merge;
- inspecionou todo o PR da funcionalidade e as evidências de verificação;
- autorizou o Agent Merge somente depois da revisão e confirmou se o PR foi integrado.

Em seguida, você [usará um canvas existente e criará um canvas de triagem][next-lesson] para explorar uma maneira mais rica de inspecionar, planejar e visualizar o trabalho com o agente.

## Recursos

- [Gerenciar issues e pull requests com o aplicativo GitHub Copilot][managing-issues-prs]
- [Sobre o aplicativo GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
