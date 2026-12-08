---
title: 'Valor negativo dividido após cancelamento parcial em pagamentos com vários cartões.'
slug: valor-negativo-dividido-apos-cancelamento-parcial-em-pagamentos-com-varios-cartoes
status: PUBLISHED
createdAt: 2026-12-08T23:21:01.000Z
updatedAt: 2026-12-08T23:21:01.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: negative-split-amount-after-partial-cancellation-in-multicard-payments
locale: pt
kiStatus: Backlog
internalReference: 1493881
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Em transações com divisão de pagamento na captura, pagas com mais de um cartão, um cancelamento parcial antes da captura é deduzido do cartão de menor valor. Quando o gateway divide o valor de cada destinatário entre os cartões, ele ainda usa os valores originais dos cartões. O último cartão pode então receber um valor negativo para um destinatário, o conector não o captura e a transação permanece em "Liquidação".

## Simulação

1. Use um conector de Protocolo de Provedor de Pagamento com `allowsSplit: onCapture` e divisão de pagamento habilitada.

2. Faça um pedido em um marketplace com itens do marketplace e de um vendedor, pago com dois cartões (por exemplo, item do marketplace de 130,00 e item do vendedor de 70,00, pagos com 120,00 e 80,00).

3. Antes da captura, cancele parcialmente o pedido (por exemplo, 60,00 do item do marketplace). O cancelamento é deduzido do cartão de menor valor.
4. Emita a fatura do pedido e verifique as solicitações de pagamento enviadas ao conector. O cartão de menor valor apresenta um saldo negativo para um dos destinatários (por exemplo, 42,00 / 78,00 no cartão de 120,00 e 28,00 / -8,00 nos 20,00 restantes).

O saldo negativo depende dos valores: ele aparece quando a parte do destinatário no cartão de maior valor excede o seu total após o cancelamento.

## Workaround

Nenhuma solução alternativa disponível no momento.