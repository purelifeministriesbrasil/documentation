# Runbook de Implantação nas Contas Institucionais (Cloudflare + Neon)

!!! note "Baseline de código atualizada em 04/12/2026"
    Os permalinks desta página foram movidos para o `main` atual (conferência de que cada caminho existe no novo commit):

    - frontend: `21a5c87` (era `a3aa6d9`)

    Os textos com baseline original foram escritos contra o commit anterior. **Não foram todos reconferidos** contra o código novo; a releitura depende de quem altera a página.

Este runbook leva o ecossistema das contas pessoais de desenvolvimento para as **contas institucionais do
Pure Life Ministries Brasil**, com o site no **Cloudflare Pages**, a API no **Cloudflare Workers** e o banco no
**Neon Postgres** (São Paulo), acessado pela API por meio do **Cloudflare Hyperdrive**.

!!! warning "Ordem importa"
    Siga as etapas na ordem. Cada etapa termina com uma **verificação**; não avance se ela falhar.
    Nenhum segredo deste processo deve ser colado em chat, e-mail, issue ou commit — use o cofre de senhas da
    organização.

---

## Situação atual (21/11/2026)

| Etapa | Situação | Observação |
|---|---|---|
| 1. Chaves criptográficas | ✅ Concluída | `TRIAGE_KEY_V1` e `HASH_PEPPER` no cofre |
| 2. Banco Neon + migrations | ✅ Concluída | Migrations `0001`–`0003` aplicadas; backup de segurança já removido |
| 3. Hyperdrive | ✅ Concluída | Configuração `purelife-db` ligada ao binding `HYPERDRIVE` |
| 4. Turnstile | ✅ Concluída | Widget com os hostnames do domínio oficial |
| 5. Resend | ✅ Concluída | Domínio **Verified**; e-mails com a identidade visual ([DNS, E-mail e Borda](dns-and-email.md)) |
| 6. Gateway PIX | ⏸️ Em decisão | Site exibe a chave PIX do CNPJ (`PUBLIC_ENABLE_PIX_GATEWAY=false`) |
| 7. API (Worker) | ✅ Publicada no domínio | `https://api.purelifeministriesbrasil.org` (workflow Deploy API, destino `domain`) |
| 8. Site (Pages) | ✅ Publicado no domínio | `https://purelifeministriesbrasil.org` e `www` |
| 9. Zona DNS e troca de nameservers | ✅ Concluída em 21/11/2026 | Nameservers `ivy`/`tanner` ativos |
| 10. Domínio no site e na API | ✅ Concluída em 21/11/2026 | Ver [Virada do domínio](#10-virada-do-dominio) |
| 11. Testes de fumaça | ✅ Concluída em 21/11/2026 | Contato, triagem, newsletter e e-mails; registros de teste apagados |
| 12. Desativação do legado | ⏳ Pendente | WordPress/OVH, conta Cloudflare antiga e credenciais; ver [passo 12](#12-desativacao-do-legado) |

Pendências fora do técnico: Política de Privacidade (13 campos), decisões de retenção R-RET-1 a R-RET-5 e a
transferência do registro do domínio para a Cloudflare.

---

## 0. Pré-requisitos

| Item | Responsável | Observação |
|---|---|---|
| Conta **Cloudflare** da organização (com 2FA e e-mail verificado) | Administração | Workers só funcionam com o e-mail da conta verificado |
| Projeto **Neon** do ministério (região São Paulo) | Administração | O plano gratuito atende; o banco “dorme” sem uso e acorda sozinho |
| Conta **Resend** com o domínio do ministério | Comunicação | E-mails transacionais (newsletter e avisos à equipe) |
| Conta **Asaas** (ou **Mercado Pago**) em nome do CNPJ | Financeiro | Opcional enquanto o site exibe a chave PIX |
| Acesso ao **registrador** do domínio (eNom, via revendedor) | Liderança | Necessário para trocar os nameservers |
| Organização **GitHub** `purelifeministriesbrasil` | TI | Repositórios `backend`, `frontend`, `documentation` |
| Cofre de senhas da organização (ex.: Bitwarden Organizations) | TI | Guarda chaves AES, pepper e credenciais |
| Máquina do operador com Node 22, pnpm 12 e Git | TI | Para migrations e publicação |

Clone os repositórios e instale as dependências:

```bash
git clone https://github.com/purelifeministriesbrasil/backend.git
git clone https://github.com/purelifeministriesbrasil/frontend.git
cd backend && pnpm install --frozen-lockfile && cd ..
cd frontend && pnpm install --frozen-lockfile && cd ..
```

---

## 1. Chaves criptográficas (antes de tudo)

Gere **localmente** e salve imediatamente no cofre (itens separados, acesso restrito):

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"   # TRIAGE_KEY_V1
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"   # HASH_PEPPER
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"   # ASAAS_WEBHOOK_SECRET (se usar Asaas)
```

!!! danger "Perda de chave = perda de dados"
    Sem `TRIAGE_KEY_V1` nenhuma triagem ou mensagem de contato pode ser lida novamente. Sem `HASH_PEPPER`
    a deduplicação da newsletter recomeça do zero. Mantenha cópia no cofre da organização com no mínimo
    duas pessoas com acesso. Rotação: [Rotação de Chaves](key-rotation.md).

---

## 2. Banco de dados: Neon

1. **Criar o projeto** no Neon com a conta institucional, na região **AWS São Paulo (`aws-sa-east-1`)**. A região
   não pode ser alterada depois.
2. **Strings de conexão** (*Connect*):
    - **Direta** (host **sem** `-pooler`) → Hyperdrive com `plm_runtime`, migrations com a role dona e caixa pastoral com uma role por operador.
    - Use `?sslmode=require` e **remova** `&channel_binding=require`, que o driver da API não suporta.
3. **Aplicar as migrations** (fonte única de verdade: `backend/drizzle/`):

    ```bash
    cd backend
    export MIGRATION_DATABASE_URL='postgresql://<usuario>:<senha>@ep-<endpoint>.c-2.sa-east-1.aws.neon.tech/neondb?sslmode=require'
    pnpm db:migrate:dry-run   # lista: 0001_initial.sql, 0002_supabase_hardening_and_rls.sql
    pnpm db:migrate
    ```

4. **Verificação** (no *SQL Editor* do Neon):

    ```sql
    select relname, relrowsecurity from pg_class
     where relnamespace = 'public'::regnamespace and relkind = 'r' order by 1;   -- todas = true
    select filename, applied_at from schema_migrations order by 1;                -- 0001 e 0002
    ```

Detalhes do endurecimento: [Hardening do Banco](database-hardening.md). Configuração completa:
[Configuração do Banco (Neon)](../getting-started/database-setup.md).

---

## 3. Hyperdrive (conexões da API com o banco)

O Hyperdrive mantém conexões abertas com o Neon na rede da Cloudflare, o que corta o tempo de abertura de
conexão a cada requisição.

```bash
cd backend
pnpm exec wrangler hyperdrive create purelife-db \
  --connection-string="postgresql://<usuario>:<senha>@ep-<endpoint>.c-2.sa-east-1.aws.neon.tech/neondb?sslmode=require"
```

Configure o Hyperdrive com `plm_runtime` e copie o `id` para o bloco `[[hyperdrive]]` do `backend/wrangler.toml` (binding `HYPERDRIVE`). Esse binding fornece a conexão do Worker em produção.

**Verificação**: depois da etapa 7, `POST /api/forms/newsletter/confirm` com um token inexistente responde
`410` em menos de 1 s (a consulta passou pelo banco).

### 3.1 Cache de consultas do Hyperdrive (P5-REL-002, aplicado em 30/11/2026)

!!! success "Aplicado em 30/11/2026"
    O cache de consultas da configuração `purelife-db` foi **desabilitado** em 30/11/2026 (≈ 14:30 UTC), pelo painel da Cloudflare (*Armazenamento e bancos de dados → Postgres e MySQL (Hyperdrive) → `purelife-db` → Configurações → Caching → Desabilitar*), com a sessão autenticada da coordenação e confirmação expressa em chat. Decisão: [ADR-012](../adrs/ADR-012-hyperdrive-sem-cache-de-consultas.md). **Não** foi usado o `wrangler`; os comandos abaixo continuam válidos para quem preferir a CLI e para reconferir.

**Estado antes da mudança** (somente leitura, `wrangler hyperdrive get` com o Wrangler 4.162.0 do `backend`, em 29/11/2026 03:55 UTC): configuração `purelife-db` com `"caching": { "disabled": false }`; `max_age` e `stale_while_revalidate` **não** estão definidos, logo valem os padrões da Cloudflare (60 s e 15 s, segundo a [documentação do Hyperdrive](https://developers.cloudflare.com/hyperdrive/concepts/query-caching/)). Nenhum arquivo do `backend` define `caching`.

**Por que importa** (fatos da documentação da Cloudflare): o Hyperdrive **não invalida** o cache quando a aplicação grava; um `SELECT` parametrizado igual pode devolver o resultado antigo por até `max_age` e, na janela `stale_while_revalidate`, por mais alguns segundos.

**Onde o código lê depois de gravar** (`backend` `a9fc9bf`):

| Caminho | Leitura | Dentro de transação? | Efeito possível com cache |
|---|---|---|---|
| `infrastructure/db/idempotency.ts:54` | `SELECT` do evento após o `INSERT … ON CONFLICT` não alterar linha | **Não** | Pode devolver estado antigo (por exemplo `processing` já concluído): a API responde `409` em vez de `200 duplicate`, e o provedor reenvia. É **inferência** do código e da documentação; **não foi reproduzida em produção** |
| `contact-repository.ts`, `unit-of-work.ts`, `donation-repository.ts` (reencontrar o vencedor da chave) | `SELECT` após `INSERT … onConflictDoNothing` | Sim, em `db.transaction` | **Não extrapolado**: a documentação consultada não diz como o Hyperdrive trata consultas dentro de transações. Verificar no teste abaixo |

**Mudança equivalente pela CLI** (a aplicada foi a do painel):

```bash
cd backend
pnpm exec wrangler hyperdrive get 9194030c37b94749ba819e8428d40edf          # antes: "disabled": false
pnpm exec wrangler hyperdrive update 9194030c37b94749ba819e8428d40edf --caching-disabled
pnpm exec wrangler hyperdrive get 9194030c37b94749ba819e8428d40edf          # depois: "disabled": true
```

A configuração do `wrangler.toml` não muda (o `id` é o mesmo). A mudança vale para as próximas conexões; o pool e a conexão rápida do Hyperdrive continuam funcionando sem cache.

**Evidência operacional de 30/11/2026.** O painel do Hyperdrive e uma consulta de leitura pelo Wrangler mostraram o cache desabilitado. O Worker se conecta pelo binding com a role `plm_runtime`.

| Janela de produção (UTC) | Consultas registradas pelo Hyperdrive | Latência média por classificação |
|---|---|---|
| Antes, de 29/11 às 14:28 até 30/11 às 14:28 | 12 concluídas, todas `uncacheable` | 4 ms |
| Depois, em 30/11, das 14:32 às 21:44 | 50 concluídas, sem erro de consulta registrado | 33 `transaction` a 7 ms, 16 `uncacheable` a 132 ms e 1 `disabled` a 9 ms |

Fonte: [métricas do Hyperdrive](https://developers.cloudflare.com/hyperdrive/observability/metrics/), dataset `hyperdriveQueriesAdaptiveGroups`, filtrado pela configuração e agrupado por `cacheStatus` e `eventStatus`. As janelas tiveram durações e perfis de tráfego diferentes. A medição caracteriza o tráfego observado. A parcela de latência causada pela configuração permanece indeterminada. A chamada HTTP de referência tinha apenas uma amostra anterior.

O [teste de integração da rota de contato](https://github.com/purelifeministriesbrasil/backend/pull/69) enviou duas requisições idênticas em sequência ao aplicativo e conferiu o mesmo protocolo, uma submissão e um consentimento em PostgreSQL descartável. Ele usa um verificador de teste e envio de e-mail desativado. Os [670 testes do backend](https://github.com/purelifeministriesbrasil/backend/actions/runs/46516517377) passaram. Em produção, a [newsletter](dns-and-email.md) exerceu leitura e escrita pelo binding, envio de e-mail, confirmação e cancelamento. Os testes de integração de idempotência e as métricas de produção são evidências distintas para a [issue #23](https://github.com/purelifeministriesbrasil/documentation/issues/23).

**Rollback**: `pnpm exec wrangler hyperdrive update 9194030c37b94749ba819e8428d40edf --caching-disabled=false --max-age=60 --swr=15` (a ajuda do Wrangler 4.162.0 lista `--caching-disabled`, `--max-age` e `--swr`; a forma `=false` **não foi testada**. Pelo painel, o rollback é o botão **Habilitar** em *Caching*, que pede de novo a idade máxima e o *stale-while-revalidate*; o rollback pelo painel também **não foi exercitado**). Se o comando recusar, recrie a configuração pela documentação da Cloudflare e atualize o `id` em `wrangler.toml`.

---

## 4. Cloudflare: Turnstile

*Turnstile → Add widget*:

- Nome: `purelife-site` · Hostnames: `purelifeministriesbrasil.org`, `www.purelifeministriesbrasil.org` · Modo: *Managed*.
- Guarde a **Site Key** (pública → `PUBLIC_TURNSTILE_SITE_KEY`) e a **Secret Key** (cofre → `TURNSTILE_SECRET_KEY`).

!!! note
    As chaves de teste `1x0000…AA` são **recusadas** pelo Worker quando `ENVIRONMENT=production`. Em
    desenvolvimento local use as chaves de teste, porque a chave real só funciona nos hostnames cadastrados.

---

## 5. Resend (e-mail transacional)

1. *Domains → Add domain* `purelifeministriesbrasil.org`. Use **Auto configure** com a conta Cloudflare da
   organização ou copie os registros manualmente, sempre como **Somente DNS** (nuvem cinza). O Resend cria
   `resend._domainkey` (TXT) e os CNAMEs `send` e `rsend`; não crie MX nem SPF na raiz (o Zoho foi removido em 10/12/2026; o domínio não recebe e-mail).
2. *API Keys → Create* com permissão **Sending access** restrita ao domínio → `RESEND_API_KEY` (cofre).
3. Remetente (`EMAIL_FROM`) e destinatário dos avisos (`STAFF_NOTIFICATION_EMAIL`) ficam em `backend/wrangler.toml`.

!!! note "Proteção contra abuso (R5)"
    `RATE_LIMIT_MODE = "enforce"` em `backend/wrangler.toml` (desde 14/11/2026): acima do limite a API responde 429 com `Retry-After: 60`. Os bindings usam a configuração nativa `[[ratelimits]]` (`RL_CONTACT`, `RL_TRIAGE`, `RL_NEWSLETTER`, `RL_DONATION`, `namespace_id` 1001 a 1004); a versão anterior, `[[unsafe.bindings]]`, era aceita pelo Wrangler mas **não limitava** — confirmado em produção (40+ requisições sem 429 antes; 429 e `rate_limit.blocked` depois). Os limites são aproximados e contados por localidade da Cloudflare (ex.: Rio e São Paulo contam separadamente), então rajadas podem passar um pouco do valor. As rotas de formulário e de criação de doação exigem `Origin` ou `Sec-Fetch-Site` válidos (403 sem nenhum); webhooks não são afetados.
4. A verificação do domínio só conclui depois que a zona ficar **Active** (etapa 9).

---

## 6. Gateway PIX (opcional enquanto a chave PIX estiver em uso)

Por decisão da diretoria, o site exibe a **chave PIX do CNPJ** com botão de copiar e envio de comprovante pelo
WhatsApp (`PUBLIC_ENABLE_PIX_GATEWAY=false`). Para ligar o PIX dinâmico, escolha **um** provedor, defina
`PAYMENT_PROVIDER` em `backend/wrangler.toml` e publique o site com `PUBLIC_ENABLE_PIX_GATEWAY=true`.

=== "Asaas"

    1. Conta Asaas aprovada no CNPJ do ministério, com **chave PIX** cadastrada.
    2. *Integrações → API*: gere a chave de produção → `ASAAS_API_KEY` (cofre).
    3. *Clientes → Novo*: cadastre **“Doador Anônimo — doações pelo site”** com o CNPJ do ministério.
       Copie o ID (`cus_…`) → `ASAAS_DONATION_CUSTOMER_ID`. O Asaas exige cliente com CPF/CNPJ em toda
       cobrança; o e-mail do doador, quando informado, fica cifrado no nosso banco.
    4. *Integrações → Webhooks → Adicionar*:
        - URL: `https://api.purelifeministriesbrasil.org/api/webhooks/payment`
        - Token de autenticação: o valor gerado para `ASAAS_WEBHOOK_SECRET` (**nunca** a chave de API)
        - Eventos de cobrança: `PAYMENT_RECEIVED`, `PAYMENT_CONFIRMED`, `PAYMENT_OVERDUE`, `PAYMENT_DELETED`, `PAYMENT_REFUNDED`
        - Fila de envio: sequencial · Versão da API: v3
    5. Homologação: use primeiro `ASAAS_API_BASE_URL = "https://api-sandbox.asaas.com/v3"` com chaves de sandbox.

=== "Mercado Pago"

    1. *Suas integrações → Criar aplicação* (Checkout Transparente / Pagamentos online).
    2. *Credenciais de produção*: **Access Token** → `MERCADOPAGO_ACCESS_TOKEN` (cofre).
    3. *Webhooks*: URL `https://api.purelifeministriesbrasil.org/api/webhooks/payment`, evento **Pagamentos**;
       revele a **assinatura secreta** → `MERCADOPAGO_WEBHOOK_SECRET` (cofre).
    4. `MERCADOPAGO_PAYER_FALLBACK_EMAIL`: e-mail institucional usado como pagador quando o doador não informa
       o seu (o Mercado Pago exige `payer.email`).
    5. Em `wrangler.toml`: `PAYMENT_PROVIDER = "mercadopago"`.

As inscrições da **Viagem EUA** são pagas na plataforma da SEBI (link fixo na página `/viagem-eua/`) e não
passam pela API.

---

## 7. API: Cloudflare Workers

```bash
cd backend
pnpm exec wrangler login            # autentique com a conta da ORGANIZAÇÃO
pnpm exec wrangler whoami           # confirme a conta e o account ID

# Segredos obrigatórios (cada comando pede o valor; cole do cofre)
pnpm exec wrangler secret put TRIAGE_KEY_V1
pnpm exec wrangler secret put HASH_PEPPER
pnpm exec wrangler secret put TURNSTILE_SECRET_KEY
pnpm exec wrangler secret put RESEND_API_KEY
# Gateway (somente se ligado): ASAAS_* ou MERCADOPAGO_*

pnpm verify                          # lint + fronteiras + typecheck + testes
pnpm run deploy                      # publica e associa api.purelifeministriesbrasil.org
```

!!! info "Antes da zona ficar ativa"
    O domínio personalizado (`custom_domain` no `wrangler.toml`) só pode ser associado com a zona **Active** na
    mesma conta. Até lá, a API é publicada no endereço `workers.dev` com uma cópia local do `wrangler.toml`
    sem o bloco `[[routes]]` e com `workers_dev = true` (`wrangler.workersdev.toml`, fora do git):

    ```bash
    pnpm exec wrangler deploy --config wrangler.workersdev.toml
    ```

    Os segredos são do Worker `purelife-api` e valem para os dois endereços.

**Verificação**:

```bash
curl -s https://api.purelifeministriesbrasil.org/health                 # {"status":"healthy",...}
pnpm exec wrangler tail --format pretty                                 # logs JSON sem PII
```

Se algum segredo faltar, as rotas afetadas respondem `503` e o log mostra `config.invalid` com os **nomes**
das chaves inválidas.

---

## 8. Site: Cloudflare Pages

O projeto `purelife-site` recebe o site de duas formas. O caminho normal é o **pipeline do GitHub Actions** do repositório `frontend`; o upload manual fica como contingência.

### 8.1 Pipeline automático (padrão)

[`.github/workflows/ci.yml`](https://github.com/purelifeministriesbrasil/frontend/blob/21a5c876df1513a1f3982c225febb2e7e854e5af/.github/workflows/ci.yml) do `frontend`:

| Job | Quando roda | O que faz |
|---|---|---|
| `verify` | `push` e `pull_request` para `main` | pnpm 12 + Node 22, `pnpm install --frozen-lockfile`, `pnpm ci:verify` (typecheck, build com geração do CSP, verificações de topologia e de estilo inline) com valores públicos de teste |
| `deploy` | somente `push` em `main`, depois de `verify`, no *environment* `production` | Repete o build com `PUBLIC_TURNSTILE_SITE_KEY` vinda da variável do repositório (falha se vazia) e executa `pnpm exec wrangler pages deploy dist --project-name=purelife-site --branch=main` |

O deploy usa o segredo `CLOUDFLARE_API_TOKEN` do *environment* `production` (desde 11/12/2026; token `frontend-production-pages`, só *Conta → Cloudflare Pages: Editar* na conta do ministério; não existe mais cópia no nível do repositório) e o `concurrency` `pages-production` (sem cancelar execuções em andamento). `PUBLIC_ENABLE_PIX_GATEWAY` fica `"false"` no pipeline: **ligar o PIX dinâmico exige alterar o workflow** (alteração fora do escopo desta documentação).

!!! info "O que não foi verificado"
    A existência do segredo `CLOUDFLARE_API_TOKEN`, da variável `PUBLIC_TURNSTILE_SITE_KEY` e do *environment* `production` no GitHub, e o resultado de execuções reais do job `deploy`, **não foram verificados** nesta auditoria; o fluxo acima descreve o que o workflow declara.

!!! info "Integração Git do Cloudflare Pages (conferida em 30/11/2026)"
    O CI do `frontend` verifica que essa integração não gera mais preview (commit `f324fa0`, 30/11/2026).

    No painel (*Workers e Pages → `purelife-site` → Configurações → Build*), o projeto está conectado ao repositório `purelifeministriesbrasil/frontend` (ramificação de produção `main`, comando `npm run build`, saída `dist`), mas **"Implantações automáticas: Desabilitado"** e o card do projeto mostra "Implantações pausadas". Ou seja, existe um **terceiro caminho potencial** (a integração Git), **hoje desligado**: nenhum push dispara publicação por ela. Os caminhos ativos são os do workflow do `frontend` (seção 8.1) e a publicação manual (8.2). Ligar as implantações automáticas criaria um segundo publicador em paralelo ao workflow e exige decisão explícita. Leitura somente; nada foi alterado no painel.

### 8.2 Publicação manual (contingência)

A partir de um build local:

```bash
cd frontend
export PUBLIC_SITE_ORIGIN=https://purelifeministriesbrasil.org
export PUBLIC_API_URL=https://api.purelifeministriesbrasil.org
export PUBLIC_TURNSTILE_SITE_KEY=<site key do Turnstile>
export PUBLIC_ENABLE_PIX_GATEWAY=false
pnpm ci:verify                                                        # typecheck + build + verificações
cd ../backend
pnpm exec wrangler pages deploy ../frontend/dist --project-name purelife-site --branch main
```

- `--branch main` publica em produção; qualquer outro nome de branch gera uma **prévia** em
  `https://<branch>.purelife-site.pages.dev`, útil para revisão antes do merge.
- O build gera `dist/_headers` com o CSP calculado (hashes dos scripts inline + origem da API) e copia
  `public/_redirects` com os redirecionamentos 301 do site antigo.
- `PUBLIC_SITE_ORIGIN` é definida no pipeline mas **nenhum código do frontend a lê** (a origem está fixa em `site-config.ts` e `astro.config.mjs`).

**Verificação**:

```bash
curl -sI https://purelife-site.pages.dev/ | grep -i -E "content-security-policy|strict-transport|x-frame"
curl -sI https://purelife-site.pages.dev/triagem/ | grep -i cache-control   # no-store
```

Abra o site com o DevTools e confirme **zero** violações de CSP no console.

---

## 9. Zona DNS e troca de nameservers

1. **Adicionar a zona** `purelifeministriesbrasil.org` à conta da organização (plano Free).
2. **Corrigir os registros importados.** A varredura automática copia os IPs da Cloudflare antiga (a zona
   estava em outra conta Cloudflare), e não a origem real:
    - apague os registros **A** e **AAAA** com IPs `104.21.x`, `172.67.x` e `2606:4700:…`;
    - crie `A`, nome `@`, valor `158.69.199.156` (servidor do WordPress antigo), **com proxy**;
    - mantenha o `CNAME www` e os registros do Resend (os `MX` e `TXT` do Zoho existiam na época e foram removidos em 10/12/2026).
3. **DNSSEC**: confirme que está desligado no registrador (consulta RDAP: `delegationSigned: false`).
4. **Trocar os nameservers** no registrador (consta como **eNom** na consulta RDAP, mas é administrado pelo painel
   de domínios da **Locaweb**, que é lento: aguarde a resposta sem repetir o envio; vence em 16/08/2027) para os indicados pela Cloudflare: `ivy.ns.cloudflare.com` e `tanner.ns.cloudflare.com`.
5. Clique em **“Atualizei meus nameservers”** e aguarde o status **Active** (de minutos a 24 h).

**Verificação**: `nslookup -type=NS purelifeministriesbrasil.org 1.1.1.1` mostra `ivy` e `tanner`; o site
antigo continua abrindo e os e-mails do Zoho continuam chegando.

---

## 10. Virada do domínio

Executada em **21/11/2026**, com a zona ativa:

1. **API**: *GitHub → backend → Actions → Deploy API → Run workflow*, destino `domain` (associa
   `api.purelifeministriesbrasil.org`). O teste automático final do workflow pode falhar se o DNS ainda não
   propagou; rode `./go-live-final.sh verify` e, se passar, a publicação está correta.
2. **Resend**: o domínio ficou **Verified** sozinho depois da propagação.
3. **Site**: em *Workers & Pages → purelife-site → Custom domains*, adicione `purelifeministriesbrasil.org` e
   `www.purelifeministriesbrasil.org` (a Cloudflare troca o registro A do WordPress por `CNAME` para o Pages).
   Crie a *Redirect Rule* `www` → raiz (301, preservando a query string).
4. **Rate limiting**: regra por IP no host `api.`, 30 pedidos por 10 s ([DNS, E-mail e Borda](dns-and-email.md#3-regras-na-borda)).

---

## 11. Testes de fumaça em produção

| # | Ação | Resultado esperado |
|---|---|---|
| 1 | Enviar triagem de teste | Código `PLM-XXXX-XXXX` na tela; e-mail “[Triagem] …” com o conteúdo completo e “Responder” apontando para o e-mail informado |
| 2 | Ler a triagem pela caixa pastoral | `node --env-file=.env scripts/pastoral-inbox.mjs show PLM-… --reason "teste de implantação"` decifra; `audit_events` registra |
| 3 | Enviar contato | Código `CTT-XXXX-XXXX` |
| 4 | Inscrever e-mail na newsletter | E-mail de confirmação; link abre `/newsletter/confirmar/` e confirma |
| 5 | Doação | Chave PIX exibida e copiada; com gateway ligado, PIX de R$ 5,00 confirmado em `payment_charges` |
| 6 | Endereços antigos | `/sobre-nos/`, `/residencial/` e `/doacao/` redirecionam (301) para as páginas novas |
| 7 | Remover os registros de teste | Apague por SQL, em transação e por código de referência; apague antes `triage_consents`/`contact_consents` (chave estrangeira `RESTRICT`) |

---

## 12. Desativação do legado

1. **WordPress antigo**: depois da virada, avise o responsável pela hospedagem para desativá-la. Por decisão
   da diretoria, **nenhum dado** do site antigo (clientes, pedidos, doações, newsletter) é importado ou mantido;
   o backup recebido deve ser descartado. Ver [Migração do Site Antigo](legacy-migration.md).
2. **Supabase**: o projeto foi substituído pelo Neon; exclua-o em *Settings → General → Delete project*.
3. **Vercel**: não faz mais parte do projeto (confirmado pelo responsável em 07/11/2026); o `vercel.json` foi retirado do repositório. Nada a fazer, exceto conferir que nenhum domínio ainda aponta para ela.
4. **Cloudflare pessoal**: remova Workers, rotas e widgets Turnstile antigos.
5. **Rotacione** qualquer credencial que tenha circulado fora do cofre (senhas de contas, chaves de API,
   senha do banco). Siga o procedimento para a credencial afetada em [Rotação de Chaves](key-rotation.md).
   Em 07/12/2026 a coordenação decidiu não rotacionar as credenciais atuais por considerá-las seguras (risco
   aceito); a senha do administrador do WordPress segue um caso à parte, ligado à issue #30.

---

## 13. Rollback

| Componente | Como reverter |
|---|---|
| Worker | `pnpm exec wrangler deployments list` e `pnpm exec wrangler rollback <deployment-id>` |
| Pages | *Deployments* → implantação anterior → **Rollback to this deployment** |
| Domínio | Remova os *Custom domains* do Pages e recrie o registro `A @ 158.69.199.156` (com proxy) enquanto o WordPress existir |
| Banco | Migrations são *forward-only*. Em emergência, restaure um ponto anterior pelo Neon — ver [Backup & Recuperação](backup-recovery.md). Nunca edite uma migration já aplicada: o runner recusa checksum divergente. |
| Gateway | Desative o webhook no painel do provedor e publique o site com `PUBLIC_ENABLE_PIX_GATEWAY=false` |

---

## 14. Limitações conhecidas

- **Doação mensal**: `frequency = "monthly"` registra a intenção e emite apenas a primeira cobrança PIX; a
  recorrência automática (assinatura no gateway) ainda não foi implementada.
- **Painel pastoral**: a leitura de dados cifrados é feita pela CLI auditada `scripts/pastoral-inbox.mjs`; um
  painel web (ex.: protegido por Cloudflare Access) é evolução recomendada.
- **Publicação do site**: o deploy automático existe no workflow do `frontend` (seção 8.1); depende do segredo `CLOUDFLARE_API_TOKEN`, cuja configuração não foi verificada.
- **Wrangler**: o backend usa o Wrangler 4 do lockfile (`pnpm exec wrangler`); o job `deploy` do frontend ainda usa `npx --yes wrangler@3.114.0` (P4-OPS-001b).
  Atualizar para Wrangler 4 é recomendado em uma mudança dedicada.
