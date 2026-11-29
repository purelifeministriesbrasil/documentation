# Matriz de Divergências Documentais (D1–D33)

!!! abstract "Resumo"
    Registro das 33 divergências entre a documentação, o código, o SQL, os workflows e o runtime, apontadas pela auditoria de 22/11/2026 (issue [#26](https://github.com/purelifeministriesbrasil/documentation/issues/26)). Para cada linha: fonte da verdade, ação, PR e estado de validação. **Atualizada em 29/11/2026, depois do merge dos PRs 26a–26d (#38–#41).** "Corrigido (main)" vale na `main` desta documentação; "Em PR" ainda não.

## Como ler

| Estado | Significado |
|---|---|
| **Consistente** | A releitura confirmou que doc e código concordam; não foi alterado |
| **Corrigido (main)** | Corrigido e mesclado na `main`, conferido contra o código da data indicada |
| **Em PR** | Corrigido em PR ainda aberto; só vale após o merge |
| **Depende de terceiros** | A correção do documento depende de mudança de código ou de verificação em sistema externo (zona Cloudflare, painel) |
| **Aceito** | Divergência aceita formalmente com justificativa |

Fonte da verdade usada: `backend` `a9fc9bf`, `frontend` `760e3e5` (ambos `main` em 29/11/2026), `curl -I` em produção na mesma data e a auditoria (`FINAL-REPORT`, evidências EV-nnn). Onde a única fonte é a auditoria, a linha diz **"evidência da auditoria, não reverificada"**.

## Matriz

PRs: [26a #38](https://github.com/purelifeministriesbrasil/documentation/pull/38) (LGPD/retenção) · [26b #39](https://github.com/purelifeministriesbrasil/documentation/pull/39) (segurança) · [26c #40](https://github.com/purelifeministriesbrasil/documentation/pull/40) (operações/CI).

| D | Documento | Divergência | Sev. | Estado | Fonte da verdade | Ação / PR | Validação |
|---|---|---|---|---|---|---|---|
| D1 | `security/lgpd-compliance.md` | Newsletter "sem prazo e sem descadastro" | MÉDIO | Corrigido (main) | `0003/0004`, `newsletter-repository.ts` | 26a #38 | `mkdocs --strict` |
| D2 | idem | `subject` "não nulificado" | BAIXO | Corrigido (main) | `retention-policy.ts` (`[removido]`) | 26a #38 | idem |
| D3 | idem | Webhooks e auditoria "sem expurgo" | BAIXO | Corrigido (main) | `retention-policy.ts` (365 d) | 26a #38 | idem |
| D4 | idem | Falha de uma etapa para o expurgo | BAIXO | Corrigido (main) | `apply-retention.ts`, `purge-alert-log.ts` | 26a #38 | idem |
| D5 | `schemas/newsletter-schema.md` | "Sem descadastro nem expurgo" | BAIXO | Corrigido (main) | idem D1 | 26a #38 | idem |
| D6 | `requirements/functional.md` | `set-status` "não valida" | BAIXO | Corrigido (main) | `scripts/pastoral-inbox.mjs` | 26c #40 | idem |
| D7 | `operations/legacy-migration.md` | `?assunto=` pré-seleciona o assunto | BAIXO | Corrigido (main) | `frontend` `ContactForm.tsx` (lê `assunto`, verificado em `b73e897`) | Doc em 26c #40, atualizada nesta revisão; código em [frontend#56](https://github.com/purelifeministriesbrasil/frontend/pull/56) (mesclado) | leitura do código |
| D8 | `operations/database-hardening.md` | Banco "só pela API" | MÉDIO | Corrigido (main) | `migrate.mjs`, `pastoral-inbox.mjs` (`DATABASE_URL` direto) | 26c #40; papéis separados: P3-SEC-003 (fora desta matriz) | idem |
| D9 | `security/crypto-architecture.md` | Baseline `ca9737f` desatualizada | BAIXO | Corrigido (main) | `a9fc9bf` | Rótulo datado, 26c #40 | idem |
| D10 | `operations/key-rotation.md` | Newsletter "nunca expira" | BAIXO | Corrigido (main) | `retention-policy.ts` | 26a #38 | idem |
| D11 | `operations/deployment.md` | Só dois caminhos de publicação; a integração Git do Pages também está ativa | BAIXO | Depende de terceiros | Painel Cloudflare Pages (**sem acesso nesta sessão**) | Não alterado; conferir o painel | — |
| D12 | (sem página) | Beacon de Web Analytics na zona, sem menção na política | BAIXO | Depende de terceiros | `curl` com User-Agent de navegador em 29/11/2026: o HTML do apex **contém** `<script src="https://static.cloudflareinsights.com/beacon.min.js/…">` (sem User-Agent de navegador, o `curl` não o recebe); o toggle da zona não foi localizado | Issue [#25](https://github.com/purelifeministriesbrasil/documentation/issues/25) | — |
| D13 | `operations/branch-protection.md` | 0 aprovações com um mantenedor | — | **Consistente** | `gh api` em 29/11/2026 (`required_approving_review_count: 0`) | Nenhuma | `gh api` |
| D14 | `security/data-retention.md` | Primeira execução do cron "a conferir" | BAIXO | Corrigido (main) | Evidência da auditoria (EV-034/064), **não reverificada** | 26a #38 | idem |
| D15 | `frontend` `politica-de-privacidade.astro` | "Não compartilhada com terceiros"; reautenticação | MÉDIO | Corrigido no `frontend` (parcial) | `politica-de-privacidade.astro` em `b73e897` lista Cloudflare, Neon e Resend como operadores | [frontend#54](https://github.com/purelifeministriesbrasil/frontend/pull/54) (mesclado). **A frase sobre reautenticação não foi reconferida**; validação jurídica da política segue pendente | leitura do código |
| D16 | `operations/database-hardening.md` | CI testa `anon`/RLS | — | **Consistente** | Auditoria | Nenhuma | — |
| D17 | `security/data-retention.md` | 180/180/7/30/365/365 | — | **Consistente** | `retention-policy.ts` | Nenhuma | leitura do código |
| D18 | `operations/go-live-checklist.md` | "0001–0003 aplicadas" | BAIXO | Corrigido (main) | Registro operacional (auditoria) | 26c #40 | idem |
| D19 | 21 páginas | Permalinks de baseline antiga | BAIXO | Corrigido (main), parcial | `a9fc9bf`, `760e3e5` | Regra de permalink e rótulo datado em `documentation-style.md`, 26c #40. **Permalinks não foram trocados em massa**: as linhas mudam | idem |
| D20 | `operations/backup-recovery.md` | RPO de 7 dias com dump semanal, sem teste | MÉDIO | Depende de terceiros | Painel Neon + teste de restauração | Issue [#22](https://github.com/purelifeministriesbrasil/documentation/issues/22) | — |
| D21 | `requirements/functional.md` RF-002 | Newsletter protegida por Turnstile | MÉDIO | Corrigido (main) | Frontend exige Turnstile ([frontend#53](https://github.com/purelifeministriesbrasil/frontend/pull/53)); backend também ([backend#49](https://github.com/purelifeministriesbrasil/backend/pull/49), `newsletter.ts`, `newsletter/schema.ts`), com `hostname` e `action` conferidos ([backend#55](https://github.com/purelifeministriesbrasil/backend/pull/55)) | Doc em 26b #39, atualizada em 29/11/2026 após o merge de backend#49 e #55 | leitura do código |
| D22 | `requirements/functional.md` RF-008 | "Sem descadastro" | BAIXO | Corrigido (main) | `0003/0004` | 26a #38 | idem |
| D23 | `requirements/business-rules.md` RN-002-B | Só triagem e contato expiram | BAIXO | Corrigido (main) | `retention-policy.ts` | 26a #38 | idem |
| D24 | `requirements/non-functional.md` RNF-004 | "HTTPS obrigatório com HSTS" | MÉDIO | Corrigido (main) na doc / Depende de terceiros (zona) | `curl -I` em 29/11/2026: `http://api…` → **200 sem redirect** (e nas portas 8080, 8880, 2052, 2082, 2086, 2095) | Doc em 26b #39; correção na zona: issue [#24](https://github.com/purelifeministriesbrasil/documentation/issues/24) | `curl` |
| D25 | `security/data-retention.md` | 0004 via `go-live-final.sh` | MÉDIO | Corrigido (main) | Registro operacional (auditoria) | 26a #38 | idem |
| D26 | `operations/deployment.md` | "Wrangler 3" | BAIXO | Corrigido (main) | `backend/package.json` (`^4.162.0`); `frontend/ci.yml:95` (`3.114.0`) | 26c #40 | idem |
| D27 | `quality/dependency-updates.md` | Merge exige revisão CODEOWNERS | BAIXO | Corrigido (main) | Proteção da `main` (0 aprovações) | 26c #40 | idem |
| D28 | `backend` `.github/CODEOWNERS` | Revisão "exigida pela proteção" | BAIXO | Em PR | `gh api` em 29/11/2026 | [backend#53](https://github.com/purelifeministriesbrasil/backend/pull/53) | — |
| D29 | `security/threat-model.md` | Rate limit em modo `log` | MÉDIO | Corrigido (main) | `wrangler.toml` `enforce` (commit `41a4381`, 14/11/2026) | 26b #39 | idem |
| D30 | `security/threat-model.md` T8 | `Origin` ausente aceito | BAIXO | Corrigido (main) | `request-guards.ts` (sem Origin e sem `Sec-Fetch-Site` → 403) | 26b #39 | idem |
| D31 | `requirements/business-rules.md` RN-004 | "`confirmed` nunca regride" | BAIXO | Corrigido (main) na doc / latente (código) | `donation-repository.ts:150`; só trigger de `updated_at` | 26b #39; trigger em `P3-SEC-002b`/`004` (fora desta matriz) | idem |
| D32 | `adrs/ADR-005…` | "Zero risco de duplicidade" | BAIXO | Corrigido (main) | `idempotency.ts`, `process-payment-event.ts` | ADR-011 (Proposto), 26b #39 | idem |
| D33 | `quality/testing-and-cicd.md` | Contagens e deploy manual | BAIXO | Corrigido (main), parcial | 28 arquivos de teste, 19 `.astro`, `deploy.yml` | 26c #40. **Número de casos de teste não reverificado** | idem |

## Resultado em 29/11/2026

- **Consistentes, sem ação:** D13, D16, D17.
- **Sem alteração em nenhum PR (dependem de verificação ou decisão externa):** D11 (painel Cloudflare), D12 (#25), D20 (#22).
- **Corrigido na `main`, com dependência aberta:** D21 (falta [backend#49](https://github.com/purelifeministriesbrasil/backend/pull/49)), D24 (#24 e zona), D31 (trigger futura), D15 (validação jurídica da política) e D19/D33 (parciais).
- **Em PR ainda aberto:** D28 ([backend#53](https://github.com/purelifeministriesbrasil/backend/pull/53)).
- **Corrigido na `main`, sem dependência aberta:** D1–D10, D14, D18, D22, D23, D25–D27, D29, D30, D32 (D7 depois do merge de frontend#56).
- A issue #26 **não pode ser encerrada** até as dependências acima serem resolvidas ou aceitas formalmente.
