---
name: analisar-metricas
description: >
  Recebe as métricas de uma campanha (do gerenciador de anúncios + plataforma
  de vendas) e diagnostica POR QUE a oferta não escalou — em qual estágio do
  funil ela vaza (criativo / página / checkout / unit economics / entrega) —
  e decide matar, iterar ou escalar, contra o critério de vitória do briefing.
  Use quando o usuário disser "analisa minhas métricas", "por que não
  escalou", "minha campanha não vende", colar números de campanha, ou
  /analisar-metricas.
---

# /analisar-metricas — Diagnóstico de métricas

Esta skill lê números e devolve **veredito**: onde a oferta vaza, o que
mexer primeiro (e o que NÃO mexer), e se é caso de matar, iterar ou escalar.
Decisão de dado, não de humor.

## Princípio: o funil vaza em um lugar por vez

Toda venda de tráfego frio atravessa **criativo → página → checkout →
oferta/entrega**. Cada estágio tem uma assinatura de métrica. O erro clássico
é mexer no lugar errado (trocar criativo quando o furo é a página). O
diagnóstico aponta o estágio certo antes de agir.

## Dependências

- **Cérebro:** `conhecimento/diagnostico-de-metricas.md` — LER ANTES. Toda a
  árvore de diagnóstico, as métricas, o IC e as regras de matar/escalar estão
  lá. Esta skill é a aplicação dele.
- **Contexto do projeto:** `_projeto/briefing-oferta.md` — pra saber o
  **modelo**, a **margem** e o **critério de vitória** (sem isso o veredito
  sai errado). Se não existir, rodar `/montar-oferta` antes, ou pedir ao
  usuário o ticket, a esteira e o que ele considera "validado".

## Workflow

### Passo 1 — Coletar os números

Pedir (aceitar print/planilha/colado), do **gerenciador de anúncios**: CPM,
CTR, CPC, cliques no link, finalizações/inícios de checkout, compras, valor
gasto, CPA. E, da **plataforma de vendas**: ticket médio/RPU e taxa de
reembolso, se tiver. Anotar também o período e o orçamento.

> Se houver **conector/MCP** ligado (Meta Marketing API, plataforma de
> checkout), puxar os números direto por ele em vez de pedir print. Sem
> conector, seguir no modo colar/export — sem travar. (Ver `LEIA-ME`,
> Conectores.)

> Adapta ao modelo (ver `modelos-de-negocio.md`): low ticket/ecom → IC, CPA,
> ROAS, AOV; high ticket → calls, show rate, fechamento; SaaS → ativação,
> churn, LTV/CAC. A árvore abaixo é do jogo pago/low ticket; pra outros
> modelos, diagnosticar pela métrica que manda naquele modelo.

### Passo 2 — Rodar a árvore de diagnóstico

Ler de cima pra baixo; a primeira assinatura que bater aponta o estágio (ver
`diagnostico-de-metricas.md`, §2):

- **CTR baixo** → problema no **CRIATIVO** (hook/ângulo/imagem) ou CPM/leilão.
  Ação: modelar/trocar criativo, variar ângulo, testar vídeo. Se CPM absurdo,
  checar rip cru. **Não** mexer na página ainda.
- **CTR bom + muitos cliques, poucas finalizações** → problema na **PÁGINA**.
  Ação: copy/estrutura/quiz, consistência de persona anúncio→página. **Não**
  trocar criativo.
- **Muitas finalizações, poucas compras** → problema no **CHECKOUT**. Ação:
  fricção, meios de pagamento, order bumps atravancando, confiança.
- **Vende, mas CPA > margem / ROAS < break-even** → **UNIT ECONOMICS**. Ação:
  subir RPU (esteira), recalibrar bid cap, ou baratear CPA melhorando os
  estágios acima. Não escalar até fechar.
- **Converte, mas reembolso alto** → **ENTREGA**. Ação: reforçar entregável,
  bônus após 7 dias, alinhar promessa. Consertar produto, não copy.
- **Tudo mediano mas ROAS/EPC positivo e estável** → **iterar e escalar**.

Usar o **IC** (ver §4.3) quando a amostra for pequena: custo por IC vs o IC
ideal diz se dá pra subir orçamento sem sair da zona.

### Passo 3 — Veredito

Entregar, curto e direto:
1. **Estágio do furo** + a assinatura de métrica que sustenta.
2. **Por que não escalou**, em uma frase.
3. **Ação priorizada** — o que mexer primeiro; o que NÃO mexer.
4. **Decisão:** matar / iterar / escalar, contra o critério de vitória do
   briefing (não do humor).

### Passo 4 — Encaminhar

Apontar o módulo da ação: criativo → `criativos.md`; página/checkout →
`funis-de-venda.md` + `ux-e-produto.md`; unit economics/RPU →
`esteira-de-monetizacao.md`; entrega → `entregavel.md`; escala →
`trafego-e-campanhas.md` + gatilho de `protecao-de-oferta.md`.

**Alimentar o próximo criativo.** Fechar o loop deixando explícito, num bloco
curto, os **ângulos / formatos / hooks vencedores** (e os perdedores) — é o que
a `/criar-criativos` lê pra curar as próximas variações por dado, não força
bruta. Se o furo é **página/oferta** com a oferta correta, checar os sinais de
**valor percebido** (`diagnostico-de-metricas.md` §4.4): bônus (value stack
visual), nome (transformação, não "PDF") e capa (nunca crua).

## Regras

- **Ler `diagnostico-de-metricas.md` e o briefing antes de opinar.**
- **Bid cap não é CPA:** ler CPA contra a **margem**, não contra o lance.
- **Uma assinatura por vez** — não mandar mexer em tudo; apontar o estágio.
- **Sem critério de vitória, sem veredito de escala** — se o briefing não tem,
  definir com o usuário antes.
- Número sem contexto de margem/modelo leva a veredito errado — sempre cruzar.
