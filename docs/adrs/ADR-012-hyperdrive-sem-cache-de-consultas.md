# ADR-012 — Hyperdrive sem cache de consultas

- **Status**: Aceito e aplicado em 2026-11-30 (decisão da coordenação, confirmada em chat; complementa o [ADR-008](ADR-008-neon-hyperdrive.md), que não é alterado). Configuração, métricas e teste de integração em [Deploy §3.1](../operations/deployment.md)
- **Data**: 2026-11-29 (proposta); 2026-11-30 (aceite e aplicação)
- **Decisores**: Equipe de Engenharia Pure Life Ministries Brasil

---

## 1. Contexto

- A configuração `purelife-db` do Hyperdrive está com cache de consultas **ligado**: `wrangler hyperdrive get` em 29/11/2026 03:55 UTC mostrou `"caching": { "disabled": false }`, sem `max_age` nem `stale_while_revalidate` próprios, logo valem os padrões da Cloudflare (60 s e 15 s).
- A documentação do Hyperdrive afirma que ele **não invalida** resultados em cache quando a aplicação grava, e que um `SELECT` igual pode devolver o resultado antigo até `max_age`.
- O backend usa a idempotência como garantia central (ADR-005, ADR-011). Em `infrastructure/db/idempotency.ts:54` há um `SELECT` logo após um `INSERT … ON CONFLICT` que não alterou linha, **fora de transação**.
- A API é de baixo volume: poucas consultas repetidas, e nenhuma delas é conteúdo público cacheável por natureza (formulários, webhooks, auditoria).

## 2. Decisão proposta

Desativar o cache de consultas na configuração `purelife-db` (`wrangler hyperdrive update <id> --caching-disabled`), mantendo o pool de conexões do Hyperdrive. A API não tem leituras seguras e úteis para cachear.

## 3. Alternativas Consideradas

| Alternativa | Por que não |
|---|---|
| Manter o cache e reduzir `--max-age`/`--swr` | Mantém uma janela de leitura antiga em um caminho que precisa de leitura fresca |
| Duas configurações (com e sem cache) e dois bindings | Mais conexões de origem no Neon Free e mais código, sem leitura que se beneficie do cache |
| Não fazer nada | A inconsistência **não foi reproduzida**; o custo de desligar é baixo, mas é uma mudança de produção que exige aprovação |

## 4. Consequências

- A medição contou 12 consultas antes e 50 depois, com mudança na composição do tráfego. Latências por grupo e limites da comparação estão no [runbook](../operations/deployment.md#31-cache-de-consultas-do-hyperdrive-p5-rel-002-aplicado-em-30112026).
- A mudança é operacional (não altera código nem `wrangler.toml`). Rollback documentado no runbook.
- O caminho dentro de transação **não foi extrapolado**: a documentação consultada não diz como o Hyperdrive trata consultas em transações; o teste de retentativa do runbook deve cobrir isso.
- Em 30/11/2026, a consulta de leitura pelo Wrangler confirmou cache desabilitado e origem com a role `plm_runtime`.
