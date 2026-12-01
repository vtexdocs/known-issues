---
title: 'A pesquisa de organizações por campo personalizado falha quando o nome do campo personalizado contém espaços.'
slug: a-pesquisa-de-organizacoes-por-campo-personalizado-falha-quando-o-nome-do-campo-personalizado-contem-espacos
status: PUBLISHED
createdAt: 2026-12-01T23:53:27.000Z
updatedAt: 2026-12-01T23:53:27.000Z
contentType: knownIssue
productTeam: B2B
author: 2mXZkbi0oi061KicTExNjo
tag: B2B
slugEN: organization-search-by-custom-field-fails-when-the-custom-field-name-has-spaces
locale: pt
kiStatus: Backlog
internalReference: 1491086
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Na administração de Organizações B2B (lista de organizações), a busca por organizações usando um campo personalizado falha quando o nome do campo contém espaços (por exemplo, "ID SAP"). Nenhum resultado é retornado. A consulta `getOrganizations` retorna o erro "O comando 'AND' é inválido no filtro".

## Simulação

1. Instale o `vtex.b2b-organizations-graphql` versão 2.8.0 ou posterior e a versão correspondente do `vtex.b2b-organizations`.

2. Nas configurações de B2B, defina um campo personalizado de organização cujo nome contenha um espaço (por exemplo, "ID SAP").

3. Defina um valor para este campo personalizado em qualquer organização.

4. Acesse **Administração > Organizações B2B > Organizações**.

5. Selecione o campo personalizado no filtro de campos personalizados e digite qualquer valor na caixa de pesquisa. 6. A lista não retorna resultados e a solicitação `getOrganizations` falha com a mensagem "O comando 'AND' é inválido no filtro".

## Workaround

Use nomes de campos personalizados sem espaços (por exemplo, "IDSAP" ou "id_sap") para os campos que precisam ser pesquisáveis.