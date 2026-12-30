# Fluxo orientado ao GitHub (Fases 1–5)

Fonte da verdade do trabalho: **milestones, issues e PRs no GitHub**. `docs/sessoes/` é a narrativa que referencia os números. Workflow vigente declarado no início da sessão; padrão: **GitHub Flow** (uma branch por issue direto da `main`).

> **Adaptabilidade.** Este documento descreve o GitHub Flow. Se o repositório adotar outro workflow (trunk-based com feature flags, ship trains, release branches), as Fases 1–2 (objetivo → milestone → issues) permanecem idênticas; só a Fase 3 muda a mecânica de branch/merge, e a Fase 5 mantém a tabela de promoção por ambiente. A mudança de workflow é registrada no cabeçalho da sessão, não reescreve a skill.

## Fase 1 — Objetivo → Milestone

1. Estabelecer o objetivo do repositório em uma frase (reaproveitar da Fase 0).
2. Destilar em milestones: cada um é um **estado de prontidão**, não uma lista de tarefas. Exemplo: `M1: autenticação utilizável por terceiros` — fecha-se quando os critérios de fechamento se cumprem, não quando as issues abrem.
3. Cada milestone exige: título em linguagem de estado, **critério de fechamento** verificável, escopo em uma linha, alvo de ambiente (o que deve estar em dev/homolog/prod quando fechar).

Comandos de referência:
```bash
gh api repos/{owner}/{repo}/milestones -f title="M1: ..." -f description="..."
gh api repos/{owner}/{repo}/milestones --jq '.[] | {number, title, open_issues}'
```

**Reprovação:** milestone sem critério de fechamento; milestone cujo critério não é verificável por issue/PR/ambiente.

## Fase 2 — Milestone → Issues

1. Quebrar cada milestone em issues, uma **unidade de PR** por issue: pequena o bastante para um diff revisável em uma leitura.
2. Cada issue contém:
   - Objetivo em uma frase.
   - **Critérios de aceitação como checkboxes verificáveis** (o que o diff precisa demonstrar).
   - Label + milestone.
   - Ambiente(s) afetado(s), quando relevante.
3. Issues de descoberta/risco são permitidas, com saída binária: decisão registrada em ADR ou fechada sem código. Nunca ficam abertas indefinidamente.

```bash
gh issue create --title "..." --body "..." --milestone "M1" --label "..."
gh issue list --milestone "M1" --state open
```

**Reprovação:** issue sem critérios de aceitação; issue que não cabe em um PR; issue solta fora de todo milestone (lab de descarte pode abrir exceção, registrada).

## Fase 3 — Issue → Branch → PR

1. Branch direto da `main`: `tipo/resumo-curto-#N` (`feat/token-refresh-#12`). Uma branch por issue.
2. PR aberto cedo (draft se incompleto) com o template `assets/pr.md`:
   - `Closes #N` no corpo.
   - Os critérios de aceitação da issue copiados como checkboxes.
   - "O que mudou" e "como testar" preenchidos.
3. O PR é julgado **contra os critérios copiados**: qualquer critério sem evidência no diff é reprovado na revisão, antes mesmo do CI.

```bash
gh pr create --title "..." --body-file assets/pr.md --base main
gh pr checks <numero-pr>
```

## Fase 4 — CI como gate

O PR só mergeia quando **todos os checks verdes** e os critérios demonstrados.

1. **Camadas no CI** (por objetivo do repo): formatter check + linter + unit + integração; E2E/smoke rodando contra homologação quando ela existir.
2. **O bloqueio precisa ser real.** Verificar, por comando:
   ```bash
   gh api repos/{owner}/{repo}/branches/main/protection --jq '.required_status_checks.contexts'
   gh api repos/{owner}/{repo}/branches/main/protection --jq '.required_pull_request_reviews'
   ```
   CI que roda mas não impede merge = gate falso → voltar à Fase 0 (`arrumacao-casa.md`, seção 8).
3. **Revisão:** evidência de cada critério de aceitação no diff; testes novos cobrindo o comportamento novo (com o aviso de trapaça do `arrumacao-casa.md` em mente — diff que "prova" com mock do que deveria testar de verdade é reprovado).
4. Merge só após: checks verdes + critérios demonstrados + (quando configurado) aprovação de revisão.

## Fase 5 — Merge → CD por ambientes

Princípio: **build uma vez, promover muitas**. O artefato testado no CI é o mesmo que chega em homologação e produção; re-buildar por ambiente destrói a equivalência entre o que foi testado e o que foi deployado.

| Ambiente | Deploy | Gate antes de chegar lá |
|---|---|---|
| Desenvolvimento | automático no merge da `main` | CI completo (unit + integração) |
| Homologação | automático após dev, ou no mesmo fluxo | CI completo + smoke/E2E (MCP de QA) contra homologação |
| Produção | manual ou aprovado — nunca automático sem critério | tudo acima + checklist de release; validação em prod é só health check (leitura), nunca teste mutável |

- Em produção **nunca há teste mutável** (escrita, criação de dados). Só monitoramento/health check. Testar em prod com dados reais é o inverso do teste enganoso: o teste vira o acidente.
- Escala do CD conforme o objetivo: pacote publicado no registry, site deployado, imagem de container, ou **N/A com justificativa** (lab).
- O checklist de release de produção fica no PR de release (ou na issue de release do milestone) como checkboxes.

## Traçabilidade (o que amarra o fluxo)

Todo número gerado nas Fases 1–5 aparece na amarração (Fase 6): milestone → issues → PR → merge → deploy por ambiente. Se um elo da cadeia não existe (ex.: PR sem issue, merge sem PR), a trilha está quebrada e o fluxo reprovado. Exceções:

1. **Hotfix** direto na `main` após incidente em produção — exige PR retrospectivo no mesmo dia e registro na amarração.
2. **Commit de bootstrap** — num repositório que ainda não tem branch protection, não há para onde abrir PR: o commit inicial com a arrumação entra direto na `main`. É o **único push direto permitido**; precisa ser anterior à protection e registrado no `ARRUMACAO.md` com o hash do commit. Tudo o que vier **depois** da protection segue a regra geral, no milestone `M0`.

## Milestone M0: casa arrumada

Milestone padrão da própria Fase 0, criado junto com (ou antes de) os milestones da demanda:

- **Critério de fechamento:** veredito do `ARRUMACAO.md` = aprovada **e** protection verificada via `gh api`.
- **Pós-protection, toda mudança da Fase 0 é issue no M0** com PR `Closes #N` — registrar o gate remoto fechado no relatório, reclassificar itens, atualizar a matriz. Nunca push direto, nunca issue solta fora de milestone.
- O M0 fecha com a primeira arrumação aprovada pós-protection. Reexecuções futuras que gerem mudanças voltam ao M0 (ou ao milestone vigente da demanda, se tocarem o trabalho dela) — nunca a issue solta.
