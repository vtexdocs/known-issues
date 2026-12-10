---
title: 'Inconsistências na busca do catálogo podem impedir a exibição de produtos devido a um problema de indexação.'
slug: inconsistencias-na-busca-do-catalogo-podem-impedir-a-exibicao-de-produtos-devido-a-um-problema-de-indexacao
status: PUBLISHED
createdAt: 2025-11-25T20:00:17.000Z
updatedAt: 2026-12-10T22:42:40.000Z
contentType: knownIssue
productTeam: Catalog
author: 2mXZkbi0oi061KicTExNjo
tag: Catalog
slugEN: catalog-search-inconsistencies-may-not-return-products-due-to-an-indexing-issue
locale: pt
kiStatus: Fixed
internalReference: 1330325
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Ocasionalmente, os produtos podem não ser atualizados corretamente no CatalogSearch durante o processo de indexação. Como efeito colateral, o produto não aparecerá na Busca do Catálogo, afetando lojas do Store Framework ou o uso da API. Outro efeito colateral é o CatalogSearch retornar menos itens do que o solicitado (de acordo com os parâmetros de paginação). Isso também afeta lojas do Portal (CMS legado). Para contextualizar, as lojas do Store Framework dependem dessa API para a PDP (Página de Detalhes do Produto) e, nesses casos, a PDP não pode ser carregada, enquanto uma PLP (Página de Página de Produtos) usando a Busca Inteligente ainda pode exibir o item.

## Simulação

Acesse a PDP de um SKU afetado onde um erro 404 é retornado; revise os logs de indexação no Catálogo e verifique a sessão GenerateAndSaveIndexDocuments. Se houver uma mensagem de "commit ignorado", o documento interno não foi indexado corretamente.

## Workaround

Edite as informações do produto para acionar uma indexação com o objetivo de atualizar as informações registradas no banco de dados do CatalogSearch. Em larga escala, execute uma reindexação completa na conta.