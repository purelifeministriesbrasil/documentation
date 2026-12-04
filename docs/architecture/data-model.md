# Modelo de Dados Relacional (Neon Postgres)

!!! note "Baseline de código atualizada em 04/12/2026"
    Os permalinks desta página foram movidos para o `main` atual (conferência de que cada caminho existe no novo commit):

    - backend: `f5d1388` (era `ca9737f`)

    Os textos com baseline original foram escritos contra o commit anterior. **Não foram todos reconferidos** contra o código novo; a releitura depende de quem altera a página.

Fonte de verdade: [`backend/drizzle/`](https://github.com/purelifeministriesbrasil/backend/blob/f5d1388700c768901ab236b24c8cd2b4db9a0be2/drizzle)
(`0001_initial.sql` + `0002_supabase_hardening_and_rls.sql`), espelhada coluna a coluna em
[`schema.ts`](https://github.com/purelifeministriesbrasil/backend/blob/f5d1388700c768901ab236b24c8cd2b4db9a0be2/src/infrastructure/db/schema.ts) (baseline `ca9737f`). Campos `*_ciphertext` / `*_cipher` são AES-256-GCM com IV próprio
(`*_iv`) e `key_version`; o AAD vincula `entidade:id:campo:versão`.

---

## 1. Diagrama Entidade-Relacionamento

```mermaid
erDiagram
    triage_submissions ||--o{ triage_consents : "consentimento"
    contact_submissions ||--o{ contact_consents : "consentimento"
    donation_intents ||--o{ payment_charges : "tentativas"
    payment_charges ||--o{ payment_webhook_events : "eventos"

    triage_submissions {
        uuid id PK
        text reference_code UK "PLM-XXXX-XXXX (NULL após expurgo)"
        text program_interest "residencial|online|esposas|indefinido"
        text contact_channel "email|telefone|whatsapp"
        text status "received|in_review|contacted|closed|purged"
        text contact_ciphertext "nome, e-mail, telefone, perfil"
        text report_ciphertext "relato opcional"
        smallint key_version
        uuid idempotency_key UK
        date created_month "métrica que sobrevive ao expurgo"
        timestamptz retention_until "created_at + 180 dias"
        timestamptz purged_at
        text purge_reason
        text purge_policy_version
    }
    triage_consents {
        uuid id PK
        uuid triage_submission_id FK
        text purpose
        text policy_version
        timestamptz granted_at
        text origin_route
    }
    contact_submissions {
        uuid id PK
        text reference_code UK "CTT-XXXX-XXXX"
        text subject
        text contact_ciphertext
        text message_ciphertext
        text status "received|answered|closed|purged"
        uuid idempotency_key UK
        timestamptz retention_until "created_at + 180 dias"
    }
    contact_consents {
        uuid id PK
        uuid contact_submission_id FK
        text purpose
        text policy_version
    }
    donation_intents {
        uuid id PK
        integer amount_cents "500..5000000"
        text frequency "one_time|monthly"
        text donor_email_hash "HMAC-SHA256 com pepper"
        text donor_email_cipher
        uuid idempotency_key UK
    }
    payment_charges {
        uuid id PK
        uuid donation_intent_id FK
        smallint attempt_number
        text provider "asaas|mercadopago"
        text provider_charge_id
        text status "pending|confirmed|failed|refunded|cancelled|expired"
        text pix_copy_paste
        timestamptz expires_at
        timestamptz confirmed_at
    }
    payment_webhook_events {
        uuid id PK
        text provider
        text event_id "UNIQUE(provider, event_id)"
        text process_status "received|processing|processed|ignored|failed|dead_letter"
        smallint attempts
        timestamptz processing_lease_until
        uuid charge_id FK
    }
    newsletter_subscriptions {
        uuid id PK
        text email_hash UK
        text email_cipher
        text status "pending|confirmed|unsubscribed|bounced|suppressed"
        text confirm_token_hash "SHA-256 do token"
        text policy_version
        timestamptz consented_at
        timestamptz confirm_sent_at
        timestamptz confirm_expires_at
        timestamptz unsubscribed_at "gravado no descadastro"
        smallint bounce_count
        timestamptz suppressed_at
    }
    newsletter_send_reservations {
        bigint id PK
        timestamptz reserved_at "instante da reserva de envio; sem dados pessoais"
    }
    audit_events {
        uuid id PK
        text actor
        text action "triage.contact_read, charge.amount_mismatch, ..."
        text reason
        text entity_type
        uuid entity_id
        jsonb metadata
    }
```

---

## 2. Regras de integridade relevantes

| Constraint | Garante |
|---|---|
| `triage_purged_clean` / `contact_purged_clean` | Registro `purged` não guarda código, ciphertext nem IV |
| `contact_cipher_present` | Contato ativo sempre tem mensagem e contato cifrados |
| `charge_provider_unq` | Uma cobrança por `(provider, provider_charge_id)` |
| `charge_attempt_unq` | Uma cobrança por tentativa de cada intenção (idempotência de criação) |
| `webhook_idempotency_unq` | Um registro por evento do provedor (lease ADR-005) |
| `*_idempotency_unq` | Uma triagem / contato / intenção por `Idempotency-Key` |
| `intent_amount_chk` | R$ 5,00 a R$ 50.000,00 |
| `intent_lease_pair_chk` | Token e prazo do lease de criação da cobrança existem juntos ou não existem (0006) |
| `charge_status_guard` (trigger) | Só transições da máquina de estados: `pending → confirmed/failed/cancelled/expired`, `expired → confirmed`, `confirmed → refunded`; demais recusadas com SQLSTATE `23514` (0008) |
| `webhook_processing_token` (coluna) | Fencing do lease de webhook: só o titular atual conclui o evento (0007) |
| `audit_events` imutável | Sem UPDATE/DELETE/TRUNCATE para roles comuns; expurgo só por `purge_audit_events()` (SECURITY DEFINER, piso de 365 dias), que grava `audit.purged` (0010) |
| `audit_pastoral_actor` (trigger) | Em sessões pastorais, `actor` é a role de login, sobrescrevendo valor informado (0011) |

`set_updated_at()` mantém `updated_at` em `triage_submissions` e `payment_charges`.

---

## 3. Matriz de acesso

| Ator | Acesso |
|---|---|
| Worker (`plm_runtime` via Hyperdrive; sem DDL, sem `BYPASSRLS`, sem DELETE em triagem/contato/cobranças) | Leitura/escrita conforme casos de uso; dados sensíveis só chegam cifrados |
| Migrations (credencial dona, `MIGRATION_DATABASE_URL`) | DDL e GRANT; nunca usada pelo Worker |
| Caixa pastoral (`plm_pastoral` / `plm_pastoral_editor`, uma role por pessoa) | Lê triagem/contato; altera só `status` (com `plm_pastoral_editor`); grava auditoria; não lê a trilha |
| `anon`, `authenticated` (Data API) | **Nenhum**: RLS sem políticas + `REVOKE ALL` (inclusive privilégios padrão) |
| Equipe pastoral | Caixa pastoral (`scripts/pastoral-inbox.mjs`) com motivo obrigatório e registro em `audit_events` com a identidade da role |
| Cron diário | Expurgo de triagens, contatos e webhooks; expurgo de auditoria vencida pela função `purge_audit_events()` |

---

## 4. Retenção (LGPD)

Resumo do comportamento **implementado**. A tabela completa, os detalhes do expurgo e as decisões pendentes estão em [Controles de Privacidade](../security/lgpd-compliance.md#3-retencao-comportamento-atual-por-tabela).

| Tabela | Expira? | Mecanismo |
|---|---|---|
| `triage_submissions` | Sim, 180 dias | Cron `0 3 * * *` nulifica código, programa, canal, ciphertexts, IVs e versão e marca `purged`; `created_month` permanece |
| `contact_submissions` | Sim, 180 dias | Mesmo cron; o `subject` passa a `[removido]` |
| `triage_consents`, `contact_consents` | Não | `revoked_at` existe, mas nenhum código o preenche |
| `newsletter_subscriptions` | Parcial | Pendentes apagadas após 7 dias; canceladas anonimizadas após 30 dias (fica o hash; `unsubscribed_at` gravado no descadastro). **Confirmadas não expiram** |
| `newsletter_send_reservations` | Sim, 24 h | Sem dados pessoais (só o instante). Linhas com mais de 24 h são apagadas a cada reserva; a tabela nunca passa do teto diário |
| `donation_intents`, `payment_charges` | **Não** | Prazo contábil/fiscal a definir pela organização |
| `payment_webhook_events` | Sim, 365 dias | Só eventos concluídos (`processed`, `ignored`, `dead_letter`) |
| `audit_events` | Sim, 365 dias | `ip_hash` existe e não é preenchido |

Os itens "Não" e as inscrições confirmadas da newsletter são **decisões pendentes** (R-RET-2 para doações, atrelada à escolha do gateway). Prazos vigentes e histórico em [Inventário de Retenção](../security/data-retention.md).
