# Guia de Estilo da Documentação

Padrão para todas as páginas deste site e para os READMEs dos três repositórios.

## Estrutura de uma página

1. **Título (H1)** com o nome do assunto, sem prefixos como "Documento de" ou "Guia completo de".
2. **Resumo** logo abaixo, num bloco `!!! abstract`, dizendo para quem é a página e quando usá-la.
3. **Seções H2** curtas e em ordem de uso (o que fazer primeiro vem primeiro).
4. **Referências** no fim, com links relativos para páginas relacionadas.

## Escrita

| Regra | Exemplo |
|---|---|
| Português do Brasil, frases curtas, voz ativa | "Rode o comando" em vez de "O comando deverá ser rodado" |
| Tabelas para comparações e listas de arquivos/comandos | — |
| Um comando por bloco de código `bash` | facilita copiar |
| Nomes de arquivos, variáveis e comandos em `código` | `wrangler.toml`, `PUBLIC_API_URL` |
| Datas absolutas | "12/11/2026", nunca "semana passada" |
| Estado real, não desejado | escreva "pendente" quando algo depende de deploy ou decisão |
| Nunca incluir segredos | só **nomes** de variáveis e secrets |

## Avisos (admonitions)

| Tipo | Uso |
|---|---|
| `!!! abstract` | resumo no topo |
| `!!! info` | contexto útil |
| `!!! warning` | risco ou pré-requisito |
| `!!! danger` | ação irreversível, produção ou dados pessoais |

## READMEs dos repositórios

Mesmas seções, na mesma ordem, nos três repositórios: Sumário · 1. Visão geral · 2. Início rápido ·
3. Comandos · 4. Estrutura do repositório · 5. Configuração · 6. Qualidade e CI · 7. Publicação e
reversão · 8. Manutenção · 9. Governança.

## ADRs

- Numeração sequencial (`ADR-NNN-titulo.md`); o próximo número livre está em [Decisões de Arquitetura](../adrs/index.md).
- Uma ADR aprovada **não é reescrita**: decisões novas geram ADR nova, e a antiga recebe o status
  *Substituído* com link para a sucessora.

## Imagens e logotipo

- Publique cada imagem no tamanho exibido, com margem de 2× a 3× para telas de alta densidade; não publique o arquivo-mestre.
- O logotipo do cabeçalho (`docs/assets/images/PLM_Logo-header.webp`) é exibido com 28 px de altura (≈ 23×28 px, medido no navegador em 29/11/2026) por regra de `assets/stylesheets/extra.css`. Ele é um **WebP sem perdas** de 69×84 px (3×), gerado a partir do PNG-mestre com reamostragem Lanczos.
- Ao trocar o logotipo, mantenha a altura natural entre 56 e 84 px e confira o cabeçalho nos temas claro e escuro (o cabeçalho é escuro nos dois e o logotipo é branco).

| Item (#31, 29/11/2026) | Antes | Depois |
|---|---|---|
| Logotipo do cabeçalho | `PLM_Logo-header.png`, PNG 131×160, 3.286 B | `PLM_Logo-header.webp`, WebP sem perdas 69×84, 1.444 B |
| Original publicado no site | `PLM_Logo.png`, PNG 5394×6584, 309.236 B, sem referência | removido de `docs/` (continua no histórico do Git, commit `ce496b0`) |
## Referências ao código

- Links para o código usam **permalinks** (commit fixo). Cada página que os usa deve declarar a **baseline** e a data (`backend ca9737f`, `frontend 4a08dfc`, de 07/11/2026).
- Ao conferir uma afirmação contra o código mais novo, cite o commit conferido na própria página (em 29/11/2026: backend `a9fc9bf`, frontend `760e3e5`) e só então troque o permalink; **não** troque o permalink sem reler o trecho, porque as linhas mudam.
- Conteúdo histórico (planos, relatórios) deve vir datado e não pode ser lido como estado atual.

## Antes de abrir o PR

```bash
uv run --with-requirements requirements.txt mkdocs build --strict
```

Links quebrados ou avisos fazem o check **mkdocs build --strict** falhar.
