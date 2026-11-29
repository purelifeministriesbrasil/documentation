# Proteção de Branches e Checks Obrigatórios

!!! info "Situação em 13/11/2026"
    Proteção **aplicada e conferida** nos três repositórios com o script abaixo: PR e checks obrigatórios,
    sem force push nem exclusão da `main`, secret scanning com bloqueio de push, alertas do Dependabot e
    ambiente `production` restrito à `main`. Lembre: um merge em `main` do `frontend` publica o site e um
    merge em `documentation` publica esta documentação.

## Checks reais de cada repositório

| Repositório | Workflow | Check (nome exato) | Obrigatório |
|---|---|---|---|
| `backend` | `ci.yml` | `Lint, Boundaries, Typecheck, Tests and DB integration` | Sim |
| `backend` | `codeql.yml` | `Análise de segurança (CodeQL)` | Sim |
| `backend` | `deploy.yml` | `Verificação completa` / `Publicar Worker (…)` | Não (manual) |
| `backend` | `schema-sync.yml` | `src/schemas idêntico ao do frontend` | Não (só avisa em PR) |
| `frontend` | `ci.yml` | `Typecheck, Static Build, CSP and Topology` | Sim |
| `frontend` | `codeql.yml` | `Análise de segurança (CodeQL)` | Sim |
| `frontend` | `ci.yml` | `Deploy to Cloudflare Pages (production)` | Não (roda só após push em `main`) |
| `frontend` | `schema-sync.yml` | `src/schemas idêntico ao do backend` | Não (só avisa em PR) |
| `documentation` | `validate-docs.yml` | `mkdocs build --strict` | Sim |

Com a trava da Política de Privacidade em `ci:verify` (frontend#14), o check obrigatório do frontend falha
enquanto houver `[PREENCHER` — comportamento desejado.

## Como aplicar

A configuração completa está no script `aplicar-governanca-github.sh`, na pasta de trabalho que reúne os três
repositórios (fora deles). Exige admin da organização:

```bash
bash aplicar-governanca-github.sh
```

| Item | Configuração |
|---|---|
| `main` | PR obrigatório; checks obrigatórios da tabela acima; conversas resolvidas; sem force push; sem exclusão |
| Aprovações | 0 enquanto uma só pessoa mantém os repositórios (exigir 1 travaria os próprios PRs); suba para 1 quando houver um segundo revisor |
| Segurança | Alertas e correções automáticas do Dependabot; secret scanning com bloqueio de push |
| Higiene | Branch apagada após o merge |
| `backend` | Ambiente `production` restrito à branch protegida (usado pelo Deploy API) |

Conferência:

```bash
gh api repos/purelifeministriesbrasil/backend/branches/main/protection --jq '.required_status_checks.contexts'
```

## Governança de revisão e ambientes (P8-GOV-002)

!!! abstract "Decisão proposta em 29/11/2026, aguardando ratificação"
    A coordenação indicou, em conversa com a engenharia, o **aceite consciente de 0 aprovações obrigatórias** na `main` enquanto a revisão independente não for viável, com os controles compensatórios abaixo. Esta página registra a decisão como **proposta**: falta a ratificação por escrito da instituição e, por isso, a issue #27 continua aberta.

### Estado medido (`gh api`, 29/11/2026)

| Item | `documentation` | `backend` | `frontend` |
|---|---|---|---|
| Aprovações exigidas | 0 | 0 | 0 |
| Revisão de *code owner* exigida | não | não | não |
| Administradores sujeitos à regra (`enforce_admins`) | **não** | **não** | **não** |
| Checks obrigatórios | `mkdocs build --strict` | `Lint, Boundaries, Typecheck, Tests and DB integration`; CodeQL | `Typecheck, Static Build, CSP and Topology`; CodeQL |
| Conversas resolvidas obrigatórias | sim | sim | sim |
| Force push / exclusão da `main` | bloqueados | bloqueados | bloqueados |
| Ambientes | `github-pages`: só branches definidas | `production`: só branches protegidas | `Production` e `Preview`: **sem nenhuma regra** (o deploy do site publica a partir daí) |
| *Rulesets* | 0 | 0 | 0 |

Organização: plano **Free**; **autenticação em duas etapas não é exigida** pela organização (`two_factor_requirement_enabled: false`). Há **2 membros**, ambos com permissão de administração em `documentation` (`pedrohpsantos` e `heavensstudio191`).

### Decisão e critérios

| Pergunta da issue | Registro |
|---|---|
| Mínimo de mantenedores ativos | Hoje **1 ativo** (`pedrohpsantos`); o segundo membro existe, mas a atuação como revisor **não foi confirmada**. O mínimo desejado é 2 |
| Aprovação independente | **Não exigida** agora: com um só mantenedor, exigir 1 aprovação travaria os próprios PRs. **Passa a ser exigida (1 aprovação + *code owner*) assim que houver um segundo mantenedor que revise de fato**; o gatilho é decidido pela instituição |
| Revisores nos ambientes | Sem segundo revisor, um revisor obrigatório no `production` seria o próprio autor (sem valor). Com o segundo mantenedor, configurar revisores no `production` do `backend` e em `Production` do `frontend` |
| Ajuste imediato proposto | Restringir `Production` do `frontend` a branches protegidas (hoje sem regra), como o `backend` já faz — **não aplicado**; aguarda confirmação por ação |
| Exceção de emergência | Um administrador pode contornar a proteção (`enforce_admins` desligado). Uso restrito a incidente em produção (ver [Resposta a Incidentes](incident-response.md)), com PR de regularização no mesmo dia explicando causa e impacto |
| Trilha de auditoria | Histórico do PR/commit; **log de auditoria da organização** do GitHub (consulta limitada pelo plano Free: **não verificado**); o commit de bypass deve citar o incidente |
| Risco aceito | Um único autor pode mesclar e publicar sem segunda leitura; controles compensatórios: checks obrigatórios, CodeQL, Dependabot, secret scanning, `CODEOWNERS` apenas como lista de responsáveis (não bloqueia) |
| Pendência de segurança | Exigir 2FA na organização (ação do administrador, fora deste documento) |

!!! note "O que este PR não muda"
    Nenhuma regra de branch ou de ambiente foi alterada no GitHub. A evidência acima é o estado lido por `gh api`, sem dados sensíveis.
