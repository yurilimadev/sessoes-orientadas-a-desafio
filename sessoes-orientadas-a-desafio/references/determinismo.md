# Controle de não-determinismo dos agentes

Agentes de IA são não-determinísticos por natureza. O controle não é "pedir cuidado" — é arquitetura: **quanto menos o agente julga, mais determinístico ele é**. Estes sete princípios governam esta skill e são referenciados pelo `SKILL.md`.

## 1. Detecção por comando, nunca por impressão

Todo item de mapeamento (Fase 0) tem um comando com saída binária. O agente executa e registra o código de saída; ele não "acha".

- `test -f AGENTS.md`, presença de config no manifest, `gh api .../branches/main/protection` — a resposta é medida, não opineda.
- Onde o julgamento é inevitável (ex.: "o AGENTS.md está enxuto?"), existem **critérios binários explícitos** no `arrumacao-casa.md` (tem as seções? passa de N linhas? contém filosofia? → reprova). Critério difuso é proibido.

## 2. Estado gravado em artefato

O relatório da Fase 0 é escrito em `docs/sessoes/ARRUMACAO.md` com resultado por item, justificativas de N/A e data. A retomada **lê esse estado em vez de re-decidir** — dois modelos diferentes rodando a skill no mesmo repo chegam ao mesmo relatório. Re-execução é idempotente: mesmo repo → mesmo relatório; só se regenera quando o shape do repo muda.

## 3. Contratos de saída fixos

Os assets fixam a estrutura (`pr.md`, `checklist-arrumacao.md`, `sessao.md`, `amarracao.md`, `adr.md`). O agente **preenche slots, não inventa formato**. Idioma (pt-BR), nomes de arquivos e ordem das fases estão travados no `SKILL.md`: decisão de estilo tomada uma vez na skill, nunca a cada execução.

## 4. Fases com saída binária e sem pulo

Cada fase termina em aprovado/reprovado explícito. Gate reprovado = sessão não avança; não existe "deixa pra depois". "Não aplicável" só existe com justificativa derivada do objetivo do repositório — o que fecha tanto a trapaça quanto a inconsistência entre execuções.

## 5. CI como determinizador externo

O gate remoto é o juiz final porque é **máquina, não agente**: lint, testes e required status checks não têm humor. Decisões do agente viram artefatos verificáveis: critérios de aceitação são checkboxes no PR; o CI cobra os checks; a revisão cobra a evidência no diff. Se o PR difere do prometido, o sistema (não o agente) bloqueia.

## 6. Evals adversários como régua

`evals/evals.json` testa a skill contra fixtures armadilha: CI que não bloqueia, `--passWithNoTests`, testes tautológicos, N/A sem justificativa, AGENTS.md inflado. Se um modelo diferente executa a skill e os evals passam igual, o não-determinismo está contido **onde importa: no resultado**.

## 7. Liberdade só onde é legítima — e auditável

Onde a variância é inerente (estimar escopo, escolher abordagem técnica, priorizar issues), a variância não é eliminada — é **registrada**: ADR com a decisão, as alternativas descartadas e o porquê. O não-determinismo restante fica rastreável e discutível, que é o máximo de controle possível nesses pontos.

## Resumo operacional

| Situação | Como o controle age |
|---|---|
| "O projeto tem linter?" | Comando de detecção + registro da saída (princípio 1) |
| "A sessão foi interrompida" | Ler o artefato de estado, não re-decidir (princípio 2) |
| "Escreva o PR" | Template fixo, slots preenchidos (princípio 3) |
| "Podemos pular os testes desta vez?" | Não: saída binária da fase (princípio 4) |
| "Está pronto para mergear?" | CI + protection decidem, não o agente (princípio 5) |
| "A skill funciona com outro modelo?" | Evals adversários garantem o resultado (princípio 6) |
| "Qual abordagem técnica escolher?" | ADR com alternativas descartadas (princípio 7) |
