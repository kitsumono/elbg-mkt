---
name: montar-oferta
description: >
  Entrevista estratégica que molda um projeto de oferta. Faz perguntas
  adaptativas pra descobrir nicho, ângulo, persona, nível de consciência e
  sofisticação, ticket, modelo de negócio e critério de validação — e
  gera o briefing-oferta.md que passa a guiar todas as outras skills do
  ELBG-Mkt. Diferencia oferta nova de clonagem/melhoria de oferta
  existente. É o ponto de partida de qualquer projeto novo.
  Use quando o usuário disser "montar oferta", "nova oferta", "começar
  oferta", "vou criar uma oferta", "clonar oferta", ou /montar-oferta.
---

# /montar-oferta — Entrevista estratégica que molda o projeto

Esta skill é o portão de entrada de um projeto no ELBG-Mkt. Ela não
executa a oferta — ela **descobre o projeto** através de perguntas
estratégicas e cristaliza tudo em `_projeto/briefing-oferta.md`, que vira
a espinha que todas as outras skills leem.

## Princípio: adaptativo, não rígido

Isto é uma conversa, não um formulário. As perguntas **mudam conforme as
respostas**. Nunca despejar todas de uma vez. Uma pergunta (ou um bloco
curto) por vez, esperando a resposta antes da próxima. Se o usuário já
respondeu algo numa fala anterior, não repergunte — aproveite. Se ele não
sabe uma resposta, isso vira uma **lacuna** anotada no briefing e
roteada pra pesquisa, não um travamento.

O objetivo não é preencher campos — é entender o projeto fundo o
suficiente pra que a oferta "quase se escreva sozinha" depois.

## Dependências

- **Roteador de modelo:** `conhecimento/modelos-de-negocio.md` — LER PRIMEIRO.
  Define o modelo (low ticket / high ticket / SaaS / e-commerce / serviço) e
  a stack de módulos certa. É o Passo 0.
- **Teoria base:** `conhecimento/construcao-de-oferta.md` — LER ANTES.
  A entrevista inteira é derivada desse módulo (5 componentes, 3 pilares,
  níveis de consciência e sofisticação, camada de métrica). É universal —
  vale em qualquer modelo.
- **Teoria de clonagem:** `conhecimento/clonagem-de-oferta.md` — ler se a
  resposta do Passo 0.1 for "clonagem".
- **Saída:** `_projeto/briefing-oferta.md` (a espinha do projeto).
  Pode gerar também `_projeto/persona.md` e `_projeto/metricas.md` quando
  fizer sentido.

---

## Workflow

### Passo 0 — Qual o modelo de negócio?

**A primeira decisão, porque ela define a estratégia e a stack inteira.** O
ELBG-Mkt não é só low ticket — atende low ticket, high ticket, SaaS,
e-commerce e serviço, e cada um é um jogo diferente. Ler
`conhecimento/modelos-de-negocio.md` e perguntar:

> "O que você está vendendo? **(a)** info barato/low ticket em tráfego frio ·
> **(b)** high ticket (mentoria/consultoria/curso caro) · **(c)** SaaS/app ·
> **(d)** produto físico/e-commerce · **(e)** serviço/agência?"

Com a resposta, fixar no briefing o **modelo** e a **stack recomendada** (§1–6
do módulo de modelos). Isso muda tudo daqui pra frente: aquisição, funil,
precificação e a **métrica que manda**. Erro nº 1 é aplicar a tática de um
modelo em outro (ex.: tratar SaaS como low ticket e ignorar retenção). Se o
usuário não souber classificar, ajudar a identificar pelas perguntas do §1.

### Passo 0.1 — Nova ou clonagem?

Segunda bifurcação (dentro do modelo escolhido):

> "Essa oferta é **nova do zero** ou é **clonagem/melhoria de uma oferta
> que você já viu rodando**?"

- **Nova** → segue o fluxo completo abaixo (Passos 1–5).
- **Clonagem/melhoria** → ainda passa pelos mesmos passos, mas com foco
  em engenharia reversa: capturar qual oferta está sendo clonada, por que
  ela parece funcionar, e o que vai ser melhorado. Puxar
  `conhecimento/clonagem-de-oferta.md` pra conduzir. Anotar no briefing o
  campo "Origem: clonagem de [oferta]". (Clonagem é mais típica de low
  ticket/ecom; em SaaS/high ticket, modelar referências vale mais que clonar.)

Não tratar clonagem como cópia burra. O ponto é **entender por que a
oferta original gera resultado** — senão, quando ela saturar, não há como
recriar. (Ver módulo de clonagem.)

### Passo 1 — Terreno do projeto

Descobrir onde o projeto pisa. Perguntar de forma encadeada, adaptando:

1. **Nicho e ângulo.** Qual grande nicho (relacionamento, saúde,
   dinheiro) ou outro? Qual o ângulo de entrada? (Ver seção 6 do módulo —
   lateralização.)
2. **Solução-núcleo.** O que o produto entrega, em uma frase?
3. **Tipo e ticket.** Infoproduto, físico, serviço? Low ticket ou high
   ticket? (O ELBG-Mkt é orientado a **low ticket + tráfego frio + escala
   por criativo** — se for low ticket, a conversa privilegia volume de
   ângulo/criativo; se for high ticket, privilegia profundidade de
   funil.)
4. **Modelo.** Perpétuo ou lançamento? Venda única ou funil com upsell?

### Passo 2 — Persona

O pilar-chave. Perguntar antes de tudo:

> "Você **já conhece bem a persona** dessa oferta ou **precisa
> pesquisar**?"

- **Já conhece** → extrair no nível certo: a dor exata nas **palavras
  dela**, o que ela já tentou, do que desconfia, rotina, onde ela está
  nas redes. Cuidado com demografia rasa — se a resposta for "mulher de
  30 a 45", cavar mais fundo.
- **Precisa pesquisar** → não inventar persona. Anotar como lacuna e
  apontar pro processo de pesquisa (seção 5 do módulo: comentários,
  avaliações, formulário, dados de anúncio). Registrar em
  `_projeto/persona.md` o que já se sabe e o que falta.

### Passo 3 — Consciência e sofisticação

Derivam da persona, então vêm depois dela.

1. **Nível de consciência da persona** (1 a 5, seção 4.2): ela sabe que
   tem o problema? Conhece a saída? Conhece a sua solução? Isso define
   **onde a comunicação começa** — falar no nível errado é a causa nº 1
   de oferta boa não vender.
2. **Nível de sofisticação do mercado** (1 a 5, seção 4.3): quantas
   promessas parecidas o mercado já ouviu? Dica prática: olhar a
   biblioteca de anúncios dos concorrentes. Isso define **como se
   posicionar** — promessa crua, promessa maior, mecanismo, ou
   prova+identidade.

Se o usuário não souber, oferecer diagnosticar junto a partir do que ele
descreveu — não forçar um número no escuro.

### Passo 4 — Onde roda e o que conta como vitória

1. **Canal e frio vs quente.** Onde vai rodar? Tráfego frio? Qual
   plataforma?
2. **Objetivo.** Meta concreta do projeto agora.
3. **Critério de "mercado respondeu".** Fechar isto **antes** de subir
   qualquer campanha (seção 7 do módulo): qual número, em quanto tempo /
   quantos cliques, faz você considerar a oferta validada? (Ex.: EPC ≥ X
   após N cliques; ROAS ≥ Y estável por Z dias.) Sem isso, não dá pra
   decidir matar/manter/escalar com dado — só com humor.

### Passo 5 — Gerar o briefing

Consolidar tudo em `_projeto/briefing-oferta.md` no template abaixo.
Mostrar pro usuário antes de salvar. Marcar claramente as **lacunas**
(o que ficou sem resposta e precisa de pesquisa).

### Passo 6 — Próximos passos

Fechar apontando o que fazer com o briefing:
- Lacunas de persona → rodar pesquisa (processo da seção 5 do módulo).
- Briefing completo → montar os 5 componentes da oferta.
- Se clonagem → seguir pro módulo de clonagem.
- Quando a campanha rodar → alimentar a skill de análise de métricas com
  os números + este briefing.

Perguntar se algum passo já pode ser disparado agora.

---

## Template — `_projeto/briefing-oferta.md`

```markdown
# Briefing da Oferta — [nome do projeto]

> Espinha do projeto. Preenchido pela /montar-oferta, editável a qualquer
> momento. Todas as skills do ELBG-Mkt leem este arquivo.

**Origem:** [nova do zero | clonagem/melhoria de: ___]
**Modelo:** [low ticket | high ticket | SaaS | e-commerce | serviço] → stack: ___
**Data:** [YYYY-MM-DD]

## Terreno
- **Nicho / ângulo:**
- **Solução-núcleo:**
- **Tipo / ticket:** [infoproduto/físico/serviço] · [low/high ticket]
- **Modelo:** [perpétuo/lançamento] · [venda única/funil]

## Persona
- **Quem é (além da demografia):**
- **Dor exata (palavras dela):**
- **O que já tentou:**
- **Do que desconfia:**
- **Onde/quando está nas redes:**
- **[LACUNA]** o que ainda falta pesquisar:

## Consciência e sofisticação
- **Nível de consciência (1–5):** ___ → comunicação começa em: ___
- **Nível de sofisticação (1–5):** ___ → posicionamento: ___

## Escala e canal
- **Canal / plataforma:**
- **Tráfego:** [frio/quente]
- **Estratégia de lateralização (ângulos/avatares futuros):**

## Vitória
- **Objetivo agora:**
- **Critério de "mercado respondeu":** [número + prazo/cliques definidos ANTES de subir]

## Lacunas abertas
- [ ] ...
```

---

## Regras

- **Ler `conhecimento/construcao-de-oferta.md` antes de começar.** A
  entrevista é aplicação direta dele.
- **Uma pergunta ou bloco curto por vez.** Nunca despejar o questionário
  inteiro. Adaptar ao que já foi dito.
- **Não inventar persona, consciência ou sofisticação.** O que o usuário
  não souber vira lacuna anotada, não chute.
- **Demografia rasa não é persona.** Cavar até a dor nas palavras dela.
- **Fechar o critério de vitória antes de qualquer campanha.**
- **Sempre mostrar o briefing antes de salvar** e destacar as lacunas.
- **Clonagem não é cópia** — capturar o *porquê* a oferta original
  funciona.
- O briefing é vivo: quando a pesquisa preencher uma lacuna ou o projeto
  mudar de foco, atualizar o arquivo, não recomeçar do zero.
