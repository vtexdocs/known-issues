---
title: 'O resultado da pesquisa "fetchMore" ignora produtos na primeira página quando "maxItemsPerPage" é maior que o limite inicial de itens.'
slug: o-resultado-da-pesquisa-fetchmore-ignora-produtos-na-primeira-pagina-quando-maxitemsperpage-e-maior-que-o-limite-inicial-de-itens
status: PUBLISHED
createdAt: 2026-12-03T21:20:19.000Z
updatedAt: 2026-12-03T21:20:19.000Z
contentType: knownIssue
productTeam: Intelligent Search
author: 2mXZkbi0oi061KicTExNjo
tag: Intelligent Search
slugEN: search-result-fetchmore-skips-products-on-the-first-page-when-maxitemsperpage-is-greater-than-initial-item-limit
locale: pt
kiStatus: Backlog
internalReference: 1492109
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Quando a primeira página usa `fetchMore` para renderizar uma PLP, `vtex.search-result` primeiro executa uma busca limitada ao limite predefinido de 18 itens e, em seguida, executa uma segunda busca para obter os produtos restantes até o valor definido em `maxItemsPerPage`.

O problema ocorre quando `maxItemsPerPage` é maior que 18 e a busca retorna mais de 18 produtos: a segunda busca muda para um esquema de paginação diferente. Por exemplo, um intervalo de `from: 18, to: 47` torna-se `page=2&count=30`, portanto, os produtos nas posições 18 a 29 nunca são retornados e ficam ausentes da lista.

## Simulação

1. Abra a PLP onde `maxItemsPerPage` é `50`.

2. Execute a mesma busca por meio da API Intelligent Search v1.

3. Compare os resultados.

- **Comportamento esperado:** Na página de produtos (PLP), os resultados da pesquisa retornam os produtos da posição 18 à 50, para completar a primeira página.
- **Comportamento real:** A PLP retorna produtos a partir da posição 32. Os produtos das posições 18 a 49 não são retornados.

## Workaround

A solução alternativa é definir `maxItemsPerPage` como `18` ou `36` no tema da loja.