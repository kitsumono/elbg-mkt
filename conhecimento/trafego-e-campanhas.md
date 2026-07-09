# Tráfego e Campanhas (Meta Ads) — Módulo

> Módulo de conhecimento do ELBG-Mkt.
> Cobre estrutura de campanha, BIDCAP, orçamento, público, teste,
> pré-escala e escala no Meta Ads para low ticket + tráfego frio.
> Pares: `criativos.md` (o que subir), `diagnostico-de-metricas.md` (ler o
> resultado), `construcao-de-oferta.md` (o motor por trás).

> **Aviso de validade:** mecânicas de plataforma mudam com frequência
> (nomes de menu, opções, o que "está funcionando"). Este módulo reflete a
> prática de 2026; ao aplicar, conferir se a interface e as recomendações
> ainda batem. O raciocínio (por que cada escolha) envelhece menos que o
> passo a passo.

---

## 0. A escolha de estratégia: teste tudo

Não existe regra única no Meta Ads. BIDCAP, escala baiana, CBO clássico,
duplicação — cada um performa melhor pra uma combinação diferente de
produto, conta de anúncio e BM. **O segredo é testar tudo** e ficar com o
que dá certo pra *sua* operação; ninguém consegue afirmar o vencedor sem
ter testado.

Dito isso, na prática de low ticket / tráfego frio de 2026, **BIDCAP
(limite de lance)** tem sido o que mais entrega quando o resto (baiana,
CBO duplicando) esfria — a ponto de muita gente ter achado que o Meta Ads
tinha "morrido" quando na verdade só o método é que estava defasado. Este
módulo detalha BIDCAP como caminho principal e registra a alternativa CBO.

### 0.1 Teste a estrutura NA conta, antes dos criativos

"Teste tudo" tem uma ordem. A **estrutura** que ganha (ABO / CBO / Advantage /
BIDCAP / baiana) **muda de conta pra conta** — o mesmo BM/conta/pixel/histórico
reage diferente. Então, ao entrar numa conta nova, o primeiro teste **não é de
criativo, é de estrutura**: suba a mesma oferta + o mesmo punhado de criativos
validados em 2–3 estruturas em paralelo e veja **qual estrutura a conta
prefere**. Só depois você escala criativo dentro da estrutura vencedora. Testar
criativo numa estrutura que a conta rejeita é confundir problema de mídia com
problema de peça.

### 0.2 GCO — Geração, Coleta, Otimização

O ciclo operacional do tráfego, em três tempos (dá pra pensar cada dia/semana
por ele):
- **Geração** — colocar coisa nova na rua: criativos novos, hooks novos, ângulos
  novos, estruturas novas. É o motor de topo; sem geração constante, a conta
  seca (criativo cansa — ver `algoritmo-meta.md`).
- **Coleta** — deixar rodar tempo suficiente pra **juntar dado** (não julgar
  cedo). Só se otimiza o que tem volume; matar/escalar sem dado é chute.
- **Otimização** — com o dado coletado, agir: escalar o que dá ROAS, matar o que
  gasta sem vender, modelar o vencedor. O loop `analisar → identificar →
  priorizar` de `construcao-de-oferta.md`, §5.1.
A disciplina é **manter os três girando** — a maioria só gera (e nunca coleta
direito) ou só otimiza (e para de gerar, secando a conta).

---

## 1. Estrutura de campanha BIDCAP

**Objetivo:** sempre **Vendas**.

**Orçamento no nível certo:** usar **CBO** (orçamento na **campanha**), não
ABO (orçamento no conjunto). No fluxo de criação, não mexer no orçamento do
conjunto.

**Estratégia de lance:** em "estratégia de lances da campanha", escolher
**limite de lance** (bid cap). Comparando as opções:
- *Volume mais alto* — diz à Meta "quero muitas vendas" sem controle de
  CPA. Fraco pra este jogo.
- *Meta de custo por resultado* — um pouco melhor (busca um CPA).
- **Limite de lance (bid cap)** — o melhor pra low ticket. Fica meio
  escondido ("a Meta não quer que você use").
- *Teste A/B* e *tipo de veiculação* — não mexer (o segundo, no padrão;
  ligá-lo costuma gastar sem vender).

**Conjunto:**
- **Local de conversão:** sempre **Site**. (Site+ligações ou site+app
  tende a bugar.)
- **Meta de desempenho:** maximizar número de conversões.
- **Conjunto de dados:** o pixel. **Evento de conversão:** sempre
  **Comprar** — é o que faz dinheiro pingar; não otimizar por evento
  intermediário.
- **Público:** deixar **Advantage+** (aberto) sempre que possível — é o
  melhor caso. Só restringir **gênero** se o produto for gênero-específico
  (ex.: item só feminino). Idade mínima 18. Localização conforme o mercado
  (ex.: Brasil, removendo outros países). Não mexer em mais nada.
- **Posicionamentos:** Advantage+ (aberto).
- **Atribuição:** cliques de 7 dias (porque a campanha roda ≥ 7 dias).

**Anúncio:**
- Rodar por **página do Facebook + Instagram** conectados, com nome da
  oferta. **Instagram é praticamente obrigatório** — a página do Facebook
  sozinha não roda 100% dos posicionamentos; o Instagram sim. IG bem
  montado (seguidores, posts) dá credibilidade.
- Site = página de vendas.
- Mídia: subir o criativo pronto (ver `criativos.md`). Manter corte/edições
  no original.
- Texto: título (comumente selo de 5 estrelas + nota factível tipo
  4,83/5). CTA "Saiba mais". **Se o funil for quiz/diagnóstico**, a copy do
  anúncio e o CTA puxando um **"teste/diagnóstico gratuito"** (em vez de
  "compre"/"saiba mais") costuma subir o CTR e a taxa de início do quiz — a
  pessoa clica pra *ganhar um diagnóstico*, não pra ver oferta (ver
  `funis-de-venda.md`, §1).
- **Desativar todos os aprimoramentos manualmente.** Não usar geração de
  imagem do gerenciador.

---

## 2. Os dois números que definem o BIDCAP

**Bid cap (limite de lance)** = quanto você aceita pagar por cada venda.

- **Regime permanente / iniciante:** bid cap ≈ **metade do ticket** →
  busca **ROAS 2** automático (pagar R$10 por venda num ticket de R$20 já
  é ROAS 2, antes de order bump/upsell). Pode subir até ~R$15; com muitos
  order bumps, até o próprio ticket.
- **Teste de oferta clonada:** bid cap **alto** (acima do front) pra
  **forçar gasto** e existir no leilão (ver `clonagem-de-oferta.md`, Erro
  3). O bid cap é o **teto** comunicado à Meta, não o CPA real — a entrega
  costuma vir bem abaixo (ex.: bid cap R$100–120, CPA efetivo R$46–63).

**Orçamento diário** = **2× o ticket**. (Ticket R$20 → orçamento R$40;
ticket R$150 → R$300.) Se o caixa for muito curto, concentrar em 1 dia
força gasto, mas 7 dias dá mais chance de ROAS.

---

## 3. Estrutura de conjuntos e criativos

Notação: **campanha–conjuntos–criativos**. Ex.: 1-1-1 (mínimo), 1-2-3, 1-5-1.

**Regra prática:** dentro de um conjunto, só criativos **semelhantes**.
Exemplos:
- 6 criativos (3 imagem + 3 vídeo) → **1-2-3**: conjunto 1 com as 3
  imagens, conjunto 2 com os 3 vídeos.
- 9 vídeos separados por ângulo/público → **1-3-3**: um conjunto por
  ângulo, 3 criativos cada.

**Volume de teste:** testar **no mínimo 6 criativos, idealmente 10** por
oferta. Duplicar o anúncio trocando só a mídia. Pode subir sem medo.

---

## 4. Fluxo teste → pré-escala → escala

**Subir** na madrugada do dia seguinte (data de início ~meia-noite/6h).
Deixar gastar e observar se sai venda.

**Cadência de validação (dar tempo pro dado — a "Coleta" do GCO, §0.2).** Não
julgue oferta nova numa tarde. Um ritmo prático que muita operação usa: subir na
**virada da semana** e dar à campanha **~3 dias corridos** antes de decidir
matar/escalar — o algoritmo precisa sair do aprendizado e o comportamento de
compra oscila por dia da semana (fim de semana costuma ter volume e custo
diferentes de meio de semana). Defina o **critério de "respondeu" em número
antes de subir** (ver `construcao-de-oferta.md`, §7) e vá até o fim da janela
antes de desistir — matar no dia 1 é confundir ruído com sinal.

**Se NÃO sair venda:** não chutar no escuro — diagnosticar. Personalizar
colunas (CPC, cliques no link, finalizações de compra/checkout, valor
gasto, CPM, CTR), tirar print e rodar o `diagnostico-de-metricas.md` (ou
mandar pra IA que montou a página): o problema está no **criativo**, na
**página** ou no **checkout**? Cada resposta tem uma ação diferente.

**Se SAIR venda:** subir orçamento **~30%** ao dia (até 40%). **Nunca
dobrar / nunca +50%** — dobra perde o aprendizado (a campanha pode parar
de vender). Incrementar dia a dia: 8 → 12 → 20 → 35 → 60...

**Pré-escala e escala são a mesma coisa no BIDCAP** — a campanha é
inteligente e redistribui o orçamento sozinha. Não criar campanha nova:
o método funciona com **uma campanha só**. Criativo novo → **conjunto
novo** dentro da mesma campanha.

**Escala por modelagem do vencedor:** identificar o melhor anúncio (por
vendas), pedir à IA **muitas variações** dele, e subir num conjunto novo.
Pegar o que dá certo, multiplicar em quantidade, esperar pipocar. Desativar
anúncios que gastam muito sem vender — **mas não desativar um conjunto só
por ter CPA maior se ele ainda é lucrativo** (dois conjuntos com CPA R$46 e
R$75 podem valer a pena os dois se ambos dão ROAS acima do bid cap).

Feito o feijão com arroz, dá pra chegar a R$200–500/dia (~R$15k/mês) e
seguir escalando.

> **Gatilho de proteção.** No instante em que a oferta valida e o orçamento
> começa a subir, ela fica exposta na Ad Library e vira alvo de clonagem.
> Este é o momento de o sistema **sugerir proativamente** blindar a oferta —
> ver `protecao-de-oferta.md` (volume de criativo novo sempre; ocultar o
> vencedor da biblioteca como camada opcional, com os riscos na mesa).

---

## 4.1 BIDCAP avançado: estrutura 1-3-X e escala por volume

Refinamento do fluxo acima, para escalar forte no BIDCAP.

**Estrutura 1-3-X.** 1 campanha, **3 conjuntos**, **X criativos** por
conjunto (1-3 testou melhor que 1-1 ou 1-2 no BIDCAP). Não segmentar
público no conjunto — deixar o **criativo** segmentar. Para personas bem
distintas (ex.: homem × mulher), subir **uma campanha por persona**, não
segmentar dentro de uma só.

**O X é a alavanca de escala.** No BIDCAP, a campanha e os conjuntos são
"centros de inteligência" que procuram público comprador. Você os alimenta
**adicionando muitos criativos** à campanha (dezenas, até 100–200) — a Meta
escolhe sozinha, a cada dia, qual criativo entrega melhor dentro do seu
limite de lance e joga orçamento nele. **Continue adicionando criativos à
campanha já rodando; não desative os vencedores.** Cada criativo novo deve
falar com uma **persona diferente** (ver `algoritmo-meta.md`, §4, entity
ID) — senão colapsam num só ID e a Meta trata como spam.

**Fluxo de validação → volume:** valide primeiro **um body**; depois teste
**vários hooks com personas diferentes** sobre esse body; conforme validam,
vá empilhando no X.

**Cálculo do bid cap (mais preciso).** Ponto de partida ≈ **0,75 × o valor
líquido que você recebe por venda** (comissão menos taxas). Testar ~3–5
valores em torno disso, começando baixo. (Isto refina a heurística "metade
do ticket" da seção 2 — ambas são pontos de partida; calibre pelo seu
líquido e esteira.) Orçamento diário: **2× a 3× o ticket** (mais verba →
testa com 3×).

**Loop de otimização do bid cap:**
- Campanha **travada** (não gasta) → **aumentar** o lance (ex.: 0,75× →
  1,5× o ticket). Ainda travada → aumentar de novo.
- Campanha **gastando muito e não vendendo** → **diminuir** o lance (não
  volte ao piso; desça pra um meio-termo, ex.: de 150 pra 100) e reavalie.
É um jogo de equilíbrio entre gastar o suficiente e manter o CPA na margem.

**Aquecer o criativo em paralelo.** Ao subir um criativo no BIDCAP, subir
também uma campanha de **engajamento** com ele — chega mais engajado e já
validado (conecta com o aquecimento de conta em `algoritmo-meta.md`, §3).

## 5. Alternativa: CBO clássico

Registro da abordagem alternativa (parte do "teste tudo" da seção 0):

- Rodar sempre **CBO** (triplo clássico), com **1 ticket do produto** no
  orçamento diário da campanha.
- **Pausar quando gastar meio ticket sem vender.** Não deixar campanha
  rodando vários dias.
- Escala por duplicação/modelagem do criativo vencedor.

Contraste com BIDCAP: aqui o corte é mais agressivo (meio ticket sem venda
= mata) e o orçamento é 1 ticket (vs 2 ticket no BIDCAP). Qual usar? Teste
os dois na sua conta e produto.

---

## 5.1 Escala baiana (duplicação de conjunto)

Método validado nos EUA pra nutracêutico, adaptável pra infoproduto. Base:
uma campanha **ABO**, **50 conjuntos, 1 criativo por conjunto**, orçamento
baixo por conjunto (~R$7, ou ~$1,5 em dólar).

**Por que a base não fecha pra low ticket:** 50 × R$7 = R$392 pra validar um
criativo. Com ticket de nutra ($200) fecha; com infoproduto de R$20–30 você
gasta ~2× o ticket só pra validar — insustentável.

**Baiana adaptada (conta de padaria):** teto de **50% do ticket** por
criativo. Fórmula: `(gasto-alvo por criativo) ÷ 7 = nº de conjuntos`. Ex.:
ticket R$150, quero gastar R$100/criativo → 100÷7 ≈ **14 conjuntos** → sobe
`1-14-1` por criativo. Validou com lucro? **Dobra os conjuntos:** 14 → 28 →
56 → 112.

**Regras da baiana:**
- **Não aumenta orçamento.** A única alavanca é **duplicar conjunto**.
- **Não otimiza conjunto — otimiza campanha.** Campanha com CPA ruim: mata a
  campanha inteira, mesmo com um conjunto bom dentro. (O nome "baiana" é
  porque quase não exige otimização.)
- Gastando muito sem ROI? Acrescenta **bid cap** na baiana.

---

## 5.2 Outros canais (multicanal) — TikTok, Google, Native

A Meta é o núcleo, mas não é o único jogo. Diversificar canal reduz risco de
conta e abre público novo. Princípio geral: **a lógica de resposta direta
transfere (oferta, criativo nativo, teste por volume), mas a mecânica e as
regras de cada canal mudam — teste pra achar o seu.**

- **TikTok Ads:** criativo **nativo/UGC** manda (o que parece anúncio morre).
  Otimiza **muito rápido** (janela curta), CPM/CPC baratos, e os mesmos
  criativos validados na Meta/Reels/Shorts costumam funcionar. Tem estruturas
  próprias (Smart / CBO manual / ABO), aquecimento de conta e **regras de
  aprovação/bloqueio** próprias. **Cobertura completa: `trafego-tiktok.md`**
  (validação, escala, CVR/avatar/precel e a fronteira de contingência).
- **Google Ads:** jogo diferente — **intenção** (search/PMax) e YouTube.
  Captura quem já procura a solução (fundo de funil), complementa o frio da
  Meta.
- **Native ads (Taboola/Outbrain):** o canal clássico de **VSL + advertorial**
  no low ticket gringo — tráfego de portais, casa muito com presell
  (`vsl-e-copy.md`, §4).

> Cobertura do sistema aqui ainda é introdutória (o núcleo é Meta). Cada canal
> adensa quando você mandar conteúdo — a estrutura (modelo → canal → métrica)
> já comporta. Rastreamento e diagnóstico valem pra todos (ver
> `tracking-e-pixel.md`, `diagnostico-de-metricas.md`).

---

## 6. Checklist de campanha

**Setup BIDCAP**
- [ ] Objetivo Vendas, orçamento na campanha (CBO), lance = limite de lance?
- [ ] Local de conversão = Site, evento = Comprar, pixel certo?
- [ ] Público Advantage+ aberto (só restringe gênero se necessário)?
- [ ] Bid cap calibrado ao regime (metade do ticket / alto no teste de clone)?
- [ ] Orçamento diário = 2× ticket?
- [ ] Instagram conectado e bem montado?
- [ ] Aprimoramentos desativados manualmente?

**Estrutura**
- [ ] ≥ 6 criativos (ideal 10), agrupados por semelhança no conjunto?
- [ ] Uma campanha só; criativo novo = conjunto novo?

**Operação**
- [ ] Sem venda → diagnosticar (criativo/página/checkout), não adivinhar?
- [ ] Com venda → subir ~30%/dia, nunca dobrar?
- [ ] Escalar modelando o vencedor em variações?
- [ ] Não matar conjunto lucrativo só por CPA mais alto?

---

*Encaixa com: criativos.md, diagnostico-de-metricas.md,
clonagem-de-oferta.md, /montar-oferta (critério de "mercado respondeu").*
