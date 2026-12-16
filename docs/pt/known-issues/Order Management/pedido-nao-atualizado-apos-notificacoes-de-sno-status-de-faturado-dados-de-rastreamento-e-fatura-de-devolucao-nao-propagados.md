---
title: 'Pedido não atualizado após notificações de SNO: status de faturado, dados de rastreamento e fatura de devolução não propagados.'
slug: pedido-nao-atualizado-apos-notificacoes-de-sno-status-de-faturado-dados-de-rastreamento-e-fatura-de-devolucao-nao-propagados
status: PUBLISHED
createdAt: 2026-03-03T22:42:44.000Z
updatedAt: 2026-12-16T22:39:42.000Z
contentType: knownIssue
productTeam: Order Management
author: 2mXZkbi0oi061KicTExNjo
tag: Order Management
slugEN: order-not-updated-after-sno-notifications-invoiced-status-tracking-data-and-return-invoice-not-propagated
locale: pt
kiStatus: Backlog
internalReference: 1372902
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Identificamos que, em alguns cenários, as notificações geradas no SNO não são refletidas no pedido do Marketplace, mesmo que o pedido do vendedor (ou da logística) esteja correto. Manifestações conhecidas:

1. O pedido do Marketplace não atinge o status "faturado", permanecendo em "pagamento aprovado" ou outro status que não seja o de faturado, mesmo que a fatura esteja preenchida corretamente e o valor corresponda ao valor total do pedido. O pedido do vendedor progride corretamente para o status de faturado. Observamos que esse cenário ocorre devido a conflitos ao salvar a fatura no SNO.

2. Os dados de rastreamento (por exemplo, URL de rastreamento) enviados após a criação da fatura, por meio de atualização de fatura ou atualização de rastreamento, são salvos no pedido do vendedor/logística, mas o pedido do Marketplace permanece vazio, embora as chamadas da API retornem sucesso. Os eventos de status de rastreamento (por exemplo, "coletado", "entregue") ainda podem chegar ao pedido do Marketplace.

3. A fatura de devolução (fatura do tipo Entrada, emitida quando um cliente devolve itens) é salva no pedido do vendedor, mas não chega ao pedido do Marketplace. Consequentemente, o pedido do Marketplace não exibe a fatura de devolução e o processamento da devolução é bloqueado.

## Simulação

Não há uma maneira fácil de reproduzir o cenário.

## Workaround

Vamos reindexar manualmente a fatura no SNO!