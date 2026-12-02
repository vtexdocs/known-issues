---
title: 'O conteúdo agendado do Editor do Site pode levar horas para aparecer na loja após a data de início.'
slug: o-conteudo-agendado-do-editor-do-site-pode-levar-horas-para-aparecer-na-loja-apos-a-data-de-inicio
status: PUBLISHED
createdAt: 2026-12-02T17:10:56.000Z
updatedAt: 2026-12-02T17:10:56.000Z
contentType: knownIssue
productTeam: Store Framework
author: 2mXZkbi0oi061KicTExNjo
tag: Store Framework
slugEN: scheduled-site-editor-content-can-take-hours-to-appear-on-the-storefront-after-its-start-date
locale: pt
kiStatus: Backlog
internalReference: 1491333
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Quando um bloco do Editor de Sites tem uma versão de conteúdo agendada para iniciar em uma determinada data e hora, a loja virtual pode continuar exibindo a versão anterior por várias horas após esse horário (até cerca de 6 a 7 horas). O comportamento é intermitente:

- algumas solicitações, dispositivos ou navegadores exibem a nova versão, enquanto outros ainda exibem a antiga;

- a página se recupera sozinha após algumas horas;

- ela se recupera imediatamente quando qualquer conteúdo é salvo na página no Editor de Sites.

O agendamento em si está correto. O Editor de Sites e o ambiente myvtex exibem a nova versão no horário agendado.

## Simulação

1. No Editor de Sites, abra uma página mestre (por exemplo, a página inicial) e selecione um bloco que suporte versões de conteúdo.

2. Crie a versão A, ativa agora, com uma data de término em cerca de 30 minutos.

3. Crie a versão B com uma data de início igual à data de término da versão A.

4. Antes da troca, abra a página pública da loja algumas vezes para que ela seja renderizada com a versão A.
5. Após o horário da troca, abra repetidamente a página pública nas horas seguintes em janelas anônimas e em dispositivos diferentes. Algumas respostas continuarão mostrando a versão A, mesmo com `x-router-cache: MISS` e uma idade baixa, enquanto outras mostrarão a versão B.
6. No Editor do Site, abra a versão B e clique em Salvar sem alterações. Em poucos minutos, todas as respostas mostrarão a versão B.

## Workaround

Após cada troca agendada:

1. No Editor do Site, abra o bloco e sua lista de versões.

2. Abra a versão que acabou de iniciar (mostrada como ATIVA) e clique em Salvar sem fazer alterações. Isso mantém as datas da versão e atualiza a página.

3. Verifique a página pública em uma janela anônima e aguarde até 10 minutos.

Não utilize a opção Ativar no menu de três pontos. Ela remove as datas de início e término da versão, fazendo com que a versão nunca expire e afetando o restante da programação.