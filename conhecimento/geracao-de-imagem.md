# Geração de Imagem — Conector plugável — Módulo

> Módulo de conhecimento do ELBG-Mkt.
> Define como o sistema gera imagem de criativo/capa **de forma desacoplada**:
> com um conector (MCP) ligado, gera; sem conector, entrega o **spec** pronto. O
> cérebro é o sistema (contexto + métricas + identidade visual); o gerador é só
> o executor.
> Pares: `criativos.md` (o que gerar e por quê), `entregavel.md` (capa/
> atmosféricas), `CLAUDE.md` (identidade visual e defaults),
> `construcao-de-oferta.md` (contexto que educa o prompt).

---

## 0. Princípio: cérebro no sistema, gerador plugável

A inteligência do criativo — ângulo vencedor (das métricas), marca, oferta,
identidade visual — é do **sistema**. O gerador de imagem (Higgsfield ou
qualquer outro) é **executor intercambiável**. Por isso a integração é
**opcional e desacoplada**: nada no fluxo depende de um gerador específico estar
ligado.

Mesmo padrão dos conectores de dado (Meta/checkout no `LEIA-ME`, §Conectores):
**ligado → usa; desligado → modo manual, sem travar.**

---

## 1. Detecção do conector

Antes de gerar, a skill verifica se há um **MCP de imagem conectado** no
ambiente:

- Procurar, na lista de ferramentas disponíveis, alguma cujo nome contenha
  **`higgsfield`** (ex.: `mcp__higgsfield__...`) — ou outro gerador de imagem
  equivalente.
- **Achou** → **Modo A (geração automática)**.
- **Não achou** → **Modo B (entrega de spec)**.

A detecção é em **tempo de execução**, a cada rodada — plugar/desplugar não
quebra nada.

---

## 2. Modo A — geração automática (conector ligado)

1. Montar o prompt final (seção 4) a partir de marca + oferta + ângulo vencedor
   + identidade visual.
2. **Apresentar os prompts/specs pro usuário e só gerar após aprovação** — o
   portão interativo vale **mesmo com o conector ligado**. Nunca gerar às cegas.
3. Chamar a ferramenta de geração do Higgsfield com prompt, proporção e modelo
   (ver identidade visual no `CLAUDE.md` / `_projeto/identidade-visual.md`).
4. Coletar os links/arquivos e devolver **lado a lado com cada conceito**
   (imagem ↔ ângulo/hook).
5. **Degradação:** se a chamada falhar (erro, limite, timeout), cair pro **Modo
   B** entregando o spec — avisar em uma linha, não travar.

---

## 3. Modo B — spec do criativo (sem conector)

Entregar, por conceito, um **bloco de spec** pronto pra colar em qualquer
gerador:

```
Spec do criativo — [conceito/ângulo]
- Prompt final:  [texto pronto, sem pedir texto sobreposto na imagem]
- Modelo sugerido: [ex.: Higgsfield {modelo top} / SDXL / Midjourney]
- Proporção:     [1:1 / 4:5 / 9:16 / 16:9 / A4] (pelo posicionamento)
- Notas de estilo: [paleta hex, clima, luz, composição, referência]
- Evitar:        [texto na imagem, cara "de IA", cores fora da paleta]
- (opcional) Seed / negativos / imagem de referência
```

É o **mesmo conteúdo** que o Modo A consome — só muda quem aperta o botão.

---

## 4. Montagem do prompt (o que o sistema injeta)

Prompt = **marca + oferta + ângulo vencedor (métricas) + identidade visual**.
Regra fixa (herdada de `criativos.md` §5): **injetar material real** — nada de
prompt genérico. Nunca pedir texto sobreposto no prompt (o texto entra na edição
do criativo). Proporção e modelo saem do posicionamento + identidade visual.

---

## 5. Reuso: criativo, capa e página no mesmo motor

O mesmo gerador serve a três pontos, com prompts **atmosféricos neutros**
(reutilizáveis):

- **Criativo** — cena do ângulo.
- **Capa do entregável** — ativo de topo de funil (`entregavel.md` §4), nunca crua.
- **Imagens atmosféricas da página** (hero, seções) — clima da oferta.

Gerar a base neutra **uma vez** e derivar — economiza e mantém consistência
visual entre página, entregável e anúncio.

---

## 6. Setup (opcional — passo do usuário)

O sistema **roda sem** conector. Pra ligar o Higgsfield:

- Endpoint MCP: `https://mcp.higgsfield.ai/mcp`.
- Conectar via connector settings (claude.ai) ou `claude mcp` (Claude Code) —
  fora do markdown, é ação sua.
- Ligou → as skills detectam e passam pro Modo A automaticamente. Desligou →
  voltam pro Modo B. Sem reconfigurar nada no sistema.

---

## 7. Checklist

- [ ] Detectei o conector antes de gerar (sem **assumir** que existe)?
- [ ] Apresentei specs/prompts e **só gerei após aprovação**?
- [ ] Prompt tem marca + oferta + ângulo vencedor + identidade visual (material real)?
- [ ] Proporção e modelo pelo posicionamento e pela identidade?
- [ ] Sem texto sobreposto no prompt?
- [ ] Se o conector falhou, degradei pro spec **sem travar**?

---

*Encaixa com: criativos.md (conceitos/ângulos), entregavel.md (capa/atmosféricas),
CLAUDE.md (identidade visual, conector), construcao-de-oferta.md (contexto que
educa o prompt), analisar-metricas (ângulo vencedor que alimenta o prompt).*
