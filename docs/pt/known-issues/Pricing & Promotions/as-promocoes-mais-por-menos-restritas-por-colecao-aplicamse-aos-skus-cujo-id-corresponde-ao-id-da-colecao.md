---
title: 'As promoções "Mais por Menos" restritas por coleção aplicam-se aos SKUs cujo ID corresponde ao ID da coleção.'
slug: as-promocoes-mais-por-menos-restritas-por-colecao-aplicamse-aos-skus-cujo-id-corresponde-ao-id-da-colecao
status: PUBLISHED
createdAt: 2026-12-30T14:40:10.000Z
updatedAt: 2026-12-30T14:46:28.000Z
contentType: knownIssue
productTeam: Pricing & Promotions
author: 2mXZkbi0oi061KicTExNjo
tag: Pricing & Promotions
slugEN: more-for-less-promotions-restricted-by-collection-apply-to-skus-whose-id-matches-the-collection-id
locale: pt
kiStatus: Backlog
internalReference: 1500588
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Promoções "Mais por Menos" que usam uma coleção como condição também podem ser aplicadas a SKUs que não pertencem a essa coleção. Isso ocorre quando um SKU não pertence a nenhuma coleção e seu ID é o mesmo que o ID de uma coleção configurada na promoção. Nesse caso, a promoção trata o SKU como parte da coleção e aplica o desconto.

SKUs que pertencem a pelo menos uma coleção não são afetados. O problema não ocorre em outros tipos de promoção com condições de coleção, como Desconto Progressivo.

## Simulação

1. Crie uma promoção "Mais por Menos" cuja única condição seja uma coleção, por exemplo, a coleção 2867.
2. Certifique-se de que exista um SKU cujo ID seja o mesmo que o ID da coleção (SKU 2867) e que esse SKU não esteja na coleção 2867 nem em nenhuma outra coleção.
3. Adicione a quantidade mínima do SKU 2867 ao carrinho.
4. A promoção é aplicada ao SKU 2867, mesmo que ele não faça parte da coleção.

## Workaround

- Na promoção, use uma lista de SKUs em vez de uma coleção.

- Ou certifique-se de que cada SKU vendido na loja pertença a pelo menos uma coleção, para que a promoção verifique as coleções reais do SKU em vez de seu ID.