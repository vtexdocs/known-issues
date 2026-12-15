---
title: 'Pedido preso em "Pagamento Pendente" após aprovação antifraude (fluxo de pagamento interrompido em "Risco Aprovado")'
slug: pedido-preso-em-pagamento-pendente-apos-aprovacao-antifraude-fluxo-de-pagamento-interrompido-em-risco-aprovado
status: PUBLISHED
createdAt: 2026-12-15T15:43:32.000Z
updatedAt: 2026-12-15T15:44:32.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: order-stuck-in-payment-pending-after-antifraud-approval-payment-flow-halts-at-risk-approved
locale: pt
kiStatus: Backlog
internalReference: 1496241
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

O pedido permanece com o status "Pagamento pendente" indefinidamente, mesmo que o provedor de pagamento tenha autorizado o pagamento e o provedor antifraude o tenha aprovado. Isso ocorre quando a etapa que leva a transação da aprovação antifraude para a aprovação final falha uma vez. As tentativas automáticas não conseguem ser retomadas a partir desse ponto e param após algumas tentativas.

O status da transação no painel de administração permanece como "Aprovado pelo sistema antifraude" e nunca muda para "Aprovado".
O status do pagamento é "Autorizado" e a interação com o sistema antifraude mostra a aprovação.
As interações com a transação mostram falhas repetidas: "não é possível avançar de Aprovado pelo sistema antifraude para Autorizado".

## Simulação

Não reproduzível sob demanda: o problema depende de uma falha intermitente de concorrência no processamento interno. Para confirmar um caso:

1. O status da transação é Aprovado pelo sistema antifraude, sem nenhuma alteração posterior.

2. O pagamento é Autorizado, com uma resposta de aprovação do provedor de pagamento.

3. A interação com o sistema antifraude mostra a aprovação.

Obs.: A transação nunca foi aprovada. Caso tenha sido, consulte o KI 1456295.

## Workaround

Abra um chamado com a equipe técnica de Pagamentos (Suporte ao Produto - Pagamentos) para retomar a aprovação da transação.