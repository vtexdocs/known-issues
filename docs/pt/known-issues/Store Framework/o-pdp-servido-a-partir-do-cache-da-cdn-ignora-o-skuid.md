---
title: 'O PDP servido a partir do cache da CDN ignora o skuId.'
slug: o-pdp-servido-a-partir-do-cache-da-cdn-ignora-o-skuid
status: PUBLISHED
createdAt: 2026-12-04T17:51:40.000Z
updatedAt: 2026-12-04T17:51:40.000Z
contentType: knownIssue
productTeam: Store Framework
author: 2mXZkbi0oi061KicTExNjo
tag: Store Framework
slugEN: pdp-served-from-cdn-cache-ignores-skuid
locale: pt
kiStatus: Backlog
internalReference: 1492392
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Nas páginas de produtos (PDP) do Store Framework, a página em cache é a mesma para qualquer valor de `?skuId=`. Após o carregamento, o seletor de SKU mantém o destaque da página em cache. O contexto do produto e o botão "Adicionar ao Carrinho" usam o SKU da URL do visitante. O comprador vê uma cor ou tamanho selecionado, mas um SKU diferente é adicionado ao carrinho.

O problema é intermitente. Depende de qual cópia em cache da página está sendo exibida naquele momento, e as cópias são rotacionadas a cada 10 minutos aproximadamente. A mesma URL pode parecer correta em um carregamento e incorreta no seguinte. Sem o `skuId`, o comportamento também pode divergir: a página pode ser exibida a partir de uma cópia com outro SKU destacado, enquanto o botão usa o primeiro SKU disponível.

## Simulação

Reproduzido no tema padrão da loja, portanto, nenhuma personalização foi envolvida.

1. Primeiro, abra `https://storetheme.vtex.com/alternative-shoes/p` (sem o `skuId`). Isso carregará a cópia em cache da página. Observe qual cor e tamanho estão destacados no seletor de SKU (por exemplo, Rosa / 40).
2. Em seguida, abra `https://storetheme.vtex.com/alternative-shoes/p?skuId=310124232` (Verde / 41). Use um SKU que não seja o padrão do produto. O SKU padrão (`310124230`) não o reproduz.
3. Observe o seletor de SKU. Ele mantém o destaque da cópia em cache da etapa 1 (Rosa / 40). Com JavaScript, o rótulo pode mudar para "Verde", enquanto a cor Rosa e o tamanho 40 permanecem destacados.
4. Clique em "Adicionar ao carrinho". O carrinho recebe o SKU Green/41, proveniente da URL, e não o destacado na tela.
5. Se o resultado não se reproduzir, tente novamente após alguns minutos ou com outro `skuId`, pois depende da cópia em cache que está sendo exibida.

## Workaround

Não há solução alternativa disponível.