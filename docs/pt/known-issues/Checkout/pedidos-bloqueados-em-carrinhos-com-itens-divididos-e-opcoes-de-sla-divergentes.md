---
title: 'Pedidos bloqueados em carrinhos com itens divididos e opções de SLA divergentes.'
slug: pedidos-bloqueados-em-carrinhos-com-itens-divididos-e-opcoes-de-sla-divergentes
status: PUBLISHED
createdAt: 2026-12-15T00:37:26.000Z
updatedAt: 2026-12-15T00:37:25.000Z
contentType: knownIssue
productTeam: Checkout
author: 2mXZkbi0oi061KicTExNjo
tag: Checkout
slugEN: orders-blocked-in-carts-with-split-items-and-divergent-sla-options
locale: pt
kiStatus: Backlog
internalReference: 1496069
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Quando um carrinho de compras possui itens divididos seguidos por um item diferente que **não** compartilha um **SLA** em comum com o item dividido, a mensagem "Tipo de frete alterado" é exibida em todas as execuções do pipeline de finalização da compra. Os usuários não conseguem concluir a compra com esse estado do carrinho.

Este é um exemplo de configuração de carrinho:

**Item** **SLAs**
ABC Exemplo_1
ABC (item dividido) Exemplo_1
XYZ Exemplo_2, Exemplo_3

Se o item dividido for seguido apenas por itens que compartilham uma opção de SLA em comum, o problema não ocorrerá.

## Simulação

- Adicione um item ao carrinho e force a divisão do item (por exemplo, aplicando uma promoção);

- Adicione outro item que não compartilhe um SLA em comum;

- Adicione detalhes de envio, garantindo que as divergências de SLA sejam mantidas.

## Workaround

Insira os itens do carrinho em um pedido que garanta que apenas itens com uma opção de SLA em comum sigam os itens divididos.