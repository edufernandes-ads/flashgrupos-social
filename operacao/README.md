# Operação do Instagram @flashgrupos.ia

Como o Instagram se vigia e se corrige sozinho (montado em 26/11/2026, por ordem do Edu). Mesmo modelo da operação do painel (repositório redirectpro, pasta operacao/).

| Peça | Onde fica | O que faz |
|---|---|---|
| Robô de publicação | `.github/workflows/publicar.yml` + `scripts/publish.py` | A cada 30 min (8h às 22h) publica o post aprovado que venceu e grava o status no post.json. |
| Regra de aprovação | `agents/EQUIPE.md` e `due_posts()` do publish.py | Só sai post com `"aprovado": true`, marcado depois do "aprovado" do Edu. Ninguém mais marca. |
| Vigia 2 vezes por dia | rotina na nuvem "Instagram Flash Grupos: vigia" (lê `REVISAO-HORA.md`), 10:30 e 21:30 de Brasília | Confere a publicação, mantém 7 dias de fila pronta, corrige o que tem causa provada, publica na main, anota o resto. |
| Setores | `.claude/agents/` | estrategia-calendario, copy, design-render, revisao-marca, publicacao-actions, metricas. Cada um com arquivos, o que é saudável, como diagnosticar, erros já vistos, o que pode e o que nunca faz. |
| Caixa do Claude | `operacao/vigia/para-o-claude.md` | O que o vigia achou e não corrigiu. O Claude lê no começo de toda sessão deste repositório e corrige primeiro. |
| Fila de aprovação | `operacao/aprovar.md` (o vigia cria e mantém) | Roteiros revisados esperando o "aprovado" do Edu, do mais próximo ao mais distante. |
| Avisos já dados | `operacao/avisados.txt` (o vigia cria) | Uma linha por aviso ao Edu por dia, para não repetir. |

Fluxo de um post: estrategia-calendario (pauta) > copy (post.json) > design-render (imagens) > revisao-marca (outro agente) > operacao/aprovar.md > Edu aprova > Claude marca aprovado > robô publica > metricas mede.

Pausar tudo: arquivo `PAUSAR` na raiz (só o Edu). Pausar um post: `"status": "pausado"` no post.json (qualquer agente, com `"motivo"`).
