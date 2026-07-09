# Criativos — Módulo

> Módulo de conhecimento do ELBG-Mkt.
> Cobre a lógica de criativo vencedor, formatos, consistência, pesquisa de
> objeção e geração de criativo por IA (prompts).
> Pares: `construcao-de-oferta.md` (o que dizer), `trafego-e-campanhas.md`
> (como distribuir), `clonagem-de-oferta.md` (de onde tirar referência).

---

## 0. O que é um criativo vencedor

Um criativo vencedor **não** nasce de reinventar a roda nem de tirar coelho
da cartola testando 30 formatos aleatórios. Criativo vencedor é, na
prática, **um que já está funcionando no mercado** — que você **modela**
pra sua operação.

O método: olhar o que os concorrentes do mesmo nicho estão rodando (na
biblioteca de anúncios), identificar o que performa, e **adaptar pra sua
oferta** — não copiar cru (ver `clonagem-de-oferta.md`, Erro 1: rip cru é
flagrado pela plataforma). Fazer o que já dá certo, melhorado.

Isso não elimina o teste — define o ponto de partida. Você modela o que
funciona e testa variações em cima, em vez de apostar do zero.

---

## 1. Consistência é o motor

Um criativo não sustenta operação. **Volume e constância** sustentam:
fazer muitos criativos, todos os dias. É a aplicação do princípio de
volume (ver `clonagem-de-oferta.md`, seção 5): muitos criativos → algum
acerta. A IA tornou isso barato e rápido — não há desculpa pra rodar dois
ou três e esperar milagre.

A cadência ideal de teste sai no módulo de tráfego (quantos criativos por
conjunto, como estruturar). Aqui a regra é cultural: **criativo é
produção contínua, não evento.**

---

## 2. Formatos padrão do mercado

Alguns formatos são consolidados em resposta direta — são o repertório de
onde partir:

- **Prova mediática** — o criativo simula/usa a estética de mídia
  (matéria, reportagem, "saiu na imprensa"). Empresta credibilidade.
- **Depoimento** — cliente relatando a transformação. Prova social direta.
  Ganha peso conforme o mercado sobe em sofisticação (ver
  `construcao-de-oferta.md`, 4.3 — nível 4 vende por prova + identidade).
- **VSL (video sales letter)** — vídeo de vendas. Formato de peso pra
  conduzir a pessoa por níveis de consciência dentro da própria peça. VSL
  longa (inclusive 1h+) funciona — "VSL longa não vende" é crença, não
  dado (ver `construcao-de-oferta.md`, nota sobre crenças).

**Imagem x vídeo.** Vídeo no geral converte mais que imagem. Se um
concorrente só roda imagem, isso é uma brecha pra superá-lo com vídeo
(ver `clonagem-de-oferta.md`, Erro 4).

**Conceitos de imagem que funcionam (low ticket):**
- **Curiosidade** — desperta a pergunta "como faz isso?" (ex.: um "antes"
  intrigante que promete virar resultado). Puxa o clique pela lacuna de
  informação.
- **Avatar** — pessoa do perfil da persona, pra ela se reconhecer.

**O que evitar:** o "panfletão" — criativo que grita o preço e enche de
texto/selo como um panfleto. Satura e queima. Preferir variações que
geram curiosidade ou identificação a variações que anunciam preço na cara.

---

## 3. Pesquisa de objeção pra alimentar criativo

O criativo fala com a persona nas palavras dela — e essas palavras se
extraem, não se inventam. Fonte principal: **comentários do YouTube**,
que costumam trazer público qualificado desabafando.

Fluxo: buscar no YouTube o tema da oferta (ex.: "como perder peso em X
dias") → abrir vídeos → ler os comentários → colher **objeções, medos,
receios e desejos** nas palavras reais do público. Cada dor colhida vira
ângulo de criativo e linha de copy.

Isso conecta direto com o pilar Persona de `construcao-de-oferta.md` (4.1)
e com o processo de pesquisa (seção 5 de lá). O criativo é o ponto onde
essa pesquisa vira imagem e hook.

### 3.1 O dado também aponta o ângulo

Quando já rodou e existe análise (`/analisar-metricas`), o **ângulo/formato/hook
vencedor** vira o ponto de partida do próximo criativo — **curadoria por dado,
não força bruta**. Sem dado, vale a pesquisa de objeção acima. Com dado, prioriza
o que já performou e testa variação em cima (3–4 relevantes > 10 aleatórios).

---

## 4. Convenções de anúncio (o que costuma funcionar)

Detalhes práticos de montagem do anúncio que se repetem em low ticket de
tráfego frio:

- **Título com selo de avaliação:** cinco estrelas + nota **factível**
  (ex.: 4,83/5) — nunca nota 5,0 cravada, que denuncia ser fake. Funciona
  bem pra público de topo de funil. Vale testar alternativas.
- **CTA:** "Saiba mais" domina (usado na grande maioria das ofertas).
- **Aprimoramentos/otimizações automáticas da plataforma:** desativar.
  Costumam derrubar o desempenho do criativo. Desativar manualmente, não
  confiar no botão "desativar tudo".
- **Geração de imagem dentro do gerenciador:** não usar — tende a baixar
  o desempenho. Gerar fora (IA própria) e subir a mídia pronta.

---

## 5. Geração de criativo por IA — sementes de prompt

A IA gera os criativos, mas obedece ao contexto (ver
`construcao-de-oferta.md`, seção 8). Se a IA já foi "educada" recriando a
página de vendas, ela entende a oferta e gera prompts/criativos melhores.
Estes scaffolds servem às skills de criativo do ELBG-Mkt.

> **Identidade visual + conector.** O prompt herda a identidade visual do
> projeto (`CLAUDE.md` / `_projeto/identidade-visual.md`: estilo, paleta,
> proporção, modelo). E a **geração é plugável**: com o MCP de imagem
> (Higgsfield) ligado, a skill **gera**; sem ele, entrega o **spec** pronto — ver
> `geracao-de-imagem.md`. O sistema é o cérebro; o gerador é executor. Portão
> fixo: **apresentar os prompts/specs e só gerar após aprovação.**

**Gerar conceitos de criativo (não só imagem):**
> "Contexto da oferta: [colar página/briefing]. Persona e objeções:
> [colar pesquisa]. Gere [N] CONCEITOS de criativo para tráfego frio, cada
> um com: ângulo (dor/desejo que ataca), formato (curiosidade / avatar /
> prova / depoimento / VSL), hook de abertura, e o prompt de imagem/vídeo
> correspondente. Varie os ângulos. Nada de 'panfletão' que grita preço."

**Gerar prompts de imagem prontos pra modelo gerador:**
> "Para cada conceito acima, escreva o prompt final de geração de imagem
> (formato quadrado 1:1), pronto pra colar num gerador. Descreva cena,
> sujeito, estética e clima — sem texto sobreposto pedindo pra 'escrever
> o preço'."

**Modelar criativo vencedor em variações:**
> "Este criativo está vendendo muito: [descrever/colar]. Gere [N]
> variações mantendo o ângulo e o hook que funcionam, mudando cena,
> enquadramento e abertura, para eu testar sem perder o que deu certo."

**Roteiro de VSL calibrado por consciência:**
> "Persona: [resumo]. Nível de consciência: [1–5]. Sofisticação do
> mercado: [1–5]. Escreva o roteiro de uma VSL que começa no nível de
> consciência indicado e conduz até a compra, passando pelos 5 componentes
> da oferta (transformação, mecanismo, ancoragem, empilhamento, inversão
> de risco)."

> Regra fixa das skills: injetar material real (página minerada, pesquisa
> de objeção) nos placeholders. Prompt sem material vira criativo genérico.

---

## 5.1 Autenticidade: IA pra validar, humano pra escalar

A Meta **detecta criativo de IA** (voz de IA tem frequência constante; rosto
"de IA" denuncia). Criativo obviamente de IA tende a ser reprovado, a
performar pior e a atrair **público de baixa qualidade** (ver
`algoritmo-meta.md`, §5). Então:

- **Validar rápido / volume** → IA serve (copy + TTS + vídeo, como no
  `playbook-validacao-24h.md`).
- **Escalar** → humanizar: voz e rosto reais, ou pelo menos criativo que
  não grite "IA". Ganha por mérito, não por disfarce.

## 5.2 Pipeline rápido de criativo (para volume)

Linha de produção enxuta pra gerar muitos criativos:
1. **Copy** com hook de curiosidade (IA), uma por criativo.
2. **Narração** por TTS (com a ressalva de autenticidade acima).
3. **Vídeo de fundo** — **próprio, licenciado ou gerado por IA**. Nunca
   ripar vídeo de criadores (direito autoral).
4. **Edição**: cortes no tamanho do áudio, som do fundo desativado,
   legenda (ex.: uma palavra).

**Nomeação (entregável é veículo).** O produto entregue é só o veículo —
o criativo vende a **transformação**, não o artefato. "20 mapas mentais" é
veículo; "Kit Revisão Rápida" é oferta. Nomear pelo **formato** ("PDF",
"apostila") **commoditiza e derruba o valor percebido** — vale na capa, na copy
e no criativo. (Ver `construcao-de-oferta.md`, 3.1/3.2.)

**Capa não é enfeite (topo de funil).** A capa do entregável aparece no criativo
e na página — capa crua / IA fraca **não atrai**. Gerar em **modelo bom**, com
prompt **atmosférico neutro** reutilizável nos dois lugares (ver `entregavel.md`
§4 e `geracao-de-imagem.md`).

## 6. Checklist de criativo

- [ ] Modelei o que já funciona no nicho (não inventei do zero)?
- [ ] Recriei (não subi rip cru do concorrente)?
- [ ] Estou produzindo em volume e com constância (não 2–3 avulsos)?
- [ ] Variei formatos (curiosidade, avatar, prova, depoimento, vídeo)?
- [ ] Os ângulos saíram da pesquisa de objeção (palavras da persona)?
- [ ] Fugi do "panfletão" que grita preço?
- [ ] Título/nota factível, CTA definido, aprimoramentos desativados?
- [ ] Testando vídeo onde o concorrente só usa imagem?

---

*Encaixa com: construcao-de-oferta.md (persona, componentes),
trafego-e-campanhas.md (estrutura de teste), clonagem-de-oferta.md
(referência de mercado), geracao-de-imagem.md (gerar via conector ou spec),
entregavel.md (capa/tangibilização), diagnostico-de-metricas.md (ângulo vencedor).*
