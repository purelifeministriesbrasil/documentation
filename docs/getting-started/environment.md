# Variáveis de Ambiente e Configuração

!!! note "Baseline de código atualizada em 04/12/2026"
    Os permalinks desta página foram movidos para o `main` atual (conferência de que cada caminho existe no novo commit):

    - backend: `f5d1388` (era `ca9737f`)
    - frontend: `21a5c87` (era `4a08dfc`)

    Os textos com baseline original foram escritos contra o commit anterior. **Não foram todos reconferidos** contra o código novo; a releitura depende de quem altera a página.

Referências de código desta página: backend `ca9737f` (2026-10-29), frontend `4a08dfc` (2026-10-29).

Segurança por padrão: o frontend só recebe valores **públicos**; todos os segredos ficam no Worker
(`wrangler secret put`) ou no cofre da organização. O Worker valida a configuração de cada funcionalidade a cada
requisição e **falha fechado** (`503` + log com os nomes das chaves inválidas, nunca os valores).

Arquivos de referência no código: [`frontend/.env.example`](https://github.com/purelifeministriesbrasil/frontend/blob/21a5c876df1513a1f3982c225febb2e7e854e5af/.env.example), [`backend/.dev.vars.example`](https://github.com/purelifeministriesbrasil/backend/blob/f5d1388700c768901ab236b24c8cd2b4db9a0be2/.dev.vars.example) (Worker em desenvolvimento) e [`backend/.env.example`](https://github.com/purelifeministriesbrasil/backend/blob/f5d1388700c768901ab236b24c8cd2b4db9a0be2/.env.example) (scripts Node: migrations, caixa pastoral, testes de integração).

---

## 0. Matriz por funcionalidade (backend)

O Worker valida cada grupo de configuração por requisição ([`env.ts`](https://github.com/purelifeministriesbrasil/backend/blob/f5d1388700c768901ab236b24c8cd2b4db9a0be2/src/infrastructure/config/env.ts)). Uma funcionalidade só responde se **todas** as variáveis do seu grupo estiverem válidas; caso contrário, `503` e log `config.invalid` com os **nomes** (nunca os valores).

| Rota / função | Banco | Cripto (`TRIAGE_KEY_V*`, `HASH_PEPPER`) | Turnstile | E-mail (3 chaves) | Pagamento |
|---|---|---|---|---|---|
| `POST /api/forms/triagem` | sim | sim | sim | opcional (aviso à equipe) | — |
| `POST /api/forms/contato` | sim | sim | sim | opcional (aviso à equipe) | — |
| `POST /api/forms/newsletter` | sim | sim | sim (se houver token) | **obrigatório** | — |
| `POST /api/forms/newsletter/confirm` | sim | sim | — | — | — |
| `POST /api/donations/create-pix` | sim | sim | sim | — | sim |
| `POST /api/webhooks/payment` | sim | — | — | — | sim |
| Cron de expurgo | sim | — | — | — | — |

O grupo **e-mail** exige as **três** variáveis juntas: `RESEND_API_KEY`, `EMAIL_FROM` e `STAFF_NOTIFICATION_EMAIL`. Com qualquer uma ausente, os avisos à equipe de triagem e contato são desativados (log `email.notifications_disabled`) e a newsletter responde 503.

---

## 1. Frontend (variáveis de build)

No pipeline, os valores vêm do workflow [`ci.yml`](https://github.com/purelifeministriesbrasil/frontend/blob/21a5c876df1513a1f3982c225febb2e7e854e5af/.github/workflows/ci.yml) (ver [Deploy, §8](../operations/deployment.md#8-site-cloudflare-pages)); localmente, de `frontend/.env`.

| Variável | Lida pelo código? | Exemplo | Uso |
|---|---|---|---|
| `PUBLIC_API_URL` | sim | `https://api.purelifeministriesbrasil.org` | Base da API; entra no CSP (`connect-src`, `form-action`) pelo `generate-csp.mjs` |
| `PUBLIC_TURNSTILE_SITE_KEY` | sim | `0x4AAAA…` | Widget Turnstile (teste: `1x00000000000000000000AA`). No job `deploy`, vem da variável do repositório e o build falha se estiver vazia |
| `PUBLIC_ENABLE_PIX_GATEWAY` | sim | `false` | `true` liga o PIX dinâmico pela API; qualquer outro valor mostra a chave PIX do CNPJ. O workflow fixa `"false"` |
| `PUBLIC_SITE_ORIGIN` | **não** (somente declarada em `env.d.ts` e definida na CI) | `https://purelifeministriesbrasil.org` | Nenhum código a lê: a origem está fixa em `site-config.ts` e `astro.config.mjs`. Mantida por convenção |

!!! note
    `NODE_VERSION` **não** é variável deste projeto (não aparece nos repositórios). Node 22 e pnpm 12 são declarados nos workflows. O navegador nunca acessa o banco: as antigas `PUBLIC_SUPABASE_*` foram removidas.

---

## 2. Backend Worker — variáveis não secretas (`[vars]` do `wrangler.toml`)

| Variável | Exemplo | Descrição |
|---|---|---|
| `PUBLIC_SITE_ORIGIN` | `https://purelifeministriesbrasil.org` | Única origem aceita (CORS e verificação de `Origin`); também monta o link de confirmação da newsletter |
| `ENVIRONMENT` | `production` | `production` proíbe chaves de teste do Turnstile e origens `localhost`. Após backend#16: só `development` ou `test` relaxam esses controles; ausente, vazio ou desconhecido conta como produção |
| `PAYMENT_PROVIDER` | (não definido) | `asaas` ou `mercadopago`. **Gateway ainda não escolhido:** sem a variável, doações dinâmicas e webhook respondem 503 e o site usa a chave PIX manual |
| `PIX_EXPIRATION_MINUTES` | `60` | Validade do QR Code (30 a 43200) |
| `TRIAGE_KEY_CURRENT_VERSION` | `1` | Versão de chave usada para novas cifras |
| `EMAIL_FROM` | `Pure Life Ministries Brasil <nao-responda@purelifeministriesbrasil.org>` | Remetente |
| `STAFF_NOTIFICATION_EMAIL` | `purelifeministriesbrasil1986@gmail.com` | Recebe os avisos de triagem e contato com o conteúdo completo (desde 11/12/2026) e os alertas operacionais |
| `NEWSLETTER_DAILY_CAP` | `80` | Teto global de e-mails de confirmação da newsletter por janela móvel de 24 h (inteiro de 1 a 1000; padrão 80). Valor inválido → 503 |
| `TURNSTILE_ALLOWED_HOSTNAMES` | (não definido) | Hostnames extras (ex.: `www.purelifeministriesbrasil.org`) aceitos na resposta do Turnstile, separados por vírgula; o de `PUBLIC_SITE_ORIGIN` sempre vale. Só nome de host (sem esquema, porta ou caminho); valor inválido → 503 |
| `ASAAS_API_BASE_URL` | `https://api.asaas.com/v3` | Sandbox: `https://api-sandbox.asaas.com/v3`. Após backend#16 é **obrigatório** com `PAYMENT_PROVIDER=asaas` (sem padrão; ausente → 503) |

## 3. Backend Worker — bindings

| Binding | Tipo | Descrição |
|---|---|---|
| `HYPERDRIVE` | Hyperdrive (`purelife-db`) | Conexão do Worker de produção com o Neon pela role `plm_runtime` |

## 4. Backend Worker — segredos (`wrangler secret put <NOME>`)

| Segredo | Obrigatório | Como obter |
|---|---|---|
| `TRIAGE_KEY_V1` | sim | `openssl rand -base64 32` ou `node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"` (exatamente 32 bytes) |
| `TRIAGE_KEY_V2…` | rotação | Mesma regra; ver [Rotação de Chaves](../operations/key-rotation.md) |
| `HASH_PEPPER` | sim | `openssl rand -base64 32` (≥ 32 bytes) |
| `TURNSTILE_SECRET_KEY` | sim | Cloudflare → Turnstile → widget |
| `RESEND_API_KEY` | newsletter (com `EMAIL_FROM` e `STAFF_NOTIFICATION_EMAIL`) | Resend → API Keys (*Sending access*). Sem o trio completo, triagem/contato funcionam sem aviso à equipe e a newsletter responde 503 |
| `RESEND_NEWSLETTER_API_KEY` | opcional | Chave exclusiva das mensagens públicas da newsletter; ausente, usa `RESEND_API_KEY`. A cota do Resend é por conta: isolar de fato os avisos internos exige outra conta ou plano |
| `ASAAS_API_KEY` | se Asaas | Asaas → Integrações → API |
| `ASAAS_WEBHOOK_SECRET` | se Asaas | Valor aleatório definido por você no cadastro do webhook |
| `ASAAS_DONATION_CUSTOMER_ID` | se Asaas | ID `cus_…` do cliente “Doador Anônimo” |
| `MERCADOPAGO_ACCESS_TOKEN` | se Mercado Pago | Credenciais de produção |
| `MERCADOPAGO_WEBHOOK_SECRET` | se Mercado Pago | Assinatura secreta do webhook |
| `MERCADOPAGO_PAYER_FALLBACK_EMAIL` | se Mercado Pago | E-mail institucional usado quando o doador não informa o seu |

---

## 5. Desenvolvimento local

```bash
# API
cd backend && cp .dev.vars.example .dev.vars   # preencha TRIAGE_KEY_V1 e HASH_PEPPER com chaves NOVAS
pnpm dev                                         # http://localhost:8787

# Site
cd frontend && cp .env.example .env              # PUBLIC_API_URL=http://localhost:8787
pnpm dev                                         # http://localhost:4321
```

Com o site em `http://localhost:4321`, use `PUBLIC_SITE_ORIGIN=http://localhost:4321` no `.dev.vars`.
Chaves de teste oficiais do Turnstile: site `1x00000000000000000000AA`, secret `1x0000000000000000000000000000000AA`.

Com o binding do Hyperdrive no `wrangler.toml`, defina também a variável de ambiente
`CLOUDFLARE_HYPERDRIVE_LOCAL_CONNECTION_STRING_HYPERDRIVE` com a conexão do banco de desenvolvimento.

---

## 6. Scripts Node (`backend/.env.example`)

| Variável | Uso |
|---|---|
| `MIGRATION_DATABASE_URL` | `pnpm db:migrate` com a role dona (conexão direta do Neon, sem `-pooler`) |
| `PASTORAL_DATABASE_URL` | Caixa pastoral com a role individual do operador (conexão direta do Neon) |
| `TRIAGE_KEY_V1` (…`Vn`) | Caixa pastoral (decifra localmente) |
| `TEST_DATABASE_URL` | Testes de integração — **somente** banco descartável (tabelas são truncadas) |

Os scripts leem o arquivo com `node --env-file=.env scripts/<script>.mjs`.
