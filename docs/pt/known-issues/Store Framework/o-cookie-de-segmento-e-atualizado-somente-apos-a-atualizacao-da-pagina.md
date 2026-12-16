---
title: 'O cookie de segmento é atualizado somente após a atualização da página.'
slug: o-cookie-de-segmento-e-atualizado-somente-apos-a-atualizacao-da-pagina
status: PUBLISHED
createdAt: 2022-08-29T16:22:23.000Z
updatedAt: 2026-12-16T23:11:42.000Z
contentType: knownIssue
productTeam: Store Framework
author: 2mXZkbi0oi061KicTExNjo
tag: Store Framework
slugEN: segment-cookie-updated-only-after-refreshing-the-page
locale: pt
kiStatus: Backlog
internalReference: 647116
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Alguns recursos e componentes do VTEX podem usar dados solicitados do Cookie de Segmento para apresentar informações (como preço, dados promocionais, disponibilidade de SKU, etc.) na loja virtual. Este cookie é armazenado no navegador do usuário quando a sessão é criada. Às vezes, principalmente em cenários dinâmicos onde é necessário fazer alterações na loja virtual que acionam uma atualização do Cookie de Segmento, o próprio cookie perde alguns dados. Isso ocorre devido a um comportamento no ambiente de renderização que não aciona a alteração do segmento no contexto.

Como recuperar informações da sessão:
https://developers.vtex.com/vtex-rest-api/reference/getsession

Você pode obter os dados do Cookie de Segmento através do token de segmento:

- Abra o console do navegador;

- Decodifique o token de segmento apresentado no objeto de renderização;
- No console, execute: `atob(__RUNTIME__.segmentToken)`

![](https://vtexhelp.zendesk.com/attachments/token/wHuslnrutSh5W2CZS4FlHBm0d/?name=Captura+de+Tela+2022-09-23+a%CC%80s+14.09.57.png)

## Simulação

- Selecione uma loja que apresente informações com base nos dados de um Cookie de Segmento:
- Ex.: Preços diferentes são exibidos com base na identificação do cliente - relacionados às tabelas de preços;

- Obtenha os dados do Cookie de Segmento em diferentes cenários usando o aplicativo que recupera a identificação do usuário;

## Workaround

Atualize a página