# Visão Geral do Sistema e Arquitetura

!!! note "Baseline de código atualizada em 04/12/2026"
    Os permalinks desta página foram movidos para o `main` atual (conferência de que cada caminho existe no novo commit):

    - backend: `f5d1388` (era `ca9737f`)

    Os textos com baseline original foram escritos contra o commit anterior. **Não foram todos reconferidos** contra o código novo; a releitura depende de quem altera a página.

Referências de código desta página: backend `ca9737f` (2026-10-29).

O sistema Pure Life Ministries Brasil adota uma arquitetura orientada a serviços leves e serverless, com separação rígida entre a camada de apresentação na borda, a API de regras de negócio/segurança e a camada de persistência confidencial.

---

## 1. Topologia do Sistema

```mermaid
flowchart TD
    subgraph Clients["Camada de Apresentação (Edge & Browser)"]
        Browser["Navegador do Usuário / Mobile"]
        PagesEdge["Cloudflare Pages (CDN Global + _headers/CSP)"]
    end

    subgraph App["Frontend (Astro 5 SSG + ilhas Preact)"]
        Pages["Páginas estáticas pré-renderizadas (18 rotas)"]
        Islands["Ilhas Preact interativas (formulários e estado)"]
        ZodSchemas["Validação de entrada com zod/mini"]
    end

    subgraph IntegrationLayer["Camada de API & Segurança (Cloudflare Workers)"]
        WorkerAPI["Hono API Serverless (Wrangler)"]
        Turnstile["Cloudflare Turnstile (Anti-Bot)"]
        CryptoProvider["Provedor AES-256-GCM + AAD"]
        AsaasGateway["Gateway PIX (Asaas ou Mercado Pago)"]
        CronJob["Cloudflare Cron Trigger (0 3 * * * - Expurgo LGPD)"]
    end

    subgraph DataPlatform["Camada de Dados e Gestão (Neon, São Paulo)"]
        PgBouncer["Cloudflare Hyperdrive (pool de conexões na borda)"]
        PostgresDB[(Neon PostgreSQL)]
        PastoralUI["Caixa Pastoral CLI (decifra + audit_events)"]
    end

    Browser -->|Requisição HTTPS| PagesEdge
    PagesEdge -->|Cache Hit Instantâneo| Pages
    Browser -->|Hidratação Parcial| Islands
    Islands -->|Validação Local| ZodSchemas
    Islands -->|POST https://api.purelifeministriesbrasil.org + Idempotency-Key| WorkerAPI

    WorkerAPI -->|Validação de Token Anti-Bot| Turnstile
    WorkerAPI -->|Cifragem de Confissões/Contato| CryptoProvider
    WorkerAPI -->|Drizzle + postgres.js| PgBouncer
    PgBouncer -->|TLS, conexões reaproveitadas| PostgresDB

    PastoralUI -->|Leitura auditada com motivo| PostgresDB

    WorkerAPI -->|Cobrança PIX Dinâmico| AsaasGateway
    AsaasGateway -->|Webhook Assinado| WorkerAPI
    CronJob -->|Rotina Diária de Expurgo Criptográfico| PostgresDB
```

---

## 2. Componentes Principais

### A. Frontend Web (`frontend`)
- **Framework**: Astro 5 configurado com `output: 'static'`.
- **Estilização**: Tailwind CSS v4 com tokens unificados na folha global. Zero atributos `style` inline (auditado no build).
- **Acessibilidade & Movimento**: Respeito estrito a `prefers-reduced-motion: reduce`, atributos ARIA dinâmicos (`aria-live`, `role="alert"`, `aria-describedby`) e foco visível em todos os controles interativos.
- **Roteamento Seguro**: Nenhum cliente de banco de dados no bundle. Todas as submissões vão direto à API (`PUBLIC_API_URL`), com CORS restrito à origem do site e CSP gerado com hashes no build.
- **Performance**: ilhas em **Preact** (`preact/compat`), schemas com **`zod/mini`**, imagens com `astro:assets`
  (AVIF + WebP responsivos) e prefetch por `hover` ([ADR-009](../adrs/ADR-009-performance-ilhas-preact-imagens.md)).
  A Home não carrega JavaScript de framework; as páginas de formulário ficam entre 19 e 30 KB (gzip) segundo o ADR-009 (medidas não reverificadas nesta auditoria).
- **Formulários Interativos**:
  - `TriageForm.tsx`: Triagem confidencial com consentimento de sigilo pastoral.
  - `ContactForm.tsx`: Formulário de contato institucional.
  - `ManualPixDonation.tsx`: Chave PIX do CNPJ com cópia e envio de comprovante (padrão).
  - `DonationForm.tsx`: PIX dinâmico pela API, ligado por `PUBLIC_ENABLE_PIX_GATEWAY=true`.
  - `NewsletterSignup.tsx`: Captação de informativos por e-mail (ilha; exige JavaScript e Turnstile).
- **Conteúdo editável**: contatos, programas, depoimentos, fotos, linha do tempo e viagem em `src/lib/site-config.ts`
  e `src/data/` ([Gestão de Conteúdo do Site](../operations/content-management.md)).
- **Redirecionamentos**: `public/_redirects` leva os endereços do site antigo para as páginas novas (301).

### B. Backend na Borda (`backend`)
- **Runtime**: Cloudflare Workers com `compatibility_flags = ["nodejs_compat"]`.
- **Roteador & Middlewares**: **Hono** gerenciando cabeçalhos de segurança OWASP (`secureHeaders`), controle rigoroso de CORS por ambiente e limites de tamanho de corpo por rota aplicados por `guardRequest`/`readJson` ([`request-guards.ts`](https://github.com/purelifeministriesbrasil/backend/blob/f5d1388700c768901ab236b24c8cd2b4db9a0be2/src/infrastructure/security/request-guards.ts)); o middleware `bodyLimit` do Hono **não** é usado.
- **Criptografia de Campo em Repouso**: Provedor AES-256-GCM com Dados Adicionais Autenticados (AAD vinculando `entityType`, `entityId`, `field` e `keyVersion`) para proteção de campos confidenciais em repouso ([detalhes](../security/crypto-architecture.md)).
- **Proteção Anti-Bot**: Porta hexagonal `BotProtectionPort` acoplada ao Cloudflare Turnstile com limite de tempo (`AbortSignal.timeout(3000)`).
- **Driver de Persistência**: `postgres.js` com `drizzle-orm/postgres-js`, com suporte a transações atômicas interativas (`db.transaction`). Em produção, o **Cloudflare Hyperdrive** (binding `HYPERDRIVE`) conecta ao Neon com `plm_runtime` e `prepare: false`.
- **Idempotência**: Processamento de webhooks de pagamento baseado no modelo de lease atômico.
- **Expurgo Criptográfico Agendado**: Cloudflare Cron Trigger executando diariamente às 03:00 UTC em lotes seguros (`LIMIT 500`) com nulificação dos campos de triagens e contatos vencidos (180 dias); as demais tabelas não expiram, ver [Controles de Privacidade](../security/lgpd-compliance.md#3-retencao-comportamento-atual-por-tabela).

### C. Plataforma de Dados (Neon)
- **Hospedagem**: Neon Postgres na região AWS São Paulo (a versão principal do PostgreSQL em produção não é verificável pelo repositório; a CI usa 17); o processamento é desligado quando ocioso e religado
  automaticamente na próxima conexão ([ADR-008](../adrs/ADR-008-neon-hyperdrive.md)).
- **Segurança de Linha (RLS)**: RLS ligado em todas as tabelas, **sem políticas**: somente a API acessa os dados.
- **Isolamento de Segredos**: Não há API pública de dados; todas as gravações passam pela validação, pelo Turnstile
  e pela cifragem do Worker.
- **Leitura pastoral**: A equipe usa a caixa pastoral (`scripts/pastoral-inbox.mjs`), que decifra localmente e
  registra cada leitura com motivo em `audit_events`.

---

## 3. Mais detalhes

- Camadas do Worker e regras de dependência: [Camadas do Backend](backend-layers.md).
- Estrutura do site: [Estrutura do Frontend](frontend-structure.md).
- Testes e pipelines: [Testes e CI/CD](../quality/testing-and-cicd.md).
