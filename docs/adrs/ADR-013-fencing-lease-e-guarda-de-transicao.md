# ADR-013 — Fencing do lease de webhook e guarda de transição no banco

- **Status**: Aceito (implementado no `backend`; migrations `0007` e `0008`). Aceite registrado em 2026-12-04 com a aprovação do plano de fechamento da documentação pela coordenação.
- **Data**: 2026-12-04
- **Substitui**: as consequências do [ADR-011](ADR-011-garantias-reais-idempotencia-webhooks.md) sobre fencing e trigger de regressão. A decisão do [ADR-005](ADR-005-modelo-lease-idempotencia.md) continua vigente.
- **Decisores**: Equipe de Engenharia Pure Life Ministries Brasil

---

## 1. Contexto

O [ADR-011](ADR-011-garantias-reais-idempotencia-webhooks.md) (29/11/2026) registrou duas lacunas e as deixou como "futuras": (a) o lease de 60 s expira e uma segunda execução pode reivindicar o mesmo evento, sem *fencing token*; (b) o banco não impedia a regressão de estado de uma cobrança. Em 30/11/2026, o `backend` mesclou as duas correções. Esta decisão documenta o estado atual, conferido no código de `main` (`40588b5`).

## 2. Decisão

### 2.1 Fencing do lease de webhook (migration `0007`)

- Coluna `payment_webhook_events.processing_token` (UUID). Cada reivindicação ou retomada grava um token novo (`crypto.randomUUID()` em `infrastructure/db/idempotency.ts`).
- As escritas de conclusão e falha só alteram a linha se o token ainda for o do titular **e** o estado for `processing` (`asHolder`). Um worker cujo lease expirou e foi assumido por outro não consegue regredir `processed` para `failed`.
- A migration é aditiva: o Worker anterior segue funcionando.

### 2.2 Guarda de transição de cobrança (migration `0008`)

- Trigger `charge_status_guard` em `payment_charges`, chamando `guard_charge_status_transition()`. Espelha `src/domains/donations/state-machine.ts`:

| De | Para permitido |
|---|---|
| `pending` | `confirmed`, `failed`, `cancelled`, `expired` |
| `expired` | `confirmed` (Pix pago após a expiração nominal) |
| `confirmed` | `refunded` |
| `failed`, `cancelled`, `refunded` | nenhum (terminais) |

- Transição fora da matriz é recusada pelo banco (SQLSTATE `23514`). Atualizações que não mudam o status (`confirmed_at`, `updated_at`, outros campos) passam.

### 2.3 Garantias que continuam valendo

- Chave única `(provider, event_id)`, lease de 60 s, no máximo 5 tentativas, respostas `200 duplicate`, `409`, `500` e `200` em `dead_letter` (ver [Esquema de Doações](../schemas/donation-schema.md)).
- O efeito é único, não a execução: o mesmo evento pode ser executado mais de uma vez (ADR-011, §2.1).

## 3. Alternativas consideradas

| Alternativa | Situação |
|---|---|
| Fencing só na aplicação, sem coluna | Descartada: a checagem de titular precisa ser atômica com a escrita; a coluna permite isso na própria cláusula `WHERE` |
| Trigger que bloqueie qualquer `UPDATE` de cobrança | Descartada: bloquearia reconciliação de campos que não mudam o status |
| Idempotência na criação de cobrança no Asaas | Fora deste ADR: o Asaas não recebe `Idempotency-Key` (RN-004, R2); o gateway segue desligado |

## 4. Consequências

- O enunciado "não implementado" do ADR-011 e as linhas correspondentes da [Matriz de divergências](../quality/drift-matrix.md) (D31, D32) deixam de valer.
- A verificação do fencing e da guarda depende da suíte com PostgreSQL real do `backend` (`tests/`); esta documentação não reexecutou os testes.
- Reavaliar se o gateway de pagamento for ligado (ADR-011, §3).
