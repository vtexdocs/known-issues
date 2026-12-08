---
title: 'As opções de parcelamento permanecem válidas mesmo após a remoção de itens, mesmo com o valor do carrinho zerado.'
slug: as-opcoes-de-parcelamento-permanecem-validas-mesmo-apos-a-remocao-de-itens-mesmo-com-o-valor-do-carrinho-zerado
status: PUBLISHED
createdAt: 2026-12-08T23:52:20.000Z
updatedAt: 2026-12-08T23:52:20.000Z
contentType: knownIssue
productTeam: Checkout
author: 2mXZkbi0oi061KicTExNjo
tag: Checkout
slugEN: installments-options-persistence-after-items-removal-even-with-cart-value-0
locale: pt
kiStatus: Backlog
internalReference: 1493893
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Quando todos os itens são removidos de um carrinho, as opções de parcelamento (`paymentData.installmentsOptions`) são mantidas no carrinho, mesmo que o valor total atual do carrinho seja `0`.

## Simulação

- Crie um carrinho vazio;

- Adicione qualquer número de itens;

- Usando o método POST Update Cart Items, defina a quantidade de todos os itens como `0`;

- As opções de parcelamento serão mantidas no carrinho.

## Workaround

N/A