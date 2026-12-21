---
title: 'Atualização do status de falhas nas solicitações da organização'
slug: atualizacao-do-status-de-falhas-nas-solicitacoes-da-organizacao
status: PUBLISHED
createdAt: 2025-08-12T23:11:11.000Z
updatedAt: 2026-12-21T21:49:59.000Z
contentType: knownIssue
productTeam: B2B
author: 2mXZkbi0oi061KicTExNjo
tag: B2B
slugEN: failure-in-organizations-requests-status-update
locale: pt
kiStatus: Backlog
internalReference: 1275305
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Ao aprovar uma Solicitação de Organização no B2B Suite, é possível que o status da solicitação não seja atualizado corretamente após a criação da organização, permanecendo como "Pendente".

Isso ocorre por razões desconhecidas e dois cenários possíveis são conhecidos:

- A organização é criada corretamente, mas o status da solicitação não é atualizado;

- A organização é criada incompletamente, faltando informações de centro de custo e usuários, e o status não é atualizado.

## Simulação

Não há como reproduzir o problema.

## Workaround

Quando a organização é criada corretamente (com usuários e centro de custo), você pode solicitar uma sincronização de status para as equipes de suporte da VTEX.

Quando a organização é criada com usuários e centro de custo ausentes, ela deve ser excluída usando uma solicitação `deleteOrganization` via GraphQL. A solicitação da organização pode ser aprovada novamente após a exclusão da organização com problemas criada anteriormente.