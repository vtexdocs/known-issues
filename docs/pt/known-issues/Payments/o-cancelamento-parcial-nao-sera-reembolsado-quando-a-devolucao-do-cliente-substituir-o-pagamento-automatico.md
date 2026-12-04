---
title: 'O cancelamento parcial não será reembolsado quando a devolução do cliente substituir o pagamento automático.'
slug: o-cancelamento-parcial-nao-sera-reembolsado-quando-a-devolucao-do-cliente-substituir-o-pagamento-automatico
status: PUBLISHED
createdAt: 2026-12-04T21:29:31.000Z
updatedAt: 2026-12-04T21:29:31.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: partial-cancellation-not-refunded-when-the-shoppers-return-overwrites-the-autosettlement
locale: pt
kiStatus: Backlog
internalReference: 1492577
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Nos fluxos de redirecionamento do Protocolo de Provedor de Pagamento (PPP), o comprador retorna da página do provedor através da URL de retorno. Se esse retorno ocorrer enquanto a liquidação automática estiver em execução, o manipulador de retorno salva uma cópia desatualizada do pagamento sobre a cópia que a liquidação automática acabou de salvar. A ação de liquidação automática é perdida e o pagamento retorna ao status "Autorizado", mesmo que o provedor já tenha capturado o valor total. Um cancelamento parcial posterior atualiza apenas os registros do gateway, sem chamar o conector, portanto, nenhum reembolso é gerado.

## Simulação

Não é possível simular.

## Workaround

Não há solução alternativa disponível no momento. O comerciante pode reembolsar o valor cancelado diretamente ao provedor.