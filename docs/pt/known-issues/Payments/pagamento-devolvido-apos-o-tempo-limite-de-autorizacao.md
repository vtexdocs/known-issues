---
title: 'Pagamento devolvido após o tempo limite de autorização.'
slug: pagamento-devolvido-apos-o-tempo-limite-de-autorizacao
status: PUBLISHED
createdAt: 2026-12-07T19:16:14.000Z
updatedAt: 2026-12-07T19:16:14.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: payment-back-to-authorizing-after-authorization-timeout
locale: pt
kiStatus: Backlog
internalReference: 1493318
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Nos fluxos do Protocolo de Provedor de Pagamento (PPP), o conector pode enviar o retorno de chamada `aprovado` enquanto a solicitação de autorização do gateway ainda aguarda a resposta do conector. O retorno de chamada move o pagamento para `Autorizado` e a transação para `Aprovado`. Se a solicitação original expirar (30 s), o gateway salva uma cópia desatualizada do pagamento sobre a atualização do retorno de chamada. O pagamento retorna para `Autorizando` sem `tid`/`nsu`, enquanto a transação permanece como `Aprovado`, de modo que a fatura nunca aciona a captura.

## Simulação

Não é possível simular.

## Workaround

Nenhuma solução alternativa disponível no momento.