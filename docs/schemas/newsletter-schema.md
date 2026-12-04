# Esquema de Validação: Inscrição na Newsletter

!!! note "Baseline de código atualizada em 04/12/2026"
    Os permalinks desta página foram movidos para o `main` atual (conferência de que cada caminho existe no novo commit):

    - backend: `f5d1388` (era `f02355d`)

    Os textos com baseline original foram escritos contra o commit anterior. **Não foram todos reconferidos** contra o código novo; a releitura depende de quem altera a página.

Valida inscrições do formulário `NewsletterForm.astro` + ilha `NewsletterSignup.tsx`, que **exige JavaScript e o Turnstile**: sem token não existe inscrição.

!!! info "Fonte de verdade"
    Código canônico: [`backend/src/schemas/newsletter/schema.ts`](https://github.com/purelifeministriesbrasil/backend/blob/f5d1388700c768901ab236b24c8cd2b4db9a0be2/src/schemas/newsletter/schema.ts). O repositório `frontend` mantém cópia **byte a byte**
    em `src/schemas/`, e os dois usam exatamente **Zod 4.6.7** pela API funcional `zod/mini` (menor no navegador, mesmas regras). Qualquer alteração deve ser feita nos dois
    repositórios no mesmo ciclo de release.

## Definição do schema (`zod/mini`)

```typescript
import { z } from "zod/mini";
import { emailSchema, policyVersionSchema, turnstileTokenSchema } from "../common/schema.js";

export const newsletterSchema = z.strictObject({
  email: emailSchema,
  website: z.optional(z.string().check(z.maxLength(0, "Campo de segurança inválido"))), // honeypot
  policyVersion: policyVersionSchema,
  turnstileToken: turnstileTokenSchema, // obrigatório: sem token não há inscrição
});
```

## Blocos compartilhados

Veja [Contratos Comuns](common-schema.md): telefone, e-mail, versão da política, token do Turnstile e `Idempotency-Key`, com exemplos validados e o contrato HTTP comum (403, 413, 415, 422, 503).

## Contrato HTTP

`POST /api/forms/newsletter` · `application/json` **ou** `application/x-www-form-urlencoded` · corpo ≤ 1 KiB. O `x-www-form-urlencoded` só é aceito quando traz `turnstileToken`; um POST nativo sem JavaScript não tem token e é recusado.

- Token **ausente**: `400 { "error": "turnstile_required" }` (JSON) ou `303` para `PUBLIC_SITE_ORIGIN/?inscricao=verificacao` (form). Nada é gravado nem enviado e o Siteverify nem é consultado.
- Token **inválido ou expirado**, Siteverify indisponível (timeout, HTTP não 2xx, JSON inválido), `hostname` fora da lista autorizada ou `action` diferente de `newsletter`: `403 turnstile_failed` (JSON) ou `303` para `?inscricao=verificacao` (form). Falha fechada: nada é gravado nem enviado.
- Token válido: com `Accept: application/json`, sempre `200 { "ok": true, "message": "..." }` (resposta **neutra**: não revela se o e-mail já existe, se caiu no honeypot nem se o teto global foi atingido); no form, `303` para `PUBLIC_SITE_ORIGIN/?inscricao=confirmar`.
- Parâmetros repetidos no form: `400`.

`POST /api/forms/newsletter/confirm` com `{ "token": "<43 caracteres base64url>" }` → `200` confirmado · `410` expirado/usado · `400` inválido.

## Invariantes

1. **Double opt-in**: o e-mail recebe um link `https://purelifeministriesbrasil.org/newsletter/confirmar/#token=...`. O token fica no **fragmento** (não vai a servidores nem ao `Referer`) e a confirmação exige `POST` explícito da página — scanners de e-mail que fazem `GET` não confirmam inscrições.
2. **Sem e-mail em claro**: deduplicação por `email_hash` (HMAC-SHA256 com `HASH_PEPPER`); o endereço fica cifrado. Apenas o SHA-256 do token é armazenado (válido por 48 h).
3. **Anti e-mail bombing**: reenvio de confirmação para o mesmo endereço no máximo a cada 15 minutos; inscrições `bounced`/`suppressed` nunca recebem novo envio.
4. **Turnstile obrigatório no servidor** (`backend#49` e `backend#55`, mesclados em 29/11/2026), verificado **antes** de qualquer gravação ou envio. Além do `success`, a resposta do Siteverify precisa trazer um `hostname` autorizado (o de `PUBLIC_SITE_ORIGIN` mais `TURNSTILE_ALLOWED_HOSTNAMES`) e a `action` `newsletter`; em produção, `action` ausente também é recusada. **Honeypot** (`website`) com dados inválidos recebe a mesma resposta neutra.
5. **Teto global de envios**: no máximo `NEWSLETTER_DAILY_CAP` (padrão **80**) e-mails de confirmação em qualquer janela móvel de 24 h, somando todos os IPs e instâncias (reserva atômica na tabela `newsletter_send_reservations`, sob `pg_advisory_xact_lock`, na mesma transação da inscrição). Com o teto esgotado a resposta continua neutra, nada é gravado e o log registra `newsletter.global_cap_reached` (sem dados pessoais). O limite protege a cota do plano gratuito do Resend (100 e-mails/dia por conta) e deixa a diferença para os avisos à equipe. A chave `RESEND_NEWSLETTER_API_KEY` é opcional (sem ela, usa `RESEND_API_KEY`); como a cota do Resend é por conta, isolar de fato os avisos internos exige outra conta ou plano.
6. **Prova de consentimento**: `policy_version` e `consented_at` gravados.
7. **Descadastro e retenção**: link de cancelamento de uso único (0003); pendentes apagadas após 7 dias e canceladas anonimizadas após 30 dias (0004). Ver [Controles de Privacidade](../security/lgpd-compliance.md).
