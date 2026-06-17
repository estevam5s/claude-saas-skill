# Claude Code — SaaS Bootstrap Skill

Uma **skill + comando** para o [Claude Code](https://claude.com/claude-code) que transforma qualquer projeto em um **SaaS funcional de ponta a ponta**: planos, checkout, webhook, trial, reembolso e gestão de assinatura — com **Stripe** + **Supabase**.

Baseada numa implementação **testada live e2e** (trial de 7 dias → sincronização de assinatura + eventos idempotentes).

## O que entrega

- **Stripe**: cria produtos, preços (mensal / anual com −20% / vitalício) e o **webhook**, com **trial de 7 dias**.
- **Supabase**: schema de billing (`plans`, `subscriptions`, `payment_events`, `cancellation_feedback`) com RLS + triggers, e **seed dos planos** com os `price_…` gerados.
- **Backend serverless pronto** (`templates/api/`): `checkout`, `portal`, `subscription`, `webhook`, `_lib`.
- **Fluxo SaaS completo**: signup → dashboard → banner de escolha de plano → checkout → webhook ativa o plano → gating (grátis = limitado).
- **Gestão de assinatura**: upgrade imediato (proração), downgrade agendado, cancelar/reativar, consultar, **cancelar conta com feedback** (salvo para o admin), **reembolso em 7 dias**.

## Instalação

Copie a pasta `.claude/` para a raiz do seu projeto (ou do seu workspace):

```
.claude/
├── skills/saas/        # a skill (motor técnico)
└── commands/saas.md    # o comando /saas (orquestra tudo)
```

O Claude Code descobre a skill automaticamente, e o comando fica disponível como `/saas`.

## Como usar

### 1. Comando (recomendado)

No Claude Code, digite:

```
/saas NOME-DO-PROJETO transformar em SaaS completo
```

O comando analisa o projeto (+ `doc/historico.txt` e `plano-preco.md` se existirem), gera/atualiza o `plano-preco.md` (5 planos, mensal + anual −20%, análise de mercado, **sem armazenamento em GB**), configura Stripe + Supabase, implementa o fluxo e **testa o webhook com a Stripe real**.

### 2. Linguagem natural

> "use a skill `saas` para transformar o projeto X em SaaS"

### 3. Manual (scripts)

```bash
cp .claude/skills/saas/config.example.json .claude/skills/saas/config.json
# preencha config.json com a sua chave Stripe + token Supabase + projectRef + siteUrl
cd .claude/skills/saas
node scripts/run-all.mjs   # verify → stripe → supabase
```

## Configuração

Copie `config.example.json` → `config.json` (gitignored) e preencha:

| Campo | Descrição |
|-------|-----------|
| `stripe.secretKey` | `sk_live_…`/`sk_test_…` ou **restricted key** `rk_live_…` (write em Products, Prices, Webhook Endpoints, Customers, Checkout, Coupons) |
| `supabase.accessToken` | Personal Access Token (`sbp_…`) |
| `supabase.projectRef` | ref do projeto Supabase |
| `siteUrl` | URL pública do app |

Defina os planos em `plans.json` (modelo em `plans.example.json`).

## Segurança

- **Nunca** commite `config.json` nem chaves reais — o `.gitignore` da skill já ignora `config.json`, `plans.json` e `plans.generated.json`.
- Prefira **restricted keys** da Stripe; **rotacione** qualquer chave exposta.
- O `service_role` do Supabase só deve viver no backend/host (nunca no bundle do frontend).

## Requisitos

- Node ≥ 18 (usa `fetch` nativo).
- Conta Stripe + projeto Supabase.

## Licença

MIT.

---

🤖 Gerado com [Claude Code](https://claude.com/claude-code)
