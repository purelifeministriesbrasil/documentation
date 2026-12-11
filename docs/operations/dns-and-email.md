# DNS, E-mail e Borda (Cloudflare)

Configuração de produção do domínio `purelifeministriesbrasil.org` na conta Cloudflare do ministério (plano
Free), conferida em 21/11/2026. Serve de referência para auditar a zona e para recriá-la, se preciso.

## 1. Zona DNS

| Tipo | Nome | Destino / conteúdo | Proxy | Para quê |
|---|---|---|---|---|
| `CNAME` | `@` (raiz) | `purelife-site.pages.dev` | Sim | Site no Cloudflare Pages |
| `CNAME` | `www` | `purelife-site.pages.dev` | Sim | Site; redireciona para a raiz (ver §3) |
| Worker (domínio) | `api` | Worker `purelife-api` | Sim | API, associada pelo workflow **Deploy API** (destino `domain`) |
| `TXT` | `resend._domainkey` | `p=…` | — | DKIM do Resend |
| `CNAME` | `send`, `rsend` | Hosts de envio do Resend | **Não** (só DNS) | Retorno e SPF do Resend |
| `TXT` | `_dmarc` | `v=DMARC1; p=quarantine;` | — | DMARC em quarentena desde 11/12/2026 (antes `p=none`); o único remetente do domínio é o Resend, alinhado pelo DKIM |

!!! warning "Registros do Resend não podem ter proxy"
    `send` e `rsend` ficam em **DNS only**. Com proxy, a verificação do Resend falha.

- **SSL/TLS:** modo *Completo* (Full). Não rebaixe para *Flexível*.
- **DNSSEC:** desligado até a transferência do registro para a Cloudflare; depois, ligar (Cloudflare → DNS →
  Configurações).
- **Registro do domínio:** a consulta RDAP lista a eNom, mas a administração é feita pelo painel de domínios da
  Locaweb. Vence em 16/08/2027. O plano de transferência para a Cloudflare está em
  [Migração do Site Antigo](legacy-migration.md).

!!! note "Zoho removido em 10/12/2026"
    A coordenação confirmou que não há caixa de e-mail no domínio. Os registros `MX` (`mx`, `mx2`, `mx3.zoho.com`), o SPF `v=spf1 include:zohomail.com ~all` da raiz e o DKIM `zmail._domainkey` foram **removidos em 10/12/2026**. O Resend não dependia deles: o DKIM `resend._domainkey` e o retorno em `send` continuam, e o DMARC passa pelo alinhamento do DKIM. O domínio não recebe e-mail; o canal de contato é o Gmail da igreja.

## 2. E-mail transacional (Resend)

A API envia dois tipos de e-mail pelo Resend, sempre de `EMAIL_FROM` (endereço de envio, sem caixa de
entrada):

| E-mail | Destinatário | Conteúdo |
|---|---|---|
| Confirmação da newsletter | Quem se inscreveu | Botão de confirmação, link de cancelamento, validade de 48 h |
| Avisos à equipe (contato, triagem, alertas de expurgo) | `STAFF_NOTIFICATION_EMAIL` | Conteúdo completo de triagem e contato, com `reply_to` para quem enviou (desde 11/12/2026; substitui a regra US-5.5 de só enviar o código) |

### Teste de entrega em 30/11/2026

Uma inscrição foi enviada pelo formulário do domínio oficial depois da verificação da Cloudflare. Às 18h41 de Brasília, o destinatário de teste recebeu **Confirme sua inscrição — Pure Life Ministries Brasil** na caixa de entrada do Gmail, aba Promoções. O cabeçalho de autenticação do Gmail registrou `spf=pass`, `dkim=pass` e `dmarc=pass`. O link da mensagem abriu a página oficial, que confirmou a inscrição. O link de descadastro abriu uma segunda página, e o site confirmou o processamento do cancelamento após o clique. A evidência pública preserva o endereço do destinatário e os tokens de uso único.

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

### 3.1 HTTP → HTTPS na API e HSTS (P4-OPS-008, aplicado em 30/11/2026)

!!! success "Aplicado em 30/11/2026"
    **Sempre usar HTTPS** foi ligado na zona `purelifeministriesbrasil.org` (≈ 14:25 UTC), no painel da Cloudflare, com a sessão autenticada da coordenação e confirmação expressa em chat. Estado anterior: **desligado**. Afeta todos os hosts da zona, não só a API.

**Estado antes da mudança, medido em 29/11/2026 (≈ 03:58 UTC, `curl` a partir de uma máquina da equipe)**

| Verificação | Resultado |
|---|---|
| `GET http://api.purelifeministriesbrasil.org/health` | `200`, **sem redirect** (também nas portas 8080, 8880, 2052, 2082, 2086 e 2095) |
| `POST http://api.purelifeministriesbrasil.org/api/forms/newsletter/confirm` (token inexistente, nenhuma escrita) | `410`: a API **processou** a requisição por HTTP, em vez de redirecionar |
| `GET https://api.purelifeministriesbrasil.org/health` | `200` |
| HSTS em `https://api…` | `max-age=15552000; includeSubDomains` (180 dias; o Hono `secureHeaders` emite esse valor — inferência pelo código, o header foi observado) |
| HSTS em `https://purelifeministriesbrasil.org` | `max-age=31536000; includeSubDomains` |
| `http://purelifeministriesbrasil.org/` e `https://www…` | `301` para `https://purelifeministriesbrasil.org/`; `https://www…` **não** envia HSTS |
| HSTS preload | não configurado |

O HSTS do apex, com `includeSubDomains`, cobre `api.` **nos navegadores que já visitaram o apex por HTTPS**; a API também emite o seu. O HSTS **não** protege clientes que não são navegadores nem o primeiro acesso: por isso o redirect é necessário.

**Mudança aplicada** (Cloudflare, zona `purelifeministriesbrasil.org`):

1. *SSL/TLS → Edge Certificates → **Always Use HTTPS** → ligado* (o modo de criptografia não pode estar em **Off**; ver a [documentação](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/always-use-https/)). A opção redireciona `http` para `https` em **todos** os hosts da zona e **não** é só da API.
2. A documentação da Cloudflare **não diz** se o redirect cobre as portas HTTP não padrão (8080, 8880, 2052, 2082, 2086, 2095); a Cloudflare as proxia por padrão ([portas](https://developers.cloudflare.com/fundamentals/reference/network-ports/)). **Teste cada porta depois da mudança.** Bloquear portas fora de 80/443 usa a regra do WAF *Anomaly:Port – Non Standard Port*, que a documentação cita para planos **pagos**; esta zona está no plano Free, então essa regra **provavelmente não está disponível** (a confirmar no painel). Se alguma porta continuar respondendo `200` por HTTP, registre como risco aceito ou como pendência.
3. Não mexer no HSTS agora; `preload` fica como decisão futura (exige `max-age` ≥ 1 ano e é difícil de reverter).

**Verificação depois da mudança, em 30/11/2026 (≈ 14:34 UTC)**

```bash
for p in 80 8080 8880 2052 2082 2086 2095; do
  echo -n "porta $p: "; curl -s -o /dev/null -w "%{http_code} %{redirect_url}
" --max-time 8 "http://api.purelifeministriesbrasil.org:$p/health"
done
curl -s -o /dev/null -w "%{http_code} %{redirect_url}
" -X POST -H "Origin: https://purelifeministriesbrasil.org" -H "Content-Type: application/json"   --data '{"token":"AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"}' http://api.purelifeministriesbrasil.org/api/forms/newsletter/confirm
curl -sI https://api.purelifeministriesbrasil.org/health | grep -i -E "^HTTP|strict-transport"
```

| Verificação | Antes (29/11) | Depois (30/11) |
|---|---|---|
| `GET http://api…:80/health` | `200`, sem redirect | **`301`** → `https://api…/health` |
| Portas 8080, 8880, 2052, 2082, 2086, 2095 | `200`, sem redirect | **`301`** → `https://api…/health` em **todas as seis** |
| `POST http://api…/api/forms/newsletter/confirm` (token inexistente, nenhuma escrita) | `410` (processado por HTTP) | **`301`** → `https://api…/api/forms/newsletter/confirm` (**não** é processado por HTTP) |
| `GET https://api…/health` | `200` | `200` (5 amostras consecutivas, todas `200`) |
| HSTS em `https://api…` | `max-age=15552000; includeSubDomains` | inalterado |
| HSTS em `https://purelifeministriesbrasil.org` | `max-age=31536000; includeSubDomains` | inalterado |
| `http://purelifeministriesbrasil.org/` e `http://www…` | `301` (apex) | `301` → `https://purelifeministriesbrasil.org/` e `https://www…/` |

Um redirect `301` de um `POST` faz muitos clientes repetirem como `GET`; isso é aceitável aqui, porque nenhum cliente legítimo usa HTTP (o site e o webhook do Asaas usam `https://`; o gateway de pagamento está desligado hoje).

**Rollback**: desligar **Always Use HTTPS** no mesmo painel (efeito imediato) e repetir a verificação. Risco conhecido: um cliente que chame a API por `http://` passa a receber redirect; o frontend e o webhook usam `https://`.

**Critérios da issue**: redirect observado em todas as portas aplicáveis (**atendido**: 7 de 7); nenhuma submissão aceita por HTTP (**atendido**: o `POST` por HTTP retorna `301` e a API não o processa); HTTPS funcional depois da mudança (**atendido**: `200` e HSTS preservado); rollback descrito (acima).

**Fora do escopo desta mudança**: HSTS *preload* e a regra de WAF para portas não padrão (plano Free) continuam como decisão futura; o painel da zona mostra o HSTS próprio da Cloudflare **não habilitado** — o HSTS observado vem da aplicação (`Strict-Transport-Security` do Hono) e do apex.

## 4. Verificação rápida

```bash
nslookup -type=NS purelifeministriesbrasil.org 1.1.1.1     # ivy e tanner
curl -sI https://www.purelifeministriesbrasil.org/sobre/    # 301 para https://purelifeministriesbrasil.org/sobre/
curl -sI https://api.purelifeministriesbrasil.org/          # 302 para o site (a raiz da API redireciona ao site)
./go-live-final.sh verify                                    # 7 verificações sem alterar dados
```

## 5. Web Analytics da zona (P4-OPS-002, aplicado em 30/11/2026)

!!! success "Aplicado em 30/11/2026"
    **Decisão registrada em 29/11/2026 (coordenação do projeto, em conversa com a engenharia): desligar** a injeção do Web Analytics. Aplicada em 30/11/2026 (≈ 14:24 UTC) no painel da Cloudflare, com a sessão autenticada da coordenação, depois de confirmação expressa em chat.

**Aplicado**: *Web Analytics → purelifeministriesbrasil.org → Gerenciar site → Documentação de Usuários Reais (RUM)*: de **"Permitir, excluindo dados de visitantes na UE"** para **"Desabilitar"** ("o JS Snippet não será injetado e foi desativado"). Ao reabrir a página depois de salvar, a opção **Desabilitar** continua marcada. **Rollback**: voltar a marcar a opção anterior e *Atualizar*.

**Estado antes da mudança, medido em 29/11/2026 (≈ 12:38 UTC)**

| Verificação | Resultado |
|---|---|
| `curl` **sem** User-Agent de navegador em `/`, `/triagem/`, `/contato/`, `/politica-de-privacidade/` | 0 referências a `cloudflareinsights` — **resultado enganoso**: a injeção só ocorre para clientes que se apresentam como navegador |
| `curl -A "<User-Agent de navegador>" -H "Accept: text/html"` em `/` e `/contato/` | **1 referência** em cada: `<script src="https://static.cloudflareinsights.com/beacon.min.js/…">` (token do beacon omitido aqui) |
| CSP do site | `script-src` e `connect-src` **não** incluem `cloudflareinsights.com`; o navegador **bloqueia** o beacon (comportamento desejado enquanto a decisão não é aplicada) |
| Política de Privacidade (`frontend` main) | Não menciona Web Analytics; a afirmação "sem rastreamento" está em revisão em `frontend#54` |

**Como desligar** (documentação da Cloudflare, [Web Analytics — Get started](https://developers.cloudflare.com/web-analytics/get-started/)): no painel, **Web Analytics → Manage site** do hostname → trocar a configuração automática para **Disable** ("o snippet não será injetado"). As outras opções (excluir visitantes da UE; instalar o snippet manualmente) não atendem à decisão. O controle está em *Web Analytics → Gerenciar site → RUM*; o site estava listado com "Configuração automática".

!!! danger "Não afrouxar a CSP"
    A CSP **não** deve ganhar `static.cloudflareinsights.com` (`script-src`) nem `cloudflareinsights.com` (`connect-src`) para "fazer o beacon funcionar". Se a decisão mudar para **manter**, a ordem é: política de privacidade (cookies/terceiros) primeiro, ajuste mínimo da CSP depois, com PR no `frontend`.

**Verificação depois da mudança, em 30/11/2026 (≈ 14:34 UTC)** — comando exato, com User-Agent de navegador:

```bash
UA="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/130.0 Safari/537.36"
for p in / /triagem/ /contato/ /politica-de-privacidade/; do
  echo -n "$p: "; curl -s -A "$UA" -H "Accept: text/html" "https://purelifeministriesbrasil.org$p" | grep -c -i -E "cloudflareinsights|data-cf-beacon"
done
```

| Verificação | Resultado |
|---|---|
| Referências ao beacon em `/`, `/triagem/`, `/contato/`, `/politica-de-privacidade/` | **0** em todas (antes: 1 em `/` e `/contato/`) |
| CSP (`curl -sI`), `script-src` | lista só `'self'`, hashes `sha256-…` e `https://challenges.cloudflare.com`; **nenhuma** ocorrência de `cloudflareinsights` na CSP inteira |
| Aba *Network* de um navegador real | **não verificada** nesta sessão; a ausência do `<script>` no HTML já elimina a requisição pelo caminho de injeção |

!!! info "Limite da evidência"
    A medição é de uma única coleta, ≈ 10 minutos depois do toggle, e o HTML pode estar em cache da borda. Repita a verificação em outra janela de tempo antes de tratar como definitivo.

**Critérios da issue**: decisão do responsável **registrada** (acima); requisições ao beacon coerentes com "desligado" (**atendido** pela ausência do snippet; aba *Network* não verificada); política e CSP coerentes (a política não declara analytics e a CSP não permite o beacon); `script-src`/`connect-src` não ampliados (**verdadeiro**, conferido acima).
