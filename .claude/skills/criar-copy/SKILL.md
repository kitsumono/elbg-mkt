---
name: criar-copy
description: >
  Gera a copy pronta — roteiro de VSL e/ou página de vendas — a partir do
  briefing do projeto. Entrega o arquivo escrito, não orientação. Use quando o
  usuário disser "escreve a VSL", "cria a copy", "faz a página de vendas", ou
  /criar-copy.
---

# /criar-copy — Produz a copy (arquivo pronto)

Transforma o briefing em copy escrita e salva como arquivo. Entrega, não
aconselha.

## Dependências
- `_projeto/briefing-oferta.md` (persona, oferta, consciência, sofisticação).
  Sem ele, rodar `/montar-oferta` antes.
- `conhecimento/vsl-e-copy.md` (3 vendas + 7 blocos + copy simples).
- `conhecimento/persuasao-e-copy.md` + `conhecimento/gatilhos-mentais.md` (toolkit).
- `conhecimento/construcao-de-oferta.md` (a oferta = venda do valor).
- `templates/roteiro-vsl.md` e `templates/estrutura-pagina.md` (esqueletos).

## Workflow
1. Perguntar o que gerar: **VSL**, **página**, ou os dois. E o formato de saída.
2. Puxar persona/oferta/níveis do briefing (não inventar — o que faltar vira
   pergunta ou lacuna marcada).
3. Escrever seguindo `vsl-e-copy.md`: as 3 vendas (conteúdo→esperança→valor),
   os 7 blocos, linguagem simples/específica, uma persona, prova em cada
   promessa, escassez/urgência honestas. Hook por último. Ao montar a oferta na
   página, usar **value stack visual** no bloco de bônus (cada bônus com valor
   ancorado + riscado + "grátis hoje" → total riscado → preço) e **nomear por
   transformação, nunca pelo formato** (Guia/Método, não PDF/apostila).
4. **Salvar o arquivo** (ex.: `_projeto/copy-vsl.md`, `_projeto/copy-pagina.md`)
   e apresentar. Se gerar a **página em HTML**, entregar **mobile-first e
   responsiva** (a maioria do tráfego é mobile). Oferecer uma rodada de revisão
   ("onde afrouxa em cada venda?").
5. Emendar: a copy vem **antes** de site, entregável e criativos — ela modela
   todos. Próximo passo natural: "quer que eu monte o entregável
   (`/montar-entregavel`) agora?". Os **criativos ficam pro fim**, depois de
   página e entregável fechados (usam a página final + a capa + o ângulo
   vencedor das métricas).

## Regras
- **Entrega arquivo pronto**, editável, não um resumo.
- **Página em HTML nasce mobile-first/responsiva** (maioria do tráfego é mobile).
- **Value stack visual nos bônus** e **nome por transformação (Guia/Método),
  nunca "PDF"** — formato commoditiza e derruba valor percebido.
- Não inventar prova/número — usar os reais do briefing; se não houver, marcar
  [LACUNA] pra o usuário preencher.
- Ler só os módulos acima (economia).
