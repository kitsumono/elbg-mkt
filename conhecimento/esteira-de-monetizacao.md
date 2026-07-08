# Esteira de Monetização — Módulo

> Módulo de conhecimento do ELBG-Mkt.
> Como extrair mais receita do MESMO cliente: downsell, upsell,
> cross-sell, order bump e escada de ascensão.
> É a camada de RPU/LTV que faz a conta do tráfego frio fechar.
> Pares: `construcao-de-oferta.md` (3.6, arquitetura de preço),
> `diagnostico-de-metricas.md` (RPU como alavanca), `funis-de-venda.md`
> (funil de ascensão).

---

## 0. Por que isto é o jogo do low ticket

No low ticket, o front mal paga o tráfego. O lucro mora na **esteira** — no
que cada comprador rende além da primeira venda (RPU / ticket médio). Duas
verdades que orientam o módulo:

1. **Faturamento é métrica de vaidade; margem é o que importa.** Vender
   muito sem margem não significa nada. Toda alavanca aqui existe pra
   proteger ou aumentar a **lucratividade por cliente**, não o número
   bruto.
2. **Cliente novo é caro; cliente que já comprou é barato.** Aumentar
   receita com quem já está comprando (mesma sessão ou depois) é o jeito
   mais lucrativo de crescer — sem gastar mais em aquisição.

---

## 1. Downsell — a ferramenta antidesconto

**O que é:** oferecer uma solução **mais simples e mais barata** quando o
cliente sinaliza que **não vai comprar** a principal.

**Por que importa:** é o antídoto do desconto. Desconto **destrói o valor**
do produto e **come a margem** desproporcionalmente — dar R$2.000 de
desconto numa venda que renderia R$4.000 de lucro corta o lucro pela
metade, e aí você precisa vender o **dobro** pra chegar no mesmo resultado.
O downsell mantém a margem saudável: você lucra menos, mas com margem
sadia, e não sucateia o preço do produto principal.

**Como fazer:** o downsell tira features da solução completa e vira uma
versão mais simples por um preço menor. Precisa **existir como opção
treinada** na operação — não improvisada.

**Timing (crítico):** só no **gatilho claro** de que o cliente não vai
fechar a principal. **Cuidado:** se o downsell estiver fácil/pouco treinado
demais, o time o oferece no primeiro "não tenho dinheiro" e mata vendas que
fechariam com contorno de objeção. Primeiro contorna objeção e mostra
valor; downsell é o último recurso, não o reflexo.

## 2. Upsell — aumentar o ticket depois do fechamento

**O que é:** oferecer uma versão **melhor/maior** do que já foi comprado
(mais memória, garantia estendida, "batata grande").

**Timing (crítico):** **depois** que a venda já foi fechada — no momento de
confiança e rapport (o "aperto de mão"). Nunca durante a decisão, pra não
**plantar dúvida** ("minhoca na cabeça") que faça a pessoa não comprar nada.

**Encarar como venda nova:** upsell é uma **nova venda**, não "a mesma mais
cara". Se cai, a venda original segue de pé — a pessoa volta pro que já
decidiu, sem risco. Aumenta o ticket médio (fechar R$12k em vez de R$10k na
mesma venda).

## 3. Cross-sell — produto complementar

**O que é:** oferecer um produto **complementar** (não um upgrade) — celular
→ fone, carregador.

**Timing:** mesmo do upsell — **após o fechamento**, como venda nova.
Maximiza o ticket médio sem clientes novos.

**Upsell x cross-sell:** upsell melhora o *mesmo* produto; cross-sell soma
*outro* produto ao lado. Mesma lógica de timing e de "venda nova".

## 4. Order bump — contextual (não dogma)

Oferta somada **no checkout**. É alavanca de RPU, mas o efeito **depende da
estrutura de planos** (ver `construcao-de-oferta.md`, 3.6):

- Com **plano único**, uma esteira de order bumps costuma virar o jogo (leva
  o front que empatava pro lucro).
- Com **dois planos**, bump no checkout pode **derrubar** a conversão do
  premium (quem pegou "o melhor" sente que ainda falta comprar). Aí,
  **tirar os bumps** pode *subir* o ticket médio.

Regra: testar, não presumir.

## 5. A escada de ascensão (LTV)

Além dos incrementos por venda, a esteira estrutural é uma **escada de
valor**:

**Low ticket (até ~R$50) → Mid ticket (até ~R$500) → High ticket (R$5k–15k+)**

- O **low ticket** filtra compradores reais, gera caixa e cria a base de
  confiança pra vender caro depois (ver `funis-de-venda.md`, funil 5).
- Cada degrau monetiza um nível diferente de audiência (quem só paga R$19;
  quem paga R$500; quem paga R$15k).

**Gargalo:** a maioria **não sobe** de degrau. A ascensão é lenta e precisa
de um **mecanismo único forte** e de uma estratégia de ascensão dedicada —
não acontece sozinha.

---

## 6. Checklist da esteira

- [ ] Tenho um **downsell** treinado, acionado só no gatilho de "não vai
      fechar" (em vez de dar desconto)?
- [ ] Tenho **upsell** e **cross-sell** oferecidos **após** o fechamento,
      como venda nova?
- [ ] A decisão de usar/remover **order bump** foi testada contra a
      estrutura de planos?
- [ ] Existe uma **escada** (low → mid → high) com mecanismo de ascensão
      dedicado?
- [ ] Estou medindo **margem e RPU**, não só faturamento?

---

*Encaixa com: construcao-de-oferta.md (3.6), diagnostico-de-metricas.md (§4),
funis-de-venda.md (funil 5).*

---

## 7. Os 3 formatos de upsell (resposta direta)

Todo upsell de tráfego direto que presta cai num destes três — cada um
resolve algo que o front não resolve:

1. **Antecipação de problema** — o produto gera um problema-consequência;
   você vende a solução dele antes. Ex.: comprou curso de emagrecimento →
   "vai emagrecer tanto que vai ter flacidez; quer já resolver?".
2. **Faço por você (done-for-you)** — acelera/facilita o resultado. Ex.:
   suplemento/nutra que acelera o emagrecimento do infoproduto.
3. **Faço com você (done-with-you)** — acompanhamento próximo (ex.: diário
   por WhatsApp). Aguenta ticket alto: 2× a 3× o front (front R$100 →
   upsell R$400–500).

**A verdade dura:** mais de **90% do lucro vem do upsell**, não do front. O
front paga o tráfego; o dinheiro que sobra vem da esteira. Ignorar isso é
deixar quase todo o lucro na mesa — literalmente, é a conta.

## 8. Como testar upsell com dado (não achismo)

1. **Dados reais.** Se já roda: formulário pra base de compradores capturando
   **D.S.J = Dores, Sonhos e o que Já tentou**. Resposta de comprador = ouro.
   (Se **não roda ainda**: esquece upsell, valida o front primeiro — sem
   gente no funil, upsell é perda de tempo.)
2. **Gera ~5 ofertas** cruzando os 3 formatos com as dores capturadas.
3. **Testa isolado.** Divide o tráfego igual (1000 vendas ÷ 5 = 200 cada),
   um upsell por vez. A/B ou na mão (troca a página a cada X vendas; clocker
   distribui cliques).
4. **Rankeia:** maior ticket médio vira upsell #1, e assim por diante.

**Foco no 80/20:** não faça esteira de 10–15 de cara. Faça **3 upsells bem
validados** (+ **2 downsells cada**). Esteira longa é pra depois que o 80/20
está de pé. E quanto poder pagar por IC depende do ticket médio — subir a
esteira é o que destrava pagar mais caro por venda e ainda escalar (ver
`diagnostico-de-metricas.md`, IC).
