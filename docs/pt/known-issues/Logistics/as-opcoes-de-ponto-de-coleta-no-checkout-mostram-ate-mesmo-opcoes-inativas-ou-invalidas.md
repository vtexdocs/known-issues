---
title: 'As opções de ponto de coleta no checkout mostram até mesmo opções inativas ou inválidas.'
slug: as-opcoes-de-ponto-de-coleta-no-checkout-mostram-ate-mesmo-opcoes-inativas-ou-invalidas
status: PUBLISHED
createdAt: 2021-01-27T19:32:01.000Z
updatedAt: 2026-12-10T00:10:27.000Z
contentType: knownIssue
productTeam: Logistics
author: 2mXZkbi0oi061KicTExNjo
tag: Logistics
slugEN: pickup-point-options-in-the-checkout-shows-even-inactive-or-invalid-options
locale: pt
kiStatus: Fixed
internalReference: 328464
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Na janela modal de pontos de coleta no checkout, as opções exibidas em cinza são pontos de coleta próximos ao endereço do cliente que não foram calculados como opção de envio para o carrinho. Essa lista costumava incluir pontos de coleta que haviam sido desativados nas configurações de Logística da loja, para que os clientes pudessem ver opções que a loja havia desativado.

Agora, a lista de pontos de coleta no checkout retorna **apenas** pontos de coleta ativos. Os pontos desativados não são mais exibidos na janela modal.

**Observação**: a lista de pontos de coleta na janela modal não considera o canal de vendas. Pontos de coleta ativos próximos ao endereço do cliente podem ser listados em cinza mesmo que não estejam disponíveis para o canal de vendas atual.

## Simulação

Para simular uma loja com alguns pontos de coleta desativados e/ou não relacionados ao canal de vendas atual.

## Workaround

Nenhuma ação é necessária por parte da loja.