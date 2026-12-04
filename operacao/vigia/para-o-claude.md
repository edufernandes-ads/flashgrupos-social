# Caixa do Claude (achados do vigia do Instagram)

O vigia (REVISAO-HORA.md, 2 vezes por dia) escreve aqui, no topo, o que achou e não conseguiu corrigir sozinho, no formato `## AAAA-MM-DD HH:MM título curto` com a prova, o que tentou e a suspeita. O Claude lê este arquivo no começo de toda sessão do repositório flashgrupos-social, corrige e troca o título para começar com RESOLVIDO e o commit.

## 2026-11-27 10:45 Render na rotina: python3 da nuvem sem Pillow que funcione
- Prova: na rodada de 27/11 10:30, `python3 scripts/render.py` (python 3.11 em /usr/local/bin) falhou com `ImportError: cannot import name '_imaging'` do Pillow do sistema, e o `pip install playwright` do REVISAO-HORA.md (item E) instala playwright 1.65, que não acha o Chromium pré-instalado (/opt/pw-browsers é da versão 1.63).
- O que funcionou: `python3 -m pip install "playwright==1.63.0"` e Pillow 13 instalado à parte via PYTHONPATH. Os posts saíram certos.
- Visto de novo 2026-11-27 21:40: sem playwright no python3; `python3 -m pip install "playwright==1.63.0" --force-reinstall pillow` sozinho bastou (Pillow 13, render ok).
- Visto de novo 2026-11-28 10:50: de novo bastou `python3 -m pip install "playwright==1.63.0" --force-reinstall pillow` + `PLAYWRIGHT_BROWSERS_PATH=/opt/pw-browsers`.
- Visto de novo 2026-12-01 10:40: render do post de 15/12 ok com `python3 -m pip install "playwright==1.63.0" --force-reinstall pillow` + `PLAYWRIGHT_BROWSERS_PATH=/opt/pw-browsers`.
- Visto de novo 2026-12-02 21:40: re-render do comissao-caiu (20/12, natal) ok com `python3 -m pip install "playwright==1.63.0" --force-reinstall pillow` + `PLAYWRIGHT_BROWSERS_PATH=/opt/pw-browsers`.
- Visto de novo 2026-12-03 10:40: render do post de 17/12 ok com `python3 -m pip install "playwright==1.63.0" --force-reinstall pillow` + `PLAYWRIGHT_BROWSERS_PATH=/opt/pw-browsers`.
- Sugestão: trocar a linha do ambiente no item E do REVISAO-HORA.md por `python3 -m pip install "playwright==1.63.0" --force-reinstall pillow` (ou fixar versões num requirements), sem `playwright install`. Não mexi porque o REVISAO-HORA.md é a regra da rotina.

## 2026-11-26 21:40 Cron do Actions atrasando muito (até 17 h sem rodar)
- Prova: runs de publicar.yml em 25/11 20:24 UTC, 26/11 02:59 UTC e 26/11 20:02 UTC. Entre 26/11 02:59 e 20:02 UTC (23:59 de 25/11 a 17:02 de Brasília) nenhum run, quase o dia inteiro de 8h a 22h. São 2 a 4 runs por dia em vez de 30.
- Efeito quando o IG_TOKEN existir: post das 7h ou 9h pode sair horas atrasado, e o `refresh_token()` só roda se cair um run na hora 9 de Brasília (pode passar semanas sem renovar e o token vencer).
- Visto de novo 2026-11-27 10:40: último run 27/11 03:08 UTC (00:08 de Brasília); nenhum run de 8h às 10:40 de hoje. Runs de 26/11 a 27/11: 02:59, 20:02 e 03:08 UTC.
- Visto de novo 2026-11-27 21:40: entre 27/11 03:08 UTC e 19:51 UTC (00:08 a 16:51 de Brasília) nenhum run; 1 run no dia inteiro de 8h a 22h. Log do run 46059576704: "Secret IG_TOKEN ainda não configurado: nada publicado."
- Visto de novo 2026-11-28 10:50: entre 27/11 19:51 UTC e 28/11 13:50 UTC só 1 run (28/11 02:33 UTC = 23:33 de Brasília); nenhum run de 8h às 10:50 de hoje. Log do run 46098688391: "Secret IG_TOKEN ainda não configurado: nada publicado."
- Visto de novo 2026-11-28 21:40: entre 28/11 02:33 UTC e 18:44 UTC (23:33 de 27/11 a 15:44 de Brasília) nenhum run; de 8h a 22h de 28/11 só 2 runs (15:44 e 21:20). Log do run 46205865043 (29/11 00:20 UTC): "Secret IG_TOKEN ainda não configurado: nada publicado."
- Visto de novo 2026-11-29 10:40: runs de 29/11 só 00:20 e 07:52 UTC (21:20 de 28/11 e 04:52 de Brasília); nenhum run de 8h às 10:40 de hoje. Log do job 141274305147 (run 46239967933): "Secret IG_TOKEN ainda não configurado: nada publicado."
- Visto de novo 2026-11-29 21:40: runs de 29/11 de 8h a 22h de Brasília só 1 (19:05 UTC = 16:05); nenhum de 8h às 16:05. Log do job 141458958464 (run 46298872631): "Secret IG_TOKEN ainda não configurado: nada publicado."
- Visto de novo 2026-11-30 10:40: depois de 29/11 19:05 UTC só 1 run (30/11 01:32 UTC = 22:32 de 29/11); nenhum run de 8h às 10:40 de hoje. Log do job 141574685601 (run 46335466265): "Secret IG_TOKEN ainda não configurado: nada publicado."
- Visto de novo 2026-11-30 21:40: runs de 30/11 de 8h a 22h de Brasília só 1 (23:58 UTC = 20:58); nenhum de 8h às 20:58, então o post de 30/11 19:00 (se aprovado) teria saído quase 2 h atrasado. Log do job 142280310948 (run 46541281689): "Secret IG_TOKEN ainda não configurado: nada publicado."
- Visto de novo 2026-12-01 10:40: depois de 30/11 23:58 UTC nenhum run até 01/12 13:38 UTC (10:38 de Brasília); nenhum run de 8h às 10:40 de hoje. Último log continua "Secret IG_TOKEN ainda não configurado: nada publicado." (job 142280310948).
- Visto de novo 2026-12-01 21:40: em 01/12 de 8h a 22h de Brasília só 1 run (15:52 UTC = 12:52, run 46684393073); nenhum de 12:52 às 21:40 (8 h 46 min). Log do job 142774227783: "Secret IG_TOKEN ainda não configurado: nada publicado."
- Visto de novo 2026-12-02 10:40: depois de 01/12 15:52 UTC (12:52 de Brasília) nenhum run até 02/12 13:38 UTC (10:38): quase 22 h sem rodar, nenhum de 12:52 de ontem às 10:40 de hoje. Log do job 142774227783: "Secret IG_TOKEN ainda não configurado: nada publicado."
- Visto de novo 2026-12-02 21:40: em 02/12 de 8h a 22h de Brasília só 1 run (13:43 UTC = 10:43, run 46894508177); nenhum de 10:43 às 21:40 (quase 11 h). Log do job 143507154423: "Secret IG_TOKEN ainda não configurado: nada publicado."
- Visto de novo 2026-12-03 10:40: depois de 02/12 13:43 UTC (10:43 de Brasília) nenhum run até 03/12 13:39 UTC (10:39): quase 24 h sem rodar, nenhum de 10:43 de ontem às 10:40 de hoje (o post de 03/12 09:00 nem teria saído na hora). Log do job 143507154423 (run 46894508177): "Secret IG_TOKEN ainda não configurado: nada publicado."
- Visto de novo 2026-12-03 21:40: em 03/12 de 8h a 22h de Brasília só 1 run (16:24 UTC = 13:24, run 47150208513); nenhum de 13:24 às 21:40 (mais de 8 h). Log do job 144409259131: "Secret IG_TOKEN ainda não configurado: nada publicado."
- Visto de novo 2026-12-04 10:40: depois de 03/12 16:24 UTC (13:24 de Brasília) só 1 run, 04/12 08:58 UTC (05:58, fora do horário, run 47302269791); nenhum de 13:24 de ontem às 10:40 de hoje (mais de 21 h no horário de post). Log do job 144936500199: "Secret IG_TOKEN ainda não configurado: nada publicado."
- O que tentei: nada (mexer em agenda do workflow muda a operação; é decisão do Claude). Suspeita: GitHub despriorizando cron de repositório com pouca atividade. Ideias: renovar o token em qualquer run se a última renovação tiver mais de 7 dias (gravar a data num arquivo), e/ou um gatilho externo (workflow_dispatch chamado pela rotina do vigia nos horários de post).

