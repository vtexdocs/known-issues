---
title: 'Arquivos XML com recurso multilíngue criam links de URL incorretos'
slug: arquivos-xml-com-recurso-multilingue-criam-links-de-url-incorretos
status: PUBLISHED
createdAt: 2021-06-28T15:30:31.000Z
updatedAt: 2026-12-14T18:49:17.000Z
contentType: knownIssue
productTeam: Catalog
author: 2mXZkbi0oi061KicTExNjo
tag: Catalog
slugEN: xml-files-with-multilanguage-feature-create-wrong-url-links
locale: pt
kiStatus: No Fix
internalReference: 387383
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Arquivos XML com recurso multilíngue criam links de URL incorretos com `//` duplicados.

## Simulação

- Abra um arquivo XML do domínio personalizado. Exemplo: `https://storeexample.com/XMLData/file.xml`
- Abra o mesmo arquivo XML com o domínio `myvtex`. Exemplo: `https://storeexample.myvtex.com/XMLData/file.xml`
- Compare o campo `link` dos produtos em ambos os arquivos.

- **Comportamento esperado:** O campo `link` deve exibir `/` após o domínio personalizado. Exemplo: `https://storeexample.com/product-name-478/p?idsku=479`
- **Comportamento real:** O campo `link` deve exibir `//` após o domínio personalizado. Exemplo: `https://storeexample.com//product-name-478/p?idsku=479`

## Workaround

N/A