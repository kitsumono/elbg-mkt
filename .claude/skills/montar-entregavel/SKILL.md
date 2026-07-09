---
name: montar-entregavel
description: >
  Monta o entregável do projeto escolhendo o FORMATO pelo contexto — PDF/
  documento, SaaS/app, curso, materiais de high ticket ou entrega de serviço —
  com base no modelo do briefing. Não assume PDF: decide e orquestra a
  produção do formato certo, com qualidade que sustenta o preço e segura
  reembolso. Use quando o usuário disser "montar entregável", "criar o
  produto", "gerar o entregável", ou /montar-entregavel.
---

# /montar-entregavel — Monta o entregável no formato certo

O entregável não é sempre um PDF. Um low ticket info pede PDF diagramado; um
SaaS **é** o software; um high ticket pede acompanhamento. Esta skill **lê o
contexto, decide o formato e produz** — em vez de forçar um molde.

## Dependências

- **Contexto:** `_projeto/briefing-oferta.md` — o **modelo** e a oferta
  definem o formato. Se não existir, rodar `/montar-oferta` antes, ou perguntar
  o modelo/ticket/oferta.
- **Roteador:** `conhecimento/modelos-de-negocio.md` — mapa modelo → formato.
- **Por formato (ler só o do ramo escolhido):**
  - PDF/documento/curso → `conhecimento/entregavel.md` (layout executor).
  - SaaS/app → `conhecimento/ux-e-produto.md` + `conhecimento/saas-seguranca.md`.
  - Qualquer → `conhecimento/construcao-de-oferta.md` (3.1 transformação; 3.6
    anti-reembolso) e `conhecimento/criativos.md` (tangibilização/demo).
  - Capa/imagens → `conhecimento/geracao-de-imagem.md` (gerar via conector ou
    entregar o spec) + identidade visual (`CLAUDE.md` /
    `_projeto/identidade-visual.md`).

## Passo 0 — Decidir o formato pelo contexto

Ler o **modelo** no briefing e mapear (confirmar com o usuário em 1 linha se
houver dúvida):

| Modelo / oferta | Formato do entregável | Ramo |
|---|---|---|
| Low ticket info (PDF/ebook) | PDF diagramado (5 partes + bônus) | A |
| Curso / mentoria gravada | Vídeo-aulas + área de membros | A/C |
| SaaS / app / ferramenta | O **software** (onboarding + segurança) | B |
| High ticket (consultoria/mentoria) | Materiais + acompanhamento (done-with/for-you) | C |
| E-commerce / físico | Produto físico + fulfillment | D |
| Serviço / agência | Entrega do serviço + onboarding do cliente | C/D |

Se o usuário pedir explicitamente um formato ("quero em PDF"), respeitar — mas
avisar se o modelo sugere outro melhor.

## Passo 1 — Produzir (por ramo)

### Ramo A — PDF / documento / curso
Aplicar `entregavel.md`:
- **Estrutura:** ~5 partes (4 + 1 bônus), bônus liberado após 7 dias.
- **Layout executor (4 elementos por página):** título em destaque (24+),
  texto curto (10–12, sem justificar, com respiros), blocos de destaque
  pastéis, ícones/imagens na paleta. A4 (imprimível → vira criativo demo).
- **Gerar de fato:** produzir o conteúdo estruturado (via prompts da §5 do
  `entregavel.md`) e o arquivo. Duas rotas de diagramação: **Canva** ou
  **HTML→PDF pelo navegador** (ícones **SVG** + fotos IA, imprimir/exportar pra
  PDF) — alternativa **sem plano pago**, com controle total de layout e fácil de
  gerar em série. Reposicionar como **transformação** (Guia/Método), nunca "20
  PDFs"/formato.
- **Capa = ativo de topo de funil.** A capa aparece na página e no criativo —
  nunca subir IA fraca. Gerar em **modelo bom**, com prompt **atmosférico
  neutro** (reutilizável na página e no anúncio). Com o conector ligado, gera
  direto; sem ele, sai o **spec da capa** (ver `geracao-de-imagem.md`).

### Ramo B — SaaS / app (o produto é o entregável)
O "entregável" é o software funcionando + a experiência que retém:
- **Núcleo:** a funcionalidade/mecanismo que entrega a transformação.
- **Onboarding e ativação** (`ux-e-produto.md`): defaults inteligentes, nunca
  começar em 0% (goal-gradient), deixar construir antes do cadastro
  (endowment), valor antes de pedir (reciprocidade). É isso que faz ativar e
  reter — não é opcional.
- **Página de preço:** contraste/ancoragem (`ux-e-produto.md`, §6).
- **Segurança (obrigatória antes de vender):** as 10 medidas do
  `saas-seguranca.md` (MFA, RBAC, rate limiting, HTTPS, criptografia, WAF,
  logs, segredos em .env, senha forte, backup) + validar no servidor
  (anti-IDOR). Entregar um SaaS inseguro é entregar um problema.
- **Saída:** spec/escopo do produto (ou scaffold, se o ambiente permitir
  gerar código) com onboarding e checklist de segurança.

### Ramo C — High ticket / acompanhamento / serviço
- Materiais de apoio (documentos, templates, gravações) no layout executor.
- **Estrutura de acompanhamento:** área de membros/comunidade, cadência de
  calls, onboarding do cliente, suporte (done-with-you eleva o ticket — ver
  `esteira-de-monetizacao.md`, upsell "faço com você").
- Foco em **resultado do cliente** (a prova que alimenta a venda seguinte).

### Ramo D — Físico / e-commerce
- Especificar produto, embalagem e **fulfillment** (estoque/frete).
- Materiais de unboxing/instrução como camada de valor percebido.

## Passo 2 — Tangibilizar (realimenta o funil)
Independentemente do ramo, o entregável vira venda: prints/demo do produto na
página de vendas e **criativo demonstrativo** (`criativos.md`,
`entregavel.md`, §4). Design/qualidade viram argumento.

## Passo 3 — Anti-reembolso / retenção
- Info/curso: bônus após 7 dias, entregável caprichado, área de membros + grupo.
- SaaS: ativação forte + suporte (o churn é o "reembolso" do SaaS).
- Checar: a entrega **sustenta a promessa**? (Reembolso/churn alto = entrega
  fraca, não copy — ver `diagnostico-de-metricas.md`, §2-E.)

## Passo 4 — Emendar
Entregável fechado → o próximo passo é **`/criar-criativos`** (agora o **último**
da produção): com a página final e a **capa** prontas pra alimentar o anúncio, e
o ângulo vencedor das métricas pra priorizar. Ordem: copy → site → entregável →
**criativos**.

## Regras

- **Formato segue o modelo** — não force PDF num SaaS nem software num info.
- **Material próprio / gerado por IA / licenciado — nunca ripado** (ver
  `clonagem-de-oferta.md`, IP).
- **Qualidade = valor percebido.** Entregável tosco derruba preço e sobe
  reembolso, em qualquer formato.
- **Capa nunca crua** — é topo de funil (aparece na página e no criativo):
  modelo bom, nunca IA fraca.
- **Nome por transformação (Guia/Método), nunca pelo formato** — "PDF/apostila"
  commoditiza e derruba o valor percebido.
- **Ler só o módulo do ramo escolhido** (economia de crédito — ver protocolo
  no `LEIA-ME`).
- SaaS: **não vender sem o checklist de segurança** fechado.
