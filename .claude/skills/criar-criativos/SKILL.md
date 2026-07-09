---
name: criar-criativos
description: >
  Gera os criativos prontos — conceitos, ângulos, hooks e specs/prompts de
  imagem — a partir do briefing, da copy e do entregável, curados pelo que os
  dados já mostraram. Se o conector de imagem (Higgsfield) estiver ligado, gera
  a imagem; se não, entrega o spec pronto. É o último passo de produção. Use
  quando o usuário disser "cria os criativos", "gera os anúncios", "me dá os
  hooks/prompts", ou /criar-criativos.
---

# /criar-criativos — Produz os criativos (arquivo pronto)

Transforma o briefing **+ a copy + o entregável** em uma matriz de criativos
pronta pra produzir/testar — **curada pelo que os dados já mostraram**, não força
bruta. É o **último passo de produção** (depois de copy, site e entregável):
assim o criativo usa a página final, o **ângulo vencedor das métricas** e a
**capa real** do entregável.

## Dependências
- `_projeto/briefing-oferta.md` — persona, oferta, ângulos.
- `_projeto/copy-*.md` — a copy/página já fechada (o criativo modela a
  comunicação que vende).
- `_projeto/entregavel*` — capa/mockup do entregável (ativo de topo de funil).
- **Saída da `/analisar-metricas`** (se houver) — ângulos/formatos/hooks que já
  performaram, pra priorizar.
- **Identidade visual:** `CLAUDE.md` (defaults) + `_projeto/identidade-visual.md`
  (marca do projeto).
- `conhecimento/criativos.md` (modelar o que funciona; anatomia; prompts).
- `conhecimento/gatilhos-mentais.md` (ângulos por gatilho).
- `conhecimento/geracao-de-imagem.md` (conector opcional: gerar vs spec).
- `templates/matriz-criativos.md` (esqueleto — já traz modelo/proporção/notas de estilo).

## Workflow
1. **Ler o contexto** — marca/oferta do briefing + copy/página fechada + capa do
   entregável (ler a pasta `conhecimento/` só no que a tarefa pedir).
2. **Ler os dados** — se existe análise de métricas, priorizar os **ângulos/
   formatos/hooks vencedores** (curadoria por dado). Sem dados, partir da
   pesquisa de objeção (`criativos.md` §3).
3. **Herdar a identidade visual** — estilo, paleta, proporções, modelo preferido
   (`CLAUDE.md` / `_projeto/identidade-visual.md`).
4. **Montar os prompts** combinando **marca + oferta + ângulo vencedor +
   identidade visual** (material real, nunca genérico).
5. **Propor 3–4 variações RELEVANTES** (curadas pelos dados, não 10 no chute).
   Preencher a matriz: ângulo, formato, hook copy, hook visual, body, CTA — e,
   por conceito, o **spec** (prompt final, modelo, proporção, notas de estilo).
6. **Modo interativo (portão):** apresentar os prompts/specs pra revisão e
   ajuste. **Só gerar após aprovação.**
7. **Detectar o conector de imagem** (`geracao-de-imagem.md`):
   - **Higgsfield ligado** → gerar em alta resolução e devolver os **links lado
     a lado** com cada conceito.
   - **Desligado** → entregar os **specs do criativo** prontos pra gerar onde
     quiser.
   - Geração falhou → degradar pro spec, **sem travar**.
8. **Salvar o arquivo** (`_projeto/criativos.md`: matriz + specs + links, se
   houver) e apresentar.
9. Emendar: "validou um? eu gero 5 variações de hook mantendo o body" e "quer
   subir? veja `trafego-e-campanhas.md` + `algoritmo-meta.md`".

## Regras
- **Entrega a matriz + specs** (e as imagens, se o conector estiver ligado) —
  não dicas genéricas.
- **Curadoria por dado, não força bruta** — 3–4 variações que fazem sentido >
  10 aleatórias.
- **Só gera após aprovação** — o portão interativo vale sempre, conector ligado
  ou não.
- **Desacoplado:** o sistema funciona **sem** Higgsfield — nesse caso entrega o
  spec. Nunca depender do conector.
- **Nomear por transformação, nunca pelo formato** (Guia/Método, não PDF) — vale
  no criativo. **Capa nunca crua** (topo de funil).
- Modelar o que funciona; nunca subir rip cru do concorrente (recriar —
  `clonagem-de-oferta.md`, Erro 1).
- Ler só os módulos acima (economia).
