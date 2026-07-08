# Tracking e Pixel — Módulo

> O rastreamento é o que faz o algoritmo otimizar e o diagnóstico funcionar.
> Dado errado = otimização cega + veredito errado. O sistema assumia que o
> tracking existia; este módulo monta ele.
> Pares: `diagnostico-de-metricas.md` (lê os dados), `trafego-e-campanhas.md`
> (a campanha), `algoritmo-meta.md` (a conta).

> **Aviso de validade:** nomes de menu e regras (iOS, privacidade, APIs)
> mudam. O raciocínio (por que rastrear server-side, por que deduplicar)
> envelhece menos que o passo a passo.

---

## 0. Por que isso é vital

Sem evento de conversão rastreado, a Meta **não otimiza** (ela precisa saber
quem comprou pra achar mais gente parecida) e você **analisa no escuro**. Os
dois pilares do sistema (escala e diagnóstico) dependem disso. Rastrear certo
é pré-requisito, não detalhe.

---

## 1. Pixel — e por que ele sozinho não basta

O **pixel** é um script no seu site/página que captura ações do visitante
(ver página, iniciar checkout, comprar) e manda pra Meta. Problema: o pixel
roda no **navegador**, então ele **perde dados**:
- **Bloqueadores de anúncio** barram o script.
- **iOS 14+** e restrições de privacidade da Apple cortam o rastreamento.
- Falhas de carregamento, navegador, cookie.

Resultado: parte das conversões não é atribuída → a Meta otimiza com dado
incompleto → você paga mais caro e enxerga métrica pior do que a real.

## 2. CAPI — Conversions API (o server-side)

A **CAPI (API de Conversões)** resolve o furo do pixel: é um código que roda
no **servidor** (não no navegador) e manda os eventos direto pro Facebook,
onde o bloqueador/iOS não alcança. Aí a Meta **deduplica** (compara pixel +
CAPI via um `event_id` pra não contar duas vezes) e ainda **valida** que o
lead é ele mesmo — recuperando eventos que o pixel perdeu. Efeito: mais
conversões atribuídas, otimização melhor (relatos de +40%).

**Montagem (esboço, confirmar na interface atual):**
1. Criar o **dataset/pixel** no gerenciador.
2. Ativar a **CAPI** — via integração nativa da plataforma de vendas
   (Kiwify/Hotmart/Cartpanda costumam ter campo de "API de conversões" onde
   você cola o **Dataset ID** + **token**), ou via servidor próprio/gateway
   (GTM server-side).
3. Garantir **deduplicação** (mesmo `event_id` no pixel e na CAPI).
4. Evento de conversão = **Comprar** (ver `trafego-e-campanhas.md`).

> No low ticket, o caminho mais simples é a integração nativa da plataforma
> de checkout — cola o Dataset ID + token e ela dispara os eventos
> server-side por você.

## 3. Atribuição e UTM

- **Janela de atribuição:** 7 dias clique é o padrão do jogo (ver
  `trafego-e-campanhas.md`); rode tempo suficiente pra a janela contar.
- **Atribuição mente um pouco, sempre:** iOS, cookies e múltiplos
  dispositivos fazem a Meta e a plataforma de vendas **discordarem** dos
  números. Use a **plataforma de vendas como fonte da verdade do faturamento**
  e a Meta como fonte da otimização/tendência.
- **UTM:** marque os links (utm_source/campaign/content) pra cruzar de onde
  veio a venda na plataforma — some com a atribuição da Meta pra fechar o
  quadro. **Nunca** coloque dado pessoal em UTM.

## 4. Ler os dados do jeito certo

O erro mais comum é otimizar pelas **métricas erradas** — CTR, CPM, CPC são
**sinais de diagnóstico** (ver `diagnostico-de-metricas.md`), não a meta. O
que decide é **CPA, ROAS e IC** contra a **margem**. Setup de colunas útil no
gerenciador: entrega, estratégia de lance, atribuição, CPM, CTR, CPC, cliques
no link, **inícios de checkout**, **compras**, valor gasto, **CPA**, ROAS.
Isso é exatamente o que a `/analisar-metricas` consome.

---

## 5. Checklist de tracking

- [ ] Pixel instalado e disparando os eventos certos?
- [ ] **CAPI ativa** (server-side) com deduplicação por event_id?
- [ ] Evento de conversão = **Comprar** configurado?
- [ ] Atribuição 7d clique; plataforma de vendas como verdade do faturamento?
- [ ] UTMs nos links (sem dado pessoal)?
- [ ] Colunas do gerenciador montadas pra ler CPA/ROAS/IC, não só CTR/CPM?

---

*Encaixa com: diagnostico-de-metricas.md, trafego-e-campanhas.md,
algoritmo-meta.md. Base da skill `/visualizar-metricas`.*
