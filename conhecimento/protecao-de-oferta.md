# Proteção de Oferta — Módulo

> Quando sua oferta escala, ela vira alvo. Este módulo é a **defesa**: como
> dificultar que concorrentes minerem e clonem seu criativo vencedor.
> É o outro lado de `clonagem-de-oferta.md` (lá você é o caçador; aqui,
> a caça).
> Par: `algoritmo-meta.md` (mecânica da conta), `criativos.md` (volume),
> `trafego-e-campanhas.md` (escala).

---

## 0. Realidade: você VAI ser clonado

Operações grandes têm gente que só minera a biblioteca de anúncios e clona
criativo dos outros. No momento em que sua oferta começa a escalar, ela
aparece na Ad Library e vira material pra dezenas de clonadores — muitos com
conta de tier melhor e mais orçamento, que podem **te engolir no seu próprio
leilão** copiando seu vencedor. Proteção de oferta não é paranoia: é
higiene de quem escala.

Duas camadas de defesa: a **base** (sempre) e a **ocultação** (quando o
volume justifica).

---

## 1. Defesa base — volume e evolução (sempre)

Antes de qualquer truque, a defesa mais forte é operacional:

- **Volume alto de criativos novos.** Quem produz muito, todo dia, é difícil
  de acompanhar — quando clonam um, você já tem cinco novos rodando (ver
  `criativos.md`, consistência).
- **Nunca depender de um único vencedor exposto.** Um criativo campeão
  sozinho na biblioteca é um presente pro clonador. Dilua em variações e
  ângulos.
- **Evoluir a oferta constantemente** (preço, página, quiz, entregável) —
  quando clonam a versão de hoje, você já está na de amanhã.

Isso vale pra todo mundo, o tempo todo. A ocultação (seção 2) é a camada
extra pra quem já tem volume e quer blindar o vencedor.

---

## 2. Ocultar criativos da Ad Library (método do catálogo)

**O que faz:** na **biblioteca pública** aparece uma **imagem decoy (fake)**;
o **cliente final recebe o vídeo real**. Seu criativo vencedor em vídeo fica
oculto de quem minera a biblioteca, enquanto roda normal pra quem importa.

**Distinção importante (não confundir com cloaking):** aqui o vídeo real é
o que a Meta revisa e entrega ao usuário — a revisão de segurança e a
experiência do cliente ficam íntegras. O que é "enganado" é só a **vitrine
de transparência** (a Ad Library), pra despistar concorrente. É diferente de
mostrar uma página pro revisor e outra pro usuário (isso o sistema não faz —
ver `algoritmo-meta.md`, nota de fronteira).

**Mecânica (esboço):**
1. Na BM, criar um **catálogo** (Data sources → Catálogos → online products).
2. Subir "produtos" por **planilha** (um produto = um criativo a ocultar).
   No produto vão a **imagem decoy** (ex.: uma foto genérica de relógio,
   hospedada no seu domínio como `.jpeg`) e um **título/descrição/link
   fake** — é isso que aparece na biblioteca pra quem xereta.
3. No produto, adicionar **~5 variáveis iguais** (é o que destrava a opção
   "imagem **ou vídeo**" no conjunto).
4. Criar um **conjunto** do catálogo associado ao criativo, selecionar
   formato **imagem/vídeo único**, e em preferências limitar a exibição
   àquele conjunto.
5. Ativar **"mostrar vídeo / priorizar vídeo"** — obriga a entrega a mostrar
   o **vídeo real** pro cliente, deixando a **imagem fake** só na vitrine.
6. Preencher o **texto, título e link REAIS** (os que o cliente recebe) e
   publicar. Resultado: criativo oculto na biblioteca, vídeo real pro
   cliente.

---

## 3. Riscos (na mesa, sem maquiar)

Isto é **gray-hat**: gaming da transparência da plataforma, não crime, mas
com custo real. Antes de usar, saiba:

- **Viola políticas de catálogo/transparência da Meta.** Produto fake em
  catálogo e ocultação da Ad Library vão contra as regras — **risco de
  restrição/ban da conta** (justo a conta que você aqueceu por meses).
- **Quebra sozinho, BM a BM.** A Meta vem fechando: em muitas BMs a opção
  "imagem ou vídeo" **já não aparece** (sinal de que a BM foi atualizada e
  o método morreu ali). Metade das BMs ainda permite, metade não — é
  instável e temporário.
- **Arms race.** É medida e contramedida; não conte com ela como fosso
  permanente. A defesa que dura é a da seção 1 (volume + evolução).
- **Transparência.** Ocultar da Ad Library também te esconde de jornalista/
  pesquisador/regulador que usam a biblioteca — use com consciência de que
  o fim é despistar concorrente, não fugir de escrutínio legítimo.

**Recomendação do sistema:** a camada 1 é obrigatória; a camada 2 é
opcional, pra vencedor de alto volume, com conta que você pode arriscar —
nunca a conta principal sem redundância.

---

## 4. Gatilho de sugestão proativa

> **Quando sugerir proteção durante o uso do sistema:**
> Assim que uma oferta **validar e começar a escalar** (o critério de vitória
> do briefing foi batido e o orçamento está subindo), o sistema deve
> **proativamente** levantar a proteção — porque é exatamente aí que a oferta
> fica exposta na biblioteca e começa a ser minerada.
>
> Sugestão a oferecer, nessa ordem:
> 1. "Sua oferta validou e tá escalando — hora de blindar contra clonagem."
> 2. Camada base (sempre): subir o **volume de criativos novos** e não deixar
>    um único vencedor exposto.
> 3. Camada opcional: **ocultar o criativo vencedor da Ad Library** (seção 2),
>    lembrando os riscos (seção 3) e que é pra conta com redundância.
>
> Não empurrar a camada 2 pra iniciante sem volume nem pra conta única —
> nesse caso, só a camada 1.

---

## 5. Checklist de proteção

- [ ] Estou produzindo volume de criativo novo (não dependo de 1 vencedor)?
- [ ] A oferta evolui (preço/página/entregável) mais rápido do que clonam?
- [ ] Se for ocultar da biblioteca: a BM ainda tem a opção imagem/vídeo?
- [ ] Estou usando conta com redundância (não a principal sem backup)?
- [ ] Entendi que é gray-hat, temporário e com risco de restrição?

---

*Encaixa com: clonagem-de-oferta.md (o outro lado), algoritmo-meta.md
(conta/leilão), criativos.md (volume), trafego-e-campanhas.md (escala).*
