---
title: 'Shopee Estoque e preço não atualizados nos anúncios ativos: "Produto em status inválido na Shopee"'
slug: shopee-estoque-e-preco-nao-atualizados-nos-anuncios-ativos-produto-em-status-invalido-na-shopee
status: PUBLISHED
createdAt: 2026-12-29T20:48:20.000Z
updatedAt: 2026-12-29T20:48:20.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: shopee-stock-and-price-not-updated-on-active-listings-produto-em-status-invalido-na-shopee
locale: pt
kiStatus: Backlog
internalReference: 1500399
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Em alguns casos, as atualizações de estoque e preço de um SKU são rejeitadas mesmo que seu anúncio esteja ativo no Shopee. O painel de administração exibe o erro abaixo, enquanto o mesmo SKU aparece como ativo na aba Produtos: `Produto em status inválido na Shopee. Para mais detalhes, verifique no painel do marketplace.`
Como resultado, o anúncio pode aparecer como esgotado no Shopee mesmo quando há estoque disponível na VTEX.

## Simulação

Não há uma maneira fácil de reproduzir isso. Quando ocorre, o padrão observado é:

- Em Marketplace > Conexões > Estoque ou Preço, o SKU exibe o erro acima para o canal Shopee.

- Em Marketplace > Conexões > Produtos, o mesmo SKU é exibido como ativo para o canal Shopee.

- No Shopee Seller Center, o anúncio está ativo.

![](https://vtexhelp.zendesk.com/attachments/token/vTE1FkFNn2lDDG9EllcT5jA3F/?name=image.png)

## Workaround

Abra um chamado com o Suporte da VTEX, informando o SKU e o ID do item na Shopee. Não exclua nem recrie o anúncio, pois isso pode gerar um duplicado.