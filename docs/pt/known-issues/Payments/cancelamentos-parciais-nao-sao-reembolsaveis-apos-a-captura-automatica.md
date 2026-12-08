---
title: 'Cancelamentos parciais não são reembolsáveis ​​após a captura automática.'
slug: cancelamentos-parciais-nao-sao-reembolsaveis-apos-a-captura-automatica
status: PUBLISHED
createdAt: 2026-12-04T21:29:31.000Z
updatedAt: 2026-12-08T16:30:31.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: partial-cancellation-not-refunded-after-automatic-capture
locale: pt
kiStatus: Backlog
internalReference: 1492577
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Nos fluxos de redirecionamento do Protocolo de Provedor de Pagamento (PPP), o comprador retorna da página do provedor através da URL de retorno. Se esse retorno ocorrer enquanto a liquidação automática estiver em andamento, o manipulador de retorno salva uma cópia desatualizada do pagamento sobre a cópia que a liquidação automática acabou de salvar. A ação de liquidação automática é perdida, portanto, o gateway não tem registro de que o provedor já capturou o valor total. Um cancelamento parcial posterior atualiza apenas os registros do gateway, sem chamar o conector, portanto, nenhum reembolso é gerado.

## Simulação

1. Configure um conector PPP que aprove pagamentos com `delayToAutoSettle: 1`. Quando o conector recebe a solicitação de liquidação automática, ele chama a `returnUrl` da solicitação de autorização e, em seguida, aprova a liquidação.

2. Faça um pedido pago através desse conector e aguarde cerca de 10 segundos.
3. Nas interações da transação, aparecem as mensagens `Resposta de liquidação recebida: [200 OK]` e `O processo de liquidação automática processou o pagamento… sem erros`, mas as liquidações da transação não mostram nenhuma ação de `liquidação automática`.
4. Cancele parte do pedido antes da emissão da fatura. As interações mostram o valor `Cancelado: X`, nenhuma solicitação é enviada ao conector e nenhum reembolso é criado, embora o provedor já tenha capturado o valor total.

A questão é a sincronização. Se a ação de `liquidação automática` for registrada, repita o teste.

## Workaround

Se a opção de liquidação automática estiver disponível na página do fornecedor, substitua "Captura automática imediatamente após a autorização do pagamento" (ou "Usar o comportamento recomendado pelo processador de pagamentos") por uma captura agendada (mínimo de 1 hora). Isso evita que a liquidação automática seja executada ao mesmo tempo que o cliente retorna da página do fornecedor. Cancelamentos parciais feitos antes da execução da captura agendada ainda podem não ser reembolsados ​​automaticamente.

Se essa opção não estiver disponível na página do fornecedor, não há solução alternativa por parte do lojista.

Em todos os casos, reembolse o valor cancelado diretamente ao fornecedor para os pedidos já afetados.