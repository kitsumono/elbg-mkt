---
name: criar-criativos
description: >
  Gera os criativos prontos — conceitos, ângulos, hooks e prompts de imagem/
  vídeo — a partir do briefing. Entrega a matriz preenchida + prompts, não
  orientação. Use quando o usuário disser "cria os criativos", "gera os
  anúncios", "me dá os hooks/prompts", ou /criar-criativos.
---

# /criar-criativos — Produz os criativos (arquivo pronto)

Transforma o briefing (e a copy, se houver) em uma matriz de criativos pronta
pra produzir/testar.

## Dependências
- `_projeto/briefing-oferta.md` (+ `_projeto/copy-*.md` se existir).
- `conhecimento/criativos.md` (modelar o que funciona; anatomia ângulo/formato/
  hook/body/CTA; variação de hook; prompts).
- `conhecimento/gatilhos-mentais.md` (ângulos por gatilho).
- `templates/matriz-criativos.md` (esqueleto).

## Workflow
1. Puxar persona/dores/ângulos do briefing (e da pesquisa de objeção, se tiver).
2. Gerar **≥6 conceitos** (ideal 10) na matriz: ângulo, formato (curiosidade/
   avatar/prova/depoimento/VSL), hook de copy, hook visual, body, CTA. Variar
   ângulos; fugir do "panfletão".
3. Para cada conceito, escrever o **prompt final de imagem/vídeo** pronto pra
   colar num gerador.
4. **Salvar o arquivo** (ex.: `_projeto/criativos.md`, com a matriz preenchida
   + prompts) e apresentar.
5. Emendar: "validou um? eu gero 5 variações de hook mantendo o body" e
   "quer subir? veja `trafego-e-campanhas.md` + `algoritmo-meta.md`".

## Regras
- **Entrega a matriz preenchida + prompts**, não dicas genéricas.
- Modelar o que funciona; nunca instruir a subir rip cru do concorrente
  (recriar — ver `clonagem-de-oferta.md`, Erro 1).
- Ler só os módulos acima (economia).
