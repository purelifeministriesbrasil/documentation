# Backup & Recuperação de Desastres (DR)

Este runbook define os procedimentos para garantir a continuidade operacional do banco no **Neon** e a
restauração de serviços em caso de desastre.

---

## 1. Metas de Recuperação

!!! warning "Objetivos internos, não verificados"
    Os valores abaixo são **objetivos de planejamento**. Nada no código ou na configuração dos repositórios os comprova, e não há registro de teste de restauração. Confirme no painel do Neon qual é a janela de restauração do plano em uso antes de depender dela.

| Objetivo | Valor proposto | Situação |
|---|---|---|
| RPO | **≤ 7 dias** (dump semanal agendado, seção 3.1). Dentro da janela do plano, o histórico do Neon pode ser mais fino | **Aprovado em 30/11/2026 por `pedrohpsantos` (coordenação)**, no chat da sessão. **Não calculado:** nenhum backup agendado existe ainda |
| RTO | **≤ 4 horas** (substitui a meta anterior de 1 hora, que nunca foi medida) | **Meta aprovada em 30/11/2026** pela mesma pessoa. **Nunca medido em produção**; ver o ensaio sintético na seção 5 |

**Janela de histórico do Neon, observada no painel em 30/11/2026** (*Backup & Restore* do branch `production`): plano **Free**, "restaurar de qualquer ponto nas últimas **6 horas**"; **sem snapshots agendados** ("Upgrade for schedules"). Logo, o dump semanal em GitHub Actions é o **único** backup além de 6 horas — o RPO de 7 dias depende totalmente dele.

!!! note "Retenção e backups"
    Dumps e pontos de restauração podem conter registros que o expurgo diário já removeu do banco ativo. A política de retenção desses arquivos é uma decisão pendente (ver [Controles de Privacidade](../security/lgpd-compliance.md#3-retencao-comportamento-atual-por-tabela)).

---

## 2. O que precisa de backup

| Item | Onde fica | Como proteger |
|---|---|---|
| Banco (tabelas, ciphertexts, auditoria) | Neon | Histórico do plano + `pg_dump` semanal |
| `TRIAGE_KEY_V1` (e versões seguintes) e `HASH_PEPPER` | Cofre da organização | Sem elas o backup do banco é ilegível; nunca guarde no mesmo lugar do dump |
| Segredos da API | Cloudflare (`wrangler secret`) + cofre | Recriáveis a partir do cofre |
| Código e conteúdo do site | GitHub | Os repositórios são a fonte de verdade |

---

## 3. Exportação manual (semanal e antes de manutenções)

Use a conexão **direta** do Neon (sem `-pooler`) e um `pg_dump` da mesma versão principal do servidor (consulte-a no painel do Neon; a CI do backend usa PostgreSQL 17):

```bash
pg_dump "postgresql://<usuario>:<senha>@ep-<endpoint>.c-2.sa-east-1.aws.neon.tech/neondb?sslmode=require" \
  -F c -b -v -f "backup_purelife_$(date +%Y%m%d).dump"
```

O arquivo contém apenas **ciphertext** nos campos sensíveis, mas ainda assim é dado pessoal: guarde-o em
armazenamento institucional com acesso restrito e apague cópias antigas conforme a política de retenção (ainda não definida).

---

### 3.1 Backup independente e agendado

Em 30/11/2026 foi criado o [repositório privado de operação](https://github.com/purelifeministriesbrasil/ops-backups). Ele contém o backup semanal, a verificação diária da idade da cópia e o ensaio de recuperação. A ativação de produção depende da instituição.

| Critério | Evidência ou decisão pendente |
|---|---|
| RPO e RTO | A coordenação aprovou perda máxima de 7 dias e recuperação em até 4 horas. A medição real segue pendente. |
| Recuperação sintética | O [ensaio privado](https://github.com/purelifeministriesbrasil/ops-backups/actions/runs/46516164160) gerou o dump com uma role de leitura, cifrou com GPG, conferiu SHA-256, decifrou, restaurou 11 tabelas e releu um registro fictício em outra base. |
| Acesso de produção | Confirmar versão do Postgres e conexão direta de leitura integral sob RLS para a role dedicada. Configurar os secrets no repositório privado. |
| Destino | **Cloudflare R2** (decisão da coordenação em 08/12/2026), bucket privado `plm-backups`. O workflow envia a cópia cifrada ao bucket, confere SHA-256 e tamanho, e a verificação diária lê o bucket ([ops-backups#1](https://github.com/purelifeministriesbrasil/ops-backups/pull/1)). Sem a variável `R2_BUCKET`, o workflow guarda um artefato do GitHub. Ativação do R2 na conta: **pendente**. |
| Custódia e retenção | A chave anterior foi perdida sem nunca ter cifrado um backup. Um par novo foi gerado em 08/12/2026 (impressão digital `5B576FC690BB075A99D27F427BFB6C7AD9D4B46A`), testado com cifra e decifra, e a parte privada ficou com a coordenação em gerenciador de senhas, com uma segunda pessoa e cópia impressa. Prazo das cópias aprovado em 08/12/2026: **56 dias** (oito semanas), aplicado em `BACKUP_RETENTION_DAYS` e na regra de expiração do bucket quando o R2 for ativado. |
| Aceite operacional | Ativar o agendamento, conferir um artefato real, verificar o alerta de cópia vencida, restaurar isoladamente e validar a leitura com as chaves da aplicação. Registrar a duração e a idade da cópia na [issue #22](https://github.com/purelifeministriesbrasil/documentation/issues/22). |


---

## 4. Restauração

=== "Pelo histórico do Neon"

    1. No painel do Neon, abra o projeto e vá em *Restore* (ou *Branches → Restore*).
    2. Escolha o ponto no tempo anterior ao incidente e restaure na branch principal (o Neon preserva o estado
       anterior numa branch de backup).
    3. A string de conexão não muda; o Hyperdrive continua válido.

=== "A partir de um dump"

    1. Crie um banco vazio (ou um projeto novo na região São Paulo).
    2. Restaure: `pg_restore -d "<conexão direta>" --no-owner -v backup_purelife_AAAAMMDD.dump`.
    3. Se a conexão mudou, atualize o Hyperdrive com a conexão direta de `plm_runtime` no banco de destino.

**Verificação** (em qualquer caso):

```sql
SELECT filename, applied_at FROM public.schema_migrations ORDER BY filename;
SELECT count(*) FROM public.triage_submissions;
SELECT count(*) FROM public.contact_submissions;
SELECT status, count(*) FROM public.payment_charges GROUP BY status;
```

Depois, rode `pnpm db:migrate:dry-run` no `backend` para confirmar que nenhuma migration ficou pendente e faça
um teste de leitura pela caixa pastoral.

---

## 5. Teste de restauração (simulado, sem tocar produção)

Faça **antes da entrega** e depois a cada trimestre ou mudança de provedor. O objetivo é medir o RTO real e provar que o dump é legível com as chaves guardadas no cofre.

**Pré-requisitos:** um `pg_dump` recente (seção 3), acesso ao cofre com `TRIAGE_KEY_V1` e `HASH_PEPPER`, e um destino **descartável** (branch nova do Neon ou PostgreSQL local). Nunca restaure sobre o banco de produção.

1. **Anote a hora de início** (para medir o RTO).
2. **Crie o destino descartável.** No Neon: *Branches → Create branch* a partir do ponto atual, com nome `teste-restauracao-AAAAMMDD`; copie a conexão **direta** desse branch. Local: `createdb purelife_restore_test`.
3. **Restaure o dump** no destino: `pg_restore -d "<conexão do destino>" --no-owner -v backup_purelife_AAAAMMDD.dump`. Esperado: termina sem erros fatais (avisos de ownership são normais).
4. **Confira as migrations:** `SELECT filename FROM public.schema_migrations ORDER BY filename;`. Compare nomes e checksums com o manifesto da origem na data do dump e valide com o migrador em modo de leitura.
5. **Confira contagens** (as da seção 4) e compare com a produção na mesma hora (podem diferir por novos envios).
6. **Prove que o dado é legível com as chaves do cofre.** No `backend`, defina no shell (sem gravar em arquivo) `PASTORAL_DATABASE_URL` da role individual no **destino de teste** e a chave `TRIAGE_KEY_V1` do cofre. Rode `node scripts/pastoral-inbox.mjs list`, escolha **um** código e rode `node scripts/pastoral-inbox.mjs show <CÓDIGO> --reason "teste de restauração"`. Esperado: os campos aparecem em texto legível. Erro de descriptografia significa que a chave do cofre não corresponde ao dump: trate como falha do teste.
7. **Descarte o destino** (apagar o branch do Neon ou `dropdb`) e apague o dump de teste conforme a política de retenção.
8. **Registre** no quadro abaixo.

| Data | Quem | Dump usado | Tempo total (RTO medido) | Resultado | Observações |
|---|---|---|---|---|---|
| 29/11/2026 12:43 UTC | Engenharia (assistente, a pedido) | Dump sintético: banco **local descartável** (PostgreSQL 18.7), migrations `0001`–`0004` aplicadas (**não cobre `0005`–`0011`**: o ensaio precisa ser repetido com todas), 2.000 linhas em `audit_events` e 2.000 em `payment_webhook_events`, **nenhum dado real**; 137.956 B | **1,64 s** de ponta a ponta (dump 0,35 s; `pg_restore --list` 0,29 s; criar banco 0,64 s; restaurar 0,35 s) | **Procedimento validado, não é RTO.** Contagens iguais (2.000/2.000), 9 tabelas e 91 constraints na origem e no destino; `pg_restore` sem erro com `--exit-on-error` | **Cifra GPG NÃO executada** (o `gpg-agent` do Git for Windows não inicia neste ambiente); **sem rede, sem Neon, sem Hyperdrive**; `schema_migrations` não existe aqui (criada por `migrate.mjs`); a leitura com a chave do cofre (passo 6) **não foi feita**. Não vale como RTO nem como prova de restauração de produção |
| (pendente) | | Backup real, não vazio, quando houver dado legítimo | | | RTO medido em produção: **pendente** |

Se o tempo medido passar da meta da seção 1 (proposta: 4 horas), ajuste a meta ou o processo. O resultado do teste é que valida (ou derruba) o RTO/RPO declarado; até lá ele continua "não verificado".

