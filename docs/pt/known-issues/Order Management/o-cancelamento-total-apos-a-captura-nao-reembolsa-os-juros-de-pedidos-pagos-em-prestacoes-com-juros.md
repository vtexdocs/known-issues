---
title: 'O cancelamento total após a captura não reembolsa os juros de pedidos pagos em prestações com juros.'
slug: o-cancelamento-total-apos-a-captura-nao-reembolsa-os-juros-de-pedidos-pagos-em-prestacoes-com-juros
status: PUBLISHED
createdAt: 2026-12-15T18:09:17.000Z
updatedAt: 2026-12-15T18:09:17.000Z
contentType: knownIssue
productTeam: Order Management
author: 2mXZkbi0oi061KicTExNjo
tag: Order Management
slugEN: full-cancellation-after-capture-does-not-refund-the-interest-of-orders-paid-in-installments-with-interest
locale: pt
kiStatus: Backlog
internalReference: 1496400
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Quando um pedido pago em parcelas com juros é totalmente cancelado após o pagamento ter sido processado, o valor reembolsado ao comprador não inclui os juros. O valor processado é o valor do pedido mais os juros, mas a solicitação de reembolso enviada pelo sistema de pedidos ao gateway de pagamento é limitada ao valor do pedido (itens, frete e outros totais do pedido), que não inclui os juros. A diferença permanece processada e não é devolvida ao comprador.

O valor do reembolso é calculado pelo Sistema de Pedidos de Venda (SOS), não pelo gateway de pagamento ou pelo provedor. O gateway processa apenas o valor que recebe na solicitação. Quando o pedido tem mais de um pagamento, o gateway distribui o valor recebido entre eles de acordo com sua própria regra, o que pode resultar em reembolso parcial de cada pagamento.

A correção altera a lógica de cálculo do reembolso e não há previsão de conclusão no momento.

## Simulação

Crie um pedido pago em parcelas com juros (por exemplo, dois cartões com planos de parcelamento diferentes), permita que o pagamento seja capturado (faturando o pedido ou usando um conector com captura automática) e, em seguida, cancele todo o pedido. Nos detalhes da transação no gateway, compare o valor total capturado com o valor total reembolsado: o reembolso será igual ao valor do pedido sem juros.

## Workaround

Para pedidos já afetados: solicite ao sistema de Pagamentos que reembolse manualmente o valor restante (capturado menos reembolsado, que corresponde aos juros) diretamente na transação do gateway.

Não há solução alternativa para evitar novos casos.