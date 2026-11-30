---
title: 'Facebook Produtos fora de estoque aparecem incompletos no catálogo do Facebook'
slug: facebook-produtos-fora-de-estoque-aparecem-incompletos-no-catalogo-do-facebook
status: PUBLISHED
createdAt: 2026-11-30T19:54:26.000Z
updatedAt: 2026-11-30T19:54:26.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: facebook-outofstock-products-appear-incomplete-in-the-facebook-catalog
locale: pt
kiStatus: Backlog
internalReference: 1490278
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Na integração com o Facebook, produtos ativos que estão fora de estoque podem aparecer no catálogo Meta sem nome, preço e marca e, em alguns casos, sem link e imagem. Esses itens são exibidos como "fora de estoque". Quando são excluídos manualmente do catálogo Meta, eles reaparecem incompletos após uma nova atualização de produto ou um carregamento de produto para o Facebook.

## Simulação

1. Tenha um produto ativo e fora de estoque na política comercial usada pela integração com o Facebook que não existe com dados completos no catálogo Meta.

2. Atualize o produto ou execute um carregamento de produto para o Facebook.

3. No catálogo Meta, o item aparece apenas com seu ID e a disponibilidade "fora de estoque", sem nome, preço ou marca.

4. Exclua o item no catálogo Meta e atualize o produto novamente: o item reaparece incompleto.

## Workaround

• Em vez de excluir os itens incompletos, arquive-os no catálogo Meta. De acordo com a documentação da Meta, apenas os itens ativos são exibidos em anúncios e lojas, e a Meta recomenda arquivar em vez de excluir (Campos do Catálogo, Inventário). Recomendamos testar com um item antes de aplicar isso em massa, confirmando que ele permanece arquivado após uma nova atualização do produto.
• Não exclua esses itens no catálogo da Meta e não solicite o carregamento do produto para o Facebook, pois os itens serão recriados incompletos.
• Para produtos que não serão mais vendidos, desative o SKU no VTEX. Ele será removido do catálogo da Meta na próxima atualização.