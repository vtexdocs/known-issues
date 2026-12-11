---
title: 'Pagamentos aprovados cancelados após redirecionamento quando o Checkout não consegue ler a transação (conexão recusada intermitente ao gateway de pagamento).'
slug: pagamentos-aprovados-cancelados-apos-redirecionamento-quando-o-checkout-nao-consegue-ler-a-transacao-conexao-recusada-intermitente-ao-gateway-de-pagamento
status: PUBLISHED
createdAt: 2026-12-11T18:00:34.000Z
updatedAt: 2026-12-11T18:00:34.000Z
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

Após um pagamento de redirecionamento ser aprovado pelo conector, o gatewayCallback do Checkout lê a transação do Gateway de Pagamento (`GET /api/payments/pvt/transactions/{id}`). Em episódios intermitentes, essa solicitação é recusada antes de chegar ao gateway (o Janus registra `ProxyError / ConnectionRefused` para o aplicativo `payment`). O Checkout não possui uma nova tentativa para essa leitura (`GetConnectorTransactionAsync`), portanto, trata o pedido como um erro de criação e o envia para cancelamento; a Orquestração de Pedidos (`sos-wrk`) então cancela a transação já aprovada.

Esperado: o pedido é criado com o pagamento aprovado. Atual: o pedido e o pagamento são cancelados segundos após a aprovação.

## Simulação

Não é possível simular.

## Workaround

Nenhuma solução alternativa disponível.