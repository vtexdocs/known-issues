---
title: 'As interações entre os SKUs de gerenciamento de ofertas não são estáveis.'
slug: as-interacoes-entre-os-skus-de-gerenciamento-de-ofertas-nao-sao-estaveis
status: PUBLISHED
createdAt: 2023-02-02T19:28:58.000Z
updatedAt: 2026-12-08T22:30:48.000Z
contentType: knownIssue
productTeam: Catalog
author: 2mXZkbi0oi061KicTExNjo
tag: Catalog
slugEN: offers-management-skus-interactions-are-not-stable
locale: pt
kiStatus: Fixed
internalReference: 745738
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Atualmente, o sistema de gerenciamento de ofertas exibe o status dos SKUs enviados por um vendedor para um marketplace, bem como suas interações e registros de ações como atualizações de preço e estoque.

Esses registros não são estáveis ​​neste sistema; às vezes, os envios são feitos corretamente e outras vezes não.

Um exemplo mais claro é:

Se ocorrer um erro ao tentar enviar o SKU, o status do SKU é alterado para "erro" na interface do usuário.

Depois disso, o vendedor pode ajustar o SKU de acordo com o que precisa ser corrigido e reindexá-lo para que seja enviado novamente.

Mesmo que o SKU seja enviado corretamente para o marketplace e fique disponível para aprovação por lá, o status do SKU no sistema de gerenciamento de ofertas permanece (às vezes) como erro.

Esse status está incorreto, pois o SKU já foi enviado.

No entanto, isso não acontece sempre. Ou seja, o status não é confiável.

## Simulação

1. Crie um SKU no lado do vendedor com algum tipo de erro (sem imagem, por exemplo);

2. Envie o SKU para o marketplace. Observe que ele terá um status de erro na interface de Gerenciamento de Ofertas;

3. Corrija o erro (neste caso, adicione imagens) e reindexe o SKU;

4. Pode acontecer que o status de erro não desapareça da interface, mesmo que o SKU já tenha sido enviado corretamente para o marketplace.

## Workaround

Não há necessidade de uma solução alternativa, visto que o SKU foi enviado corretamente (ou as atualizações foram feitas corretamente).