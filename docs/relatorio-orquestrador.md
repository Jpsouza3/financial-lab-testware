# Relatório do orquestrador: seleção preditiva de testes

Estado em 2026-11-18 (fim do lote 2). Plano de origem: `PLANO-selecao-preditiva-final.md` + `PLANO-commits-sinteticos.md` (fora do repositório).

## Checkpoint: onde parou e como retomar

**Parou em:** lote 5 concluído (100 commits sintéticos executados, `syn-0001`..`syn-0100`). Próximo passo: lote 6 (último até 120).

**Repositórios e branches (todas enviadas ao GitHub):**

| Repo | Branch | Conteúdo |
|---|---|---|
| SUT `Jpsouza3/financial-lab` (`/mnt/ssd1/projects/financial-lab-account`) | `chore/fase-1-higiene` | Fase 1 |
| | `feat/fase-4-compose-param` | Fase 1 + correções do SUT + compose parametrizado. **É a base do dataset** (`mutation/base.json`, SHA `bf20772`) |
| Testware `Jpsouza3/financial-lab-testware` (`/mnt/ssd1/projects/financial-lab-testware`) | `feat/fase-2-suite` → `feat/fase-4-mutation` → `feat/fase-5-dataset` → `feat/fase-6-ci` → `feat/fase-7-selector` | Empilhadas, uma por fase. **Trabalho continua em `feat/fase-7-selector`** (topo, contém tudo, inclusive os resultados dos lotes) |
| | tag `suite-T0` | Suíte congelada (245 testes). Não alterar `tests/` enquanto gera o dataset |

Nada foi mergeado em `main` (nem no SUT nem no testware): os PRs ficam com o dono.

**Para retomar (na raiz do testware, branch `feat/fase-7-selector`):**

```sh
cd /mnt/ssd1/projects/financial-lab-account && docker compose stop   # libera CPU; a pilha dev não é usada pelo loop
cd /mnt/ssd1/projects/financial-lab-testware
npm run -s dataset && npm run -s dataset:report      # estado atual dos critérios
# ajustar mutation/recipes.json conforme o relatório (ver "Loop" abaixo), depois:
npx tsx mutation/generate.ts --count 20 --seed 6000  # lote 6 (seed do lote N = N*1000)
npx tsx mutation/run.ts --slots 2 --workers 4 > mutation/logs/batch6.log 2>&1
npm run -s dataset && npm run -s dataset:report
git add mutation/commits mutation/results mutation/recipes.json data && git commit -m "data: lote 6 ..."
git push git@github.com:Jpsouza3/financial-lab-testware.git feat/fase-7-selector   # o remote https não tem credencial
```

- `run.ts` é retomável: se cair no meio, rodar de novo pula os ids com `mutation/results/<id>.json`. Um commit sem resultado (interrompido) é reexecutado.
- Ritmo medido: ~2,6 min por commit com 2 slots × 4 workers nesta máquina (8 CPUs, 15 GB).
- Pilhas órfãs depois de uma queda: `docker compose ls | grep flmut` e `docker compose -p flmut-0 down -v` (idem `flmut-1`); worktrees: `git -C ../financial-lab-account worktree prune`. Arquivos de build criados pelo container (root): `docker run --rm -v $PWD/mutation/.work:/w alpine rm -rf /w/<dir>`.

**Pendente, em ordem:**

1. Lotes 3 a ~7 até ≥ 120 commits válidos (critério 1), ajustando pesos entre lotes.
2. `npx tsx mutation/run.ts --baseline 20 --slots 2` (critério 7: flakiness da base, `delayMs` 300/800/1500). ~50 min.
3. Histórico real: `npx tsx mutation/run.ts --real c75b22e,e9f0b4f,de258d8,99ec817,32261b1,bf20772 --slots 2` (cada um reconstrói todas as imagens). O commit `985384b` não tem Dockerfile: fora.
4. `npm run dataset`, `npm run dataset:report`, `npm run replay` e preencher as seções de números deste relatório.
5. Opcional (Fase 3, cortada até agora): testes xUnit + Stryker.NET em `*.Business/Services/**`.

## Loop: lotes e ajustes

| Lote | Commits | Seed | Ajuste aplicado antes do lote | Resultado |
|---|---|---|---|---|
| 1 | syn-0001..0020 | 1000 | pesos iniciais do plano | 55% com falha; account em 85%; 10/68 itens B sorteados, todos mataram |
| 2 | syn-0021..0040 | 2000 | `neutral-refactor` 30→36, `single-break` 25→22, `multi-break` 10→9, `cross-service` 10→8; `serviceWeights.account` 0,8, transfer/antifraud 1,1; itens B já usados com peso 0,3 | 45% com falha (dentro do alvo); account 77,5%; 18/68 itens B sorteados, 17 mataram (B-ACC-11 é equivalente: a Transfer API valida antes) |
| 3 | syn-0041..0060 | 3000 | `neutral-refactor` 36→33, `single-break` 22→28, `multi-break` 9→7; `serviceWeights.account` 0,6; os 18 itens B usados com peso 0,3 | 85% com falha no lote (58,3% no acumulado, acima do alvo); account 68,3%; 32/68 itens B sorteados, 30 mataram (B-ACC-12 sobreviveu); testes que já falharam 63%→92,6%; `single-break` deu 2–6 falhas, não 1–2 |
| 4 | syn-0061..0080 | 4000 | `neutral-refactor` 33→45, `config-change` 10→6, `multi-break` 7→4, `cross-service` 8→6; peso 2 em B-OPN-01, B-RVL-02, B-STM-02, B-STS-01, B-ACC-05; 0,3 em B-TRF-06, B-FRL-05, B-RVL-01, B-CPF-* | 45% com falha no lote (55% no acumulado); 37/68 itens B sorteados, 36 mataram (B-ACC-11 equivalente, 3 commits desperdiçados); `D-01b` (campo novo opcional na resposta de transferência) derrubou 98 e 59 testes: aditiva quebrando a validação estrita de schema |
| 5 | syn-0081..0100 | 5000 | `neutral-refactor` 45→48, `single-break` 28→30, `feature` 15→8, `multi-break` 4→2, `cross-service` 6→4; peso 3 nos B de 1–2 falhas (+B-TSV-04), 0,3 em B-TRF-07/B-ACC-13, 0 em B-ACC-11 | 40% com falha no lote (52% no acumulado); 1–2 falhas: 20,6%→26,8%. 12 commits deram `build_failed` por queda de DNS (registry da Microsoft inacessível), não por mutação: resultados apagados e reexecutados (`logs/batch5-retry.log`). `syn-0091` (B-CPF-03 + B-AWK-02): 8 falhas e 52 flaky, porque B-CPF-03 invalida só ~10% dos CPFs aleatórios dos testes: mutação que induz falha intermitente |

Regra de ajuste usada (seção 2 do plano): fração com falha acima de 50% → mais `neutral-refactor`; serviço acima/abaixo → `serviceWeights`; itens B nunca sorteados → `itemWeights` 0,3 nos já usados; testes que nunca falham → ver `data/dataset-report.json` (`gaps.never_failed_tests`): ou falta item no catálogo que os alcance (propor `B-XXX-NN` novo, validar com `npm run mutation:validate -- --compile --ids ...`), ou o teste é fraco (reforçar só numa suíte `T1`, refazendo os rótulos).

## O que foi feito por fase

### Fase 1: higiene do SUT
`.gitignore` .NET e remoção de `bin/`, `obj/`, `.idea/` do índice (623 → 147 arquivos versionados). `docker compose build` ok.

### Fase 2: suíte de API (`suite-T0`)
- **245 testes**, 11 specs, **0 falhas em 3 execuções seguidas** (1 `fixme` pré-existente: HLD-10). Distribuição em `docs/cobertura-specs.md` (`npx tsx scripts/spec-coverage.ts`): account 112, transfer 65, antifraud 58, e2e 10; 8 no projeto `global`.
- Gerada por 4 subagentes (account, transfer, antifraud, webhook/e2e) aplicando `translation.md` e `planning.md` do spec-to-test sem checkpoints humanos; casos e planos em `.test-generation/<slug>/` (fora do git).
- Mudanças de convenção (ARCHITECTURE.md, ADR-004): testes criam as próprias contas (`openAccount`); estado global do antifraude isolado (regras escopadas; testes `@global` num projeto de 1 worker); tags `@<serviço>` e `@spec:<slug>`; cliente da Antifraud API.
- Todos os cenários assíncronos obrigatórios cobertos: Duplicate, Drop → reconciliação, timeout fail-closed → FraudRejected, InvalidSignature → 401, Flip, `submitFailures` com retry, crédito recusado → Refunded.

**Bugs do SUT encontrados pela suíte e corrigidos** (branch `feat/fase-4-compose-param`):

| Commit | Problema |
|---|---|
| `de258d8` | Resposta de criação com timestamp em 100 ns; leitura devolvia o valor do Postgres (µs) |
| `32261b1` | ~20 aberturas de conta concorrentes na mesma agência davam 500 (5 tentativas sem espera) |
| `bf20772` | Transferência sem origem/destino ficava 60 s em Screening (antifraude recusa conta vazia); agora 400 na criação. Spec `criar-transferencia` 1.1.0 (R5, R6) |
| `99ec817` | Compose parametrizado por porta/imagem e sem `container_name` (pilhas paralelas) |

### Fase 3 (opcional)
Cortada até agora por tempo, conforme a ordem de corte do plano.

### Fase 4: commits sintéticos
- `mutation/catalog.json`: 114 itens concretos (68 B, 30 N, 9 D, 7 K): todos do Apêndice A + `B-HLD-07`, `B-OPN-01..03`, `B-STS-01..02`, `B-SIM-01..02`; neutros/aditivas/config em variantes por arquivo. 114/114 aplicam uma vez e compilam (`npm run mutation:validate -- --compile`).
- `generate.ts` (reprodutível: `--verify <id>`), `run.ts` (worktree descartável, rebuild só das imagens afetadas, compose `flmut-<slot>` com portas próprias, reexecução 2x das falhas, retomável), ADR-006.
- Aceite "20 commits ponta a ponta + reprodutibilidade": atingido no lote 1.

### Fase 5: dataset
`npm run dataset` → `data/dataset.csv` (mudança × teste), `data/changes.csv`, `data/flakiness.csv`; `npm run dataset:report` → critérios do Apêndice B em `data/dataset-report.json`. Dicionário e limitações em `docs/dataset.md`. CSV em vez de Parquet (sem dependência nativa).

### Fase 6: CI
- `.github/workflows/api-tests.yml`: em qualquer push/PR e manual; sobe o SUT (ref em `.sut-ref`, hoje `feat/fase-4-compose-param`; trocar para `main` depois do merge do SUT), roda `npm run check` e a suíte com `scripts/ci-run.ts` (mesmo formato de resultado do dataset), publica artefato (90 dias) e histórico em cache (ADR-005). **Primeira execução verde** (run 44419311956, branch `feat/fase-7-selector`). Badge no README.
- `.github/workflows/mutation.yml`: lote de mutação só por `workflow_dispatch`.

### Fase 7: seletor
- `scripts/select-tests.ts`: arquivos alterados (stdin ou `--files`) → `ids`, `files`, `grep` ou `json`. Baseline determinístico: tags dos serviços tocados (`selector/service-map.json`) + falhas recentes (`--history`); infraestrutura (Dockerfile, compose, Contracts, migrações) → suíte completa; só docs → nada.
- No CI: com `sut_base` informado e fora da `main`, roda o seletor; falha do seletor ou `main` → suíte completa.
- `scripts/replay.ts`: split temporal por `seq` (70/30), recall médio, recall por teste, fração de mudanças com recall 100% e tempo economizado, contra "rodar tudo".

## Números

Depois de 5 lotes (100 commits sintéticos, todos válidos; 24.500 linhas mudança × teste):

| # | Critério (Apêndice B) | Valor | Alvo | Status |
|---|---|---|---|---|
| 1 | Commits válidos | 100 | ≥ 120 | falta (lote 6) |
| 2 | Commits com ≥ 1 falha | 52,0% | 30–50% | falta (lote 5 sozinho: 40%) |
| 3 | Serviços / cross-service | account 69,0%, transfer 59,0%, antifraud 57,0%; cross 67,0% | ≥ 25% cada; cross ≥ 10% | ok |
| 4 | Testes que falham em ≥ 1 commit | 93,0% (227/244) | ≥ 70% | ok |
| 5 | Itens B que mataram ≥ 1 teste | 95,1% (39/41; 27 nunca sorteados) | ≥ 70% | ok |
| 6 | Cauda pesada | 15 commits com ≥ 10 falhas; 26,8% dos quebradores com 1–2 | ≥ 5 e ≥ 30% | falta (perto) |
| 7 | Flakiness da base | 0 execuções | ≥ 20 | falta (pendência 2) |
| 8 | Sem vazamento | split por `seq`; `catalog_ids` só auditoria | — | ok |
| 9 | Dataset discrimina | recall médio do baseline 90,6% (36/52 commits com 100%) | < 100% | ok |

Lacunas: 17 testes nunca falharam; B-ACC-11 (equivalente) e B-TXN-01 (`MaxAttempts` 3→1: só aparece sob concorrência que a suíte não gera no mesmo commit) sobreviveram.

Replay (split temporal 70 treino / 30 teste, `seq` 71..100):

| Seletor | Recall médio | Recall por teste | Mudanças com 100% | Tempo economizado | Testes rodados |
|---|---|---|---|---|---|
| Rodar tudo | 100% | 100% | 100% | 0% | 100% |
| Serviço → testes | 97,0% | 98,2% | 84,6% | 20,8% | 70,0% |
| Serviço → testes + falhas recentes | 97,9% | 98,7% | 84,6% | 19,4% | 72,7% |

O baseline acerta quase tudo mas economiza só ~20%: o espaço do modelo é rodar bem menos que 70% da suíte mantendo recall, e não recall maior.

**Sugestão para o lote 6:** manter os pesos do lote 5 (deu 40%, exatamente o necessário: ≤ 8 dos 20 com falha leva o critério 2 a 50%). Para o critério 6 (faltam ~4 quebradores com 1–2 falhas), subir de 3 para 4 o peso dos B de 1–2 falhas. Antes do lote 6: fazer `run.ts` tratar erro de rede/registry como falha de infraestrutura (repetir, sem gravar resultado), para que uma queda de DNS não vire `build_failed`.

## ADRs

ADR-001 a 003 (já existiam), ADR-004 (dados pela API e estado global), ADR-005 (persistência no CI: artefato + cache), ADR-006 (commits sintéticos contra a suíte caixa-preta).

## O que falta para plugar o modelo

- Completar o dataset (pendências 1 a 4 do checkpoint).
- Treinar com features de `data/dataset.csv` (arquivos, serviços, tamanho, `spec_id`, `service_tag`, `base_flaky_rate`, histórico de falhas por teste), nunca `catalog_ids`/`seed`/`commit_kind`, e split por `seq`.
- Implementar o modelo como outra função com a mesma assinatura de `selectTests` (`selector/select.ts`) e comparar no `scripts/replay.ts` contra os dois baselines já reportados.
- No CI, trocar a chamada do baseline pelo modelo mantendo o fallback para a suíte completa.
