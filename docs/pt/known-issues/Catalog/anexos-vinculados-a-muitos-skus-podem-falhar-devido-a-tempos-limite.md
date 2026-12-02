---
title: 'Anexos vinculados a muitos SKUs podem falhar devido a tempos limite.'
slug: anexos-vinculados-a-muitos-skus-podem-falhar-devido-a-tempos-limite
status: PUBLISHED
createdAt: 2026-12-02T22:09:23.000Z
updatedAt: 2026-12-02T22:10:02.000Z
contentType: knownIssue
productTeam: Catalog
author: 2mXZkbi0oi061KicTExNjo
tag: Catalog
slugEN: attachments-linked-to-many-skus-can-fail-due-to-timeouts
locale: pt
kiStatus: Backlog
internalReference: 1491544
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Ao atualizar ou vincular mais SKUs em um anexo, as APIs do Catálogo podem gerar um erro interno do servidor e não concluir a operação. O erro é classificado como um tempo limite excedido, pois o sistema do catálogo não consegue processar totalmente todos os SKUs da lista devido ao grande número de SKUs vinculados.

## Simulação

Crie um anexo e vincule-o ao máximo de SKUs possível. Ao atingir um número realmente alto de SKUs vinculados, tente vincular outro SKU; a operação pode falhar com um código de resposta 500 na API.

## Workaround

Divida os produtos em diferentes anexos, reduzindo o número de SKUs em um único anexo.