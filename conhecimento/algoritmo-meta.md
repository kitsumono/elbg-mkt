# Mecânica do Algoritmo da Meta — Módulo

> Módulo de conhecimento do ELBG-Mkt.
> Como o sistema de IA da Meta decide quem escala: as camadas, a nota de
> confiança da conta, o agrupamento de criativos e a saúde da conta.
> Par operacional: `trafego-e-campanhas.md` (como montar a campanha).

> **Nota de fronteira — técnicas cinzas de burlar a revisão da Meta.**
> A fonte misturava entendimento legítimo do algoritmo com técnicas de
> **enganar a revisão de anúncios**. Como decisão do projeto (ELBG-Mkt),
> estas ficam registradas com **o que são e o risco**, mas **sem passo a
> passo operacional** — e a recomendação é não usar:
>
> - **Esconder a promessa da legenda / encher o vídeo** pra a análise
>   automática não "ler" o pitch. *Risco:* a camada Gen (§1) lê intenção,
>   não frame — pega assim mesmo; reprovação derruba o trust tier (§2).
> - **Submeter em horário de menor fiscalização.** *Risco:* a revisão é
>   majoritariamente automática e contínua; ganho marginal, penalidade
>   igual quando pega.
> - **Disfarçar voz/rosto de IA** pra fugir da detecção. *Risco:* além de
>   reprovar, atrai público de baixa qualidade (§5) — o caminho melhor é
>   criativo autêntico, que performa por mérito.
> - **Cloaking de página** (mostrar uma página pro revisor da Meta e outra
>   pro usuário) e **catálogo pra passar conteúdo restrito.** *Risco (e por
>   que não documento a execução):* cloaking é o mecanismo central que faz
>   **golpe e oferta proibida passarem pela revisão que existe pra proteger
>   quem vê o anúncio.* É violação grave, ban quase certo (queima a conta
>   que você levou meses pra aquecer), e em muitos casos ilegal a depender
>   da oferta. Conceito e risco: aqui. Manual de execução: não, nem a
>   pedido — é o tipo de coisa que facilita fraude contra pessoas reais.
>
> O que este módulo ensina é o caminho **sustentável**: entender o algoritmo
> e manter a conta em conformidade — o que dá escala que dura.

---

## 0. A virada de chave: Meta não é plataforma de anúncio, é sistema de IA

O erro da maioria é tratar o Meta Ads como um mural de anúncios e achar que
só compete com **outros anunciantes** no leilão. Na verdade, você compete
também com o **algoritmo**: quando você sobe um criativo, a opinião do
algoritmo sobre ele pesa tanto quanto a do público. Você não está só
anunciando pra pessoas — está **treinando um sistema de IA**. Quem entende
isso alimenta o sistema com intenção e é melhor entregue.

Consequência: a saúde da sua **conta** e a legibilidade dos seus
**criativos** pro algoritmo decidem, antes do público, se você vai pegar
público bom e escalar barato — ou pagar caro e travar.

---

## 1. As três camadas de análise

- **Andrômeda** — forma uma opinião sobre o criativo **antes do primeiro
  centavo gasto**, comparando com bilhões de impressões históricas pra
  estimar a probabilidade de conversão. Ou seja, você já sobe ranqueado.
- **Gen** — "assiste" o vídeo inteiro com compressão semântica (entende
  contexto e intenção, não frames isolados). Truques visuais que
  funcionavam antes não enganam mais — o algoritmo lê a **intenção** do
  criativo.
- **Látice** — Feed, Reels e Audience Network são otimizados de forma
  **integrada**, não separada. Uma conversão vinda dos Reels melhora também
  o Feed. A conta é um sistema único, o que melhora a entrega ao longo do
  tempo.

**O que isso muda na prática:** ao criar criativo e oferta, você pensa no
público **e** na IA da Meta. É a única época em que dá pra escalar até com
criativo e oferta medianos **se** você souber trabalhar com o algoritmo —
porque a IA entrega o criativo mediano pra pessoa certa. (Com criativo e
oferta bons, escala muito mais.)

---

## 2. Trust Tier — a nota de confiança da conta

Toda conta tem uma **nota de confiança** interna (aparece no código-fonte
do gerenciador como `trust_tier`). Ela determina o **CPM**, a **taxa de
aprovação de criativo**, o **teto de escala** e a **qualidade do público**
entregue. É por isso que alguém com oferta pior escala mais que você: tem
conta com trust alto.

**Hierarquia (contraintuitiva):**
- **Tier 1 — pior.** Conta nova ou com histórico de rejeição. Reprovação
  fácil, não escala.
- **Tier 2–3 — onde o jogo acontece.** CPM menor, aprovação mais fácil,
  escala real.
- **Tier 4 — quase inalcançável.** Contas/BMs muito antigas, rodam sem
  revisão manual.

**Como ver:** gerenciador → inspecionar → aba Network → recarregar →
Ctrl+F `trust_tier`. (Pode ter delay em relação ao valor real.)

### Critérios que definem o tier

1. **Gasto histórico acumulado** — contas com pouco gasto tendem a Tier 1
   (mas gasto sozinho não basta; infração derruba mesmo com muito gasto).
2. **Taxa de aprovação/reprovação de anúncios** — cada anúncio reprovado
   baixa o score. **Anúncios reprovados e não deletados continuam pesando,
   mesmo pausados.** 80% de aprovação sobe muito mais rápido que 60%.
3. **Histórico de pagamento** — sem chargeback e sem falha de pagamento →
   tier mais alto. Cartão recusado = penalidade imediata.
4. **Comportamento pós-clique** — a Meta é rede social: se o usuário sai
   pra páginas ruins, atribui má experiência à Meta. Alta conversão do
   site, **baixo bounce** e **site rápido/bem-feito** são sinais positivos.
5. **Tempo de existência da conta** — contas com menos de ~6 meses
   raramente passam de Tier 2 sem a estratégia certa.

**O paradoxo da escala:** se você sobe orçamento ignorando o tier
(acumulando reprovações), o tier cai, o público piora e a escala **cai
junto** — é por isso que contas "morrem" no meio da escala.

---

## 3. Como subir o tier (caminho legítimo)

Ordem: limpar antes de plantar.

1. **Limpeza.** Deletar **todos** os anúncios reprovados/rejeitados/pausados
   com conteúdo questionável (mesmo inativos, pesam no tier). Deletar
   campanhas com histórico de múltiplas reprovações.
2. **Aquecimento.** Rodar campanhas **100% em conformidade** com as
   diretrizes: objetivo de **engajamento** ou **tráfego**, orçamento baixo
   (R$30–50/dia). Cada aprovação limpa melhora o rating. **Não rodar a R$0**
   — campanha que não gasta não atrai público e não conta pra Meta; é
   preciso investir.
3. **Tráfego pra site de conteúdo.** Criar um **site de conteúdo de alta
   retenção** no seu nicho, com **pixel** instalado, e mandar tráfego pra
   ele. Conteúdo bom + boa retenção = tier sobe (a Meta vê que você entrega
   boa experiência).

Isso permite chegar a Tier 2–3 sem precisar comprar conta antiga cara.

**Saldo pré-pago baixa o risco percebido.** Colocar dinheiro adiantado na
conta (Pix/cartão) melhora o rating: pagando adiantado, o risco sai da Meta
e vai pra você — e a regra é "quanto menos risco você dá pra plataforma,
mais você performa". Sinal barato de confiança, sem chargeback pra
atrapalhar (§2, critério 3).

**O mito da duplicação (reconciliando duas escolas):** existe a tática de
"duplicar o anúncio 30–40× por dia pra subir o índice de aprovado". Cuidado
com o contexto:
- Pra **contagem de aprovados** numa **campanha de aquecimento** (engajamento/
  tráfego), duplicar aprovações limpas ajuda o rating.
- Mas pra **alcance de conversão**, duplicar **não cria 300 anúncios** — a
  Meta sabe que AD01 × 300 continua sendo AD01 (mesmo entity ID, §4). Não
  ganha alcance, e a similaridade pode ser lida como spam.
Ou seja: aquecer com volume aprovado, sim; contar com duplicata pra escalar
conversão, não. Pra escala real, criativos **genuinamente novos** falando
com **personas diferentes** (§4).

---

## 4. Entity ID — por que muitas variações pararam de funcionar

Desde ~2025, o Andrômeda agrupa criativos **visualmente similares** sob um
mesmo **identificador interno (entity ID)**. Criativos com o mesmo ID
**competem pela mesma vaga no leilão**.

**A matemática que vira a chave:**
- **50 variações da mesma persona = 1 ID** → a Meta entende como
  duplicação/spam, reduz o alcance e os criativos novos não performam
  (todos entregues à mesma pessoa).
- **3 criativos com personas diferentes = 3 IDs** → alcançam públicos
  diferentes.

**Regra nova:** testar variações só funciona se elas **falam com pessoas
diferentes**. Em vez de 3.000 variações do mesmo hook pra "mulher casada",
faça hooks pra **mulher solteira, mulher grávida, mulher casada** — IDs
distintos, públicos distintos. **5 hooks pra personas diferentes superam 50
variações pra a mesma persona.** E **não duplicar** o mesmo anúncio: a Meta
sabe que AD01 duplicado 300× é o AD01, não 300 anúncios — faça criativos
genuinamente novos.

---

## 5. Autenticidade do criativo (voz/rosto de IA)

A Meta **detecta voz de IA** (pela frequência do áudio — voz de IA é
constante; voz humana é inconstante, com respiração e variação de tom).
Criativos claramente de IA tendem a ser **reprovados** e a **performar
pior** — a base de dados associa IA a pior experiência.

Efeito prático relatado: anúncios com **rosto que parece IA** não venderam
mesmo com autoridade, e o pouco público que compraram era de **baixa
qualidade** (não sabia nem o que era tráfego direto).

**Implicação pro ELBG-Mkt:** IA é ótima pra **testar rápido e em volume**
(ver `playbook-validacao-24h.md`), mas pra **escalar** vale humanizar —
voz/rosto reais, ou ao menos criativo que não grite "IA". Isto **nuança** o
uso de TTS/IA nos criativos: rápido pra validar, humanizado pra escalar.
(A fonte ensinava disfarçar a IA pra enganar a detecção — isso foi
excluído; o caminho é usar criativo autêntico, que performa melhor por
mérito, não por evasão.)

---

## 6. Ser clonado é parte do jogo

Operações grandes têm gente que só minera a biblioteca de anúncios e clona
criativos. Quem tem mais orçamento e conta de tier mais alto **te engole no
leilão**. Defesa legítima: manter **volume alto de criativos novos** (mais
difícil de acompanhar), evoluir constantemente e não depender de um único
criativo vencedor exposto. (Ver `clonagem-de-oferta.md` — o outro lado da
mesma moeda.)

---

## 7. Checklist de conta saudável

- [ ] Anúncios reprovados **deletados** (não só pausados)?
- [ ] Taxa de aprovação alta (rodando só criativo em conformidade)?
- [ ] Pagamento em dia, sem chargeback/cartão recusado?
- [ ] Página/site rápido, bem-feito, com boa conversão (bom pós-clique)?
- [ ] Aquecimento feito (engajamento/tráfego a site de conteúdo com pixel)?
- [ ] Criativos falando com **personas diferentes** (IDs distintos), sem
      duplicar o mesmo anúncio?
- [ ] Criativos autênticos o suficiente pra não caírem como "IA óbvia" na
      escala?

---

*Encaixa com: trafego-e-campanhas.md (setup e escala), criativos.md
(autenticidade e volume), clonagem-de-oferta.md (leilão e cópia).*
