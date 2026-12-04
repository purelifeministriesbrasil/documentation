# ADR-011 — Garantias reais da idempotência de webhooks

- **Status**: Substituído em partes pelo [ADR-013](ADR-013-fencing-lease-e-guarda-de-transicao.md) (04/12/2026): as seções 1 e 3 sobre fencing e trigger de regressão estão **superadas**; a correção do enunciado do ADR-005 (§2) continua válida. Este ADR não é reescrito.
- **Data**: 2026-11-29
- **Decisores**: Equipe de Engenharia Pure Life Ministries Brasil

---

## 1. Contexto da auditoria de 22/11/2026

O ADR-005 afirma, em "Impactos Positivos", **"zero risco de processamento duplicado de ofertas ou doações"**. A auditoria de 22/11/2026 (divergência D32) mostrou que o enunciado é exagerado. Conferência no `backend` (`a9fc9bf`):

- `infrastructure/db/idempotency.ts`: a reivindicação é um único `INSERT … ON CONFLICT (provider, event_id) DO UPDATE … WHERE status IN ('received','failed') OR (status = 'processing' AND processing_lease_until < now)`. Ela é atômica **por evento**, mas o lease (60 s) **expira**: se a primeira execução ainda estiver rodando, uma segunda reivindica o mesmo evento. Não há *fencing token*.
- A leitura após o `INSERT` que não alterou linha (ramo `already_processed` / `dead_letter` / `currently_processing`) é um `SELECT` **separado, fora de transação**; se a linha sumir entre os dois comandos, o código devolve `currently_processing` (`409`) e o provedor reenvia.
- `infrastructure/db/donation-repository.ts`: a mudança de estado da cobrança usa atualização condicional (`WHERE id = … AND status = <estado anterior>`), e `application/usecases/process-payment-event.ts` trata `charge.status === targetStatus` como já processado e rejeita transições que regridem (`confirmed → failed`).
- O banco **não** impede a regressão de estado: a única trigger de `payment_charges` mantém `updated_at` (`drizzle/0002…`).

## 2. Decisão

Corrigir o enunciado do ADR-005 sem reescrevê-lo:

1. A garantia oferecida é **processamento efetivamente único do efeito**, não execução única do código. O mesmo evento pode ser **executado mais de uma vez** (reentrega do provedor *at least once*, lease expirado), e o resultado final é o mesmo por causa de três camadas: chave única `(provider, event_id)`, máquina de estados e atualização condicional por estado anterior.
2. Resposta ao provedor, por situação, conforme o contrato em [Esquema de Doações](../schemas/donation-schema.md): `200 duplicate`, `409` com lease ativo, `500` em falha (retoma), `200` em `dead_letter` (o provedor **não** reenvia; recuperação é humana).
3. Quando houver risco de efeito colateral **não idempotente** (e-mail ao doador, lançamento contábil), ele precisa ter sua própria chave de idempotência; nenhum desses efeitos existe hoje no fluxo de webhook.

## 3. Alternativas consideradas em 29/11/2026

| Alternativa | Por que não agora |
|---|---|
| *Fencing token* no lease (contador monotônico conferido em cada escrita) | Mudança de código e de schema; o gateway está desligado e o efeito final já é idempotente. Reavaliar antes de ligar o gateway |
| Trigger no banco que proíba regressão de estado (`P3-SEC-002b`/`004` da auditoria) | Migration nova (`0005`), com backup prévio; planejada pela auditoria, ainda **não implementada** |
| Manter o texto "zero risco" | Afirmação que o código não sustenta |

## 4. Consequências da proposta de 29/11/2026

- A documentação (`RN-004` e o runbook de rotação do token do Asaas, quando mesclado) passa a dizer "efeito único" e descreve a duplicidade possível.
- Reavaliar este ADR junto com a escolha do gateway e com a migration `0005`.
- Esta correção é **documental**: nenhum teste novo foi escrito nem executado; os testes citados (`backend/tests/webhook.test.ts`) são os existentes.


## Implementação de 30/11/2026

O [backend#61](https://github.com/purelifeministriesbrasil/backend/pull/61) introduziu um token novo a cada reivindicação ou retomada. Apenas o titular atual conclui a linha em processamento. O [backend#62](https://github.com/purelifeministriesbrasil/backend/pull/62) introduziu a guarda de transições da cobrança no banco. `confirmed → refunded` continua permitido. A evidência cobre a implementação e seus testes de integração. A ativação de um gateway e o aceite operacional são decisões separadas.
