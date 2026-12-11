---
title: 'Os filtros administrativos estão travados em uma consulta de erro.'
slug: os-filtros-administrativos-estao-travados-em-uma-consulta-de-erro
status: PUBLISHED
createdAt: 2021-02-19T21:47:34.000Z
updatedAt: 2026-12-11T14:56:33.000Z
contentType: knownIssue
productTeam: Catalog
author: 2mXZkbi0oi061KicTExNjo
tag: Catalog
slugEN: admin-filters-stuck-on-error-query
locale: pt
kiStatus: Fixed
internalReference: 336435
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Atualmente, alguns usuários, ao utilizarem os filtros persistentes do catálogo, recebem uma mensagem de erro ao moverem os dados filtrados, o que impede o carregamento da interface do usuário.

## Simulação

1) Filtre, utilizando os filtros principais do catálogo, por qualquer tipo de dado, como o nome de um produto.

2) Altere o nome desse produto.

3) Ao acessar a mesma interface novamente, você verá uma mensagem de erro.

## Workaround

Utilizar usuários diferentes e/ou usar as APIs do catálogo para buscar os dados e/ou restaurar os dados alterados ao seu valor original.