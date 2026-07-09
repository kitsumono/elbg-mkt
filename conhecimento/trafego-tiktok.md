# Tráfego TikTok Ads — Módulo

> Módulo de conhecimento do ELBG-Mkt.
> A fonte de tráfego **pouco explorada** e de otimização rápida. Cobre
> estruturas de campanha (Smart / CBO manual / ABO), validação, escala,
> métricas próprias (CVR, retenção, avatar, precel) e a **fronteira** de
> contingência/conta.
> Pares: `trafego-e-campanhas.md` (o núcleo Meta, escala baiana e bid cap),
> `algoritmo-meta.md` (saúde de conta e a fronteira das técnicas cinzas),
> `diagnostico-de-metricas.md` (ler os números), `vsl-e-copy.md` (precel),
> `criativos.md` (o que subir).

> **Aviso de validade:** o TikTok **se atualiza muito** — nomes de campanha,
> o que aprova, o que escala mudam por sazonalidade da plataforma. Este módulo
> reflete a prática de 2026; o raciocínio (por que cada escolha) envelhece
> menos que o passo a passo. Acompanhar as mudanças **é** parte do jogo.

---

## 0. Por que TikTok (e por que quase ninguém fica)

- **Fonte pouco explorada, prêmio alto.** Conteúdo escasso (até em gringo),
  poucos players dominam. Quem entra pega **CPM/CPC baratos** e **otimização
  rápida**.
- **Otimização muito mais responsiva que Meta/Google.** A janela de
  aprendizado é curta: o TikTok pega venda no dia 1 e, no dia 2–3, já melhora
  retenção de VSL e conversão de checkout. Existe **cluster de otimização
  real**: bateu ~10–20 conversões, a conta ganha um empurrão de entrega.
- **O que mais mata quem tenta: falta de constância.** A grande barreira é
  **conta** (bloqueio/contingência — ver §6) e a inconstância emocional. A
  maioria escala um pouco e desiste. O jogo premia quem tem cadência.
- **Serve pro pequeno e pro grande.** Pro pequeno: valida barato, CPA baixo.
  Pro grande: complementa Meta/YouTube com produtividade (mesmos criativos,
  mais faturamento sem mais time).

**Falácia a marcar:** "sobe Smart e deixa 7 dias que otimiza" — **não**. O
TikTok otimiza rápido; venda de sorte no dia 1 que não continua no dia 2–3 é
sinal de oferta/criativo fraco, não de "escala baiana amadurecendo". 3–4 dias
já dizem se a oferta responde (mesma lógica de "matar/iterar/escalar" do
`diagnostico-de-metricas.md`).

---

## 1. Regra de ouro: valide a oferta em outra fonte primeiro

**Não valide oferta nova nas 3 fontes ao mesmo tempo** — se a oferta é ruim,
você toma prejuízo em triplo. Padrão de operação:

- **Valide a oferta no Meta** (mais fácil de comprar dado rápido) → depois
  **leve pro TikTok** já validada.
- **Os mesmos criativos do Meta/Reels/Shorts funcionam no TikTok** — são
  mídias parecidas; serve de referência de **formato, narrativa e copy**.
  Pode trazer o criativo validado **cru** e adaptar (legenda, primeiros
  segundos), porque cada fonte tem seu jeitinho.
- Copywriter: buscar referência no **orgânico do TikTok** (o que viraliza) pra
  modelar o ad — o orgânico é a fonte da linguagem nativa da plataforma.

O **ativo mais importante do TikTok é o criativo** (o 80/20). Criativo bom
vende; não é desculpa culpar a conta.

---

## 2. As três estruturas de campanha

O TikTok caminhou (como o Meta) pra tirar o controle do gestor e entregar ao
algoritmo. Hoje muitas contas já só oferecem **Smart**. As três:

- **Smart Campaign (Smart+/CS Smart)** — análoga ao **Advantage+** do Meta.
  Campanha **única**, sem criar conjuntos manualmente; o algoritmo escolhe as
  fatias de público. **Mais aprovação de criativo** em nicho sensível. É onde
  se acha as **fatias de público** e onde a escala tende a **morrer/estabilizar**
  (constância). Ótima pra **startar conta** e pra **escala constante**.
- **CBO manual** — otimização de orçamento ligada, mas você controla os
  conjuntos. Bom pra **isolar criativo** (1 campanha–1 conjunto–1 criativo) e
  medir a força real dele sem o algoritmo concentrar no maior CTR.
- **ABO** — orçamento **isolado por conjunto**. É a escola do Meta: cada
  conjunto gasta o que você definiu. Permite **day-trade** agressivo e escala
  **lateralizada por fatias** (é a **"escala baiana"** — mesmo método de
  duplicação de conjunto do `trafego-e-campanhas.md`, §5.1).

**Cuidado com o CTR na Smart/CBO:** o algoritmo tende a jogar orçamento no
criativo de **maior CTR**, que **não** é necessariamente o de maior
**conversão**. Por isso muitos isolam o criativo em CBO manual / ABO pra
validar, e só depois levam o validado pra Smart.

> Não existe "melhor estrutura" universal — é **feeling de gestor + teste**.
> Uns escalam melhor em ABO (day-trade), outros em Smart (constância). O que
> quase sempre acontece: **o fluxo volta pra Smart** (ela colhe "água limpa" —
> só os validados — e dá a escala mais estável).

---

## 3. Aquecimento de conta (parecer usuário comum)

Um usuário comum **não** cria conta e já sobe campanha de conversão de nicho
sensível. Então, com conta nova (de agência ou não):

1. Subir uma campanha de **video-view / reach** com um vídeo qualquer bom
   (orçamento mínimo alto, ex.: 30–40, mas **não** gastar tudo).
2. Deixar gastar ~**$6–10** (a primeira cobrança) e pausar.
3. No dia seguinte, rodar a oferta.

Isso não é nada novo — é o **aquecimento de página** do Meta reciclado (ver
`algoritmo-meta.md`, §3). Faz um **clustering/processo por vez** (pixel hoje,
cartão amanhã, aquecer depois, rodar depois) — mexer em tudo no dia 1 derruba
a conta. "Cuidar da conta como um filho": respeitar os processos naturais dela.
Conforme gasta (US$100, US$500…), o próprio TikTok **libera mais conjuntos** e
mais geolocalizações.

---

## 4. Métricas próprias do TikTok

Além das do `diagnostico-de-metricas.md` (CPM, CPC, IC, CPA, ROAS), o TikTok
tem sinais nativos que orientam a decisão:

- **CVR / curva do criativo.** Gráfico nativo que mostra **em que segundo do
  ED sai o clique**. Curva alta só nos primeiros 3s com CPC baratíssimo, mas
  sem conversão → hook atrai **público curioso não-comprador**. O ideal é a
  curva subir **da metade pro fim** (lead qualificado). Hook chamativo demais
  qualifica mal.
- **Play rate / retenção do VSL.** Sobe com a conta otimizada; muda por nicho
  (ex.: retenção no pitch de ED ~5–15%; diabetes pode chegar a 30%). Cada
  nicho tem sua métrica-controle.
- **Avatar.** O TikTok **segmenta muito pelo avatar** do criativo. Avatar fora
  do perfil (não-comprador) puxa curioso → muitos **initiate checkout, zero
  venda**. Trocar o avatar antes de mexer no resto. Mesmo avatar validado em
  **cenários diferentes** evita marcação sem perder o que converte.

**Precel (pré-lander).** Página simples antes do VSL (padrão YouTube:
imagem + headline + botão + textinho + botão). **Qualifica o lead**, sobe play
rate e retenção do VSL — de propósito você **perde tráfego** cru pra ganhar
retenção qualificada. Foi o padrão de várias escalas fortes no TikTok (ver
`vsl-e-copy.md`, §4, presell/advertorial).

---

## 5. Validação e escala

**Validação (oferta já validada em outra fonte):**
- Leva de **15 a 30 criativos**. Alguns que **não** validaram no Meta podem
  validar no TikTok (outra amostragem/custo) — vale testar os mesmos.
- Corte por criativo: gastar ~**meio CPA** sem indício (IC, CPC bom) → cortar.
  Lembre que **US$50 ≈ R$550** — pra **low ticket** o teste é bem menor
  (~R$20–50/criativo), porque a jornada de compra é mais curta (quiz/landing)
  e o pixel bate muitas conversões rápido.
- **Low ticket bomba no TikTok** (público dopamínico/povão, vídeo rápido →
  compra barata). Campanha de low ticket aguenta orçamento que a de nutra não
  aguentaria.

**Escala:**
- **Smart** = colher validados ("água limpa"): valide o criativo em ABO/CBO,
  jogue o vencedor **dentro** da Smart e **retroalimente** ela (menos
  campanhas, mais inteligentes). Duplicar Smart que vai bem pega públicos
  novos.
- **ABO / day-trade** = aumentar orçamento **20–30% a cada ~2h** conforme
  **conversão e ROAS** (a métrica é conversão, não relógio); **dobrar só com
  ROAS alto**; ao virar o dia, começar com orçamento maior. **Matar** conjunto
  que gastou ~meio CPA sem checkout. A disciplina é a mesma do Meta (subir com
  dado, não com humor — ver `trafego-e-campanhas.md`, §4).
- **Picos de horário/dia.** Cada oferta tem seu horário de pico (mapear 1–2
  semanas). Concentrar orçamento no pico, cortar 40–70% na janela morta. Não
  "pagar pra ver" a madrugada inteira sem conhecer o comportamento da oferta.
- **Bid cap** no TikTok: **respeitado** quando a conta já está otimizada
  (vendendo por osmose) — subir de baixo pra cima até achar a faixa de lance
  que vende com constância. Contrapartida: **tem dia que não gasta** (lógica de
  leilão/shopping). Não colocar valor baixo demais (não gasta e não performa).
  Mesmo raciocínio de bid cap do `trafego-e-campanhas.md`, §2.

> **O que destrava a escala é encaixe + coragem.** Quando há encaixe de
> **oferta + criativo**, escalar é, em boa parte, **coragem de colocar
> dinheiro** dentro do ROAS que você aceita (ver `construcao-de-oferta.md`, o
> encaixe é da oferta). Sem encaixe, orçamento só acelera o prejuízo.

**Falácia a marcar:** "só subir Smart e dormir" é gestor raso. Smart precisa
de manejo — validar em ABO/CBO, retroalimentar com validados, ler CVR e
horário. Apertar botão sem entender a entrega não escala.

---

## 6. Fronteira — contingência e conta (conceito e risco, não manual)

O TikTok é uma rede que **cruza muito dado** (cartão, domínio, proxy, e-mail,
padrão de criativo). Por isso circula no mercado uma camada pesada de
**contingência** pra burlar bloqueio. O ELBG-Mkt mantém aqui a **mesma
fronteira** do `algoritmo-meta.md`: **entender o algoritmo e manter conta
saudável, sim; virar manual de burla, não.**

O que fica como **conceito + risco**, sem passo a passo de execução:

- **Farm de conta** (multilogin, proxies, e-mails, cartões em série pra criar
  muitas contas) e **contas compradas** de terceiros — existem, mas: violam os
  termos, o dinheiro fica exposto, e a própria fonte reconhece que **"quem
  gasta tempo farmando conta não tem tempo pra fazer dinheiro"** (80/20 ruim).
- **Cloaker** (esconder a página real do revisor) — é **burlar a revisão** da
  plataforma. O sistema **não** ensina a fazer (mesma linha do LEIA-ME:
  cloaking não vira manual).
- **Comprar comentários / forçar efeito manada**, **forçar queda de conta pra
  restabelecer**, **cartas de "arrependimento" pra apelar banimento** — táticas
  cinzas/pretas: cita-se a existência e o risco (ToS, perda de conta e caixa,
  exposição de dados), não o roteiro.

**O caminho legítimo do sistema:** oferta + criativo + **conta saudável**
(aquecimento, um padrão de uso coerente, conformidade de criativo/URL). Conta
de agência/relacionamento resolve o operacional sem transformar a operação numa
fábrica de burla. O 80/20 real é **fazer dinheiro** (oferta e criativo), não
farmar conta.

---

## 7. Spy / mineração no TikTok

- **PIP ads** — spy de **anúncios pagos** escalando no TikTok (mapeia perfil,
  tempo rodando, nº de criativos).
- **Calodata** — spy voltado a **TikTok Shop / produto** (revenue, ads e
  criativos orgânicos que mais venderam).
- Lógica de mineração é a mesma do `clonagem-de-oferta.md` (§1): modelar o que
  funciona, **não ripar cru** (rip cru é flagrado e ainda te marca no leilão).

---

## 8. Checklist TikTok

**Entrada**
- [ ] Oferta **já validada em outra fonte** antes de trazer pro TikTok?
- [ ] Criativos do Meta/Reels/Shorts adaptados (não só copiados crus)?
- [ ] Conta **aquecida** (video-view/reach) antes de rodar conversão?

**Estrutura e teste**
- [ ] Isolei o criativo (CBO manual/ABO) pra medir conversão, não só CTR?
- [ ] 15–30 criativos no teste; corte por ~meio CPA sem indício?
- [ ] Precel testada pra qualificar o lead (quando o funil pede)?

**Escala**
- [ ] Validados retroalimentando a **Smart** (água limpa)?
- [ ] Day-trade em ABO subindo 20–30% conforme ROAS/conversão (não relógio)?
- [ ] Mapeei picos de horário/dia da oferta?
- [ ] Li CVR/curva e avatar antes de culpar a conta?

**Fronteira**
- [ ] Conta **saudável** (sem virar fábrica de farm/cloaker)?
- [ ] Sem comprar comentário / burlar revisão?

---

*Encaixa com: trafego-e-campanhas.md (Meta, escala baiana, bid cap),
algoritmo-meta.md (saúde de conta e fronteira), diagnostico-de-metricas.md
(ler números), vsl-e-copy.md (precel), criativos.md (o que subir),
clonagem-de-oferta.md (spy/mineração).*
