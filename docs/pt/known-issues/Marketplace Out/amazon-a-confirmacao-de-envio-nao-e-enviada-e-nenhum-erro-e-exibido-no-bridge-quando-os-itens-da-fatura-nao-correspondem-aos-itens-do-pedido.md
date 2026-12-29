---
title: 'Amazon A confirmação de envio não é enviada e nenhum erro é exibido no Bridge quando os itens da fatura não correspondem aos itens do pedido.'
slug: amazon-a-confirmacao-de-envio-nao-e-enviada-e-nenhum-erro-e-exibido-no-bridge-quando-os-itens-da-fatura-nao-correspondem-aos-itens-do-pedido
status: PUBLISHED
createdAt: 2026-11-07T00:20:16.000Z
updatedAt: 2026-12-29T22:43:25.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: amazon-shipping-confirmation-is-not-sent-and-no-error-is-shown-in-bridge-when-the-invoice-items-dont-match-the-order-items
locale: pt
kiStatus: Backlog
internalReference: 1482337
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Em pedidos de autoenvio da Amazon, quando a fatura registrada no VTEX contém pelo menos um item presente no pedido da Amazon e pelo menos um item ausente, a confirmação de envio não é enviada para a Amazon. O pedido aparece como faturado no VTEX, com a fatura e o código de rastreamento preenchidos, mas permanece com o status de envio pendente na Amazon. Nenhum registro de rastreamento ou mensagem de erro é exibido no Bridge. A falha é registrada apenas nos logs de integração, com as seguintes mensagens:

O item faturado no VTEX não existe no pedido correspondente da Amazon

Item não encontrado no pedido

Pedidos cujas faturas listam os mesmos itens do pedido da Amazon são enviados normalmente, com seu status exibido no Bridge.

## Simulação

1. Receba um pedido de autoenvio da Amazon.

2. Fature o pedido no VTEX, listando pelo menos um item presente no pedido da Amazon e pelo menos um item ausente (por exemplo, os componentes de um kit em vez do SKU do kit, o código de referência em vez do código SKU ou itens extras que não estão no pedido).

3. O pedido foi faturado no VTEX, mas a Amazon não recebeu a confirmação de envio.
4. No Bridge, nenhuma mensagem de rastreamento é exibida para o pedido.

## Workaround

Ao faturar o pedido, liste apenas os itens do pedido da Amazon, usando o código SKU de cada produto. Para pedidos com um kit, liste o SKU do kit em vez de seus componentes.

Para pedidos já faturados, confirme o envio manualmente no Amazon Seller Central.