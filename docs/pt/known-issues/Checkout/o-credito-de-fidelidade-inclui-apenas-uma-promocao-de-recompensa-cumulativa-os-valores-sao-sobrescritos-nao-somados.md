---
title: 'O crédito de fidelidade inclui apenas uma promoção de recompensa cumulativa (os valores são sobrescritos, não somados).'
slug: o-credito-de-fidelidade-inclui-apenas-uma-promocao-de-recompensa-cumulativa-os-valores-sao-sobrescritos-nao-somados
status: PUBLISHED
createdAt: 2026-12-09T17:07:59.000Z
updatedAt: 2026-12-09T17:15:08.000Z
contentType: knownIssue
productTeam: Checkout
author: 2mXZkbi0oi061KicTExNjo
tag: Checkout
slugEN: loyalty-credit-includes-only-one-cumulative-reward-value-promotion-values-overwritten-not-summed
locale: pt
kiStatus: Backlog
internalReference: 1494080
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Os clientes recebem um crédito de fidelidade (cashback) menor do que o prometido pela loja: quando duas ou mais promoções com valor de recompensa cumulativo se aplicam ao mesmo item, apenas uma das porcentagens é creditada em vez da soma. Isso ocorre somente quando mais de uma promoção com valor de recompensa corresponde ao mesmo item; apenas uma promoção com valor de recompensa é creditada corretamente. O sistema de finalização de compra mantém um único valor de recompensa por item e o sobrescreve com cada promoção, em vez de somá-las, de modo que a última processada prevalece, independentemente de qual seja maior.

Todas as promoções com valor de recompensa correspondente são listadas como aplicadas ao carrinho e ao pedido.

O valor de recompensa do item no carrinho corresponde a apenas uma dessas promoções.

A interação do pedido "<valor> adicionado ao Programa de Fidelidade do cartão" corresponde a essa única porcentagem.

## Simulação

1. Crie duas promoções regulares com o efeito de valor de recompensa (porcentagem), por exemplo, 10% e 2%, ambas marcadas como cumulativas, para o mesmo SKU e política comercial.

2. Aguarde cerca de 10 minutos para que as promoções entrem em vigor.
3. Adicione uma unidade desse SKU a um novo carrinho.
4. Ambas as promoções aparecem como aplicadas, mas o valor da recompensa do item é de 2% do preço em vez de 12%.
5. Opcional: finalize e emita a fatura do pedido; o crédito do Programa de Fidelidade nas interações do pedido é de 2% do valor do item.

## Workaround

Não há solução alternativa disponível.