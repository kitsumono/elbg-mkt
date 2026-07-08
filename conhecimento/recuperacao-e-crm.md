# Recuperação e CRM — Módulo

> O dinheiro que vaza depois do "comprar". Enquanto a esteira extrai lucro de
> quem paga, este módulo **recupera** o que escapa: checkout abandonado,
> pix/boleto não pago, e chargeback. É venda **sem custo de anúncio** — e
> muitas vezes é ela que separa o lucro do empate.
> Pares: `esteira-de-monetizacao.md` (monetização de quem paga),
> `diagnostico-de-metricas.md` (quando empatar), `tracking-e-pixel.md`.

---

## 0. Por que isso decide o lucro

Quando você escala forte, chega um ponto de **investir alto e lucrar pouco
(ou empatar)** no front. É aí que a recuperação vira o lucro: recompra,
aumento de ticket médio e recuperação de vendas perdidas podem valer **15–18%
da receita** — e são vendas **sem anúncio**. Quem deixa isso "pingar pra
fora" está ralando pra trazer cliente e deixando o lucro escapar. Regra:
**não deixe nenhuma venda pelo caminho.**

E tem o outro lado — o que **sai** da conta sem você ver: estornos e
chargebacks corroem a margem em silêncio. No acumulado de um ano, é muito
dinheiro. Escalar sem estrutura de atendimento = escalar o vazamento junto.

---

## 1. Recuperação de vendas (o que já era quase seu)

**Checkout abandonado / pix e boleto não pagos.** Boa parte de quem não
pagou só teve **uma dúvida ou um medinho** de comprar. Um toque de
atendimento resolve: tira a dúvida → manda o pix/link → a pessoa paga na
hora. "Era uma venda sua, só faltava o toque."

Canais, em ordem de força:
- **WhatsApp** — o mais eficaz (resposta rápida, humano).
- **E-mail** — funil de recuperação automático.
- **Call center / ligação** — pra ticket que justifica.

Monte fluxos automáticos (com toque humano onde converte): abandono de
checkout → sequência WhatsApp+email; pix/boleto gerado e não pago →
lembrete + oferta de ajuda. Ferramentas de recuperação/atendimento
automatizam boa parte (menos gente, mas ainda precisa de gente pra atender).

## 2. Chargeback vs estorno (não confunda)

- **Estorno:** o cliente pede **direto pra você**. É bom — você tem poder de
  negociação (convencer, pedir pra ele ver o produto primeiro, resolver).
- **Chargeback:** o cliente liga **no banco/operadora** e pede cancelamento.
  É ruim — o dinheiro é puxado, mancha a saúde da conta/gateway, e a disputa
  é mais difícil (você precisa **provar a entrega**, e pode levar ~180 dias).
  Hoje o cliente cancela em 2 toques no app do banco — ficou fácil demais pro
  lado dele.

## 3. Reduzir e recuperar chargeback

- **Prevenir:** atendimento rápido (WhatsApp/email) resolve antes de virar
  chargeback — a maioria vira chargeback por **frustração de suporte**, não
  por golpe. Descrição clara na fatura, entrega confirmada, expectativa
  alinhada.
- **Recuperar:** ter alguém dedicado a **contatar quem deu chargeback mas
  recebeu e ficou com o produto** — resolver amigável (ou pedir devolução), e
  **contestar com prova de entrega** (print de conversa, rastreio, acesso à
  área de membros). Operação com faturamento considerável **precisa** de um
  colaborador (ou serviço) só pra isso — a porcentagem que se recupera paga o
  custo.
- **Estrutura de atendimento é parte da escala:** perder um atendente na alta
  temporada = chargeback comendo o lucro. Planeje suporte **antes** de
  escalar (Black Friday, virada de ano — quando você escala e o volume de
  atendimento explode).

## 4. Recuperação como camada de RPU

Recuperação conversa com a esteira (`esteira-de-monetizacao.md`): recompra,
order bump por fora, ofertas pós-venda por email/WhatsApp. Quando o front
empata, é a soma **esteira + recuperação** que traz o lucro real (ver
`diagnostico-de-metricas.md`, §4 — RPU; e o caso "low ticket empatando →
não é a mídia, é a monetização/recuperação").

---

## 5. Checklist de recuperação

- [ ] Fluxo de **checkout abandonado** (WhatsApp + email) ativo?
- [ ] Recuperação de **pix/boleto não pago** (lembrete + ajuda)?
- [ ] Atendimento rápido pra **prevenir** chargeback (suporte é a causa nº 1)?
- [ ] Alguém/serviço dedicado a **recuperar e contestar** chargeback com prova?
- [ ] Estrutura de suporte dimensionada **antes** de escalar (picos)?
- [ ] Ofertas pós-venda (recompra/bump por fora) por email/WhatsApp?
- [ ] Sei quanto % da minha receita vem de recuperação (mira 15%+)?

---

*Encaixa com: esteira-de-monetizacao.md, diagnostico-de-metricas.md,
tracking-e-pixel.md, funis-de-venda.md (WhatsApp).*
