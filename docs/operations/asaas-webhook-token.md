# Rotação do Token do Webhook do Asaas

!!! warning "Asaas fora de uso (decisão de 30/11/2026)"
    A coordenação informou em 30/11/2026 que **o Asaas não será usado por enquanto**: a doação é apenas por **chave Pix**. Este runbook fica **pronto e sem rotação de teste**. **Antes de ativar o gateway**, execute a rotação de teste num sandbox do Asaas e preencha a seção 8; só então ligue `PAYMENT_PROVIDER`. A issue [#29](https://github.com/purelifeministriesbrasil/documentation/issues/29) foi encerrada como **não aplicável** (not planned), não como concluída.

!!! abstract "Resumo"
    Runbook para trocar o token que autentica os webhooks do Asaas (`asaas-access-token` ↔ `ASAAS_WEBHOOK_SECRET`), em rotação **normal** e **emergencial**, e para tratar reentregas. Escrito em 29/11/2026 a partir do código do `backend` (`a9fc9bf`) e da documentação oficial do Asaas. **Revisão por operações e backend: pendente. Rotação de teste: pendente** (ver [§8](#8-evidencia-de-rotacao-pendente)).

!!! info "Estado em 29/11/2026"
    O gateway de pagamento **ainda não foi escolhido**: `PAYMENT_PROVIDER` está comentado em `wrangler.toml` e o Worker responde `503` nas rotas de pagamento. Este procedimento só se aplica depois que o Asaas for habilitado. Nunca registre o valor do token em issue, PR, log, exemplo ou captura de tela.

## 1. Como o token funciona hoje

| Ponto | Comportamento | Fonte |
|---|---|---|
| Quem envia | O Asaas envia o token cadastrado no webhook em **todas** as notificações, no header `asaas-access-token` | [Asaas — Webhooks](https://docs.asaas.com/docs/sobre-os-webhooks) |
| Quem valida | `verifyWebhook` compara o header com `ASAAS_WEBHOOK_SECRET` em **tempo constante**; sem segredo configurado, **nada passa** (fail-closed) | `backend/src/infrastructure/payments/asaas.ts` |
| Quantos tokens | O Worker aceita **um único** valor. Não há segundo segredo nem sobreposição (`ASAAS_WEBHOOK_SECRET_NEXT` não existe) | mesmo arquivo; nenhum teste de rotação |
| Token inválido | Resposta `400 {"error":"invalid_signature"}` e log `webhook.rejected`; **nada é gravado** em `payment_webhook_events` | `backend/src/presentation/webhooks/payment.ts` |
| O que o token NÃO é | Não pode ser a API Key do Asaas (`ASAAS_API_KEY`); são segredos distintos | Asaas — Webhooks |
| Fora de escopo | Não há janela de tempo (`ts`) por token: ela rejeitaria reentregas legítimas e atrasadas | Auditoria P3-SEC-006 |

!!! warning "Consequência da ausência de sobreposição"
    Entre a troca de um lado e a do outro, os eventos recebem `400`. O Asaas trata a falha como entrega malsucedida e tenta de novo; **após 15 falhas consecutivas a fila do webhook pode ser interrompida**, e eventos parados por mais de **14 dias** são excluídos permanentemente (documentação do Asaas). Por isso a troca deve ser feita **em minutos**, com as duas pessoas/telas prontas, e seguida da verificação da fila ([§5](#5-verificacao-pos-rotacao)).

## 2. Responsáveis e custódia

| Papel | Responsabilidade | Pessoa |
|---|---|---|
| Mantenedor do backend | Publica o segredo no Worker e confere logs e banco | **a definir** (hoje: mantenedor do repositório `backend`) |
| Responsável pela conta Asaas | Altera o token no cadastro do webhook e reativa a fila, se pausada | **a definir pela instituição** |
| Guardião do cofre | Guarda a versão **atual** e a **anterior** do token (nome, data, quem trocou; nunca em chat, e-mail, issue ou repositório) | **a definir pela instituição** |

O cofre da organização é a única fonte do valor. Gere o token com um gerador criptográfico (por exemplo `openssl rand -hex 32`, 64 caracteres) e use **pelo menos 32 caracteres aleatórios**; confira no painel do Asaas se o tamanho é aceito.

## 3. Rotação normal (anual, saída de membro, ou preventiva)

Pré-requisitos: acesso ao cofre, ao painel do Asaas (Integrações → Webhooks) e ao `wrangler` autenticado na conta Cloudflare institucional. Faça em horário de baixo movimento e avise a equipe pastoral.

1. **Gerar** o token novo e **guardar no cofre** como "versão nova", mantendo a atual como "versão anterior" (será o rollback).
2. **Conferir o estado inicial** (somente leitura): fila do webhook **ativa** no Asaas e nenhum evento `failed` ou `dead_letter` pendente ([§6](#6-reentregas-e-investigacao)).
3. **Trocar os dois lados em sequência curta**, nesta ordem: Worker primeiro, depois Asaas.

    ```bash
    cd backend
    pnpm exec wrangler secret put ASAAS_WEBHOOK_SECRET    # cole o token NOVO quando solicitado
    ```

    `wrangler secret put` publica uma nova versão do Worker imediatamente; não é preciso `pnpm run deploy`. Em seguida, no painel do Asaas, edite o webhook e cole o **mesmo** token no campo de autenticação.
4. **Verificar** ([§5](#5-verificacao-pos-rotacao)).
5. **Registrar** a evidência sem o valor ([§8](#8-evidencia-de-rotacao-pendente)) e marcar no cofre a versão anterior como "revogada em AAAA-MM-DD".

Entre o Worker e o Asaas (passo 3), qualquer evento recebe `400` e será reenviado pelo Asaas. Como a identidade do evento é o `id` do payload, a reentrega **não duplica** efeitos ([§6](#6-reentregas-e-investigacao)).

## 4. Rotação emergencial (suspeita de exposição)

1. **Declare incidente** e siga [Resposta a Incidentes](incident-response.md). Não discuta o valor do token em canais abertos.
2. **Troque imediatamente** seguindo o §3 (gerar, Worker, Asaas). Não espere a janela de baixo movimento.
3. **Considere o que um token vazado permitia**: enviar eventos que o Worker aceitaria como autênticos. Em `process-payment-event.ts` o Worker **não consulta a API do Asaas** para confirmar o evento (diferente do Mercado Pago). Um evento forjado só altera uma cobrança se trouxer o `payment.id` de uma cobrança existente e, para confirmar, o **valor exato**; transições que regridem uma doação paga são rejeitadas. Isso é **inferência a partir do código**, não um teste.
4. **Conciliar o período de exposição** ([§6](#6-reentregas-e-investigacao)): compare as cobranças `confirmed` desde o início da suspeita com o painel do Asaas. Divergência = tratar como fraude e registrar em `audit_events`.
5. **Revogue** a versão exposta no cofre e registre a causa, o intervalo suspeito e as cobranças conferidas.

## 5. Verificação pós-rotação

| Verificação | Como | Esperado |
|---|---|---|
| Fila do webhook | Painel do Asaas → Logs de Webhooks e estado da fila | Fila **ativa**; entregas recentes com `200` |
| Fila pausada | Asaas — [Fila pausada](https://docs.asaas.com/docs/fila-pausada) | Se pausou, reative **depois** de corrigir o token e acompanhe o reenvio |
| Rejeições no Worker | `wrangler tail` ou logs do Worker, filtro `webhook.rejected` | Nenhuma ocorrência **após** a conclusão da troca no Asaas |
| Eventos no banco | consulta abaixo | Sem `failed`/`dead_letter` novos |
| Segredo antigo recusado | Reenvio de teste pelo painel do Asaas com o token antigo (ambiente sandbox) | `400 invalid_signature` |

```sql
-- Somente leitura. Sem dados pessoais.
select process_status, count(*) as eventos, max(received_at) as ultimo
from payment_webhook_events
where provider = 'asaas' and received_at > now() - interval '24 hours'
group by process_status order by process_status;
```

## 6. Reentregas e investigação

O Asaas usa entrega **at least once**: o mesmo evento pode chegar mais de uma vez, e o `id` do payload deve evitar processamento duplicado. No Worker isso é a tabela `payment_webhook_events`, com `UNIQUE (provider, event_id)` e o modelo de lease descrito no [ADR-005](../adrs/ADR-005-modelo-lease-idempotencia.md).

| Situação ao receber o evento | Resposta do Worker | O que o Asaas faz |
|---|---|---|
| Evento novo | processa e responde `200` | conclui |
| Já processado ou ignorado | `200 {"received":true,"duplicate":true}` | conclui |
| Lease ativo (60 s) em outra execução | `409`, corpo vazio | tenta de novo |
| Falha ao processar (`charge_not_found`, `concurrent_update`, exceção) | `500`; evento vira `failed` | tenta de novo; o reenvio **retoma** o evento |
| Mais de 5 tentativas (`attempts > 5`) | `200` e log `webhook.dead_letter`; evento vira `dead_letter` | considera entregue |
| Token inválido | `400`; nada gravado | tenta de novo (conta como falha) |
| Tipo de evento não mapeado | processado como `unsupported_event` e `200` | conclui |

Pontos de atenção:

- Um evento em **`dead_letter` é confirmado ao Asaas com `200`** e **nunca mais é reenviado**; só um humano recupera. Consulte-os sempre:

    ```sql
    select event_id, event_type, attempts, last_error_code, last_error_at, received_at
    from payment_webhook_events
    where provider = 'asaas' and process_status in ('failed','dead_letter')
    order by received_at desc;
    ```

- `409`, `500` e `400` contam como falhas para o limite de 15 do Asaas; um evento preso em `processing` além do lease volta a ser reivindicado na próxima entrega.
- **Critérios para investigar**: qualquer `dead_letter`; `failed` com mais de 1 hora; cobrança `pending` no Worker e paga no painel do Asaas; `audit_events.action in ('charge.amount_mismatch','charge.transition_rejected')`.
- Reentrega legítima após a rotação usa o **token novo** e cai em `already_processed` ou é retomada, sem alterar o estado final da cobrança. Isso decorre do código e dos testes de duplicidade em `backend/tests/webhook.test.ts`; **não foi reexecutado em ambiente real** (pendente).

Eventos são retidos por 365 dias em `payment_webhook_events` (ver [Retenção de Dados](../security/data-retention.md)).

## 7. Rollback

Se, depois da troca, o Asaas continuar recebendo `400` e a causa for o token (valor colado errado, espaço extra):

1. Recupere do cofre a **versão anterior** (ainda não revogada).
2. Repita o §3 com o valor anterior (Worker, depois Asaas) e verifique o §5.
3. Registre o motivo e só então gere um novo token.

Não revogue a versão anterior no cofre até a verificação do §5 passar. Em rotação **emergencial** não há rollback para o valor exposto: gere outro.

## 8. Evidência de rotação (pendente)

Nenhuma rotação foi executada ainda; o gateway está desligado e, em 30/11/2026, a coordenação informou que **não há sandbox do Asaas** disponível. A rotação de teste (e os campos pendentes abaixo) só pode ser feita quando houver sandbox habilitado e o gateway for ligado; registre aqui, **sem o valor do token**:

| Campo | Valor |
|---|---|
| Data e hora (BRT) de início e fim da janela | pendente |
| Quem trocou o Worker / quem trocou o Asaas | pendente |
| Eventos com `400` durante a janela e se foram reentregues | pendente |
| Fila do Asaas ativa após a troca (captura sem segredo) | pendente |
| Resultado do teste com o token antigo (`400`) | pendente |
| Revisão de operações / backend | **Feita em 30/11/2026 por `pedrohpsantos`** (coordenação/administrador), que declarou ter revisado o runbook em ambos os papéis. Revisão **por uma só pessoa**: não houve segundo revisor de backend. Isto não substitui a rotação de teste |

## Melhoria futura (não implementada)

Aceitar dois tokens durante a troca (`ASAAS_WEBHOOK_SECRET` e `ASAAS_WEBHOOK_SECRET_NEXT`) eliminaria a janela de `400` e o risco de pausa da fila. Exige mudança e testes no `backend`; decisão registrada em 29/11/2026: **manter só o runbook** enquanto o gateway estiver desligado.
