# ADR-010 — Dependências reproduzíveis do portal e plano de migração do MkDocs

- **Status**: Aceito. O lock de dependências foi mesclado pela issue #28 (fechada em 29/11/2026); a migração do MkDocs (seção 2) **não foi executada**.
- **Data**: 2026-11-29
- **Decisores**: Equipe de Engenharia Pure Life Ministries Brasil

---

## 1. Contexto

- O `requirements.txt` usava faixas (`>=`) sem lock: duas instalações em datas diferentes podiam resolver
  versões diferentes, inclusive das dependências transitivas, e o `mkdocs build --strict` da CI deixava de ser
  comparável ao build local.
- O build exibe o aviso do **MkDocs 2.0**. A mesma mensagem informa que o **Material for MkDocs entra em fim de vida
  em 05/05/2027**, com correções críticas e de segurança até essa data, e indica o **Zensical** como sucessor
  mantido pela mesma equipe, com guia de migração para `mkdocs.yml` existente
  (<https://zensical.org/docs/compatibility/mkdocs/migration/>).
- Versões em uso após esta decisão: `mkdocs 1.6.1` e `mkdocs-material 9.8.2` (a última publicada em 29/11/2026).

## 2. Decisão

1. **Dois arquivos**: `requirements.in` guarda só as dependências **diretas**, com as mesmas faixas de antes;
   `requirements.txt` é o **lock**, com as 35 dependências (diretas e transitivas) em `==` e com `--hash=sha256`.
2. O lock é gerado com `uv pip compile requirements.in --universal --generate-hashes --python-version 3.12 -o requirements.txt`
   (`--universal` mantém um único arquivo para Linux, macOS e Windows).
3. A CI e o deploy instalam com `pip install --require-hashes -r requirements.txt`: qualquer pacote fora do lock,
   ou com hash diferente, interrompe a instalação.
4. Atualizar dependência passa a ser **uma mudança revisável**: alterar `requirements.in` (se a faixa mudar),
   regenerar o lock e abrir PR; o check `mkdocs build --strict` valida.
5. **Migração suportada**: avaliar o **Zensical** em branch própria, usando o `mkdocs.yml` atual, **sem alterar
   conteúdo** (`docs/`), com critério de aceite igual ao de hoje (`build --strict` equivalente, mesmas URLs, Mermaid,
   busca, tema claro/escuro, `glightbox` e `git-revision-date-localized` ou equivalentes). A decisão de migrar terá
   ADR própria, a ser aberta **antes de 05/05/2027**.

## 3. Alternativas Consideradas

| Alternativa | Por que não |
|---|---|
| Só trocar `>=` por `==` nas 5 dependências diretas | Não fixa as transitivas nem verifica integridade |
| `uv.lock` + `pyproject.toml` | Exige `uv` na CI e muda o fluxo de quem usa `pip`; o fluxo atual do repositório já documenta `pip` e `uv run --with-requirements` |
| Manter faixas e confiar no Dependabot | Não torna o build reproduzível |
| Migrar já para o MkDocs 2.0 ou Zensical | O MkDocs 2.0 não é a linha usada pelo Material; a migração precisa de teste de equivalência próprio |

## 4. Consequências

- Instalação limpa reproduz o mesmo conjunto: duas instalações em ambientes novos (Python 3.12.10, Windows)
  produziram o mesmo `pip freeze`, com 35 pacotes iguais ao lock.
- **Hipótese não verificada**: o Dependabot (`package-ecosystem: pip`) deve reconhecer o par `requirements.in` /
  `requirements.txt` e atualizar os dois. Confirmar na primeira execução semanal; se não reconhecer, regenerar o
  lock manualmente com o comando do item 2.
- O PR do Dependabot que só sobe `mkdocs-material>=9.8.2` fica obsoleto: o lock já fixa `9.8.2`.
- O lock é específico do Python **3.12** (versão fixada nos workflows); mudar a versão de Python exige regenerar.

## 4.1 Compatibilidade verificada na documentação do Zensical (consulta em 29/11/2026)

Fonte: <https://zensical.org/docs/compatibility/mkdocs/migration/> e <https://zensical.org/docs/compatibility/mkdocs/plugins/>. É leitura de documentação, **não** um build de teste com o Zensical.

| Item em uso neste repositório | Situação segundo a documentação do Zensical |
|---|---|
| `mkdocs.yml` | Lido sem alterações; `mkdocs build` e `zensical build` podem coexistir |
| Tema Material | Variante `classic` preserva a aparência do Material |
| `glightbox` | Implementação nativa, desde a 0.0.35 |
| `git-revision-date-localized` | Implementação nativa, desde a 0.1.3 |
| `search` | Não consta como plugin à parte na lista consultada: **verificar no teste de equivalência** |
| `hooks` (configuração) | Não suportado no Zensical; este `mkdocs.yml` não usa `hooks` nem `custom_dir` |
| `--site-dir` na CI (`validate-docs.yml`) | Opção não suportada; usar `site_dir` no `mkdocs.yml` |
| `pymdown-extensions`, Mermaid, MathJax, `extra_css`/`extra_javascript` | Fora do que a documentação consultada cobre: **verificar no teste de equivalência** |

## 5. Referências

- Issue #28 (P4-OPS-007) e achado da auditoria de 2026-11-22.
- [Contribuindo](../governance/contributing.md) e [Guia de estilo](../governance/documentation-style.md).
