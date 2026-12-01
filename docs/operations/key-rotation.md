# Procedimento de Rotação de Chaves e Segredos

Rotacione a cada 12 meses, quando um membro com acesso deixar a equipe, ou **imediatamente** diante de qualquer
suspeita de exposição.

---

## 1. Chave de cifra de campo (`TRIAGE_KEY_Vn`)

O Worker mantém um chaveiro: lê todas as variáveis `TRIAGE_KEY_V1`, `TRIAGE_KEY_V2`, … e cifra novos dados com
`TRIAGE_KEY_CURRENT_VERSION`. Cada registro guarda sua `key_version`, e o AAD inclui a versão — dados antigos
continuam legíveis com a chave antiga.

```bash
openssl rand -base64 32                       # nova chave → cofre da organização
cd backend
pnpm exec wrangler secret put TRIAGE_KEY_V2
# wrangler.toml: TRIAGE_KEY_CURRENT_VERSION = "2"
pnpm run deploy
```

Verificação: envie uma triagem de teste e confirme `key_version = 2` no banco.

**Quando a chave antiga pode ser removida**: triagens e contatos são expurgados após 180 dias e newsletters pendentes ou canceladas em 7 e 30 dias, mas inscrições **confirmadas** da newsletter e e-mails de doadores **não expiram**. Mantenha `TRIAGE_KEY_V1` no Worker e no cofre enquanto existir qualquer
linha com `key_version = 1`:

```sql
select 'triage' t, count(*) from triage_submissions where key_version = 1
union all select 'contact', count(*) from contact_submissions where key_version = 1
union all select 'newsletter', count(*) from newsletter_subscriptions where key_version = 1
union all select 'donation', count(*) from donation_intents where key_version = 1;
```

!!! danger "Exposição de chave"
    Se uma chave **vazou**, adicionar uma nova não protege os dados antigos. É preciso re-cifrar os registros
    existentes (decifrar com Vn, cifrar com Vn+1 com o novo AAD) — **não existe script nem teste** para isso no repositório (R7); trate como
    incidente de segurança. A caixa pastoral apenas decifra e não re-cifra.

## 2. Pepper de e-mail (`HASH_PEPPER`)

Trocar o pepper invalida a deduplicação: o mesmo e-mail passa a gerar outro `email_hash`. Rotacione apenas em caso
de exposição; nesse cenário, recalcule os hashes decifrando os e-mails (script manual) ou aceite reconfirmações.

## 3. Segredos de integrações

| Segredo | Onde gerar | Passos |
|---|---|---|
| `plm_runtime` | Neon, na branch de produção | Atualize o cofre e a conexão direta do Hyperdrive conforme o [runbook de roles](https://github.com/purelifeministriesbrasil/backend/blob/main/docs/runbooks/db-roles.md). Valide uma rota que consulta o banco. |
| Role dona das migrations | Neon, na branch de produção | Atualize `MIGRATION_DATABASE_URL` somente no cofre de migrações. Valide a conexão com `pnpm db:migrate:dry-run`. |
| `TURNSTILE_SECRET_KEY` | Cloudflare → Turnstile → widget → *Rotate secret* | `wrangler secret put TURNSTILE_SECRET_KEY` |
| `RESEND_API_KEY` | Resend → API Keys | Crie a nova, publique com `wrangler secret put`, depois revogue a antiga |
| `ASAAS_API_KEY` | Asaas → Integrações | Publique com `wrangler secret put ASAAS_API_KEY` e revogue a antiga |
| `ASAAS_WEBHOOK_SECRET` | Gerado por nós (cofre); cadastrado no webhook do Asaas | Procedimento completo, com janela, verificação e rollback: [Rotação do Token do Webhook do Asaas](asaas-webhook-token.md) |
| `MERCADOPAGO_*` | Mercado Pago → Suas integrações | Renove credenciais / assinatura secreta e publique no Worker |

`wrangler secret put` publica uma nova versão do Worker imediatamente; não é preciso `pnpm run deploy`.
