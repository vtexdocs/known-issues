---
title: 'Pagamentos aprovados cancelados após redirecionamento quando o Checkout não consegue ler a transação (conexão recusada intermitente ao gateway de pagamento).'
slug: pagamentos-aprovados-cancelados-apos-redirecionamento-quando-o-checkout-nao-consegue-ler-a-transacao-conexao-recusada-intermitente-ao-gateway-de-pagamento
status: PUBLISHED
createdAt: 2026-12-11T18:00:34.000Z
updatedAt: 2026-12-11T20:57:05.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: approved-payments-cancelled-after-redirect-when-checkout-cannot-read-the-transaction-intermittent-connectionrefused-to-payment-gateway
locale: pt
kiStatus: Backlog
internalReference: 1495197
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Um pagamento de redirecionamento aprovado pelo provedor de pagamento recebe, alguns segundos depois, uma solicitação de cancelamento da plataforma. Nas interações da transação (Administração > Transações):

Um aplicativo externo foi chamado para cancelar esta transação. Id = com Valor RequestId = CANCELED_ORDER. Prioridade: padrão. Autor: vtex-service::sos-wrk::stable.

Isso ocorre quando a plataforma não consegue se comunicar com o Gateway de Pagamento quando o comprador retorna da página de pagamento. O pedido é cancelado mesmo que o pagamento tenha sido aprovado.

## Simulação

Não é possível simular.

## Workaround

Nenhuma solução alternativa disponível.