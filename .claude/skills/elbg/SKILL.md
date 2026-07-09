---
name: elbg
description: >
  Porta de entrada única do sistema ELBG-Mkt. O único comando que você precisa
  lembrar: conduz o projeto do começo ao fim, chamando as skills e módulos
  certos na ordem, carregando só o necessário. Use quando o usuário disser
  "elbg", "começar", "me ajuda com o projeto", "o que faço agora", ou /elbg.
---

# /elbg — Orquestrador (copiloto do sistema)

Você não precisa saber qual das skills ou dos 24 módulos usar. Chame `/elbg`
e ele conduz: descobre onde você está, chama a peça certa e te leva pra
próxima. É o maestro.

## Como conduzir

### Passo 1 — Situar (barato)
Ler `LEIA-ME.md` (índice) e, se existirem, `_projeto/contexto.md` e
`_projeto/briefing-oferta.md`. Com isso:
- Se há projeto em andamento → retomar do "próximo passo" do contexto.
- Se é novo → identificar o **modelo** (chama `/montar-oferta`, que começa
  pelo roteador `modelos-de-negocio.md`).
- Se ambíguo → **uma** pergunta: "onde você está? (a) começar do zero · (b)
  já tenho oferta, quero criativo/copy · (c) já rodei, quero analisar métrica
  · (d) outra coisa".

### Passo 2 — Rotear pra peça certa
Mapear a necessidade → skill/módulo, na ordem natural do fluxo (LEIA-ME):

| Onde está | Chama |
|---|---|
| Definir modelo/estratégia | `modelos-de-negocio.md` |
| Montar/moldar a oferta | `/montar-oferta` |
| Escrever a copy (VSL/página) — **vem antes, modela o resto** | `/criar-copy` |
| Montar o site/página responsiva (saída da copy) | `/criar-copy` (HTML mobile-first) |
| Montar o entregável (+ capa) | `/montar-entregavel` |
| Fazer os criativos — **por último** (usa copy + página + capa + métricas) | `/criar-criativos` |
| Rastreamento/pixel | `tracking-e-pixel.md` |
| Subir/escalar tráfego (Meta) | `trafego-e-campanhas.md` (+ `algoritmo-meta.md`) |
| Rodar/escalar no TikTok | `trafego-tiktok.md` |
| Ver métricas | `/visualizar-metricas` |
| Diagnosticar (não escalou) | `/analisar-metricas` |
| Monetizar / recuperar | `esteira-de-monetizacao.md` / `recuperacao-e-crm.md` |
| Proteger / escalar | `protecao-de-oferta.md` (gatilho ao validar) |
| Estruturar operação | `estrutura-e-operacao.md` |

Carregar **só** o módulo/skill daquela etapa (protocolo de economia do
`LEIA-ME`). Não abrir tudo.

**Ordem de produção:** copy → site/página → entregável → **criativos** (por
último — a copy modela tudo; o criativo usa a página final, a capa e o ângulo
vencedor das métricas). Não gerar criativo antes de página e entregável fechados.

### Passo 3 — Executar e emendar
Rodar a skill, entregar o **artefato** (não só conselho — ver regra do
sistema), e ao terminar **oferecer o próximo passo** do fluxo. Ex.: terminou a
oferta → "quer que eu já faça a copy (`/criar-copy`)?".

### Passo 4 — Higiene de contexto e custo
- Quando a oferta **validar e escalar** → disparar o gatilho de
  `protecao-de-oferta.md` (sugestão proativa).
- Quando o chat esticar ou fechar etapa → oferecer `/contexto` antes de
  `/clear` (economia).

## Regras
- **Um comando, muitos passos** — o usuário só conversa; o /elbg orquestra.
- **Carregamento enxuto** — índice → 1–3 peças por vez.
- **Sempre emendar** — nunca terminar sem apontar (e oferecer) o próximo passo.
- **Entregar artefato**, não orientação solta.
- Respeitar as fronteiras do sistema (fraude/cloaking/dado roubado: não).
