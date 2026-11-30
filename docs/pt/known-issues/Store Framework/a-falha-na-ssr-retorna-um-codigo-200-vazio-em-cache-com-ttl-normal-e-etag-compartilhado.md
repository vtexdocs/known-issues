---
title: 'A falha na SSR retorna um código 200 vazio em cache com TTL normal e ETag compartilhado.'
slug: a-falha-na-ssr-retorna-um-codigo-200-vazio-em-cache-com-ttl-normal-e-etag-compartilhado
status: PUBLISHED
createdAt: 2026-11-30T22:50:58.000Z
updatedAt: 2026-11-30T22:51:48.000Z
contentType: knownIssue
productTeam: Store Framework
author: 2mXZkbi0oi061KicTExNjo
tag: Store Framework
slugEN: failed-ssr-returns-empty-200-cached-with-normal-ttl-and-shared-etag
locale: pt
kiStatus: Backlog
internalReference: 1490459
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Quando a renderização do lado do servidor (SSR) falha em vtex.render-server, a resposta ainda é HTTP 200, mas o contêiner de renderização está vazio e as tags de cabeçalho SEO (título, canônico, meta robots) estão ausentes. Essa resposta é armazenada em cache como uma página normal:

- **TTL do cache:** a resposta recebe os cabeçalhos de cache públicos padrão (por exemplo, s-maxage=60, stale-while-revalidate=1200) em vez do TTL de fallback mais curto. O middleware de cache é executado antes da renderização e os cabeçalhos são enviados antes que a SSR termine, portanto, o sinalizador de fallback nunca é aplicado. O roteador e o CloudFront mantêm o shell vazio, inclusive como conteúdo desatualizado, após a recuperação da SSR. Nos casos observados, isso durou cerca de 19 minutos.

- **ETag:** o shell vazio e a página completa compartilham o mesmo ETag, porque o ETag vem das versões de dependência, não do corpo da requisição. Uma requisição condicional pode então receber um código 304 e manter a cópia vazia.

Os mecanismos de busca podem indexar essas páginas, o que causa a mensagem "Duplicado, o usuário não selecionou a página canônica" no Search Console.

Esperado: uma resposta SSR com falha não deve ser armazenada em cache como um código 200 comum. Ela não deve ser armazenada em cache ou deve receber um TTL mínimo e seu próprio ETag.

## Simulação

1. Em uma conta usando vtex.render-server com render-to-string, solicite repetidamente uma página de produto ou categoria sem cookies. As falhas de SSR são intermitentes.
2. Quando uma resposta for retornada, confirme: o contêiner de renderização está vazio, as tags title e canonical estão ausentes, o Cache-Control é público com s-maxage=60 e o ETag corresponde à página completa.

3. Verifique x-router-cache e x-cache em solicitações posteriores. O shell vazio é servido do cache, inclusive como STALE_WHILE_REVALIDATE.
4. Envie uma solicitação com If-None-Match definido para esse ETag. A resposta é 304.
5. Em um ambiente de teste, force o fallback fazendo com que a renderização exceda o tempo limite do SSR.

## Workaround

Invalidar os URLs afetados limpa o shell vazio. Isso é temporário, pois o problema retorna quando a renderização do servidor (SSR) falha novamente. Além disso, adicionar folds ao código do tema da loja ajudaria na SSR.