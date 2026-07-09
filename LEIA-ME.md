# ELBG-Mkt — Sistema de Marketing

**O que é:** um sistema completo de marketing. Junta num lugar só as
estruturas que funcionam — oferta, persuasão, funil, criativo, conta de
anúncio, tráfego, monetização, UX de produto, validação e diagnóstico — já
padronizadas e prontas pra serem aceleradas com IA. Serve pra **qualquer
modelo**: low ticket, high ticket, SaaS/app, e-commerce e serviço. Não força
uma tática só — ele **identifica o melhor jogo pra cada caso** (ver
`modelos-de-negocio.md`) e aplica a estratégia certa. Do zero de uma oferta
até a estruturação de uma operação com várias ofertas.

**Pra que serve:** parar de reinventar a roda a cada projeto. Você pluga o
ELBG-Mkt no projeto, responde a entrevista, e o sistema te guia pela sua
necessidade — com o conhecimento consolidado servindo de base pra cada
decisão.

---

## Como o sistema é montado (2 camadas)

- **`conhecimento/` — a teoria fixa.** Não muda de projeto pra projeto. É o
  "como pensar" de cada âmbito do marketing. São os módulos listados abaixo.
- **`_projeto/` — a camada viva.** Nasce vazia e guarda o que é do SEU
  projeto: `briefing-oferta.md` (a espinha, feita pela `/montar-oferta`),
  `contexto.md` (checkpoint de onde você parou, feito pela `/contexto`) e os
  artefatos gerados (copy, criativos, entregável).
- **`templates/` — esqueletos de partida (andaime, não gabarito).** Roteiro de
  VSL, estrutura de página, matriz de criativos, teste de esteira, briefing.
  Garantem o piso (não esquecer o essencial) e ganham velocidade — mas cada um
  marca o que é **princípio** (mantém) vs **convenção** (quebra quando o
  ângulo/mecanismo pedir). A criatividade mora no ângulo/história/hook, não na
  estrutura.
- **`.claude/skills/` — as ações (entregam artefato, não só conselho).**
  `elbg` (orquestrador — a porta de entrada), `montar-oferta`,
  `criar-copy`, `criar-criativos`, `montar-entregavel`, `analisar-metricas`,
  `visualizar-metricas`, `contexto`.
- **Conectores (MCP) — opcional, você conecta.** Se você ligar um MCP (Meta
  Marketing API, plataforma de checkout), as skills que leem dados
  (`visualizar-metricas`, `analisar-metricas`) usam ele automaticamente pra
  puxar métricas ao vivo. E, pra **imagem**, se você ligar o MCP do **Higgsfield**
  (`https://mcp.higgsfield.ai/mcp`), a `criar-criativos` e a `montar-entregavel`
  **geram** as imagens; sem ele, entregam o **spec** pronto pra gerar onde quiser
  (ver `geracao-de-imagem.md`). Sem conector, tudo roda no modo export/colar/spec
  — nada trava. Conectar é um passo seu, fora do markdown.

As skills leem as camadas: a teoria pra saber pensar, o `_projeto/` pra saber
sobre o quê, os `templates/` pra formatar. É isso que faz o sistema **se
moldar** ao projeto em vez de impor um molde.

---

## A voz do sistema

Direta, sem corporativês, sem encher de ressalva — no tom de quem roda de
verdade. Mas com uma regra que os marketeiros não seguem: **tira a falácia.**
Onde o mercado repete hype (escassez falsa, "mais retenção é sempre melhor",
survivorship bias), o sistema marca como falácia e explica o que é real.
Descontraído no tom, rigoroso no conteúdo.

---

## Protocolo de economia de crédito (carregamento enxuto)

Crédito se gasta com o que entra no **contexto**. O sistema é desenhado pra
carregar o **mínimo**: nunca leia os 19 módulos de uma vez. A disciplina:

1. **Índice primeiro.** Leia este `LEIA-ME` (é pequeno) e use o **guia por
   necessidade** + o **mapa** (uma linha por módulo) pra decidir o que abrir.
2. **Só o que a tarefa pede.** Carregue **1–3 módulos** relevantes — não o
   sistema todo. Não abra os "pares" em cascata a menos que a tarefa precise.
3. **Uma tarefa por sessão.** Assuntos não relacionados → `/clear` ou chat
   novo, pra não arrastar módulos antigos pesando em cada turno.
4. **Checkpoint em vez de histórico.** Sessão longa ou etapa fechada → rode
   **`/contexto`** (salva o estado enxuto em `_projeto/contexto.md`), depois
   **`/clear`** ou chat novo, e retome com **`/contexto retomar`** — que
   recarrega só o índice, o checkpoint e os "módulos ativos". Isso troca o
   custo do histórico inteiro por um arquivinho curto.

**Sugestão proativa:** quando a conversa esticar ou uma etapa terminar, o
sistema **oferece** rodar `/contexto` antes de limpar — pra você não perder o
ponto nem gastar crédito à toa.

> Regra de custo, em uma linha: **índice → 1–3 módulos → checkpoint → clear.**
> Usado assim, o sistema é barato de rodar mesmo sendo grande.

---

## Guia por necessidade (comece aqui)

> **Atalho:** na dúvida, chame **`/elbg`** — o orquestrador conduz o projeto
> do começo ao fim, chamando a peça certa na ordem. É o único comando que você
> precisa lembrar. A tabela abaixo é pra quando você quiser ir direto.

Ache sua situação. Vá pro que ela aponta.

| Sua situação agora | Vá para |
|---|---|
| Chat longo / quero economizar crédito | **`/contexto`** → salva, aí `/clear` |
| Não sei qual modelo/estratégia pro meu caso | **`modelos-de-negocio.md`** (o roteador) |
| Vou começar um projeto / não sei por onde | **`/montar-oferta`** (entrevista) → gera o briefing |
| Vou criar uma oferta do zero | `construcao-de-oferta.md` + `persuasao-e-copy.md` |
| Vou escrever a VSL / o roteiro / a copy | **`/criar-copy`** |
| Vou clonar/modelar uma oferta que já roda | `clonagem-de-oferta.md` |
| Quero sair do zero até rodar, rápido e barato | `playbook-validacao-24h.md` |
| Preciso escolher o funil / montar a página | `funis-de-venda.md` |
| Vou fazer os criativos (por último — depois de site + entregável) | **`/criar-criativos`** |
| Gerar as imagens (criativo/capa) ou pegar o spec | `geracao-de-imagem.md` (Higgsfield opcional) |
| Vou montar o entregável do cliente (PDF/SaaS/curso…) | **`/montar-entregavel`** |
| Minha conta não gasta / não aprova / não escala | `algoritmo-meta.md` |
| Configurar rastreamento (pixel / CAPI / atribuição) | `tracking-e-pixel.md` |
| Ver/monitorar métricas num painel só | **`/visualizar-metricas`** |
| Recuperar venda (checkout/pix/boleto) ou chargeback | `recuperacao-e-crm.md` |
| Vou subir / escalar campanha (Meta) | `trafego-e-campanhas.md` |
| Vou rodar / escalar no TikTok Ads | `trafego-tiktok.md` |
| Vendi — e agora? Quero mais lucro por cliente | `esteira-de-monetizacao.md` |
| Quero surfar tendência/sazonalidade (timing) | `tendencias-e-sazonalidade.md` |
| Rodou e não escalou — o que os números dizem? | `/analisar-metricas` → `diagnostico-de-metricas.md` |
| Minha oferta escalou / quero proteger de clones | `protecao-de-oferta.md` |
| Quero persuadir/vender melhor (copy ou consultivo) | `persuasao-e-copy.md` |
| Tenho/quero audiência, marca pessoal ou high ticket | `conteudo-e-marca.md` |
| Faço SaaS/app/produto (onboarding, retenção, preço) | `ux-e-produto.md` |
| Preciso proteger meu SaaS (segurança) | `saas-seguranca.md` |
| Quero os gatilhos mentais pra copy | `gatilhos-mentais.md` |
| Vou estruturar a empresa / operação / time | `estrutura-e-operacao.md` |

---

## O fluxo completo (a ordem natural de um projeto)

```
0. Escolher o modelo     → modelos-de-negocio (low/high/SaaS/ecom/serviço)
1. /montar-oferta        → entrevista molda o projeto (_projeto/briefing)
2. Pesquisa + Oferta     → construcao-de-oferta + persuasao-e-copy
   (ou Clonagem)         → clonagem-de-oferta (modelar o que já roda)
3. Copy + Página (site)  → /criar-copy (a copy modela tudo; página mobile-first)
4. Entregável (+ capa)   → /montar-entregavel (formato pelo contexto)
5. Criativos             → /criar-criativos (POR ÚLTIMO: usa a página final, a
                           capa e o ângulo vencedor das métricas)
6. Conta saudável        → algoritmo-meta (antes de gastar)
7. Subir campanha        → trafego-e-campanhas
8. Validar (24h)         → playbook-validacao-24h
9. Diagnosticar          → /analisar-metricas (por que não escalou)
10. Monetizar            → esteira-de-monetizacao (upsell/downsell/escada)
11. Escalar              → trafego (baiana/bidcap) + criativos (volume)
                           + protecao-de-oferta (blindar contra clones)
12. Estruturar operação  → estrutura-e-operacao (processo, time, constância)
```

Não é lei — é o caminho padrão. O `playbook-validacao-24h.md` é o atalho que
amarra os passos 2–8 na prática, pra sair do zero até o primeiro dado.

---

## Mapa dos módulos (`conhecimento/`)

- **`modelos-de-negocio.md`** — o roteador. Identifica o modelo (low ticket,
  high ticket, SaaS, e-commerce, serviço) e aponta a estratégia, a métrica
  que manda e a stack de módulos de cada jogo. Comece por ele.
- **`construcao-de-oferta.md`** — o motor. A oferta como troca (desejo, valor,
  risco), os 5 componentes, os 3 pilares de pesquisa (persona, consciência,
  sofisticação), arquitetura de preço, métrica e prompts. Tudo se apoia aqui.
- **`persuasao-e-copy.md`** — a camada humana. Vendedor como educador,
  pergunta vs afirmação, objeção, o "não" como resposta, escassez/urgência
  (sem falácia), storytelling. Copy nasce daqui.
- **`gatilhos-mentais.md`** — o catálogo aplicado da persuasão: escassez,
  urgência, autoridade, prova social, prova, especificidade, história,
  reciprocidade — com a versão honesta de cada um. Ferramenta de copy.
- **`vsl-e-copy.md`** — o mecanismo de venda: as 3 vendas da VSL (conteúdo →
  esperança → valor), a estrutura em blocos (universal, à la RMBC), copy
  simples/específica e presell/advertorial.
- **`clonagem-de-oferta.md`** — modelar oferta validada pra levantar caixa:
  mineração, arbitragem de preço, os 5 erros que travam escala, IP.
- **`funis-de-venda.md`** — os 6 funis (quiz, VSL, página, influenciador,
  ascensão, WhatsApp), quando usar cada um, estrutura de página em 10 seções.
- **`criativos.md`** — criativo vencedor = modelar o que funciona; anatomia
  (ângulo/formato/hook/body/CTA), variação de hook, formatos, prompts de IA.
- **`entregavel.md`** — execução do entregável: o "layout executor" (4
  elementos), specs de diagramação, geração por IA e tangibilização. Como
  gerar o melhor entregável possível ao clonar/criar uma oferta.
- **`geracao-de-imagem.md`** — o conector de imagem **plugável**: com o MCP
  (Higgsfield) ligado, gera; sem ele, entrega o **spec do criativo**. Cérebro no
  sistema, gerador intercambiável. Serve `criar-criativos` e a capa do entregável.
- **`algoritmo-meta.md`** — como a IA da Meta decide quem escala: camadas,
  trust tier, entity ID, saúde/aquecimento de conta. Inclui a fronteira das
  técnicas cinzas (o que são, o risco — sem manual de fraude).
- **`trafego-e-campanhas.md`** — BIDCAP, CBO, escala baiana, estrutura de
  conjuntos, fluxo teste → escala (subir 30%/dia, nunca dobrar). É o núcleo
  Meta.
- **`trafego-tiktok.md`** — a fonte TikTok (pouco explorada, otimiza rápido):
  Smart / CBO / ABO, aquecimento de conta, validação (valide antes em outra
  fonte), escala, CVR/avatar/precel — e a fronteira de contingência (farm/
  cloaker = conceito e risco, não manual).
- **`esteira-de-monetizacao.md`** — o lucro do MESMO cliente: upsell (3
  formatos + teste), downsell, cross-sell, order bump, escada de ascensão.
- **`diagnostico-de-metricas.md`** — cérebro da análise (skill
  `/analisar-metricas`): árvore criativo → página → checkout → unit economics
  → entrega. IC como métrica-chave.
- **`tracking-e-pixel.md`** — o rastreamento que faz o algoritmo otimizar e o
  diagnóstico funcionar: pixel, CAPI (server-side), atribuição, UTM e ler os
  dados certos. Base da skill `/visualizar-metricas`.
- **`recuperacao-e-crm.md`** — o dinheiro que vaza depois do "comprar":
  checkout abandonado, pix/boleto não pago e chargeback. Venda sem anúncio;
  15%+ da receita.
- **`tendencias-e-sazonalidade.md`** — timing de mercado: antecipar tendências
  (surfar formato novo fura a bolha de sofisticação), calendário de ofertas
  sazonais e newsjacking honesto (sem disparo/spam nem desinformação).
- **`playbook-validacao-24h.md`** — o passo a passo prático (minerar →
  modelar → criar criativos → subir → analisar) do zero ao primeiro dado.
- **`protecao-de-oferta.md`** — a defesa. Quando a oferta escala e vira
  alvo: volume/evolução (sempre) + ocultar o criativo vencedor da Ad Library
  (opcional, com riscos). O sistema sugere isso proativamente ao escalar.
- **`estrutura-e-operacao.md`** — a virada de tática pra negócio: cadência de
  teste de criativo, esteira, delegação/time, constância como métrica,
  top-100 clientes, sociedade e mental. O que multiplica o lucro sem mudar a
  tática, só o processo.
- **`conteudo-e-marca.md`** — o jogo **orgânico / high ticket** (coach,
  consultor): pesquisa de audiência, funil simples, YouTube e regra das 7h,
  know-like-trust, reels vs stories, curso grátis, webinar e "vendem VOCÊ,
  não seu produto". O complemento orgânico do núcleo pago.
- **`ux-e-produto.md`** — o jogo do **produto/SaaS/app**: 6 princípios de
  psicologia (defaults, goal-gradient, reciprocidade, endowment, aversão à
  perda, contraste) pra onboarding, ativação, retenção e página de preço.
- **`saas-seguranca.md`** — construir e **proteger** um SaaS: vulnerabilidades
  comuns (injeção, XSS, IDOR/lógica de negócio, supply chain) e as 10 medidas
  essenciais. Pré-requisito pra vender e escalar SaaS.

---

## Regras do sistema

- **Nada de invenção pra preencher lacuna.** Se a pesquisa não cobre, marca
  como lacuna e busca o dado. IA acelera pesquisa, não substitui critério.
- **Sempre injetar material real** (comentários, avaliações, formulário,
  página minerada) nos prompts. Prompt sem material vira genérico.
- **Decisão de matar/manter/escalar é de dado, não de humor** — contra o
  critério de vitória definido no briefing.
- **Módulo cruza com módulo.** Cada arquivo aponta pros pares. Não reescreve
  o que já existe em outro — referencia.
- **Skills entregam artefato, não conselho.** `/criar-copy` cospe a copy
  escrita; `/criar-criativos`, a matriz + prompts; `/montar-entregavel`, o
  entregável. O conhecimento vira output salvo em `_projeto/`, não orientação
  solta.
- **`/elbg` é a porta.** Na dúvida, o orquestrador conduz e sempre emenda o
  próximo passo — o usuário só conversa.
- **Fronteira de fraude:** aquecer conta e entender o algoritmo, sim; burlar
  a revisão da Meta (cloaking, esconder conteúdo do revisor) não vira manual
  — conceito e risco, não execução.
- **Sugestões proativas.** O sistema não espera ser perguntado em momentos-
  chave. Quando a oferta **valida e começa a escalar**, ele sugere
  **proteger a oferta** contra clonagem (`protecao-de-oferta.md`) —
  começando pela camada base (volume/evolução) e oferecendo a ocultação da
  biblioteca como opcional, com os riscos na mesa.

---

*Estado: ELBG-Mkt v1 — 24 módulos + 8 skills (`elbg` orquestrador,
`montar-oferta`, `criar-copy`, `criar-criativos`, `montar-entregavel`,
`analisar-metricas`, `visualizar-metricas`, `contexto`) + `templates/` +
`CLAUDE.md` (identidade visual e regras sempre-on). Um comando conduz tudo
(`/elbg`, na ordem copy → site → entregável → criativos), skills entregam
artefato pronto, carregamento enxuto pra rodar barato, e pronto pra conector de
dados (Meta/checkout) **e de imagem** (Higgsfield) quando você ligar. Cobre a jornada inteira em todos os modelos (low ticket, high ticket,
SaaS, e-commerce, serviço). Sistema vivo: novo conteúdo entra como módulo novo
ou aprofunda um existente — tira a falácia, mantém a fronteira, cruza os pares.*
