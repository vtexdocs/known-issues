---
title: 'Reembolsos da mesma operação enviados ao conector com o mesmo requestId'
slug: reembolsos-da-mesma-operacao-enviados-ao-conector-com-o-mesmo-requestid
status: PUBLISHED
createdAt: 2026-12-04T20:11:22.000Z
updatedAt: 2026-12-04T20:11:22.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: refunds-of-the-same-operation-sent-to-the-connector-with-the-same-requestid
locale: pt
kiStatus: Backlog
internalReference: 1492473
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

O gateway reutiliza o `requestId` da operação em cada reembolso enviado ao conector. Quando uma operação gera mais de um reembolso para o mesmo pagamento, o conector recebe reembolsos diferentes com o mesmo `paymentId` e `requestId`. Se o conector remover duplicatas por `requestId`, ele retornará o resultado do primeiro reembolso para os demais, e o gateway os marcará como concluídos sem que o valor seja reembolsado ao provedor.

## Simulação

1. Use um conector do Protocolo de Provedor de Pagamento com `postPurchaseOperationMode: Total`, onde o conector captura o pagamento internamente.

2. Faça um pedido (por exemplo, 100,00) e deixe o conector capturá-lo.

3. Capture parte do valor através da API VTEX (por exemplo, 30,00).

4. Cancele a transação integralmente.
5. Observe que o conector recebe duas requisições `POST /payments/{paymentId}/refunds` com o mesmo `paymentId` e `requestId`: uma para o valor capturado pela API e outra para o restante (por exemplo, 30,00 e 70,00). Se a captura da API for metade do valor do pedido, ambas as requisições serão idênticas.

## Workaround

Não há solução alternativa disponível no momento.

O conector pode reduzir o impacto rejeitando reembolsos cujo total exceda o valor capturado. Isso não resolve o problema de dois reembolsos com o mesmo valor.