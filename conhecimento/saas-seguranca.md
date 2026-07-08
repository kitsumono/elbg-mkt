# Segurança de SaaS — Módulo

> O lado de **construir e proteger** um SaaS. Não é marketing, mas é
> pré-requisito pra vender e escalar um SaaS: uma brecha pode **acabar com o
> negócio** e vazar os dados dos clientes. E na hora de vender, segurança é
> argumento (o cliente confia mais).
> Par: `ux-e-produto.md` (o produto), `modelos-de-negocio.md` (§4, stack SaaS).

> **Aviso:** este módulo dá o mapa e as boas práticas — não substitui um
> profissional de segurança. Falhas críticas (sobretudo de lógica de
> negócio) exigem **pentest manual** por gente qualificada.

---

## 0. Por que isso importa (e o efeito do "vibe coding")

No SaaS a segurança **não é "nice to have", é vital**. Você compartilha a
responsabilidade com o provedor de nuvem e tem a superfície de ataque
ampliada pelas integrações — então a segurança tem que ser pensada **em
camadas**, com foco na aplicação e nos dados.

A IA democratizou criar SaaS (rápido e barato) e potencializou o dev — mas
**"feito por IA" não é sinônimo de seguro**. Na prática, a maior parte dos
sistemas (feitos por IA **ou** na mão) sai vulnerável. A vantagem de
velocidade/custo vem com o risco de **desenvolvimento inseguro** como
principal desvantagem. Use IA no dev entendendo as limitações e os perigos.

---

## 1. As vulnerabilidades que você precisa conhecer

**Injeção de código (SQL/NoSQL/comando).** Invasor insere comando malicioso
em campos de entrada mal validados → rouba/apaga dados, ou toma o servidor.
*Correção:* validar entradas por **whitelist** (só o formato esperado, nunca
blacklist), **sanitizar**, usar **prepared statements / consultas
parametrizadas** e ORM confiável, e **menor privilégio** nas credenciais do
banco.

**XSS (Cross-site scripting).** Script malicioso é refletido (na resposta) ou
armazenado (no banco) e executa no navegador de outros usuários. *Correção:*
sanitização/escape de saída, Content Security Policy, validação de input
(muito já é automático em stacks modernas).

**Broken Access Control / IDOR.** Falha de **lógica de negócio**: o usuário
acessa o que não deveria (trocar um ID e ver o pedido do outro; um usuário
free se marcar como "premium" ou "admin" e usar sua API às suas custas). *É a
mais crítica hoje* — não é pega por scanner, exige pentest manual e
conhecimento do negócio. *Correção:* checagem de autorização no servidor em
toda ação, RBAC (seção 2), nunca confiar no cliente.

**CSRF / SSRF.** Requisições forjadas em nome do usuário / o servidor é
induzido a acessar recursos internos. *Correção:* tokens anti-CSRF, validação
de destino, allowlists.

**Supply chain (cadeia de suprimentos).** Biblioteca/dependência sugerida
pela IA ou integração de terceiro entra **sem verificação** e traz a
vulnerabilidade. *Correção:* revisar dependências, travar versões, auditar o
que a IA sugere e o que terceiros entregam.

> **Ponto-chave 2026:** falhas de **lógica de negócio** subiram no ranking
> (acima de injeção). São críticas e **invisíveis a scanners** — só um estudo
> manual da aplicação (pentest) acha. Injeção/XSS já são mais raras em stacks
> modernas; IDOR e regra de negócio, não.

---

## 2. As 10 medidas essenciais (checklist de proteção)

Dá pra pedir pra IA implementar cada uma, mas **entenda o que cada uma faz**
(não delegue às cegas). Categorias de ferramenta em vez de marca — escolha a
sua:

1. **MFA / autenticação multifator** — camada além da senha (código no
   celular). Evita conta fantasma/e-mail falso. (Provedores de auth prontos
   resolvem.)
2. **RBAC (controle por papéis)** — admin/editor/user, e plano premium/free
   definido **no servidor** (ex.: RLS no banco). Impede o free virar premium/
   admin.
3. **Rate limiting** — limita requisições por rota/API no middleware. Barra
   força bruta e abuso de API (e o custo de API disparar por abuso).
4. **HTTPS / criptografia em trânsito** — sempre. Hospedagem/CDN que force
   TLS.
5. **Criptografia de dados sensíveis (em repouso)** — senhas (hash), tokens,
   dados pessoais.
6. **WAF (firewall de aplicação)** — bloqueia tráfego malicioso antes de
   chegar no app.
7. **Auditoria e logs de acesso** — registra atividade suspeita
   (monitoramento de erros/eventos).
8. **Gestão de segredos (.env / chaves de API)** — chaves **fora do
   front-end e do código**, em variáveis de ambiente. Chave exposta = fatura
   estourada e dados roubados.
9. **Política de senha forte.**
10. **Backup automático** — restaurar tudo após ataque/perda.

---

## 3. Regra de ouro

Segurança em **camadas** (nenhuma medida sozinha basta) + **menor
privilégio** em tudo + **validar no servidor** (nunca confiar no cliente) +
**pentest manual** para o que scanner não pega (lógica de negócio). A IA
acelera a implementação; o critério e a revisão são seus.

---

## 4. Checklist

- [ ] MFA, RBAC e rate limiting ativos?
- [ ] HTTPS + criptografia em repouso dos dados sensíveis?
- [ ] Entradas validadas (whitelist) + prepared statements (anti-injeção)?
- [ ] Autorização checada no servidor em toda ação (anti-IDOR)?
- [ ] Segredos em .env, fora do front e do código?
- [ ] WAF + logs de auditoria + backup automático?
- [ ] Dependências/integrações revisadas (supply chain)?
- [ ] Pentest manual planejado pras falhas de lógica de negócio?

---

*Encaixa com: modelos-de-negocio.md (stack SaaS), ux-e-produto.md.*
