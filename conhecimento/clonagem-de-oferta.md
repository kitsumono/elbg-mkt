# Clonagem de Oferta — Módulo

> Módulo de conhecimento do ELBG-Mkt.
> Alimenta o caminho "clonagem/melhoria" da /montar-oferta e as skills de
> criativo, tráfego e diagnóstico.
> Par teórico: `construcao-de-oferta.md` (o *porquê* a oferta funciona).

---

## 0. O que clonagem é — e o que não é

Clonar não é copiar. É **modelar**: pegar uma oferta que já está validada
no mercado como referência e reconstruir uma versão própria, melhor e mais
barata. A ideia original não precisa ser sua — praticamente nenhuma é. O
mercado inteiro se inspira nos players grandes o tempo todo.

Três princípios que governam o módulo:

1. **Clonagem é pra levantar caixa, não pra comprar Ferrari.** Uma oferta
   clonada serve pra juntar os primeiros R$50k–100k com risco baixo — o
   capital que banca as ofertas próprias que você vai criar depois. Quem
   trata clone como destino final estaciona; quem trata como rampa,
   evolui.
2. **Nunca construa do zero — mas nunca pare no clone.** Toda oferta é
   base pra outra. O fluxo saudável é: clonar → modelar → melhorar →
   criar a própria. Cada degrau escala mais que o anterior (e arrisca
   mais).
3. **Clonar sem entender não sustenta.** Se você não sabe *por que* a
   oferta original funciona (ver os 5 componentes em
   `construcao-de-oferta.md`), quando ela saturar você não consegue
   recriar nem melhorar. Clonagem burra é cópia que morre junto com a
   original.

**Guardrail de propriedade intelectual (inegociável):** modelar estrutura
e ângulo é uma coisa; copiar marca, nome, rosto, autoridade ou material
protegido é outra. O módulo trata da primeira. Não clonar ofertas
ancoradas em pessoa (rosto/nome próprio) — além do risco jurídico, é ruim
de reconstruir. Trocar nome, identidade e criar material próprio é parte
obrigatória do processo.

---

## 1. Mineração — achar a oferta certa

Onde e como garimpar na biblioteca de anúncios (Meta Ad Library).

**O truque do preço de busca.** Não pesquise "R$10" pra achar low ticket —
isso devolve as ofertas mais fracas e mais disputadas. Pesquise faixas de
oferta **melhor**: R$67 (ponto ideal) ou R$97. A jogada é pegar uma oferta
mais cara e **derrubar o preço** dela pra ~R$19. Vender o mesmo tipo de
produto mais barato é o que garante vantagem no leilão (seção 3).

- **R$67** costuma ser a faixa boa: oferta estruturada, sem rosto.
- **R$97** com frequência é curso com rosto/nome de pessoa → evitar
  (risco jurídico + difícil de clonar).

**Ler o sinal de escala.** Copie o domínio da oferta e pesquise ele na
biblioteca. O número de anúncios ativos indica se ela está escalando — um
número alto (dezenas, ~75) é ótimo sinal de que a oferta está de pé e
vale modelar. **Cuidado com a falácia "muitos anúncios = muito lucro":**
nem sempre. Já teve oferta com biblioteca cheia rodando no vermelho, e
oferta enxuta lucrando muito. Anúncio ativo diz que ela *insiste* — não
prova que ela *lucra*. Cruze com os outros sinais.

**Critérios de entrada (números de referência).** Servem de gatilho pra
**separar** uma oferta e passar a acompanhá-la — não são veredito:
- **Nº de anúncios ativos:** ~**30** é o mínimo que chama atenção; **50** já é
  interessante; **100+** é escala clara. Abaixo de 30 só entra se o criativo
  for muito diferente/superproduzido (sinal de aposta séria).
- **Volume de tráfego** (ferramenta tipo similarweb, com ressalva de imprecisão
  e atraso): **10k** visitas/mês é o piso; **50k** já não parece só teste;
  **100k+** é potencial forte de escala.

**Acompanhe antes de escolher (a curva, não a foto).** O erro comum é subir no
impulso ao ver uma biblioteca cheia. A disciplina: separar **5–10 ofertas por
semana** e acompanhar a **curva de anúncios ativos por 3–5 dias**. Você quer
**constância/crescimento**, não uma foto num pico. Uma oferta com 10 anúncios
hoje que vira 168 em três dias vale mais que uma estática com 400. No fim da
janela, escolher a **campeã** (a que escala com mais consistência) e só aí ir
pro teste. Mais análise antes de gastar = mais assertividade.

**Sinais públicos extras (cruzar com o nº de anúncios):**
- **Múltiplas contas na mesma oferta** — pesquisar **fragmentos** (trecho do
  texto/título/descrição) e o **domínio** na biblioteca revela quantas contas
  rodam a mesma oferta. Muitas contas = lateralização = escala madura.
- **Múltiplas fontes de tráfego** — achou no Meta e também aparece no Google
  (rede de pesquisa) e no YouTube? Oferta bem posicionada, escala avançada.
- **sitemap.xml do domínio** — abrir `dominio/sitemap.xml` lista as URLs do
  domínio: dá pra descobrir **upsell, back-redirect, pré-cells e ofertas novas
  em teste**. É inteligência pública valiosa (inclusive pra achar a próxima
  oferta do player antes de escalar).
- **Reclame Aqui** — pesquisar o nome da oferta: **volume e recência de
  reclamação** é termômetro de **volume de venda** (muita reclamação nas
  últimas 24h ≈ muita venda/dia). Sinal indireto de que a oferta gira.

**Triagem rápida do tipo de funil (pelo anúncio).** Antes de investir tempo,
identifique pra onde o anúncio leva — muda se vale modelar pro seu jogo:
página de vendas · quiz · VSL · **X1/WhatsApp** (venda no atendimento) ·
drop/físico · nutra. Ex.: se o seu jogo é página/VSL, uma oferta que roda
**só X1** não serve de molde direto. Ofertas que rodam **direto pro checkout**
às vezes são a brecha (você melhora pondo uma página/VSL na frente — ver §3,
Erro 4).

**Gerar termos de mineração com IA.** Pedir a um modelo (ex.: Gemini) uma lista
de palavras-chave/faixas de ticket pra buscar na biblioteca do nicho (ex.:
"por apenas R$19,90", termos de domínio de checkout/quiz) acelera a garimpagem
e diversifica os termos — quanto mais nichado o termo, melhor a oferta que
aparece.

### Os 3 níveis de inteligência (mineração)

1. **Casual (topo de funil).** Bater o olho numa biblioteca cheia e clonar
   sem checar mais nada. É como a maioria faz — e é o mais arriscado (cai na
   falácia acima).
2. **Mineração orgânica (no celular).** Usar sua própria conta (FB/IG) e
   **interagir com o nicho** — seguir, curtir, comentar, buscar fragmentos de
   texto do anúncio na barra de busca — até o algoritmo entender sua
   inclinação e começar a **te servir as ofertas nativamente**. Vantagem
   enorme: quando você recebe o anúncio nativo, você vê **o funil real** que
   o cliente vê — **sem cair em cloaker, VSL fake ou página fake**. É o jeito
   de furar o disfarce e estudar a oferta de verdade.
3. **Radar do nicho.** Mapear várias bibliotecas do nicho e acompanhar em
   tempo real — todo formato novo, VSL nova, você vê nascer. Dá "feeling" de
   mercado: o que deu certo, o que morreu, o que está funcionando agora.

**Ferramentas de swipe/mineração.** Existem ferramentas comerciais (por
assinatura) que agregam ofertas escalando e organizam VSLs, criativos e
páginas — aceleram a mineração e ajudam a manter tudo rastreado. É o caminho
legítimo de inteligência competitiva.

> **Nota de fronteira.** Circula no mercado a venda de **prints do
> gerenciador de anúncios do concorrente** (gasto/ROI/CPA reais) via
> "contatos" e serviços "secretos". Isso é **dado privado de conta obtido por
> vazamento/acesso não autorizado** — o sistema não usa nem indica. O
> caminho legítimo pra estimar a economia de um concorrente é por **sinais
> públicos**: nº de anúncios ativos × orçamento provável por criativo,
> tempo/consistência de veiculação, nº de páginas rodando a mesma oferta. Dá
> uma estimativa boa o suficiente pra decidir, sem dado roubado.

**Filtro de clonabilidade:**
- [ ] Não tem rosto/nome de pessoa como âncora?
- [ ] Está numa faixa de preço acima do que você vai cobrar?
- [ ] Tem número saudável de anúncios ativos (está escalando)?
- [ ] O nicho/ângulo cabe no seu mercado-alvo?

---

## 2. Reconstrução assistida por IA

O que antes se fazia manualmente (ou com ferramentas caras de clone que
geram código impossível de editar e configuram pirataria), hoje se faz
com IA em minutos — e sai **editável e melhorável**, não um espelho
travado.

**Fluxo de reconstrução da página:**
1. Extrair o conteúdo da página de vendas original (engenharia reversa:
   documentar copy, estrutura, blocos, oferta).
2. Passar isso pra IA com instrução explícita: recriar a página
   **trocando nome/identidade, derrubando o preço e melhorando** — deixar
   claro que é inspiração + melhoria, não cópia. A IA já fica "educada"
   no contexto da oferta, o que melhora tudo que vier depois (criativos,
   entregável).
3. Hospedar a página (opção grátis: exportar HTML → hospedagem estática).
4. Criar o produto na plataforma de vendas, pegar o link de checkout e
   inseri-lo na página.

**Reconstrução ponta-a-ponta com IA (Claude Code).** Ferramentas de IA que
editam código (ex.: Claude Code) fazem a reconstrução completa — página,
criativos e entregável — em **horas**, o que viabiliza pegar uma oferta sua
já validada (mesmo "morta") no Brasil e **subir no mesmo dia** pra gringa
(dólar), preservando o mecanismo e trocando a roupagem (ver §4, nativo não
traduzido). Um template de página de vendas validado é o que sustenta um IC
alto na largada.

**Trabalho em paralelo.** Enquanto uma sessão de IA recria a página,
outra cria o **entregável**. Estrutura padrão de entregável low ticket:
5 PDFs (partes 1–4 + uma parte bônus). A **parte bônus é liberada só após
7 dias** de compra — isso reduz reembolso de forma relevante (o cliente
espera o bônus). Entregável caprichado (com checklist, visual de
qualidade) justifica o preço e derruba reclamação. **A execução completa —
diagramação (layout executor), specs e geração por IA — está em
`entregavel.md`.**

**Nota de qualidade x preço.** Como você vende mais barato que a
original, seu leilão fica mais barato — então o produto pode ser um
pouco inferior e ainda funciona. Mas se for melhor, melhor ainda: aí você
ganha no leilão *e* na entrega. Ver o módulo de criativos pra geração dos
criativos por IA.

> Cruzamento com prompts: os scaffolds de reconstrução e de geração de
> criativo ficam no módulo de criativos e na seção 8 de
> `construcao-de-oferta.md`. Regra fixa: alimentar a IA com o material
> real minerado, não pedir invenção.

---

## 3. Os 5 erros que impedem uma clonagem de escalar

Checklist do que quebra uma oferta clonada — vale pra iniciante e pra
player avançado.

### Erro 1 — Subir o criativo cru do concorrente

Baixar o vídeo/anúncio do concorrente e subir como está. A Meta
**identifica o duplicado** e o criativo não performa, não gasta, ou cai
num leilão ruim (CPM e CPC caros) — pior do que não ter rodado.

**Certo:** não reaproveitar o arquivo cru. **Modelar e recriar** o
conceito do criativo com material próprio (ver módulo de criativos —
"modelar o que já funciona"). Criativo recriado é criativo novo aos olhos
da plataforma e ainda dá margem pra melhorar sobre o original. Uma tática
prática: subir o conceito com **micro-variações de gancho** (5+ aberturas
diferentes sobre o mesmo body) — além de gerar volume de teste, faz o seu
criativo **parecer novo** e não concorrer de frente com o original no
mesmo leilão (o original tem pixel mais velho e mais orçamento — ver Erro 2).

### Erro 2 — Clonar pelo mesmo preço

Pegar uma oferta de R$10 e vender também a R$10 (ou mais caro). O original
te amassa no leilão: pixel mais antigo e mais inteligente, mais tempo de
operação, mais criativos — ele está vários passos à frente.

**Certo:** minerar oferta mais cara (R$67) e vender **mais barato**
(R$10–19). Mesmo produto, preço menor → a pessoa compra de você → você
ganha o leilão mesmo tendo chegado por último.

### Erro 3 — Orçamento/lance errado e perder o leilão

Rodando BIDCAP (limite de lance), muita gente coloca o lance **baixo
demais** (ex.: R$5 pra vender R$10) e o original, que dá mais no leilão,
leva todo o gasto e toda a venda.

**Certo (ao testar clone):** entrar com **lance alto** — um pouco acima
do ticket do front (ex.: R$12 pra um front de R$10), sabendo que order
bump e upsell recuperam a margem. O número do bid cap **não é** o CPA
real — é o teto que você comunica à Meta; a entrega real costuma vir bem
abaixo (ex.: bid cap R$120, CPA efetivo R$63). Bid cap alto no teste é a
sua chance de gastar e existir no leilão. (Regime permanente é outro — ver
módulo de tráfego: bid cap ≈ metade do ticket pra ROAS 2.)

### Erro 4 — Se acomodar na escala do concorrente

Achar que o teto aparente do concorrente é o seu teto. Você não sabe o
número exato dele, mas dá pra estimar (nº de anúncios na biblioteca ×
orçamento provável por criativo). Não pare só porque empatou com ele.

**Certo:** olhar os **erros** do concorrente e superá-los. Ex.: ele só
roda criativo em imagem (vídeo costuma converter mais); página fraca;
quiz ruim. Cada melhoria (preço menor, página melhor, quiz melhor,
criativo melhor) **é melhoria de oferta** e destrava escala acima da dele.

### Erro 5 — Esperar que o clone resolva sua vida

Clone é rampa de capital, não linha de chegada (ver seção 0). Esforço
baixo → resultado baixo; esforço médio (modelar + melhorar) → escala
acima do clonador original; oferta própria → potencial muito maior, com
mais risco. Pra quem inicia, clonar é o começo de risco baixo — desde que
não vire zona de conforto.

---

## 4. Arbitragem geográfica (bônus)

Levar oferta de um país pra outro — mas **não** no automático.

**O mito.** "Pega oferta de fora e joga no Brasil que vende." Nem sempre:
o mercado de resposta direta brasileiro é muito competente, o que torna o
Brasil **mais difícil** de vender que vários países europeus.

**A direção recomendada:** pegar oferta **escalada no Brasil** e exportar
pra Europa (ex.: Alemanha, França) — desde que caiba na cultura e na
economia do destino. Ainda fatura em euro/dólar.

**O teste de aderência cultural/econômica:**
- Ofertas **universais** (ex.: fazer tapete pra casa, atividades/educação
  infantil) atravessam fronteiras — todo país tem pais que querem bom
  ensino, casas que querem decorar.
- Ofertas **econômico-dependentes** (ex.: renda extra) **não** traduzem —
  economias diferentes mudam todo o cenário.
- **Demanda antes de tudo.** Não basta "está escalado lá fora": posicione
  onde há **demanda real** no destino. Ex.: oferta de emagrecimento dos EUA
  (altíssima obesidade) jogada na França (baixa obesidade, população menor)
  **não vendeu** — faltou demanda. (Ver `construcao-de-oferta.md`, Passo 0,
  estudo de mercado.)
- Na dúvida, usar IA pra checar se a oferta se enquadra na cultura do país
  destino.
- **Nativo, não traduzido.** Não basta trocar o idioma. Sotaque, gírias,
  estilo de notícia, tema do criativo — tudo tem que parecer feito por um
  nativo. Uma palavra "estrangeira" quebra a credibilidade e perde a venda no
  meio do funil (é o erro dos criativos "russos" óbvios). Mercados diferentes
  = personas diferentes → criativos diferentes, às vezes funil diferente. O
  que se **preserva** ao portar é o **mecanismo/estrutura validada** (ex.:
  manter o quiz-VSL); o que se **adapta** é a roupagem cultural.
- Capital inicial sugerido pra começar nesse jogo: ~R$1.000–2.000 de caixa
  pra anúncio.

**A realidade do leilão.** Abaixar preço dá vantagem, mas quem tem mais
orçamento **e conta de trust tier mais alto** te engole no leilão de
qualquer forma (paga mais, é melhor entregue). Por isso clonagem é rampa de
caixa, não guerra de leilão contra operação grande — e por isso saúde de
conta importa tanto quanto preço (ver `algoritmo-meta.md`, §2).

---

## 5. O princípio que rege tudo: volume

O jeito mais fácil de ganhar na mídia paga é **volume** — em duas frentes:

- **Volume de criativo:** muitos criativos → algum acerta. (Ver módulo de
  criativos: consistência diária.)
- **Volume de oferta:** clonar/modelar várias → alguma escala. Não é
  garantia por unidade; é estatística. Quanto melhor a habilidade (copy,
  estética, página), mais cedo o acerto vem — mas o acerto vem.

Clone é bom, mas tem um risco: te prender numa "casinha" e fazer você
achar que não precisa evoluir. Use o clone pra levantar caixa e financiar
a evolução até a oferta própria.

---

## 6. Checklist de clonagem

**Mineração**
- [ ] Oferta minerada numa faixa acima do preço que vou cobrar (R$67)?
- [ ] Sem rosto/nome de pessoa (sem risco de IP)?
- [ ] Número de anúncios ativos confirma que está escalando?

**Reconstrução**
- [ ] Página recriada com identidade/nome próprios, não copiada?
- [ ] Preço derrubado pra faixa de vantagem no leilão?
- [ ] Entregável montado, com bônus liberado após 7 dias (anti-reembolso)?
- [ ] Melhorei algo sobre a original (preço, página, quiz, criativo)?

**Subida**
- [ ] Criativos recriados/modelados, não rips crus do concorrente?
- [ ] Bid cap alto no teste (força gasto) — não sufocado?
- [ ] Não me acomodei no teto aparente do concorrente?

**Estratégia**
- [ ] Tenho clareza de *por que* a oferta original funciona?
- [ ] Estou tratando isto como rampa de caixa, com plano de evoluir?

---

*Encaixa com: /montar-oferta (caminho clonagem), criativos.md,
trafego-e-campanhas.md, diagnostico-de-metricas.md.*
