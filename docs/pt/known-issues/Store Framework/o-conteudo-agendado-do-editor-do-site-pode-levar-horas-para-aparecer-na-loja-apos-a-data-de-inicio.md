---
title: 'O conteúdo agendado do Editor do Site pode levar horas para aparecer na loja após a data de início.'
slug: o-conteudo-agendado-do-editor-do-site-pode-levar-horas-para-aparecer-na-loja-apos-a-data-de-inicio
status: PUBLISHED
createdAt: 2026-12-02T17:10:56.000Z
updatedAt: 2026-12-02T20:30:02.000Z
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

Quando um bloco do Editor de Site tem uma versão de conteúdo agendada para iniciar em uma determinada data e hora, a loja virtual pode continuar exibindo a versão anterior por várias horas após esse horário (até cerca de 6 a 7 horas).

O comportamento é intermitente: algumas solicitações, dispositivos ou navegadores exibem a nova versão, enquanto outros ainda exibem a antiga. A página permanece desatualizada até que o conteúdo seja salvo no Editor de Site. Nos casos que pudemos verificar, a página foi corrigida após a gravação, e não automaticamente. O agendamento em si está correto. O Editor de Site e o ambiente myvtex exibem a nova versão no horário agendado. O atraso ocorre no próprio domínio da loja.

## Simulação

Não conseguimos reproduzir esse problema em uma loja de teste: no myvtex e nos espaços de trabalho, a troca ocorre no horário previsto. Os passos a seguir descrevem o que é observado nas lojas afetadas com seus próprios domínios e tráfego normal.

1. No Editor de Site, abra uma página no master (por exemplo, a página inicial) e selecione um bloco que suporte versões de conteúdo.

2. Crie a versão A, ativa agora, com uma data de término em cerca de 30 minutos.
3. Crie a versão B com uma data de início igual à data de término da versão A.
4. Antes da troca, abra a página pública da loja algumas vezes para que ela seja renderizada com a versão A.
5. Após o horário da troca, abra repetidamente a página pública nas horas seguintes em janelas anônimas e em diferentes dispositivos. Algumas respostas continuam mostrando a versão A, mesmo com `x-router-cache: MISS` e uma idade baixa, enquanto outras mostram a versão B.
6. No Editor do Site, abra a versão B, altere o nome e clique em Salvar. Resultado esperado: a página pública muda para a versão B. O tempo que isso leva ainda não foi medido.

## Workaround

Após cada troca agendada:

1. No Editor do Site, recarregue a página, abra o bloco e a lista de versões.
2. Clique no cartão da versão que acabou de iniciar (exibida como ATIVA) para abrir o formulário.
3. Altere o nome da versão no campo na parte superior do formulário. A opção Salvar só é habilitada após uma alteração real; digitar e apagar um caractere no conteúdo não é suficiente.
4. Clique em Salvar. Não altere nada na seção Visibilidade. A versão mantém suas datas de início e término.
5. Verifique a página pública em uma janela anônima e aguarde até 10 minutos. Se outro bloco ainda estiver desatualizado, repita o processo nesse bloco.

Não use a opção Ativar no menu de três pontos em uma versão agendada. Ela remove as datas de início e término da versão, a coloca em funcionamento imediatamente e desativa a versão que estava ativa. A versão desativada continua sendo exibida como AGENDADA na lista de versões, mas não é mais mostrada aos visitantes.

Observações:

Na versão que está ATIVA por data, a opção Ativar está desabilitada. Isso é esperado.
A função de salvar define como inativas outras versões do mesmo bloco que já haviam sido iniciadas. Isso não afeta a versão que acabou de terminar. Se o bloco tiver uma versão sem datas usada como alternativa, verifique-a após salvar.