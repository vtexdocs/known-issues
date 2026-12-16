---
title: 'O pedido está com o status "Pagamento Pendente" devido à falta de notificação de aprovação de pagamento.'
slug: o-pedido-esta-com-o-status-pagamento-pendente-devido-a-falta-de-notificacao-de-aprovacao-de-pagamento
status: PUBLISHED
createdAt: 2024-05-10T16:44:04.000Z
updatedAt: 2026-12-16T23:36:01.000Z
contentType: knownIssue
productTeam: Order Management
author: 2mXZkbi0oi061KicTExNjo
tag: Order Management
slugEN: order-stuck-in-payment-pending-status-due-to-missing-payment-approved-notification
locale: pt
kiStatus: Fixed
internalReference: 1031035
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Quando um pedido está com o status "Pagamento Pendente", espera-se que uma notificação de pagamento seja registrada no módulo de Pedidos. Durante essa etapa, podem ocorrer problemas no processamento de eventos.

O OMS é notificado por meio de um endpoint de retorno de chamada acionado quando o Gateway recebe uma mensagem de postback. Essa mensagem é gerada sempre que uma transação atinge estados específicos (como _Aprovado_) e é então processada por um worker que instrui o Gateway a chamar o endpoint de retorno de chamada, atualizando o OMS sobre o novo estado da transação.

Nesses casos, o postback é enviado com sucesso, o OMS o recebe e responde com sucesso, mas o pedido permanece travado devido a um erro não registrado no OMS.

Em outras palavras, o Gateway completa sua função corretamente, enquanto algum erro no processamento do OMS impede que o pedido prossiga.

## Simulação

Não há como simular esse comportamento.

## Workaround

Entre em contato com nossa equipe de suporte para que eles possam usar a ferramenta interna de solução de problemas.