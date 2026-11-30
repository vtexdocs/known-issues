---
title: 'A opção de entrega volta a ser a mais barata em carrinhos divididos quando o Envio Simplificado está ativado.'
slug: a-opcao-de-entrega-volta-a-ser-a-mais-barata-em-carrinhos-divididos-quando-o-envio-simplificado-esta-ativado
status: PUBLISHED
createdAt: 2026-11-30T14:43:55.000Z
updatedAt: 2026-11-30T14:43:55.000Z
contentType: knownIssue
productTeam: Checkout
author: 2mXZkbi0oi061KicTExNjo
tag: Checkout
slugEN: delivery-option-reverts-to-the-cheapest-one-in-split-carts-when-lean-shipping-is-enabled
locale: pt
kiStatus: Backlog
internalReference: 1490046
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Em lojas com o Lean Shipping ativado, os clientes não conseguem alterar a opção de entrega (SLA) em um carrinho dividido entre retirada e entrega. Ao clicarem em uma opção de entrega diferente, a seleção retorna à opção mais barata, que a plataforma selecionou por padrão e é a opção salva no carrinho.

Isso ocorre quando cada SLA do carrinho dividido tem um vendedor diferente. Por exemplo:

- Vendedor X: retirada
- Vendedor Y: entrega

## Simulação

1. Use uma loja com o Lean Shipping ativado (configuração de finalização de compra "Otimizar a exibição das opções de entrega").

2. Monte um carrinho que se divida em retirada e entrega — por exemplo, um item enviado por um vendedor que oferece retirada, mais um segundo item de um vendedor diferente que só pode ser entregue.

3. Vá para a etapa de envio e insira um CEP que retorne mais de uma opção de entrega para o item de entrega, com preços diferentes.

4. Selecione a opção de retirada para o primeiro pacote de itens. O item de entrega terá a opção de entrega mais barata selecionada automaticamente.
5. Para o item de entrega, clique em uma opção de entrega diferente (mais cara).

## Workaround

N/A