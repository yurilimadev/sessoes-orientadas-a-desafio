# Arrumando a casa — mapeamento e aplicação (Fase 0)

Este documento é o detalhamento operacional da Fase 0 do `SKILL.md`. Cada item segue o ciclo: **detectar por comando → classificar → propor → aplicar com confirmação → registrar no relatório** (`assets/checklist-arrumacao.md`).

Regra transversal: o agente nunca julga por impressão. Cada item abaixo traz o comando de detecção; o resultado registrado no relatório é a saída do comando mais a classificação, não uma sensação.

## 0. Objetivo do repositório (entrada do mapeamento)

Antes de classificar qualquer item, estabelecer o objetivo do repositório em uma frase: o que ele é (produto, biblioteca, lab, CLI, site), para quem, e o que define pronto. **Toda classificação Obrigatório/Recomendado/Opcional/Não aplicável é derivada desse objetivo** — o mesmo item muda de classe entre um produto e um lab. Objetivo vago = perguntar antes de classificar.

O objetivo registrado aqui é a **versão de trabalho**: suficiente para classificar, fechada provisoriamente e refinada no Fluxo A (onde o protocolo de conversa a fechará de vez). Se a reabertura de um tópico muda o objetivo e muda classificações, reclassificar **só os itens afetados** e trocar o veredito para "aprovada com reclassificação pendente" até o tópico refechar — pós-protection, essas reclassificações entram como issue no milestone `M0: casa arrumada` (ver `github-flow.md`).

## 1. AGENTS.md enxuto

**Detectar:**
```bash
test -f AGENTS.md && echo existe || echo ausente
wc -l AGENTS.md
grep -iE "filosof|história|visão|manifesto|sobre este projeto|motiva" AGENTS.md
```

**Critérios binários de "enxuto":**
- Existe na raiz do repositório.
- Contém apenas diretrizes operacionais: construção (build), desenvolvimento (rodar local), testes (comandos e convenções), e no máximo convenções de contribuição.
- Reprovação automática se: passar de ~100 linhas sem justificativa, conter filosofia/histórico do projeto, conter plano de trabalho (isso é do GitHub, não daqui) ou duplicar instruções que já existem em assets de skill.

**Aplicar (se ausente ou inflado):** gerar esqueleto com seções `## Build`, `## Desenvolvimento`, `## Testes`, `## Convenções` — cada seção só com comandos e regras verificáveis.

## 2. Skills: ponytail, ai-hero, security-audit-skill (Cloudflare), impeccable

**Detectar:**
```bash
# skills do projeto
ls .opencode/skills/ 2>/dev/null
# skills do usuário
ls ~/.config/opencode/skills/ 2>/dev/null
# marketplace / plugins configurados
grep -A5 -i "skills\|plugins" .opencode/opencode.json ~/.config/opencode/opencode.json 2>/dev/null
```

Para cada uma das quatro skills, registrar: presente (projeto/usuário) | ausente | origem.

**Classificar:**
- `security-audit-skill` (Cloudflare): **Obrigatório** em qualquer projeto que expõe superfície (API, site, pacote publicado). Recomendado em lab.
- `impeccable` (qualidade de código/UI): **Obrigatório** em projeto com interface visível; Recomendado nos demais.
- `ponytail` e `ai-hero`: **Recomendado** por padrão; Opcional em lab de descarte.

**Aplicar (se ausente e classificação ≥ Recomendado):** propor instalação via marketplace do OpenCode e aguardar confirmação. Registrar no relatório a origem instalada.

## 3. MCPs de teste/QA — por nível de teste

**Detectar:**
```bash
grep -A10 -i "mcp" .opencode/opencode.json ~/.config/opencode/opencode.json 2>/dev/null
```

Mapear os MCPs presentes e classificar contra os três níveis:

| Nível | O que procura | Classificação |
|---|---|---|
| **Unitários** | runner de testes integrado/configurado (Vitest, Jest, pytest, go test...); MCP/extension que ajude a rodar e debugar é Opcional | Ferramenta de runner: **Obrigatório** em todo projeto |
| **Integração** | ferramenta/MCP para dependências efêmeras reprodutíveis: banco, fila, container (ex.: Testcontainers) | **Obrigatório quando há I/O real** (banco, API externa, filesystem). Gate local em **pre-push**, nunca em pre-commit (lento) |
| **E2E / QA** | Playwright MCP ou browser | **Obrigatório quando há interface** (web, UI, CLI navegável). Site/API sem UI degrada para Recomendado (smoke/contrato em vez de navegador completo) |

**Aviso obrigatório no relatório — modos de trapacear os testes deste projeto.** A skill lista, com o exemplo concreto do repo, pelo menos: testes `skip`ados ou `todo` silenciosos; asserts tautológicos (`expect(true).toBe(true)`, testar getter contra setter); runner com `--passWithNoTests` ou suíte que não falha quando não roda; mocks que substituem justamente o comportamento em teste; snapshots gerados mas nunca revisados; testes que dependem de ordem ou de dados externos. O objetivo do aviso: quem lê o relatório sabe **como os testes deste projeto podem mentir**.

## 4. Linter da linguagem/framework

**Detectar** (procurar no manifest/lockfile do projeto):
- JavaScript/TypeScript: `eslint` (ou oxlint/biome) + config presente
- Python: `ruff` ou `flake8` + config
- Go: `golangci-lint`
- Rust: `clippy` (cargo, já embutido)
- Outros: linter idiomático da linguagem

```bash
grep -iE "eslint|ruff|golangci|biome|flake8" package.json pyproject.toml go.mod Cargo.toml 2>/dev/null
```

**Classificar:** **Obrigatório** em todo projeto com código-fonte.

**Aplicar:** instalar/configurar o linter idiomático + script `lint` no manifest do projeto.

## 5. Formatter da linguagem/framework

**Detectar:** mesma busca da seção 4, trocando por `prettier|black|ruff format|gofmt|rustfmt|biome format`.

**Classificar:** **Obrigatório** em todo projeto com código-fonte. Formatter e linter são coisas diferentes: o formatter resolve estilo por reescrita; o linter aponta problemas. Um não substitui o outro.

**Aplicar:** configurar + script `format` + `format:check` (o check é o que entra nos gates).

## 6. Biblioteca de testes

**Detectar:** runner presente no manifest (`vitest/jest/mocha`, `pytest`, `go test`, `cargo test`...), script `test` definido, e ao menos um teste real no repo.

**Classificar:** **Obrigatório** em todo projeto. Biblioteca sem nenhum teste escrito = Obrigatório faltante.

**Aplicar:** instalar runner, criar script `test`, escrever o primeiro teste de fumaça se não houver nenhum. Incluir o aviso de trapaça da seção 3.

## 7. Husky + hooks (gate local)

**Detectar:**
```bash
test -d .husky && ls .husky/
grep -i husky package.json 2>/dev/null
# alternativas por stack: pre-commit (python), lefthook, git hooks diretos
ls .git/hooks/ | grep -v sample
```

**Critérios de "gate local fechado":**
- pre-commit: formatter check + linter + testes rápidos (unit). Falha = commit não passa.
- pre-push: suíte completa (unit + integração). Falha = push não passa.
- Se o projeto usa outra ferramenta de hooks (pre-commit do Python, lefthook), vale — o critério é o comportamento, não a ferramenta.

**Classificar:** **Obrigatório** em todo projeto com repo git e CI.

**Aplicar:** instalar Husky (ou equivalente idiomático), criar os dois hooks apontando para os scripts `format:check`, `lint`, `test`.

## 8. CI que bloqueia (gate remoto)

**Detectar:**
```bash
ls .github/workflows/ 2>/dev/null
# o workflow roda lint + testes nas camadas do projeto?
grep -lE "lint|test" .github/workflows/*.yml 2>/dev/null
# branch protection: o merge é bloqueado sem checks verdes?
gh api repos/{owner}/{repo}/branches/main/protection --jq '.required_status_checks' 2>/dev/null
```

**Critérios de "gate remoto fechado":**
- Workflow de CI existente rodando, no mínimo, formatter check + linter + todas as camadas de teste que o projeto usa.
- **Branch protection com required status checks** apontando para o job do CI. CI que roda mas não impede merge é **gate falso** — classificar como Obrigatório faltante.
- Verificação feita via `gh api` (comando acima), não por leitura do YAML: o YAML pode prometer o que a proteção de branch não obriga.

**Classificar:** **Obrigatório** em todo projeto.

**Aplicar:** gerar workflow a partir de `assets/ci-workflow.yml` adaptado ao stack; configurar required status checks via `gh api` (pedir confirmação, pois altera settings do repositório).

## 9. Ambientes: desenvolvimento, homologação, produção

**Detectar:**
```bash
ls .env* config/ deploy/ infra/ 2>/dev/null
grep -riE "homolog|staging|prod" .github/workflows/ 2>/dev/null
```

Registrar por ambiente: existe configuração? existe deploy (pipeline/manifest)? existe gate antes de chegar nele? Segredos estão fora do repo (`grep -rE "(api_key|password|secret)\s*=" . --include="*.env*"`)? Existe `.env.example`?

**Classificar:**
- **Desenvolvimento:** Obrigatório em todo projeto.
- **Homologação + Produção:** Obrigatório em produto real. **Não aplicável (com justificativa)** em laboratório — a justificativa deve citar o objetivo do repo, não "não deu tempo".

**Aplicar:** estrutura de config por ambiente (`.env.<ambiente>` + `.env.example` no repo, segredos nos secrets do CI/plataforma); tabela de promoção do SKILL.md (Fase 5) como contrato de deploy.

## Matriz de gates (síntese do relatório)

O relatório termina com esta matriz preenchida — o par local/remoto é o produto final da Fase 0:

| Camada de qualidade | Gate local (hooks) | Gate remoto (CI + protection) |
|---|---|---|
| Format | ☐ pre-commit | ☐ check no workflow |
| Lint | ☐ pre-commit | ☐ check no workflow |
| Testes unitários | ☐ pre-commit | ☐ check no workflow |
| Testes de integração | ☐ pre-push | ☐ check no workflow |
| Testes E2E | ☐ pre-push (opcional) | ☐ check no workflow |
| Segurança/audit | ☐ Opcional | ☐ check no workflow |

Regras da matriz:
- **Só local, sem remoto** = falha: commit limpo, mas PR entra sem verificação.
- **Só remoto, sem local** = falha: erro descoberto só depois do push (feedback lento).
- **Ferramenta existe sem gate** = Obrigatório faltante ("temos testes ✓" não conta se nada os obriga a rodar).
- **Não aplicável** = só com justificativa derivada do objetivo do repositório.

## Idempotência

Re-executar a Fase 0 num repositório já arrumado deve reproduzir o mesmo relatório (mesmos comandos, mesmas classificações). O relatório é gravado em `docs/sessoes/ARRUMACAO.md` com data e versão dos comandos; a retomada **lê esse estado em vez de re-decidir**, e só o regenera se o shape do repo mudou (novo manifest, novo workflow, novo diretório de código) **ou se o objetivo foi reaberto** — nesse caso, só os itens afetados são reclassificados e o veredito muda para "aprovada com reclassificação pendente" até o tópico refechar.
