# Matriz de Divergências Documentais (D1–D33)

!!! abstract "Resumo"
    Registro das 33 divergências entre a documentação, o código, o SQL, os workflows e o runtime, apontadas pela auditoria de 22/11/2026 (issue [#26](https://github.com/purelifeministriesbrasil/documentation/issues/26)). Para cada linha: fonte da verdade, ação, PR e estado de validação. **Estado em 29/11/2026; os PRs listados ainda não estavam mesclados quando esta página foi escrita** — "Em PR" significa corrigido no PR citado, não em `main`.

## Como ler

| Estado | Significado |
|---|---|
| **Consistente** | A releitura confirmou que doc e código concordam; não foi alterado |
| **Em PR** | Corrigido no PR citado, conferido contra o código atual; vale após o merge |
| **Depende de terceiros** | A correção do documento depende de mudança de código ou de verificação em sistema externo (zona Cloudflare, painel) |
| **Aceito** | Divergência aceita formalmente com justificativa |

Fonte da verdade usada: `backend` `a9fc9bf`, `frontend` `760e3e5` (ambos `main` em 29/11/2026), `curl -I` em produção na mesma data e a auditoria (`FINAL-REPORT`, evidências EV-nnn). Onde a única fonte é a auditoria, a linha diz **"evidência da auditoria, não reverificada"**.

## Matriz

PRs: [26a #38](https://github.com/purelifeministriesbrasil/documentation/pull/38) (LGPD/retenção) · [26b #39](https://github.com/purelifeministriesbrasil/documentation/pull/39) (segurança) · [26c #40](https://github.com/purelifeministriesbrasil/documentation/pull/40) (operações/CI).

| D | Documento | Divergência | Sev. | Estado | Fonte da verdade | Ação / PR | Validação |
|---|---|---|---|---|---|---|---|
| D1 | `security/lgpd-compliance.md` | Newsletter "sem prazo e sem descadastro" | MÉDIO | Em PR | `0003/0004`, `newsletter-repository.ts` | 26a #38 | `mkdocs --strict` |
| D2 | idem | `subject` "não nulificado" | BAIXO | Em PR | `retention-policy.ts` (`[removido]`) | 26a #38 | idem |
| D3 | idem | Webhooks e auditoria "sem expurgo" | BAIXO | Em PR | `retention-policy.ts` (365 d) | 26a #38 | idem |
| D4 | idem | Falha de uma etapa para o expurgo | BAIXO | Em PR | `apply-retention.ts`, `purge-alert-log.ts` | 26a #38 | idem |
| D5 | `schemas/newsletter-schema.md` | "Sem descadastro nem expurgo" | BAIXO | Em PR | idem D1 | 26a #38 | idem |
| D6 | `requirements/functional.md` | `set-status` "não valida" | BAIXO | Em PR | `scripts/pastoral-inbox.mjs` | 26c #40 | idem |
| D7 | `operations/legacy-migration.md` | `?assunto=` pré-seleciona o assunto | BAIXO | Depende de terceiros | `frontend` `ContactForm.tsx` (ignora o parâmetro) | Doc corrigida em 26c #40; código em [frontend#56](https://github.com/purelifeministriesbrasil/frontend/pull/56) (aberto) | idem |
| D8 | `operations/database-hardening.md` | Banco "só pela API" | MÉDIO | Em PR | `migrate.mjs`, `pastoral-inbox.mjs` (`DATABASE_URL` direto) | 26c #40; papéis separados: P3-SEC-003 (fora desta matriz) | idem |
| D9 | `security/crypto-architecture.md` | Baseline `ca9737f` desatualizada | BAIXO | Em PR | `a9fc9bf` | Rótulo datado, 26c #40 | idem |
| D10 | `operations/key-rotation.md` | Newsletter "nunca expira" | BAIXO | Em PR | `retention-policy.ts` | 26a #38 | idem |
| D11 | `operations/deployment.md` | Só dois caminhos de publicação; a integração Git do Pages também está ativa | BAIXO | Depende de terceiros | Painel Cloudflare Pages (**sem acesso nesta sessão**) | Não alterado; conferir o painel | — |
| D12 | (sem página) | Beacon de Web Analytics na zona, sem menção na política | BAIXO | Depende de terceiros | `curl` com User-Agent de navegador em 29/11/2026: o HTML do apex **contém** `<script src="https://static.cloudflareinsights.com/beacon.min.js/…">` (sem User-Agent de navegador, o `curl` não o recebe); o toggle da zona não foi localizado | Issue [#25](https://github.com/purelifeministriesbrasil/documentation/issues/25) | — |
| D13 | `operations/branch-protection.md` | 0 aprovações com um mantenedor | — | **Consistente** | `gh api` em 29/11/2026 (`required_approving_review_count: 0`) | Nenhuma | `gh api` |
| D14 | `security/data-retention.md` | Primeira execução do cron "a conferir" | BAIXO | Em PR | Evidência da auditoria (EV-034/064), **não reverificada** | 26a #38 | idem |
| D15 | `frontend` `politica-de-privacidade.astro` | "Não compartilhada com terceiros"; reautenticação | MÉDIO | Depende de terceiros | Código + decisão jurídica (P8-LGPD-002) | [frontend#54](https://github.com/purelifeministriesbrasil/frontend/pull/54) (aberto) | — |
| D16 | `operations/database-hardening.md` | CI testa `anon`/RLS | — | **Consistente** | Auditoria | Nenhuma | — |
| D17 | `security/data-retention.md` | 180/180/7/30/365/365 | — | **Consistente** | `retention-policy.ts` | Nenhuma | leitura do código |
| D18 | `operations/go-live-checklist.md` | "0001–0003 aplicadas" | BAIXO | Em PR | Registro operacional (auditoria) | 26c #40 | idem |
| D19 | 21 páginas | Permalinks de baseline antiga | BAIXO | Em PR (parcial) | `a9fc9bf`, `760e3e5` | Regra de permalink e rótulo datado em `documentation-style.md`, 26c #40. **Permalinks não foram trocados em massa**: as linhas mudam | idem |
| D20 | `operations/backup-recovery.md` | RPO de 7 dias com dump semanal, sem teste | MÉDIO | Depende de terceiros | Painel Neon + teste de restauração | Issue [#22](https://github.com/purelifeministriesbrasil/documentation/issues/22) | — |
| D21 | `requirements/functional.md` RF-002 | Newsletter protegida por Turnstile | MÉDIO | Em PR | `newsletter.ts` (token só se vier); frontend sem token | Doc corrigida em 26b #39; código em [backend#49](https://github.com/purelifeministriesbrasil/backend/pull/49) e [frontend#53](https://github.com/purelifeministriesbrasil/frontend/pull/53) (abertos) | idem |
| D22 | `requirements/functional.md` RF-008 | "Sem descadastro" | BAIXO | Em PR | `0003/0004` | 26a #38 | idem |
| D23 | `requirements/business-rules.md` RN-002-B | Só triagem e contato expiram | BAIXO | Em PR | `retention-policy.ts` | 26a #38 | idem |
| D24 | `requirements/non-functional.md` RNF-004 | "HTTPS obrigatório com HSTS" | MÉDIO | Em PR (doc) / Depende de terceiros (zona) | `curl -I` em 29/11/2026: `http://api…` → **200 sem redirect** (e nas portas 8080, 8880, 2052, 2082, 2086, 2095) | Doc em 26b #39; correção na zona: issue [#24](https://github.com/purelifeministriesbrasil/documentation/issues/24) | `curl` |
| D25 | `security/data-retention.md` | 0004 via `go-live-final.sh` | MÉDIO | Em PR | Registro operacional (auditoria) | 26a #38 | idem |
| D26 | `operations/deployment.md` | "Wrangler 3" | BAIXO | Em PR | `backend/package.json` (`^4.162.0`); `frontend/ci.yml:95` (`3.114.0`) | 26c #40 | idem |
| D27 | `quality/dependency-updates.md` | Merge exige revisão CODEOWNERS | BAIXO | Em PR | Proteção da `main` (0 aprovações) | 26c #40 | idem |
| D28 | `backend` `.github/CODEOWNERS` | Revisão "exigida pela proteção" | BAIXO | Em PR | `gh api` em 29/11/2026 | [backend#53](https://github.com/purelifeministriesbrasil/backend/pull/53) | — |
| D29 | `security/threat-model.md` | Rate limit em modo `log` | MÉDIO | Em PR | `wrangler.toml` `enforce` (commit `41a4381`, 14/11/2026) | 26b #39 | idem |
| D30 | `security/threat-model.md` T8 | `Origin` ausente aceito | BAIXO | Em PR | `request-guards.ts` (sem Origin e sem `Sec-Fetch-Site` → 403) | 26b #39 | idem |
| D31 | `requirements/business-rules.md` RN-004 | "`confirmed` nunca regride" | BAIXO | Em PR (doc) / latente (código) | `donation-repository.ts:150`; só trigger de `updated_at` | 26b #39; trigger em `P3-SEC-002b`/`004` (fora desta matriz) | idem |
| D32 | `adrs/ADR-005…` | "Zero risco de duplicidade" | BAIXO | Em PR | `idempotency.ts`, `process-payment-event.ts` | ADR-011 (Proposto), 26b #39 | idem |
| D33 | `quality/testing-and-cicd.md` | Contagens e deploy manual | BAIXO | Em PR (parcial) | 28 arquivos de teste, 19 `.astro`, `deploy.yml` | 26c #40. **Número de casos de teste não reverificado** | idem |

## Resultado em 29/11/2026

- **Consistentes, sem ação:** D13, D16, D17.
- **Sem alteração em nenhum PR (dependem de verificação ou decisão externa):** D11 (painel Cloudflare), D12 (#25), D15 ([frontend#54](https://github.com/purelifeministriesbrasil/frontend/pull/54)), D20 (#22).
- **Documento corrigido em PR, mas com dependência aberta:** D7 (frontend#56), D21 (backend#49 e frontend#53), D24 (#24 e zona), D31 (trigger futura) e D28 (backend#53 é o próprio PR).
- **Documento corrigido em PR, sem dependência aberta:** D1–D6, D8–D10, D14, D18, D19 (parcial), D22, D23, D25–D27, D29, D30, D32, D33 (parcial).
- A issue #26 **não pode ser encerrada** até os PRs serem mesclados e as dependências acima serem resolvidas ou aceitas formalmente.
