---
description: Transforma o projeto atual em um SaaS completo (Stripe + Supabase) — planos, checkout, webhook, trial, reembolso e gestão de assinatura
argument-hint: [nome-do-projeto] [observações opcionais]
---

# Transformar em SaaS: $ARGUMENTS

Você vai transformar o projeto atual em um **SaaS funcional de ponta a ponta**, usando a skill `saas` (`.claude/skills/saas/`). Trabalhe de forma completa, avançada e sem deixar pontas soltas. Faça commits por etapa e deixe tudo no ar.

## 0. Contexto (leia ANTES de agir)
1. Analise o projeto atual: stack, rotas, auth, banco, e o que já existe de billing.
2. **Leia `doc/historico.txt`** (histórico completo do projeto) se existir, para entender decisões e estado atual.
3. **Leia `plano-preco.md`** se existir; senão você vai gerá-lo (passo 1).
4. **Defina a CATEGORIA do SaaS** (ex.: CRM, Educação, Financeiro, Produtividade, Ferramentas, Segurança, Marketing, Jurídico, Gestão). Registre em `config.json` (`"category"`) e use-a para **organizar/agrupar os SaaS por categoria** em qualquer listagem, vitrine ou relatório.

## 0.5. Conta Stripe (escolha + ANUNCIE) — obrigatório
A skill é **multi-conta**. ANTES de criar qualquer produto/preço/webhook:
1. Liste as contas disponíveis em `stripe.accounts` (de `config.json`).
2. **Diga ao usuário qual conta e qual chave (mascarada) será usada** e em que **modo** (LIVE/TEST). Ex.: "Vou usar a conta **Linkium** [linkium] · TEST · chave `sk_test_51Ti…2bC1`".
3. Escolha com `--account=<nome>` ou `SAAS_ACCOUNT=<nome>` (senão usa `stripe.defaultAccount`). Os scripts já imprimem `🏦 Conta Stripe: …` no início — confirme que é a conta certa antes de seguir.
4. **Separe as empresas**: cada empresa/cliente tem sua própria conta Stripe; nunca misture produtos de empresas diferentes na mesma conta.

## 1. Planos + análise de mercado → `plano-preco.md`
Gere/atualize um **`plano-preco.md` bem completo** com **5 planos**:
- **Inicial (grátis)** — recursos limitados, para experimentar.
- **Starter**, **Pro** (destaque/popular), **Enterprise** e **Vitalício** (pagamento único, mais caro).

Regras:
- **Valores reais com base no mercado atual** (faça uma análise de concorrentes do nicho; nada de preço irregular/abusivo).
- **Mensal e anual**, com o **anual = 20% de desconto** sobre 12 meses (`anual = round(mensal * 12 * 0.8)`).
- **Funcionalidades específicas e completas por plano** (o que cada um libera, limites por número de itens/usuários/uso de IA/etc).
- **NUNCA** use armazenamento em GB como funcionalidade/limite de plano.
- Inclua uma seção de **análise de mercado** (concorrentes, posicionamento, justificativa dos preços).

Depois, traduza os planos para `.claude/skills/saas/plans.json` (slug/name/description/billingType/monthlyPrice/yearlyPrice/lifetimePrice/includedUsers/highlight/sortOrder/cta/limits/features).

## 2. Stripe (via skill) — produtos, preços, webhook
Preencha `.claude/skills/saas/config.json` (a partir de `config.example.json`) com as contas Stripe (`stripe.accounts`), o token do Supabase, o projectRef e o siteUrl. Então rode (informando a conta certa):
```bash
cd .claude/skills/saas
node scripts/verify.mjs --account=<empresa>        # valida chaves/escopos + anuncia a conta
node scripts/setup-stripe.mjs --account=<empresa>  # cria produtos + preços (mensal + anual -20% + vitalício) + webhook
```
- Crie de fato os **produtos e preços na Stripe** (mensal e anual; vitalício como pagamento único).
- Configure o **webhook** apontando para `{siteUrl}/api/webhook`. Guarde o `STRIPE_WEBHOOK_SECRET`.
- **Trial de 7 dias** no checkout de assinatura.

## 3. Supabase (via skill) — schema + seed
```bash
node scripts/setup-supabase.mjs  # aplica schema (plans/subscriptions/payment_events/cancellation_feedback + RLS + triggers) e semeia os planos com os price IDs
```

## 4. Backend serverless
Copie/adapte `.claude/skills/saas/templates/api/*.js` para o `/api` do projeto: `checkout`, `portal`, `subscription`, `webhook`, `_lib`. Configure no host (Vercel) as env vars: `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE`, `VITE_SITE_URL`, `APP_NAME`, `ALLOWED_ORIGINS`, `TRIAL_DAYS=7`.

## 5. Fluxo do usuário (implemente de ponta a ponta)
1. **Signup → redireciona ao dashboard** (painel do usuário).
2. No dashboard, **banner para escolher o plano** (mensal/anual com toggle e selo -20% no anual).
3. **Checkout da Stripe** (trial 7 dias). Cancel/success voltam para o billing.
4. **Webhook** sincroniza a assinatura: ao pagar/iniciar trial, **ativa o plano no dashboard** e libera as funcionalidades.
5. **Gating**: plano **grátis = recursos limitados**; cada plano libera o que está em `plano-preco.md`/`limits`.

## 6. Gestão da assinatura (completa)
- **Upgrade** (imediato, com proração) e **downgrade** (agendado para o próximo ciclo via subscription schedule).
- **Cancelar** (no fim do período) e **reativar**.
- **Consultar plano** atual, ciclo, próximo vencimento, status do trial.
- **Cancelar a conta** com **tela de feedback** (motivo + comentário) salvo em `cancellation_feedback` → visível na **rota do admin** para melhorar o produto.
- **Reembolso em até 7 dias** após a assinatura (documente e trate; via portal/admin).

## 7. Testes (obrigatório)
- Teste o **webhook com a Stripe** (de verdade): dispare um checkout/trial e confirme que `subscriptions` + `payment_events` sincronizam. Use a API key real.
- Verifique upgrade/downgrade/cancelamento e o gating por plano.

## 8. Fechamento
- `tsc`/build → commit por etapa → push → deploy (`vercel --prod --yes`).
- Atualize a memória do projeto com o que ficou pronto e o que faltou.
- ⚠️ Segurança: nunca commite `config.json`/chaves; rotacione chaves expostas.

Siga o playbook em [[saas-bootstrap-playbook]] e a doc da skill em `.claude/skills/saas/SKILL.md`.
