# Checklist de arrumação — <nome do repositório>

Data: <AAAA-MM-DD> | Executado por: <modelo/agente> | Objetivo do repositório: <uma frase>

## Mapeamento

| # | Item | Classificação | Estado | Evidência (comando/saída) | Ação proposta |
|---|---|---|---|---|---|
| 1 | AGENTS.md enxuto | | | | |
| 2 | Skill: ponytail | | | | |
| 3 | Skill: ai-hero | | | | |
| 4 | Skill: security-audit-skill | | | | |
| 5 | Skill: impeccable | | | | |
| 6 | MCP: testes unitários | | | | |
| 7 | MCP: integração | | | | |
| 8 | MCP: E2E/QA | | | | |
| 9 | Linter (<linguagem>) | | | | |
| 10 | Formatter (<linguagem>) | | | | |
| 11 | Biblioteca de testes | | | | |
| 12 | Husky + hooks (gate local) | | | | |
| 13 | CI que bloqueia (gate remoto) | | | | |
| 14 | Env: desenvolvimento | | | | |
| 15 | Env: homologação | | | | |
| 16 | Env: produção | | | | |

Coluna **Estado**: presente | ausente | falso (ex.: CI roda mas não bloqueia) | N/A.
Classificação válida: Obrigatório | Recomendado | Opcional | N/A com justificativa derivada do objetivo do repo.

## Matriz de gates

| Camada de qualidade | Gate local (hooks) | Gate remoto (CI + protection) |
|---|---|---|
| Format | | |
| Lint | | |
| Testes unitários | | |
| Testes de integração | | |
| Testes E2E | | |
| Segurança/audit | | |

Célula: fechado | aberto | N/A (justificado).

## Aviso: modos de trapacear os testes deste projeto

<lista concreta: skips silenciosos, asserts tautológicos, --passWithNoTests, mocks que esvaziam o teste, snapshots não revisados, dependência de ordem/dados externos — cada um com o exemplo real encontrado no repo, ou "nenhum padrão detectado ainda">

## Ações aplicadas nesta passagem

| Item | Ação aplicada | Confirmado por |
|---|---|---|
| | | |

## Gaps aceitos (decisão do usuário)

| Item | Classificação | Decisão | Risco assumido |
|---|---|---|---|
| | | | |

## Vínculos do ciclo GitHub

- Objetivo (versão de trabalho usada na classificação): <uma frase>
- Commit de bootstrap (push direto, antes da protection): <hash> | N/A (repo já tinha protection)
- Milestone da Fase 0: `M0: casa arrumada` #<N>
- Issues/PRs da Fase 0 pós-protection: #<N> (PR #<M>) | nenhuma nesta passagem
- Reclassificações pendentes (objetivo reaberto): <itens> | nenhuma

**Veredito da Fase 0:** aprovada | aprovada com gaps aceitos | aprovada com reclassificação pendente | reprovada
