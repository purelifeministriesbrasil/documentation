# Testes e CI/CD

!!! note "Baseline de código atualizada em 04/12/2026"
    Os permalinks desta página foram movidos para o `main` atual (conferência de que cada caminho existe no novo commit):

    - backend: `f5d1388` (era `40588b5`)
    - backend: `f5d1388` (era `ca9737f`)
    - frontend: `21a5c87` (era `a3aa6d9`)

    Os textos com baseline original foram escritos contra o commit anterior. **Não foram todos reconferidos** contra o código novo; a releitura depende de quem altera a página.

Estado em 30/11/2026, com as execuções do [backend](https://github.com/purelifeministriesbrasil/backend/actions/runs/46516517377) e do [frontend](https://github.com/purelifeministriesbrasil/frontend/actions/runs/46516350219). As medições de novembro nas seções seguintes estão datadas.

---

## 1. Suítes de teste

| Repositório | Ferramenta | O que existe | O que não existe |
|---|---|---|---|
| `backend` | Vitest com PostgreSQL 17 | 46 arquivos, 670 testes aprovados. Inclui migrations, acessos, domínios, rotas e retentativa de contato sobre banco real descartável. | Teste da recuperação real de produção e aceite de gateways externos |
| `frontend` | Vitest e Playwright | 6 arquivos e 80 testes de unidade/componentes aprovados. 42 testes de navegador aprovados. Build com CSP, checagem de tipos e topologia. | Validação humana com leitor de tela |
| `documentation` | `mkdocs build --strict` (local e em PR) | Links, nav e avisos do MkDocs | Verificação de Mermaid; verificação automática contra o código |

Mapa dos arquivos do backend: [`tests/README.md`](https://github.com/purelifeministriesbrasil/backend/blob/f5d1388700c768901ab236b24c8cd2b4db9a0be2/tests/README.md). Regra do projeto: fluxo novo que manipula dado sensível precisa de um caso em [`canary.test.ts`](https://github.com/purelifeministriesbrasil/backend/blob/f5d1388700c768901ab236b24c8cd2b4db9a0be2/tests/canary.test.ts).

## 2. Pipelines (GitHub Actions)

| Repositório | Workflow | Gatilhos | Jobs / etapas |
|---|---|---|---|
| `backend` | [`ci.yml`](https://github.com/purelifeministriesbrasil/backend/blob/f5d1388700c768901ab236b24c8cd2b4db9a0be2/.github/workflows/ci.yml) | `push` e `pull_request` em `main` | Postgres 17 como serviço; pnpm 12, Node 22; `pnpm lint` (ESLint + fronteiras); `pnpm typecheck`; cria roles `anon`/`authenticated`; `pnpm db:migrate`; prova que `anon` não lê `triage_submissions`; `pnpm test` (com `TEST_DATABASE_URL`); `wrangler deploy --dry-run` (bundle). **Não publica o Worker** |
| `frontend` | [`ci.yml`](https://github.com/purelifeministriesbrasil/frontend/blob/21a5c876df1513a1f3982c225febb2e7e854e5af/.github/workflows/ci.yml) | `push` e `pull_request` em `main` | Job `verify`: pnpm 12, Node 22, `pnpm ci:verify`. Job `deploy` (só `push` em `main`, ambiente `production`): rebuild com a site key real e `pnpm exec wrangler pages deploy` no projeto `purelife-site` |
| `documentation` | [`deploy-pages.yml`](https://github.com/purelifeministriesbrasil/documentation/blob/beb4a18febc32092b352f96eea984d9ace52a3ae/.github/workflows/deploy-pages.yml) | `push` em `main` e `workflow_dispatch` | Python 3.12, `pip install -r requirements.txt`, `mkdocs build --strict`, publica no GitHub Pages |

O deploy do Worker é **manual**, disparado pelo workflow `deploy.yml` (`workflow_dispatch`, só em `main`, ambiente `production`) ou por `pnpm run deploy`, conforme o [runbook](../operations/deployment.md).

Workflows adicionados nos PRs de R7 e R8 (2026-11-07):

| Repositório | Workflow | Gatilhos | O que faz |
|---|---|---|---|
| `documentation` | `validate-docs.yml` | `pull_request` para `main` e manual | `pip install -r requirements.txt` e `mkdocs build --strict` em diretório temporário; não publica nada |
| `backend`, `frontend` | `schema-sync.yml` | `pull_request`, `push` em `main`, semanal e manual (falha) | Compara `src/schemas/` com o do repositório irmão pelo script `verify-schema-sync.mjs` (cópia idêntica nos dois repositórios); o check é obrigatório em PR que altera `src/schemas` e informativo para os demais |
| `backend`, `frontend` | `ci.yml` | (já existente) | Passo `verify-package-manager` garante que o pnpm em uso é o de `packageManager` (12.18.0) e que a action não declara `version:` |

### Validação da documentação em PR

Resolvida em R8: antes, um link quebrado só falhava depois do merge. O workflow `validate-docs.yml` roda `mkdocs build --strict` em todo PR para `main`. Ainda não há validação dos diagramas Mermaid.

## 3. Critérios antes de publicar

| Alteração em | Execute |
|---|---|
| `frontend` | `pnpm ci:verify` |
| `backend` | `pnpm verify`; com banco descartável, `pnpm db:migrate` + `pnpm test` com `TEST_DATABASE_URL` |
| Migrations | Nova migration, nunca editar uma aplicada; conferir `schema.ts` |
| Schemas | Copiar byte a byte para o outro repositório |
| `documentation` | `mkdocs build --strict` local, sem avisos |

## 4. Versões declaradas na CI × validação local

| Item | Declarado nos workflows | Validação local da auditoria (07/11/2026) |
|---|---|---|
| Node | 22 (`actions/setup-node`) | 22.23.4 |
| pnpm | **12.18.0** (campo `packageManager`; `pnpm/action-setup` sem `version:`) | 10.28.0 (primeira rodada) **e 12.18.0** (reprodução com a versão da CI) |
| PostgreSQL | **17** (`postgres:17`) | 16 (primeira rodada) **e 17.5** (reprodução, binário embutido descartável) |
| Python (docs) | 3.12 | 3.11+ |

### Resultados da reprodução com as versões da CI

Executada em cópias de trabalho descartáveis (`git archive` dos commits auditados), sem alterar `frontend` nem `backend`.

| Verificação | pnpm 10.28 / PG 16 | pnpm 12.18 / PG 17.5 |
|---|---|---|
| Backend `pnpm verify` | PASS (108 passaram, 6 puladas) | PASS (108 passaram, 6 puladas) |
| Backend `db:migrate` em banco vazio | PASS | PASS (2 migrations; segunda rodada idempotente) |
| Backend `anon` sem acesso a `triage_submissions` | PASS | PASS (`permission denied`) |
| Backend testes com banco real | PASS (114/114) | PASS (114/114, 17 arquivos) |
| Frontend `pnpm ci:verify` | PASS (18 páginas, 9 hashes de CSP) | PASS (18 páginas, 9 hashes de CSP) |
| Backend `wrangler deploy --dry-run` (bundle) | PASS | **Não repetido** com pnpm 12 (repetido depois, com pnpm 12.18 e Wrangler 4: PASS) |
| `pnpm deploy` sem `run` | Falha (`ERR_PNPM_NOTHING_TO_DEPLOY`), comando nativo | Também é comando **nativo** (`pnpm help deploy`: "Deploy a package from a workspace"); use `pnpm run deploy` |

Limitações da reprodução: o PostgreSQL 17.5 veio de um binário embutido (`embedded-postgres`) e não da imagem `postgres:17` do GitHub Actions (o Docker não estava disponível); `pnpm 12.18.0` é a versão mais recente do major 12 no registro, e o workflow pede apenas `12`.

## 5. O que nenhum pipeline verifica

- Estado real de produção (Cloudflare, Neon, Resend, DNS, gateways).
- Existência do segredo `CLOUDFLARE_API_TOKEN`, da variável `PUBLIC_TURNSTILE_SITE_KEY` e do ambiente `production` no GitHub.
- Core Web Vitals, acessibilidade e as medidas de tamanho do ADR-009 (R9).
- Publicações de produção têm histórico próprio. O [deploy do Worker](https://github.com/purelifeministriesbrasil/backend/actions/runs/46516141881) e a [publicação do site](https://github.com/purelifeministriesbrasil/frontend/actions/runs/46516774573) passaram em 30/11/2026.

Riscos relacionados: [R1–R9](../security/threat-model.md#5-riscos-e-pendencias-conhecidos).

---

## 6. Acessibilidade e desempenho: medição local (07-08/11/2026)

Método, repetível: `pnpm build` no frontend; servir `dist/` com um servidor estático (`python3 -m http.server`); abrir cada página no Chromium (Playwright) em 1280 px e 375 px; rodar `axe-core` com as regras WCAG 2.0/2.1 A e AA e *best-practices*; rodar Lighthouse (mobile e desktop) em sete páginas.

| Medida | Resultado | Limite |
|---|---|---|
| axe-core, 16 páginas × 2 larguras | 4 regras violadas antes; **0 violações** depois das correções (frontend #13) | Teste automático cobre só parte do WCAG; não substitui leitor de tela e navegação por teclado feitos por pessoas |
| Lighthouse local | Acessibilidade 100 e SEO 100 nas 7 páginas; desempenho 96 a 100; melhor prática 96 a 100 | Sem CDN, sem os cabeçalhos do Cloudflare e sem rede real: **não é medição do site publicado** |

### Verificação no domínio publicado em 30/11/2026

| Verificação | Resultado |
|---|---|
| axe-core 4.14.1 | 18 páginas em 375 e 1280 px. Após a publicação de [frontend#71](https://github.com/purelifeministriesbrasil/frontend/pull/71), as 36 verificações responderam HTTP 200 e terminaram com zero violações nas regras WCAG 2.0/2.1 A/AA e boas práticas selecionadas. A rolagem percorreu o conteúdo e aguardou as animações. |
| Lighthouse 13.6.0 | Sete páginas no domínio oficial, em mobile e desktop, após [frontend#70](https://github.com/purelifeministriesbrasil/frontend/pull/70). Nas 14 medições, desempenho de 98 a 100, acessibilidade e boas práticas 100. SEO 100 nas páginas indexáveis e 69 na triagem, configurada com `noindex`. Medição de laboratório com Chrome Headless Shell 149. |
| Teclado | No domínio oficial, Tab e Shift+Tab alcançaram os campos de contato e newsletter e permitiram sair e voltar. Na entrada da triagem, Tab alcançou as duas opções de idade. |
| Validação humana | O guia da coordenação registra a conferência anterior em celular físico. Falta percorrer os três fluxos com NVDA ou VoiceOver. |

### Auditoria de responsividade (21/11/2026)

Repetível sem ferramentas extras: sirva `dist/` (`pnpm build` com as quatro variáveis `PUBLIC_*` explícitas) e carregue
cada página em um `iframe` com o tamanho de cada resolução. Em cada uma, meça o **texto real** (`Range.getClientRects`)
em vez de `scrollWidth`, porque o site usa `overflow-x: hidden`, que esconde o transbordo; procure também texto cortado
por contêineres e elementos de texto sobrepostos. Faça sempre um **teste de controle** (injete um texto largo e confirme
que o detector o acusa) e desative as animações de entrada.

Resoluções cobertas: 320×568, 360×800, 390×844, 430×932, 640×360, 768×1024, 1024×768, 1280×720, 1366×768,
1440×900, 1920×1080 e 2560×1440, em 15 páginas. Resultado depois das correções (frontend: título do hero, contador da
triagem, e-mail do contato, botões da editora e dos programas): **sem texto fora da tela, cortado ou sobreposto**; o
conteúdo fica centralizado com no máximo 1440 px. O detector mede geometria: não substitui olhar em aparelhos
reais nem teste com leitor de tela.

## Verificações acrescentadas no fechamento técnico (2026-11-12)

Valem após o merge de backend#16 e frontend#15.

| Repositório | Verificação | O que prova |
|---|---|---|
| `backend` | `tests/migrate-lib.test.ts`, `tests/migrate.db.test.ts` | Checksum independente de EOL, dry-run sem escrita, lock contra execução concorrente, recusa de nome inválido/órfão/fora de ordem |
| `backend` | `tests/rls.db.test.ts` | Com `GRANT SELECT` explícito, `anon` lê 0 linhas nas 9 tabelas (RLS ativa), com controle negativo |
| `backend` | `tests/pastoral-inbox.db.test.ts` | `pastoral-inbox list` não exibe nada se a auditoria falhar |
| `backend` | `tests/rate-limit.test.ts` | Modos `log` (só registra) e `enforce` (429) nas três rotas da newsletter, com contadores independentes |
| `backend` | `tests/scrubber-values.test.ts` | PII redigida pelo valor; campos reservados do log não sobrescritos |
| `frontend` | `verify-dist-secrets.mjs` (em `ci:verify`) | Nenhum padrão de credencial de servidor no build |
| `frontend` | `verify-topology.mjs` | Falha se `'unsafe-inline'`/`'unsafe-eval'` voltar à CSP |
| `frontend` | job `deploy` | Recusa chave de teste do Turnstile |

Os testes `*.db.test.ts` criam um banco descartável a partir de `TEST_DATABASE_URL` e o removem ao final;
sem a variável eles são pulados — no CI ela é sempre definida, e um run com testes pulados não conta como
aprovação.

## Análise contínua e publicação da API

- **CodeQL** (`codeql.yml`) em `backend` e `frontend`: a cada PR, push em `main` e toda segunda-feira.
- **Dependabot** nos três repositórios; política em [Dependências, Segurança Contínua e Releases](dependency-updates.md).
- **Deploy API** (`backend/.github/workflows/deploy.yml`): publicação manual do Worker que reutiliza o `ci.yml` (mesma verificação) antes de publicar, no ambiente `production`.
