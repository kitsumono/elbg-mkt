# Diagnóstico de Métricas — Módulo

> Módulo de conhecimento do ELBG-Mkt.
> É o **cérebro da skill de análise de métricas**: dado um conjunto de
> números, decide por que a oferta não escalou e o que mudar.
> Consolida e aprofunda a seção 7 de `construcao-de-oferta.md`.
> Pares: `trafego-e-campanhas.md` (de onde vêm os números),
> `criativos.md` e `construcao-de-oferta.md` (o que consertar).

---

## 0. Princípio: o funil vaza em um lugar por vez

Toda venda de tráfego frio atravessa quatro estágios em sequência:

**Criativo → Página de vendas → Checkout → Oferta/entrega**

Quando não sai venda (ou não escala), o problema está **em um estágio
específico** — e cada estágio tem uma assinatura de métrica própria. O
erro clássico é mexer no lugar errado (trocar criativo quando o furo é a
página). O diagnóstico existe pra apontar o estágio certo antes de agir.

**Regra de ouro:** não adivinhar. Coletar os números do estágio, ler a
assinatura, agir no estágio indicado. "Melhor perguntar à IA com os dados
na mão do que aprender no chute" — e é justamente essa leitura que este
módulo automatiza.

---

## 1. As métricas que importam (e o que cada uma revela)

| Métrica | Estágio | O que revela |
|---|---|---|
| **CPM** | Criativo/leilão | custo de mil impressões; alto → leilão ruim (às vezes rip cru flagrado, público estreito) |
| **CTR** | Criativo | % que clica; baixo → hook/ângulo/imagem fracos |
| **CPC (link)** | Criativo | custo por clique no link; alto → criativo não engaja o leilão |
| **Cliques no link** | Ponte criativo→página | volume que chegou na página |
| **Finalizações/Inícios de checkout** | Página→checkout | quantos avançaram pra pagar |
| **Compras** | Checkout→venda | conversão final |
| **CPA** | Resultado | custo por aquisição; vs bid cap e vs margem |
| **ROAS / ROI** | Resultado | retorno sobre o gasto |
| **Ticket médio / RPU** | Oferta | receita por comprador; sobe com plano premium, order bump, upsell |
| **Taxa de reembolso** | Entrega | se a entrega sustenta a promessa |

Lembrete de BIDCAP: **o bid cap não é o CPA real** — é o teto comunicado à
Meta. CPA efetivo costuma vir abaixo (ex.: bid cap R$100, CPA R$46–75). Ao
ler CPA, comparar com a **margem** (ticket + esteira), não com o bid cap.

---

## 2. A árvore de diagnóstico

Ler de cima pra baixo. A primeira assinatura que bater aponta o estágio.

**A. CTR baixo (poucos cliques pro tanto de impressão)**
→ Problema no **CRIATIVO** (hook, ângulo, imagem) — ou no CPM (leilão).
→ Ação: trocar/modelar criativo, variar ângulo, testar vídeo onde só há
imagem. Se CPM absurdo, checar se subiu rip cru (ver `clonagem`, Erro 1) e
recriar. **Não** mexer na página ainda.

**B. CTR bom, muitos cliques no link, mas poucas finalizações de checkout**
→ Problema na **PÁGINA DE VENDAS** — o criativo entrega, a página não
converte quem chega.
→ Ação: melhorar copy/estrutura/quiz da página; conferir consistência de
persona entre anúncio e página (ver `construcao-de-oferta.md`, 4.1);
revisar se a oferta responde à pergunta silenciosa (seção 1 de lá). **Não**
trocar criativo — ele está funcionando.

**C. Muitas finalizações/inícios de checkout, mas poucas compras**
→ Problema no **CHECKOUT** — a pessoa quis comprar e travou no pagamento.
→ Ação: revisar fricção do checkout (campos, meios de pagamento, order
bumps atravancando — ver nota de RPU abaixo), preço/planos, confiança.

**D. Vende, mas CPA acima da margem / ROAS abaixo do break-even**
→ Problema de **UNIT ECONOMICS** — a conta não fecha pra escalar.
→ Ação: subir RPU (plano premium, upsell, order bump — ver
`construcao-de-oferta.md`, seção de arquitetura de preço), recalibrar bid
cap (metade do ticket), ou melhorar conversão dos estágios acima pra
baratear o CPA. Não escalar até fechar.

**E. Converte bem, mas reembolso alto**
→ Problema de **ENTREGA** — vendeu melhor do que entrega.
→ Ação: reforçar o entregável, liberar bônus após 7 dias (ver
`clonagem`, seção 2), alinhar promessa à entrega real. Consertar o
produto, não a copy.

**F. Tudo mediano, mas ROAS/EPC positivo e estável**
→ Não é caso de matar — é **iterar e escalar** (subir ~30%/dia, modelar o
vencedor). Ver `trafego-e-campanhas.md`, seção 4.

---

## 3. Quando matar, manter ou escalar

Decisão de dado, não de humor. Pré-requisitos e cortes:

- **Critério de "mercado respondeu" definido ANTES de subir** (vem do
  briefing da /montar-oferta): ex. "valido se ROAS ≥ 2 estável por 7 dias"
  ou "EPC ≥ X após N cliques". Ir até esse ponto antes de desistir.
- **Corte de teste (referência CBO):** gastou ~meio ticket sem vender →
  criativo/oferta suspeitos, revisar.
- **Corte de teste (referência BIDCAP):** deixar rodar ≥ 7 dias com
  atribuição de 7 dias antes de veredito, salvo caixa curto.
- **Escala:** só com sinal positivo e estável (não uma tarde de sorte) +
  conversão de "Comprar" configurada (sem ela o algoritmo não otimiza e a
  análise é cega) + oferta que aguenta o cético.
- **Não matar conjunto lucrativo** só por ter CPA maior que outro: se ambos
  dão ROAS acima do bid cap, mantêm-se os dois.

---

## 4. RPU / ticket médio — a alavanca silenciosa

Muitas vezes a oferta "não escala" não porque não vende, mas porque cada
venda rende pouco (CPA come a margem). A alavanca é **RPU** (receita por
usuário), e ela tem ferramentas próprias — todas em
`construcao-de-oferta.md` (arquitetura de preço) e no funil:

- **Dois planos** em vez de um (básico + premium ~2×) sobe o ticket médio.
- **Order bump / upsell / downsell** somam receita por comprador — *quando*
  bem calibrados.
- **Cuidado:** order bump não é sempre bom. Com dois planos, bump no
  checkout pode **derrubar** a conversão do premium (o comprador do premium
  sente que ainda falta comprar coisa). Nesse caso, **tirar os bumps** pode
  *subir* o ticket médio. É contextual — ver `construcao-de-oferta.md`,
  seção de arquitetura de preço.

Diagnóstico de RPU: se CPA está ok mas o lucro é apertado, o alvo não é a
mídia — é a monetização por comprador.

---

## 4.1 A cascata do funil (onde some a maior parte)

Vender é, na maior parte, ouvir **não** — inclusive em oferta escalada. O
diagnóstico é achar **em qual degrau** some gente demais. Cascata de
referência (números ilustrativos):

| Degrau | Métrica | Perda típica |
|---|---|---|
| Impressão → clique | **CTR** (~2%) | 1.000 veem → ~20 clicam |
| Clique → play (VSL) | **play rate** | nem todos dão play no vídeo |
| Play → pitch | **retenção até o pitch** (~30%) | retenção cai ao longo do vídeo |
| Pitch → clique no botão | **% que clica comprar** | muitos saem ao ver que é venda |
| Botão → compra | **% que finaliza** | fricção de checkout |

Ache o degrau com queda anormal e aja **nele**:
- queda em CTR/play → **criativo/hook** (topo);
- queda na retenção até o pitch → **roteiro/ritmo da VSL**;
- queda pitch → botão → **oferta/pitch** (a proposta não fechou o desejo);
- queda botão → compra → **checkout** (fricção, preço, confiança).

## 4.2 O loop: analisar → identificar → priorizar

Depois que rodou: **analisar** os números → **identificar** o que pode
melhorar → **priorizar** o que dá **mais retorno com menos esforço**. Não
otimizar no escuro (sem dado não há o que otimizar — ver
`construcao-de-oferta.md`, 5.1). Uma decisão por vez, sempre a de maior
alavanca.

## 4.3 IC — a métrica que não mente (Initiate Checkout)

CPA e ROI **mentem com pouca amostra**: gastou R$1, saiu 1 venda de R$100 →
"ROI 100, CPA R$1, vou escalar!". Falso — não tem dado suficiente. O **IC
(Initiate Checkout / iniciar checkout)** dá leitura verdadeira com **menos
amostra**, porque está mais no topo (mais volume). É a métrica que a maioria
ignora e devia ser a principal na otimização.

**A conta (decore):**
- Sabendo sua **conversão de checkout** (ex.: 10%) e seu **ticket** (ex.:
  R$100): a cada 10 ICs sai 1 venda.
- **Break-even:** custo por IC de R$10 → 10 × R$10 = CPA R$100 = empata.
- **Pra ROAS 2** (conversão 10%, ticket R$100): **custo máximo por IC = R$5**
  (10 × R$5 = CPA R$50 → ROAS 2). Só no front; esteira melhora ainda.

**Achar seu IC ideal:** pega suas campanhas vencedoras, vê o custo por IC de
cada, tira a média. Ex.: R$4, R$3, R$7 → **IC ideal ≈ R$5**.

**Regra de otimização:**
- Campanha com custo por IC **abaixo** do ideal → **sobe orçamento**.
- **Acima** do ideal → **não sobe** (subir orçamento sobe o custo por IC e te
  tira do ideal → a campanha para de performar).

**Pra poder pagar mais caro por IC:** sobe o **ticket médio** (esteira — ver
`esteira-de-monetizacao.md`) ou a **conversão de checkout**. Ticket médio
maior = mais poder de leilão = escala. É a alavanca preferida.

## 4.4 Sinais de valor percebido (aprendizados de operação)

Coisas que **não** aparecem como uma métrica isolada, mas vazam conversão no
estágio **página/oferta** — colhidas rodando o sistema. Se a assinatura aponta a
**página** (B) e a oferta está correta, checar estes três antes de mexer no resto:

- **Bônus sem vantagem exposta** → oferta fraca. Bônus listado cru não gera
  sensação de ganho. Corrigir com **value stack visual**: cada bônus com **valor
  ancorado + riscado + "grátis hoje"**, **total riscado → preço**. (Ver
  `funis-de-venda.md` §7.)
- **Nome pelo formato ("PDF", "apostila")** → **commoditiza e derruba o valor
  percebido** (afeta CTR do criativo **e** conversão da página). Nomear pelo
  **veículo/transformação** (Guia/Método) — na capa, na copy e no criativo. (Ver
  `entregavel.md` §1.)
- **Capa crua / IA fraca** → topo de funil fraco: a capa aparece no criativo e
  na página. Gerar em **modelo bom**, prompt atmosférico neutro reutilizável.
  (Ver `entregavel.md` §4 e `geracao-de-imagem.md`.)

Esses três não se leem num número só — são a camada de **valor percebido** por
trás da assinatura da página.

## 5. O que a skill de análise recebe e devolve

**Entrada esperada** (o usuário cola/anexa): print ou export do gerenciador
com CPM, CTR, CPC, cliques no link, finalizações de checkout, compras,
valor gasto, CPA — e, se tiver, ticket médio/RPU e taxa de reembolso da
plataforma de vendas. Mais o `_projeto/briefing-oferta.md` (pra saber o
critério de vitória e a margem).

**Saída esperada** (a skill produz):
1. **Estágio do furo** (criativo / página / checkout / unit economics /
   entrega), com a assinatura de métrica que sustenta o veredito.
2. **Por que não escalou**, em uma frase direta.
3. **Ação priorizada** — o que mexer primeiro, no estágio certo, e o que
   NÃO mexer.
4. **Decisão:** matar, iterar ou escalar (contra o critério do briefing).

> Regra fixa da skill: sempre cruzar os números com o briefing do projeto.
> Número sem contexto de margem e de critério de vitória leva a veredito
> errado.

---

*Encaixa com: trafego-e-campanhas.md (fonte dos números),
construcao-de-oferta.md (arquitetura de preço, pergunta silenciosa),
criativos.md (conserto de criativo), /montar-oferta (critério de vitória).
Este módulo é a base da futura skill `analisar-metricas`.*
