---
title: 'Ao excluir rotas do arquivo routes.json, elas não são excluídas da interface do usuário.'
slug: ao-excluir-rotas-do-arquivo-routesjson-elas-nao-sao-excluidas-da-interface-do-usuario
status: PUBLISHED
createdAt: 2025-01-31T23:06:29.000Z
updatedAt: 2026-12-22T17:13:38.000Z
contentType: knownIssue
productTeam: CMS
author: 2mXZkbi0oi061KicTExNjo
tag: CMS
slugEN: when-deleting-routes-from-the-routesjson-file-they-are-not-deleted-from-the-ui
locale: pt
kiStatus: Backlog
internalReference: 1172460
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Quando uma rota declarada no arquivo `routes.json` do tema é removida ou renomeada, ela ainda pode ser listada em ****Administração > CMS > Páginas**** se a página tiver sido salva anteriormente pelo painel de administração. A página não pode ser excluída pela interface do usuário, pois a opção de exclusão não está disponível para rotas declaradas por aplicativos.

## Simulação

1. Declare uma rota no arquivo `routes.json` do seu tema e publique o tema.

2. No painel de administração, abra a página em **CMS > Páginas**, altere o título ou as meta tags e salve.

3. Remova a rota do arquivo `routes.json` ou renomeie a chave, mantendo o mesmo caminho, e publique e instale a nova versão do tema.

4. Volte para **CMS > Páginas**: a rota antiga ainda estará listada. Se a chave foi renomeada, as rotas antiga e nova serão listadas no mesmo caminho.

A nova rota não herda o título e as meta tags salvas na rota antiga.

## Workaround

Abra um chamado com o Suporte da VTEX solicitando a remoção da rota desatualizada, informando:
- A URL da página no painel de administração.

Caso a rota tenha sido renomeada, salve uma cópia do título e das meta tags da página antiga para que você possa aplicá-las à nova após a remoção.