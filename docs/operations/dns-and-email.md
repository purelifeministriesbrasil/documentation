# DNS, E-mail e Borda (Cloudflare)

Configuração de produção do domínio `purelifeministriesbrasil.org` na conta Cloudflare do ministério (plano
Free), conferida em 21/11/2026. Serve de referência para auditar a zona e para recriá-la, se preciso.

## 1. Zona DNS

| Tipo | Nome | Destino / conteúdo | Proxy | Para quê |
|---|---|---|---|---|
| `CNAME` | `@` (raiz) | `purelife-site.pages.dev` | Sim | Site no Cloudflare Pages |
| `CNAME` | `www` | `purelife-site.pages.dev` | Sim | Site; redireciona para a raiz (ver §3) |
| Worker (domínio) | `api` | Worker `purelife-api` | Sim | API, associada pelo workflow **Deploy API** (destino `domain`) |
| `MX` | `@` | `mx.zoho.com` (10), `mx2.zoho.com` (20), `mx3.zoho.com` (50) | — | E-mail do domínio (Zoho), preservado do DNS antigo |
| `TXT` | `@` | `v=spf1 include:zohomail.com ~all` | — | SPF do Zoho |
| `TXT` | `zmail._domainkey` | `v=DKIM1; k=rsa; p=…` | — | DKIM do Zoho |
| `TXT` | `resend._domainkey` | `p=…` | — | DKIM do Resend |
| `CNAME` | `send`, `rsend` | Hosts de envio do Resend | **Não** (só DNS) | Retorno e SPF do Resend |
| `TXT` | `_dmarc` | `v=DMARC1; p=none;` | — | DMARC em modo de observação |

!!! warning "Registros do Resend não podem ter proxy"
    `send` e `rsend` ficam em **DNS only**. Com proxy, a verificação do Resend falha.

- **SSL/TLS:** modo *Completo* (Full). Não rebaixe para *Flexível*.
- **DNSSEC:** desligado até a transferência do registro para a Cloudflare; depois, ligar (Cloudflare → DNS →
  Configurações).
- **Registro do domínio:** a consulta RDAP lista a eNom, mas a administração é feita pelo painel de domínios da
  Locaweb. Vence em 16/08/2027. O plano de transferência para a Cloudflare está em
  [Migração do Site Antigo](legacy-migration.md).

## 2. E-mail transacional (Resend)

A API envia dois tipos de e-mail pelo Resend, sempre de `EMAIL_FROM` (endereço de envio, sem caixa de
entrada):

| E-mail | Destinatário | Conteúdo |
|---|---|---|
| Confirmação da newsletter | Quem se inscreveu | Botão de confirmação, link de cancelamento, validade de 48 h |
| Avisos à equipe (contato, triagem, alertas de expurgo) | `STAFF_NOTIFICATION_EMAIL` | Somente o código de referência; **nunca** dados pessoais (US-5.5) |

### Identidade visual

Os modelos ficam em `backend/src/application/emails/templates.ts` (funções puras que devolvem `{ text, html }`):

- layout em tabelas e estilos inline (compatível com Gmail e Outlook), largura de 600 px, adaptável ao celular
  e legível no modo escuro;
- cabeçalho azul institucional (`#044A82`) com o logotipo branco, faixa marfim (`#C1BDA6`), botão azul, rodapé
  com o endereço do campus e o site;
- todo texto dinâmico passa por `escapeHtml`; a versão em texto simples acompanha sempre o HTML;
- o logotipo é um **PNG** publicado pelo site em `/email/logo-plm-branca.png` (WebP e SVG não são confiáveis em
  e-mail). Os arquivos ficam em `frontend/public/email/`; trocar o logotipo exige regerar esse PNG.

Para alterar um texto ou cor, edite `templates.ts`, rode `pnpm test` (há testes em
`tests/email-templates.test.ts`) e publique a API pelo Deploy API. Para ver o resultado sem usar um cliente
real, abra o e-mail enviado em *Resend → Emails* (aba **Preview**).

## 3. Regras na borda

| Regra | Onde | Configuração |
|---|---|---|
| `www` → raiz | *Rules → Redirect Rules* (modelo "Redirecionar de WWW para a raiz") | `https://www.*` → `https://${1}`, **301**, preserva a query string |
| Limite por IP na API | *Security → Security rules → Rate limiting* | Expressão `http.host eq "api.purelifeministriesbrasil.org" and starts_with(http.request.uri.path, "/api/")`; **30 pedidos por 10 s**; ação **Bloquear** por 10 s |

O limite da Cloudflare **complementa** o do Worker (`RATE_LIMIT_MODE = "enforce"`, binding nativo
`[[ratelimits]]`): o do Worker conta por endpoint; o da borda corta rajadas antes de chegarem ao Worker. No
plano Free só existe **uma** regra de rate limiting e o período fixo é 10 s.

## 4. Verificação rápida

```bash
nslookup -type=NS purelifeministriesbrasil.org 1.1.1.1     # ivy e tanner
curl -sI https://www.purelifeministriesbrasil.org/sobre/    # 301 para https://purelifeministriesbrasil.org/sobre/
curl -sI https://api.purelifeministriesbrasil.org/          # 302 para o site (a raiz da API redireciona ao site)
./go-live-final.sh verify                                    # 7 verificações sem alterar dados
```

## 5. Web Analytics da zona (P4-OPS-002, correção pendente)

!!! warning "Alteração na zona Cloudflare: não aplicada por este documento"
    **Decisão registrada em 29/11/2026 (coordenação do projeto, em conversa com a engenharia): desligar** a injeção do Web Analytics. O toggle é alterado por quem administra a zona; a issue só fecha depois da verificação abaixo.

**Estado medido em 29/11/2026 (≈ 12:38 UTC)**

| Verificação | Resultado |
|---|---|
| `curl` **sem** User-Agent de navegador em `/`, `/triagem/`, `/contato/`, `/politica-de-privacidade/` | 0 referências a `cloudflareinsights` — **resultado enganoso**: a injeção só ocorre para clientes que se apresentam como navegador |
| `curl -A "<User-Agent de navegador>" -H "Accept: text/html"` em `/` e `/contato/` | **1 referência** em cada: `<script src="https://static.cloudflareinsights.com/beacon.min.js/…">` (token do beacon omitido aqui) |
| CSP do site | `script-src` e `connect-src` **não** incluem `cloudflareinsights.com`; o navegador **bloqueia** o beacon (comportamento desejado enquanto a decisão não é aplicada) |
| Política de Privacidade (`frontend` main) | Não menciona Web Analytics; a afirmação "sem rastreamento" está em revisão em `frontend#54` |

**Como desligar** (documentação da Cloudflare, [Web Analytics — Get started](https://developers.cloudflare.com/web-analytics/get-started/)): no painel, **Web Analytics → Manage site** do hostname → trocar a configuração automática para **Disable** ("o snippet não será injetado"). As outras opções (excluir visitantes da UE; instalar o snippet manualmente) não atendem à decisão. O toggle exato na conta/zona **não foi localizado nesta sessão** (sem acesso ao painel); se o site não aparecer em *Web Analytics*, procure também o *Browser Insights/RUM* da zona e o *Metrics* do projeto Pages `purelife-site`.

!!! danger "Não afrouxar a CSP"
    A CSP **não** deve ganhar `static.cloudflareinsights.com` (`script-src`) nem `cloudflareinsights.com` (`connect-src`) para "fazer o beacon funcionar". Se a decisão mudar para **manter**, a ordem é: política de privacidade (cookies/terceiros) primeiro, ajuste mínimo da CSP depois, com PR no `frontend`.

**Verificação depois da mudança** (o toggle pode levar minutos; o HTML pode estar em cache da borda):

```bash
UA="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/130.0 Safari/537.36"
for p in / /triagem/ /contato/ /politica-de-privacidade/; do
  echo -n "$p: "; curl -s -A "$UA" -H "Accept: text/html" "https://purelifeministriesbrasil.org$p" | grep -c -i -E "cloudflareinsights|data-cf-beacon"
done                                    # esperado: 0 em todas
```

Confirme também, no console de um navegador real com a aba *Network*, que **não há** requisição a `cloudflareinsights.com`, e que a CSP não mudou (`curl -sI` e comparar a diretiva `script-src`).

**Critérios da issue**: decisão do responsável **registrada** (acima); requisições ao beacon coerentes com "desligado" (**ainda não**: o beacon é injetado); política e CSP coerentes (a CSP já não permite o beacon; a política não declara analytics, o que fica coerente **depois** de desligar); `script-src`/`connect-src` não ampliados (verdadeiro hoje).
