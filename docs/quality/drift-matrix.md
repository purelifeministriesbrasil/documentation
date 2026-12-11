# Matriz de Divergências Documentais (D1–D33)

!!! abstract "Resumo"
    Registro das 33 divergências entre a documentação, o código, o SQL, os workflows e o runtime, apontadas pela auditoria de 22/11/2026 (issue [#26](https://github.com/purelifeministriesbrasil/documentation/issues/26)). Para cada linha: fonte da verdade, ação, PR e estado de validação. **Atualizada em 30/11/2026 com as evidências dos três repositórios.** "Corrigido (main)" vale na `main` desta documentação; "Em PR" ainda não.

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
| D11 | `operations/deployment.md` | Só dois caminhos de publicação; a integração Git do Pages também está ativa | BAIXO | Corrigido (main) | Painel Cloudflare Pages em 30/11/2026: repositório `frontend` conectado, **"Implantações automáticas: Desabilitado"**, "Implantações pausadas" | Nota em `deployment.md` §8 (a integração existe, porém desligada); somente leitura | leitura do painel |
| D12 | `operations/dns-and-email.md` §5 | Beacon de Web Analytics na zona, sem menção na política | BAIXO | Corrigido (main) | `curl` com User-Agent de navegador em 30/11/2026 (≈ 14:34 UTC): **0** referências a `cloudflareinsights` em `/`, `/triagem/`, `/contato/`, `/politica-de-privacidade/`; RUM em **Desabilitar** no painel; CSP sem `cloudflareinsights` | Issue [#25](https://github.com/purelifeministriesbrasil/documentation/issues/25), `dns-and-email.md` §5 | `curl` |
| D13 | `operations/branch-protection.md` | 0 aprovações com um mantenedor | — | **Consistente** | `gh api` em 29/11/2026 (`required_approving_review_count: 0`) | Nenhuma | `gh api` |
| D14 | `security/data-retention.md` | Primeira execução do cron "a conferir" | BAIXO | Corrigido (main) | Evidência da auditoria (EV-034/064), **não reverificada** | 26a #38 | idem |
| D15 | `frontend` `politica-de-privacidade.astro` | "Não compartilhada com terceiros"; reautenticação | MÉDIO | Corrigido no `frontend`; **aceite da política confirmado pela coordenação em 10/12/2026**; revisão jurídica dispensada pela coordenação | `frontend` `main`: a política lista Cloudflare, Neon e Resend como operadores (§4), não declara analytics (coerente com o Web Analytics desligado) e **não contém** mais a palavra "reautentic" (busca em 30/11/2026) | [frontend#54](https://github.com/purelifeministriesbrasil/frontend/pull/54) (mesclado). A coordenação **informou em 30/11/2026** que o pastor aceitou a política depois de conversar com assessoria jurídica da instituição; **não há documento nem parecer anexado**, e o assistente não validou juridicamente | leitura do código
| D16 | `operations/database-hardening.md` | CI testa `anon`/RLS | — | **Consistente** | Auditoria | Nenhuma | — |
| D17 | `security/data-retention.md` | 180/180/7/30/365/365 | — | **Consistente** | `retention-policy.ts` | Nenhuma | leitura do código |
| D18 | `operations/go-live-checklist.md` | "0001–0003 aplicadas" | BAIXO | Corrigido (main) | Registro operacional (auditoria) | 26c #40 | idem |
| D19 | Referências ao código | Permalinks históricos sem contexto | BAIXO | Referências verificadas | Objetos Git dos três repositórios | Cada caminho e intervalo de linhas referenciado foi conferido no commit indicado. As páginas sem data receberam a referência da revisão. | Engenharia |
| D20 | `operations/backup-recovery.md` | RPO de 7 dias com dump semanal, sem teste | MÉDIO | **Aceito formalmente** pela coordenação em 04/12/2026, até a conclusão da [#22](https://github.com/purelifeministriesbrasil/documentation/issues/22) | Painel Neon + teste de restauração (pendentes) | Risco residual: não há backup independente com RPO/RTO medidos; a janela de restauração do plano Neon Free segue como única proteção. Reavaliar ao concluir a #22 | Coordenação (decisão de 04/12/2026) |
| D21 | `requirements/functional.md` RF-002 | Newsletter protegida por Turnstile | MÉDIO | Corrigido (main) | Frontend exige Turnstile ([frontend#53](https://github.com/purelifeministriesbrasil/frontend/pull/53)); backend também ([backend#49](https://github.com/purelifeministriesbrasil/backend/pull/49), `newsletter.ts`, `newsletter/schema.ts`), com `hostname` e `action` conferidos ([backend#55](https://github.com/purelifeministriesbrasil/backend/pull/55)) | Doc em 26b #39, atualizada em 29/11/2026 após o merge de backend#49 e #55 | leitura do código |
| D22 | `requirements/functional.md` RF-008 | "Sem descadastro" | BAIXO | Corrigido (main) | `0003/0004` | 26a #38 | idem |
| D23 | `requirements/business-rules.md` RN-002-B | Só triagem e contato expiram | BAIXO | Corrigido (main) | `retention-policy.ts` | 26a #38 | idem |
| D24 | `requirements/non-functional.md` RNF-004 | "HTTPS obrigatório com HSTS" | MÉDIO | Corrigido (main) | `curl` em 30/11/2026 (≈ 14:34 UTC): `http://api…` → **301** para HTTPS nas 7 portas (80, 8080, 8880, 2052, 2082, 2086, 2095); `POST` por HTTP → 301 (antes 410); `https://api…/health` → 200 com HSTS. Antes (29/11): 200 sem redirect | Doc em 26b #39; zona: "Sempre usar HTTPS" ligado em 30/11/2026, issue [#24](https://github.com/purelifeministriesbrasil/documentation/issues/24) | `curl` |
| D25 | `security/data-retention.md` | 0004 via `go-live-final.sh` | MÉDIO | Corrigido (main) | Registro operacional (auditoria) | 26a #38 | idem |
| D26 | `operations/deployment.md` | "Wrangler 3" | BAIXO | Corrigido (main) | `backend/package.json` (`^4.162.0`); `frontend/ci.yml:95` (`3.114.0`) | 26c #40 | idem |
| D27 | `quality/dependency-updates.md` | Merge exige revisão CODEOWNERS | BAIXO | Corrigido (main) | Proteção da `main` (0 aprovações) | 26c #40 | idem |
| D28 | `backend` `.github/CODEOWNERS` | Revisão "exigida pela proteção" | BAIXO | Corrigido (main) | `gh api` em 29/11/2026 (`required_approving_review_count: 0`) | [backend#53](https://github.com/purelifeministriesbrasil/backend/pull/53) | `gh api` |
| D29 | `security/threat-model.md` | Rate limit em modo `log` | MÉDIO | Corrigido (main) | `wrangler.toml` `enforce` (commit `41a4381`, 14/11/2026) | 26b #39 | idem |
| D30 | `security/threat-model.md` T8 | `Origin` ausente aceito | BAIXO | Corrigido (main) | `request-guards.ts` (sem Origin e sem `Sec-Fetch-Site` → 403) | 26b #39 | idem |
| D31 | RN-004 | Transição de cobrança e conclusão do lease | BAIXO | Corrigido (main) | [backend#61](https://github.com/purelifeministriesbrasil/backend/pull/61), [backend#62](https://github.com/purelifeministriesbrasil/backend/pull/62) | RN-004 e ADR-011 atualizados em 30/11/2026 | Engenharia |
| D32 | `adrs/ADR-005…` | "Zero risco de duplicidade" | BAIXO | Corrigido (main) | `idempotency.ts`, `process-payment-event.ts`, migrations `0007`/`0008` | ADR-011 (correção do enunciado) e ADR-013 (fencing e guarda implementados), 04/12/2026 | leitura do código |
| D33 | Testes e CI/CD | Contagens e deploy manual | BAIXO | Corrigido (main) | [CI backend](https://github.com/purelifeministriesbrasil/backend/actions/runs/46516517377), [CI frontend](https://github.com/purelifeministriesbrasil/frontend/actions/runs/46516350219) | Totais obtidos dos jobs, com etapas de build e publicação conferidas | Engenharia |

## Resultado em 30/11/2026

- **Consistentes, sem ação:** D13, D16, D17.
- **Corrigido na `main`, com dependência aberta:** D20 depende do aceite operacional de #22. D15 foi encerrado com o aceite confirmado pela coordenação em 10/12/2026.
- **Corrigido na `main`, sem dependência aberta:** D1–D12, D14, D18–D19, D21–D33 (D7 depois do merge de frontend#56).
- A issue #26 **não pode ser encerrada** até as dependências acima serem resolvidas ou aceitas formalmente.
