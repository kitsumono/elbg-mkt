---
name: visualizar-metricas
description: >
  Centraliza as métricas da operação (Meta Ads, pixel/CAPI, plataforma de
  vendas) num lugar só pra visualização — monta um painel legível e permite
  perguntar "o que está dando errado", encaminhando pro diagnóstico. Opcional:
  é a camada de cockpit/monitoramento. Use quando o usuário disser "ver minhas
  métricas", "monta um painel", "acompanhar a campanha", ou /visualizar-metricas.
---

# /visualizar-metricas — Cockpit de métricas (opcional)

Junta os números espalhados (gerenciador + pixel + checkout) num painel só,
pra você **ver** o estado da operação e pedir ajuda. É a camada de
visualização/monitoramento; o **diagnóstico** em si é a `/analisar-metricas`.

## Como a integração funciona (sem prometer o que não dá)

Uma skill sozinha **não acessa a API da Meta** — ela precisa de uma via de
dados. Em ordem de preferência:

1. **Conector/MCP configurado** (Meta Marketing API, plataforma de vendas):
   se existir uma ferramenta conectada, puxar os dados direto por ela. *(É o
   que torna "ao vivo" — depende de você ter conectado o app; não é automático
   por padrão.)*
2. **Export/colar** (o caminho que sempre funciona): o usuário exporta do
   gerenciador (CSV) ou cola um print/planilha; a skill lê e organiza.

Se não houver conector, seguir pelo modo export — sem travar.

## Dependências

- `conhecimento/tracking-e-pixel.md` — o que rastrear e as colunas certas.
- `conhecimento/diagnostico-de-metricas.md` — o que cada número significa.
- `_projeto/briefing-oferta.md` — modelo, margem, critério de vitória.

## Workflow

### Passo 1 — Reunir os dados
- Checar se há conector disponível (tool de Meta/vendas). Se sim, puxar:
  gasto, CPM, CTR, CPC, cliques, inícios de checkout, compras, CPA, ROAS por
  campanha/conjunto/criativo.
- Se não, pedir o export/print (orientar as colunas certas via
  `tracking-e-pixel.md`, §4) + ticket médio/reembolso da plataforma.

### Passo 2 — Montar o painel
Organizar num **quadro legível** (tabela por campanha/conjunto/criativo) com
os números que importam (CPA, ROAS, IC, ticket médio) em destaque, e os de
diagnóstico (CTR, CPM, checkout) ao lado. Se o ambiente permitir, gerar um
**visual** (gráfico/dashboard) — senão, tabela limpa. Marcar o que está
**fora da meta** (vs critério de vitória do briefing) em destaque.

### Passo 3 — "O que está dando errado?"
Quando o usuário pedir ajuda, **encaminhar pra `/analisar-metricas`** (a
árvore de diagnóstico) — não duplicar a lógica aqui. Esta skill mostra;
aquela diagnostica.

### Passo 4 — Monitoramento (opcional)
Pode virar rotina: rodar periodicamente, salvar um snapshot em
`_projeto/metricas.md` e comparar com o anterior (tendência: melhorando/
piorando). Combinar com `/contexto` pra não inflar o chat.

## Regras

- **Não prometer integração ao vivo sem conector.** Ser claro: com conector =
  puxa direto; sem = export/colar. Nunca inventar números.
- **Mostrar, não diagnosticar** — o veredito é da `/analisar-metricas`.
- **Fonte da verdade do faturamento = plataforma de vendas** (a Meta diverge —
  ver `tracking-e-pixel.md`, §3).
- **Ler o mínimo** (protocolo de economia do `LEIA-ME`).
- Dados sensíveis (tokens/IDs) nunca vão pra link/UTM nem ficam expostos.
