# ELBG-Mkt

Sistema de marketing digital para rodar dentro do Claude Code / Claude —
consolida as estruturas que funcionam (oferta, persuasão, copy/VSL, funil,
criativo, tráfego, tracking, monetização, recuperação, UX de produto,
segurança de SaaS, operação) em módulos padronizados, com skills que entregam
artefato pronto.

Serve pra **qualquer modelo**: low ticket, high ticket, SaaS, e-commerce e
serviço — e identifica o melhor jogo pra cada caso.

## Começar

Abra o **[`LEIA-ME.md`](LEIA-ME.md)** — é o índice do sistema (guia por
necessidade + fluxo + mapa dos módulos).

Ou, dentro do Claude Code, chame **`/elbg`**: o orquestrador conduz o projeto
do começo ao fim.

## Estrutura

```
LEIA-ME.md         → índice + guia por necessidade (comece aqui)
CLAUDE.md          → identidade visual + regras sempre-on (carrega toda sessão)
conhecimento/      → a teoria (24 módulos), o "como pensar"
templates/         → esqueletos de partida (andaime, não gabarito)
.claude/skills/    → as ações (9 skills) — entregam artefato pronto
_projeto/          → a camada viva, preenchida por projeto
```

## Skills

`elbg` (orquestrador) · `montar-oferta` · `criar-copy` · `criar-criativos` ·
`montar-entregavel` · `analisar-metricas` · `visualizar-metricas` · `contexto`

Utilitária (fora do fluxo do `/elbg`): `llm-council` — conselho crítico
anti-bajulação, chamado sob demanda (`/llm-council`).

## Princípios

Direto e sem hype — **tira a falácia**. Carregamento enxuto pra rodar barato
(índice → 1–3 módulos → checkpoint → clear). Pronto pra conector de dados
(MCP/checkout) **e de imagem** (Higgsfield, opcional e desacoplado) quando você
ligar. Fronteiras respeitadas (nada de fraude/cloaking/dado roubado
como manual).

## Origem

Conhecimento destilado e reorganizado a partir de conteúdo de marketing
(transcrições de vídeos), reescrito em módulos próprios. Uso pessoal por ora —
construído como sistema autônomo e portátil (integrações opcionais e
desacopladas, defaults do sistema separados do que é de cada projeto), o que
deixa a porta aberta pra uma eventual distribuição no futuro.
