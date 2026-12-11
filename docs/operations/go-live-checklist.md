# Checklist de Go-live

Ordem obrigatória. Cada etapa de produção é uma operação **separada e identificável**, executada pelo
operador com a autorização correspondente. O script `go-live-final.sh` fica na pasta de trabalho que reúne
os três repositórios (fora deles); sem argumentos ele roda só `preflight`, que não altera nada.

!!! info "Situação em 21/11/2026"
    **No ar:** site, `www` → raiz, API em `api.`, e-mails com a identidade visual, limite de abuso no Worker e na
    borda, proteção de branches. Contato, triagem e newsletter testados no domínio oficial; `verify` com 7/7
    PASS; migration `0003` aplicada; registros de teste apagados. **Naquela data estavam pendentes:** Política de Privacidade e
    decisões de retenção (pastor/jurídico), transferência do registro do domínio, desligamento do legado.
    Health check **não** equivale a teste ponta a ponta.

!!! info "Decisões da coordenação em 07/12/2026"
    - **Rotação de senhas:** a coordenação decidiu não rotacionar `plm_runtime` nem outras credenciais agora, por considerá-las seguras. É risco aceito; reabrir se algum valor aparecer em captura, chat ou log ([Rotação de Chaves](key-rotation.md)).
    - **E-mail:** não existe caixa institucional no domínio; o canal do encarregado é o Gmail usado pela igreja. Os registros MX, SPF e DKIM do Zoho foram removidos da zona em 10/12/2026 ([DNS, E-mail e Borda](dns-and-email.md)).
    - **Pagamento:** sem gateway por enquanto; a doação é só pela chave PIX.
    - **Política:** aceite confirmado pela coordenação em 10/12/2026; a revisão jurídica foi dispensada.
    - **WordPress:** nada do site antigo será guardado (decisão de 10/12/2026); seguem pendentes o desligamento do servidor, a confirmação da agência e a senha de administrador (issue #30).
    - **Backup:** em 08/12/2026 a coordenação escolheu o R2 como destino e gerou uma chave GPG nova; a ativação do R2 e a primeira cópia real seguem abertas (issue #22).
    - **Retenção:** a rotina diária das 03:00 UTC executou sem erros nas 24 horas conferidas em 04/12/2026 no painel da Cloudflare; os detalhes de cada passo não foram abertos.

## 1. Pré-condições (não técnicas)

- [ ] **Backup independente** agendado, cifrado, com integridade validada e **uma restauração isolada medida**, e RPO/RTO aprovados pela instituição (**metas aprovadas em 30/11/2026: RPO ≤ 7 d, RTO ≤ 4 h; o restante do item segue pendente**; [Backup & Recuperação](backup-recovery.md#31-backup-independente-e-agendado); issue #22). **Não marcar sem evidência**; bloqueia o recebimento de dados sensíveis reais (R1 da auditoria).
- [x] Política publicada em 30/11/2026 pelo [frontend#69](https://github.com/purelifeministriesbrasil/frontend/pull/69). O responsável adotou as decisões técnicas sem revisão jurídica, conforme [frontend#41](https://github.com/purelifeministriesbrasil/frontend/issues/41).
- [x] Decisões de retenção R-RET-1, 3, 4 e 5 adotadas e implementadas em 21/11/2026 (R-RET-2 só se o gateway for ligado). Migration `0004` aplicada e API publicada em 21/11/2026 ([detalhes](../security/data-retention.md#colocar-em-vigor)).
- [x] `RATE_LIMIT_MODE = "enforce"` (bloqueio de abuso ativo desde 14/11/2026).
- [x] [Proteção de branches](branch-protection.md) aplicada (13/11/2026).
- [x] Registrador: nameservers da Cloudflare ativos (21/11/2026); DNSSEC desligado durante a troca.

## 2. Validação local

```bash
./go-live-final.sh preflight
./go-live-final.sh validate
```

`validate` executa, em cada repositório, os mesmos verificadores dos workflows: versão do pnpm
(`verify-package-manager --runtime`), sincronização de `src/schemas` nos dois sentidos, `pnpm verify`
(backend, com PostgreSQL descartável), `pnpm ci:verify` (frontend, com as quatro variáveis `PUBLIC_*` de
teste definidas explicitamente — nunca o `.env` local), `mkdocs build --strict`, `db:migrate:dry-run` e
`wrangler deploy --dry-run`.

## 3. Merges (um PR por vez)

- [x] backend#16 e frontend#15 juntos (o `schema-sync` falha em `main` se só um entrar) — mesclados.
- [x] documentation (sincronização) — mesclado; esta página e as demais foram atualizadas em 21/11/2026.
- [x] frontend#14 encerrado e substituído pelo frontend#69, mesclado e publicado.

```bash
./go-live-final.sh production merge <repo> <número-do-PR> <sha-do-head>
```

Exige a autorização `PLM_ALLOW_MAIN_MERGE`, que só o operador define no próprio ambiente. O script recusa PR em rascunho, check não aprovado e head diferente do SHA informado. Lembre: o merge no
`frontend` publica o site.

## 4. Backup → migration → deploy

```bash
./go-live-final.sh production backup      # exige PLM_ALLOW_PROD_MIGRATION, PLM_BACKUP_DIR, PLM_BACKUP_GPG_RECIPIENT
./go-live-final.sh production migrate     # exige PLM_ALLOW_PROD_MIGRATION e backup verificado < 60 min
./go-live-final.sh production deploy-api  # exige PLM_ALLOW_BACKEND_DEPLOY
```

- O backup usa a conexão **direta** do Neon (sem `-pooler`), lida de `PLM_PROD_DIRECT_DATABASE_URL` e
  repassada ao `pg_dump` só por variáveis `PG*` do processo filho — nunca em argumento de linha de comando.
- O dump é validado com `pg_restore --list`, cifrado com GPG para o destinatário informado, gravado fora
  dos repositórios com permissão restrita; o arquivo em claro é removido e um manifesto registra os SHA-256.
- Estado em produção: `0001`–`0004` aplicadas (a `0004` em 21/11/2026, precedida de `pg_dump` manual sem GPG, fora deste script; ver [Inventário de Retenção](../security/data-retention.md#colocar-em-vigor)).

## 5. Verificação

```bash
PLM_API_BASE=https://api.purelifeministriesbrasil.org PLM_SITE_BASE=https://purelifeministriesbrasil.org ./go-live-final.sh verify
```

Sem alterar registros: `/health` 200; confirmação da newsletter com token malformado → **400**; com token
válido e inexistente → **410**; cabeçalhos CSP, HSTS e `X-Frame-Options`; `/triagem/` com `no-store`.
Testes de fumaça manuais (envio real de formulário, leitura pastoral) seguem o
[runbook de implantação](deployment.md).

## 6. Reversão

```bash
./go-live-final.sh rollback
```

Mostra e valida o procedimento (rollback do Worker, do Pages, restauração do backup); não executa nada.

## 7. Depois do go-live

- [ ] Transferir o registro do domínio para a Cloudflare (código de autorização na Locaweb; DNSSEC depois).
- [ ] Desligar o WordPress/OVH, remover a conta Cloudflare antiga e rotacionar credenciais
      ([passo 12](deployment.md#12-desativacao-do-legado)).
- [x] Migration `0004` aplicada e API publicada (retenção em vigor).
- [x] Política de Privacidade publicada (item 1).
- [x] O guia de go-live da coordenação registra a conferência anterior em celular físico. A verificação desta entrega em duas larguras foi automatizada.
- [x] As sete verificações do script de go-live passaram no domínio oficial após o deploy de frontend#71, incluindo leitura pela API, cabeçalhos de segurança e `no-store` na triagem.
- [x] Newsletter verificada ponta a ponta em 30/11/2026, com recebimento no Gmail, autenticação e cancelamento pelo link do e-mail ([registro](dns-and-email.md)).
- [x] Lighthouse e axe executados no domínio publicado ([resultados](../quality/testing-and-cicd.md)).
- [ ] Aceite humano com leitor de tela nos três formulários.
