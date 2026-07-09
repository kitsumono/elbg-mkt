# ELBG-Mkt — Identidade visual & regras sempre-on

Este arquivo carrega em **toda sessão** — por isso é curto de propósito. Guarda
os **defaults visuais do sistema** e as **regras sempre-on**. O detalhe mora nos
módulos linkados (abre só quando precisar — protocolo de carregamento enxuto do
`LEIA-ME.md`).

## Identidade visual (defaults do sistema)

Valem quando o projeto **não** define a própria. A **marca do cliente
sobrescreve** via `_projeto/identidade-visual.md` (scaffold em
`templates/identidade-visual.md`); na falta dele, herdar o que der do
`_projeto/briefing-oferta.md` e cair nestes defaults.

- **Estilo:** fotográfico/realista, limpo, clima **atmosférico neutro**
  (reutilizável entre página, entregável e criativo). Nunca pedir texto
  sobreposto no prompt de imagem — o texto entra na edição.
- **Paleta:** definida por projeto (tons da marca). Default: neutros/pastéis com
  uma cor de destaque — hex no `identidade-visual.md`.
- **Proporções por posicionamento:** feed 1:1 · feed vertical 4:5 · stories/reels
  9:16 · hero de página / wide 16:9 · capa de entregável A4 (retrato).
- **Modelo preferido:** o de maior qualidade fotográfica disponível no gerador em
  uso (no Higgsfield, o modelo top). Registrar o escolhido no `identidade-visual.md`.

## Conector de imagem (opcional, desacoplado)

Geração de imagem é **camada plugável**, nunca dependência. Se o **MCP do
Higgsfield** (`https://mcp.higgsfield.ai/mcp`) estiver conectado, as skills geram
a imagem; se não, entregam o **spec do criativo** pronto pra você gerar onde
quiser. Detecção e contrato: `conhecimento/geracao-de-imagem.md`. Conectar é
passo seu (connector settings / `claude mcp`) — o sistema roda sem.

## Regras visuais sempre-on

- **Página de vendas = mobile-first, responsiva.** A maioria do tráfego é mobile
  — toda página gerada nasce responsiva (uma coluna, botão grande, imagem leve).
  (`funis-de-venda.md` §7)
- **Nomear por veículo/transformação, nunca pelo formato.** "Guia/Método", nunca
  "PDF/apostila" — vale capa, copy e criativo (formato commoditiza).
  (`entregavel.md` §1, `criativos.md` §5.2)
- **Capa/entregável nunca cru.** Capa é ativo de topo de funil (aparece na página
  e no criativo): gerar em modelo bom, nunca subir IA fraca. (`entregavel.md` §4)
- **Bônus com vantagem exposta (value stack visual):** cada bônus com valor
  ancorado + riscado + "grátis hoje" → total riscado → preço. Bônus listado cru
  não gera vantagem. (`funis-de-venda.md` §7)

---
*Defaults do sistema. O que é do projeto vive em `_projeto/`; a teoria, em
`conhecimento/`; as ações, em `.claude/skills/`.*
