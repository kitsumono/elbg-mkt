---
name: contexto
description: >
  Salva um checkpoint enxuto do estado do projeto em _projeto/contexto.md pra
  você poder dar /clear (ou abrir um chat novo) e retomar do ponto exato
  gastando pouco crédito — sem arrastar o histórico inteiro. Use quando o
  chat estiver ficando longo, ao terminar uma etapa, antes de limpar o
  contexto, ou com /contexto (salvar) e /contexto retomar (recarregar).
---

# /contexto — Checkpoint de contexto (economia de crédito)

Crédito se gasta com o que está **no contexto**. Numa sessão longa, o
histórico inteiro pesa a cada turno. Esta skill resolve isso: salva um
**checkpoint curto** do estado do projeto num arquivo, pra você **/clear** e
retomar num chat novo lendo só o essencial (índice + checkpoint + 1–3
módulos). É o mesmo padrão de "salva contexto → limpa → continua".

## Dois modos

**`/contexto` (salvar)** — snapshot do estado atual em `_projeto/contexto.md`.
**`/contexto retomar`** — carrega o checkpoint e volta ao ponto (início de um
chat novo).

## Salvar — o que capturar (curto!)

Escrever/atualizar `_projeto/contexto.md` no template abaixo. **Regra de
ouro: é checkpoint, não diário.** Frases curtas, só o que o próximo turno
precisa pra continuar. Se ficar longo, você perdeu o ponto (e o crédito que
queria economizar). Sobrescreve o arquivo — não vira log infinito.

```markdown
# Contexto do Projeto — [nome]

**Atualizado:** [YYYY-MM-DD HH:MM]
**Modelo:** [low ticket | high ticket | SaaS | ecom | serviço]
**Fase no fluxo:** [ex.: validando front / montando esteira / escalando]

## Decisões firmadas
- [decisão curta]
- ...

## Aberto / pendente
- [ ] [pendência ou lacuna]
- ...

## Próximo passo
[a próxima ação concreta, em uma linha]

## Módulos ativos (carregar ao retomar)
- conhecimento/[modulo].md — [por quê, 3 palavras]
- ...
```

Mostrar o checkpoint pro usuário e confirmar. Depois, avisar:
> "Salvo. Pode dar **/clear** ou abrir um chat novo e mandar **/contexto
> retomar** que eu continuo daqui — carregando só o índice, este checkpoint e
> os módulos ativos."

## Retomar — o protocolo enxuto

Num chat novo, ao receber `/contexto retomar` (ou ao ver que existe
`_projeto/contexto.md`):
1. Ler `LEIA-ME.md` (pequeno) + `_projeto/contexto.md` + o `briefing-oferta.md`
   se precisar do detalhe do projeto.
2. Carregar **apenas os módulos listados em "Módulos ativos"** — não o sistema
   inteiro.
3. Retomar do "Próximo passo". Não re-explicar o que já foi feito.

## Regras

- **Curto e sobrescrito.** Checkpoint enxuto; não acumula histórico.
- **Nomear os módulos ativos** — é isso que faz a retomada ser barata (carrega
  1–3, não 19).
- **Sugestão proativa:** quando a conversa esticar ou uma etapa fechar, o
  sistema deve **oferecer** rodar `/contexto` antes de `/clear`, pra não
  perder o ponto nem gastar crédito à toa.
- Atualiza o `briefing-oferta.md` se algo estrutural mudou; o `contexto.md` é
  só o estado de trabalho volátil (onde parou), não a espinha do projeto.
