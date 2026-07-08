# Playbook — Validação de Oferta Low Ticket

> Módulo de conhecimento do ELBG-Mkt (playbook prático).
> O passo a passo de sair do zero até uma oferta rodando e medida — a
> "forma de seguir" que amarra os outros módulos na prática.
> Baseado num experimento real de validar low ticket com orçamento mínimo
> (~R$60) em 24h. Serve como roteiro de qualquer validação rápida.

---

## 0. Antes de começar: faça o mapa

Desenhe o mapa das etapas antes de executar. Quando cansar ou travar, o
mapa diz onde você está e aonde precisa chegar. O dia se divide em **5
etapas**:

**Minerar → Modelar → Criar criativos → Subir campanha → Analisar (24h)**

Duas verdades que regem o playbook:
- **Produto é o 8020.** Errar na escolha do produto invalida todo o resto.
- **Imaginação não paga boleto.** O objetivo é **colocar na rua** e coletar
  o primeiro dado — não aperfeiçoar no escuro (ver `construcao-de-oferta.md`,
  §5, "colocar na rua antes de otimizar").

---

## 1. Minerar produtos

Buscar ofertas **já validadas** numa biblioteca de anúncios / ferramenta de
mineração. Sinais de que está vendendo: **dias rodando** (quanto mais,
melhor) + **número de anúncios ativos** (dezenas = escalando). Ninguém
gasta em anúncio à toa.

Junte ~5 candidatos e escolha 1. Filtros de descarte (pra validar rápido):
- **Marca com vários produtos** → dá mais trabalho, descarta pra teste
  rápido.
- **Funil de quiz** → mais complexo; pra velocidade, prefira página de
  vendas (ver `funis-de-venda.md`).
- **Rosto/nome de pessoa** → risco jurídico, descarta (ver
  `clonagem-de-oferta.md`, §0).
- Confira o **preço e a plataforma** de checkout.

> Cruzamento: a lógica completa de mineração e o truque de preço (buscar
> faixa mais cara e vender mais barato) estão em `clonagem-de-oferta.md`.

## 2. Modelar a oferta

1. **Escolher o ângulo.** Dentro do nicho, escolha o avatar/ângulo (ex.:
   dentro de "estudo", o ângulo "medicina"). Ver `clonagem-de-oferta.md`
   (lateralização por ângulo).
2. **Ter o entregável.** Crie o entregável **próprio** — o jeito seguro é
   **gerar com IA** (ex.: PDFs estruturados) ou usar material **licenciado/
   original**. (⚠️ Não baixar e revender PDF/vídeo de terceiros protegido
   por direito autoral — é infração e risco. Gere o seu.)
3. **Reposicionar o nome.** O entregável é só o **veículo** — venda a
   **transformação**, não o artefato. "20 mapas mentais" é o veículo; "Kit
   Revisão Rápida para Medicina" é a oferta. Peça à IA nomes de oferta a
   partir do material (ver `construcao-de-oferta.md`, 3.1/3.2).
4. **Montar a página** com IA de criação de site, seguindo a estrutura de
   10 seções (ver `funis-de-venda.md`, §7). Não perca tempo embelezando num
   teste — suba simples.
5. **Subir o produto** na plataforma de vendas, pegar o **link de checkout**
   e inseri-lo na página.

## 3. Criar os criativos

Pipeline rápido (com a ressalva de autenticidade — ver
`algoritmo-meta.md`, §5):
1. **Copy** — pedir à IA ~3 copies com **hook de curiosidade** que prenda
   do início ao fim. (Uma copy por criativo.)
2. **Narração** — transformar a copy em áudio (TTS). Ressalva: voz de IA
   óbvia performa pior e atrai público ruim na escala; pra validar rápido
   serve, pra escalar humanize.
3. **Vídeo** — usar imagens/vídeos de fundo **próprios, licenciados ou
   gerados por IA**. (⚠️ Não usar vídeo ripado de criadores — direito
   autoral.)
4. **Edição** — montar em editor (cortes no tamanho do áudio), desativar o
   som do fundo, adicionar **legenda** (ex.: modelo de uma palavra).

Fazer **vários** criativos (o vídeo-fonte fez 3; o ideal é mais — ver
`trafego-e-campanhas.md` sobre volume). Variar ângulo/persona por criativo
(ver `algoritmo-meta.md`, §4, entity ID).

## 4. Subir a campanha

Setup mínimo (detalhes e variações em `trafego-e-campanhas.md`):
- Objetivo **Vendas**, evento de conversão **Comprar**, pixel configurado.
- Orçamento repartido por criativo pra testar cada um (ex.: R$20 × 3 =
  R$60), ou BIDCAP conforme o módulo de tráfego.
- Início na **madrugada** do dia seguinte.
- Título com selo de nota **factível** (ex.: 4,9/5), CTA "Saiba mais",
  aprimoramentos desativados.

## 5. Analisar (após 24h)

Ler o resultado com `diagnostico-de-metricas.md`:
- **Criativo vencedor vs perdedores.** No experimento real: 3 criativos,
  R$60 gastos → **1 criativo** gastou ~R$17 e fez 1 venda de R$27; os
  outros 2 gastaram sem vender. Ação: **matar os perdedores, escalar o
  vencedor** em variações (ver `trafego-e-campanhas.md`, §4). Isso é o
  princípio de volume na prática — alguns acertam.
- **Sem venda nenhuma** → diagnosticar o estágio do furo (criativo /
  página / checkout), não adivinhar.
- Descontar **taxas** da plataforma ao ler o líquido (uma venda de R$27
  pinga menos após taxa).

**Critério de decisão** definido **antes** de subir (ver /montar-oferta):
o que conta como "validou". Vá até esse ponto antes de matar a oferta.

---

## 6. Checklist do playbook

- [ ] Mapa das 5 etapas desenhado?
- [ ] Produto minerado com sinais de escala (dias + anúncios ativos)?
- [ ] Entregável **próprio/licenciado** (não ripado)?
- [ ] Oferta reposicionada (transformação, não artefato)?
- [ ] Página no ar (10 seções) + checkout ligado?
- [ ] Vários criativos, ângulos/personas variados, mídia própria?
- [ ] Campanha no ar com conversão "Comprar" e critério de vitória definido?
- [ ] Análise pós-24h feita pelo diagnóstico (matar perdedor, escalar
      vencedor)?

---

*Encaixa com: TODOS os módulos — é a aplicação prática de clonagem,
oferta, criativos, funis, tráfego, algoritmo e diagnóstico.*
