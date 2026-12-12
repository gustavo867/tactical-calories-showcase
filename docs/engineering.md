# Estudos de engenharia

[Voltar ao showcase](../README.md) · [English](engineering.en.md)

Estes casos explicam decisões de implementação na aplicação privada. As referências a testes indicam cobertura existente; não significam que essas suítes foram executadas novamente durante a preparação desta documentação.

## 1. Repetir uma requisição bem-sucedida sem registrar a refeição duas vezes

**Cenário de falha.** O PostgreSQL confirma um registro alimentar offline, mas a conexão cai antes de o navegador receber a resposta. A operação continua na fila local, e o navegador não pode deduzir com segurança se ela foi concluída.

**Decisão.** Manter um `operationId` estável e preservar o payload original nas repetições. O banco grava um comprovante associado à conta autenticada na mesma transação da mutação. Repetir a mesma operação devolve uma confirmação de repetição e o estado atual. Reutilizar o identificador com outro payload retorna conflito de idempotência.

Fluxos de lote e registro de refeições usam valores estáveis de `attemptId`. Quando a resposta pode ter sido perdida, a interface conserva a tentativa original para repetição antes de permitir uma nova submissão editada. A confirmação em lote é transacional: todos os itens são registrados juntos ou nenhum é.

**Resultado.** Um timeout pode ser recuperado sem exigir que a pessoa adivinhe se outro clique duplicará o consumo. Isso garante efeitos idempotentes na repetição; não pressupõe que a rede entregue cada requisição exatamente uma vez.

**Cobertura existente.** `frontend/e2e/offline-sync.spec.ts`, fluxos HTTP do backend e testes SQL de comprovantes exercitam perda de resposta e repetição. Os fluxos de lote e refeições também testam tentativas repetidas e payloads alterados.

## 2. Resolver conflitos sem reescrever o histórico nutricional

**Cenário de falha.** A pessoa altera metas offline enquanto outro dispositivo as atualiza online. Um registro alimentar offline também pode usar valores nutricionais que mudaram antes da sincronização.

**Decisão.** Operações de metas carregam uma revisão-base; consumos do catálogo carregam um hash nutricional. O servidor retorna `goals_conflict` ou `food_changed` junto ao estado atual. O cliente preserva a operação pendente e pausa o envio para uma decisão. A recuperação de metas permite descartar a alteração ou aplicá-la a partir de hoje; a recuperação nutricional compara os valores usados originalmente com a referência atual.

O consumo registrado também conserva seu snapshot nutricional e, quando disponível, uma base de cálculo imutável. Edições posteriores no catálogo não recalculam o passado. Macronutrientes ausentes continuam desconhecidos, em vez de serem convertidos para zero.

**Custo da escolha.** A recuperação explícita exige interface e lógica de domínio adicionais. Em troca, preserva o significado do registro, sem esconder uma alteração atrás de um indicador de sincronização concluída.

**Cobertura existente.** `frontend/e2e/offline-conflicts.spec.ts` exercita recuperação de metas, referências alteradas e alimentos indisponíveis. As suítes de quantidade e precisão nutricional cobrem cálculos e preservação dos valores históricos.

## 3. Manter o estado correto entre abas e respostas atrasadas

**Cenário de falha.** Duas abas enviam pendências simultaneamente, ou uma requisição antiga de bootstrap termina depois da confirmação de uma mutação mais nova. A pessoa também pode criar outra ação local enquanto uma requisição está em andamento.

**Decisão.** Serializar remetentes com Web Locks ou um lease no IndexedDB e avisar as demais abas por BroadcastChannel. Armazenar uma versão do estado confirmado e rejeitar gravações de bootstrap desatualizadas. Aplicar confirmações em transações e reconstruir a projeção visível a partir da fila pendente atual, não da fila que existia no início da requisição.

**Custo da escolha.** O armazenamento local precisa de transições explícitas, verificações de versão e lógica de recuperação. O benefício é preservar tanto os dados confirmados mais novos quanto as pendências recém-criadas.

**Cobertura existente.** `frontend/e2e/offline-bootstrap-race.spec.ts` cobre respostas antigas de bootstrap. `frontend/e2e/offline-sync.spec.ts` cobre o lease alternativo e ações criadas durante uma requisição. Testes unitários verificam lock, ciclo de sincronização e projeção.

## 4. Preservar pendências sem cruzar os limites entre contas

**Cenário de falha.** A conta A possui alterações pendentes quando sua sessão expira. A próxima pessoa entra na conta B no mesmo navegador.

**Decisão.** Separar os dados locais por conta, revalidar a sessão antes do envio e informar a conta esperada nas requisições. Manter a fila da conta A para a própria conta A, sem enviá-la pela sessão de B. Uma resposta `401` solicita reautenticação sem apagar pendências. A saída local desativa o acesso local sem afirmar que a sessão remota foi revogada.

Quando há um perfil local ativo no dispositivo, o diário abre imediatamente e verifica a sessão em segundo plano (PR [#156](https://github.com/gustavo867/tactical-calories/pull/156)), evitando bloqueio na tela de verificação inicial.

**Custo da escolha.** Identidade, acesso local e sessão de rede precisam de tratamento separado. O armazenamento do navegador continua sujeito a limpeza e expurgo; conservar uma fila não equivale a garantir backup permanente.

**Cobertura existente.** `frontend/e2e/offline-accounts.spec.ts` cobre expiração da sessão, troca de conta e retomada do trabalho pela conta original. Testes HTTP e SQL verificam os limites de autorização.

## 5. Ampliar fontes e permitir edição sem perder referências históricas

**Problema.** Somar outra fonte ao catálogo pode colidir códigos ou alterar IDs existentes. Permitir que o autor edite um alimento compartilhado também exige separar a referência atual do valor efetivamente consumido no passado.

**Decisão.** Preservar os 597 IDs TACO e adicionar 19 referências USDA por migrations novas, com identidade global estável, código textual por fonte e proveniência conservada. Conferir os lotes contra o arquivo oficial, incluindo checksum e nutrientes, permite reproduzir a verificação sem depender de uma consulta externa em tempo de uso. TBCA não foi incorporada.

A edição de alimentos privados e públicos próprios mantém ID e visibilidade, com autorização por autor. A referência atual serve a novos registros; snapshots e bases históricas permanecem intactos. A exclusão pública continua bloqueada. Se um consumo offline usar uma referência que mudou, o conflito precisa de revisão em vez de substituição silenciosa.

**Cobertura existente.** As suítes `additional-catalog.spec.ts` e `catalog-expansion.spec.ts` verificam tilápia, mostarda, fonte, cálculo proporcional e catálogo offline atualizado. Integração HTTP e SQL verificam autoria, IDs e histórico; as specs `public-food-management*.spec.ts` cobrem edição, recuperação, conflito e sincronização.

## 6. Selecionar CI incremental em `staging` e `main` sem depender apenas do grafo de imports

**Problema.** Schemas compilados, imports dinâmicos e migrations enumeradas pelo sistema de arquivos criam dependências que um seletor por imports pode não enxergar. Ao mesmo tempo, rodar toda a matriz de banco e Playwright em mudanças isoladas na `main` atrasa validações desnecessariamente.

**Decisão.** Tanto em `staging` quanto na `main` (PRs [#151](https://github.com/gustavo867/tactical-calories/pull/151), [#152](https://github.com/gustavo867/tactical-calories/pull/152) e [#153](https://github.com/gustavo867/tactical-calories/pull/153)), `scripts/ci/select.ts` compara `merge-base..checkout`:

- **Unitários (`--changed=<mergeBase>`):** mudanças isoladas em `frontend/` ou `backend/` rodam apenas testes afetados no pacote; alterações em `packages/schemas/`, `supabase/`, arquivos com `import()` dinâmico, `api/`, lockfiles, remoções ou renomeações fora de `docs/` ampliam para todas as suítes (`full`).
- **Banco e integração desacoplados (`db`):** na `main`, `db=true` (que executa `db:dataset:check`, `db:complementary:check`, `prepare-test-db`, `test:db` e `test:backend`) só é ativado quando há impacto em `backend/`, `api/`, `packages/schemas/`, `supabase/`, configs ou fallback conservador.
- **Playwright por grupos e interseção:** mudanças em primitivos de UI/estilos, scripts de CI ou áreas isoladas selecionam grupos focados em `scripts/ci/e2e-groups.ts` e `scripts/ci/e2e-map.ts`, agendando `mobile-safari` apenas quando há interseção com seu `testMatch` próprio e mantendo fallback conservador para `e2e.mode="full"` em alterações transversais. Alterações puramente documentais podem dispensar os jobs da aplicação, e a execução manual (`workflow_dispatch`) mantém a suíte completa como escape hatch.

O projeto também habilita o armazenamento global de dependências do Bun 1.4.4 com `linker = "isolated"` e `globalStore = true`, compartilhando pacotes elegíveis entre projetos e worktrees. O cache global de downloads (`~/.bun/install/cache`) não substitui `bun install --frozen-lockfile`, e o cache intermediário Next.js é separado do artifact estático (`frontend/out/`) produzido na execução atual. O gate `Validar aplicação` (`scripts/ci/gate.ts`) aceita jobs ignorados somente quando previstos no plano e rejeita falhas, cancelamentos ou jobs ausentes. Não há medição de economia de tempo ou custo publicada aqui.

## 7. Migrar ESLint para Oxlint e promover regras arquiteturais para validação estática

**Problema.** Regras arquiteturais e de legibilidade registradas apenas em Markdown (`AGENTS.md`, `docs/backend-architecture.md`, `docs/agents/domain.md`) exigiam revisão manual e podiam regredir entre PRs, enquanto quatro configurações separadas do ESLint adicionavam manutenção distribuída.

**Decisão.** Na PR [#161](https://github.com/gustavo867/tactical-calories/pull/161), substituir o ESLint por uma única configuração na raiz (`.oxlintrc.json`) executando **Oxlint + `oxlint-tsgolint`** (`--type-aware --deny-warnings --report-unused-disable-directives`), integrada a `scripts/ci/check-static.ts` dentro do comando unificado `bun run check` (`lint`, `check:static`, `format:check`, `typecheck`):

- **Via Oxlint:** `max-lines` (500 linhas físicas em todo o monorepo, incluindo `backend/` e `api/`), `max-depth` (4), `no-else-return`, `no-lonely-if`, `consistent-type-imports` e `no-restricted-imports` bloqueando `@supabase/*`, `@prisma/*`, `prisma` e `pg` em `frontend/src/**`.
- **Via `scripts/ci/check-static.ts` (com suíte de testes em `scripts/ci/`):** limite de 500 linhas físicas em migrations `.sql`, scripts `.py` e `.css`; unicidade do `CONTEXT.md` na raiz; proibição de `DIRECT_URL` em runtime (`backend/src`, `api`, `frontend/src`); proibição de variáveis/segredos de servidor e banco em `frontend/src`; e bloqueio de diretivas `eslint-disable` remanescentes.

**Armadilha capturada pela CI.** A promoção de `typescript/consistent-type-imports` converteu imports de classes injetadas via DI do NestJS em `backend/src/**` para `import { type ... }`. Como `backend/tsconfig.json` usa `emitDecoratorMetadata: true`, o TypeScript apagava esses imports no JavaScript compilado e o container NestJS falhava na inicialização ao resolver `design:paramtypes`. A PR [#163](https://github.com/gustavo867/tactical-calories/pull/163) resolveu o problema com um `override` restrito a `backend/src/**/*.ts` e restaurou os *value imports* nos 19 arquivos afetados, preservando a regra estrita no restante do monorepo e validando o boot real de `backend/dist/application.js`.

## 8. Redesenhar todas as telas (Bento Moderno iOS) sem quebrar domínio, acessibilidade e E2E

**Problema.** Uniformizar dez rotas distintas em uma nova identidade visual (*Direção C — Bento Moderno iOS*) envolve alto risco de regressão silenciosa em cálculos, acessibilidade, alvos de toque e contratos de navegação offline.

**Decisão.** Na PR [#160](https://github.com/gustavo867/tactical-calories/pull/160), documentar tokens, tipografia e mapa de componentes em `DESIGN.md`, concentrar variáveis de cor e sombras em `globals.css` (`--shadow-bento`, `--shadow-bento-sm`) e `Plus Jakarta Sans` em `layout.tsx`, e propagar o redesign pelos primitivos compartilhados (`Button`, `Card`, `Input`, `Progress`, `Badge`, `MacroTile`) sem alterar contratos Zod, store IndexedDB ou regras de domínio.

**Ajuste dos testes E2E.** As PRs [#164](https://github.com/gustavo867/tactical-calories/pull/164), [#165](https://github.com/gustavo867/tactical-calories/pull/165), [#166](https://github.com/gustavo867/tactical-calories/pull/166) e [#167](https://github.com/gustavo867/tactical-calories/pull/167) alinharam os specs Playwright às novas métricas de layout e acessibilidade: nova ordem de seções na home (`Água` → `Macronutrientes` → `Refeições`), 3 colunas de `[data-slot="macro-tile"]`, geometria da barra flutuante mobile, cliques dentro do raio `rounded-[22px]` (`x: 24`) e verificação de `boxShadow` no hover, contraste texto/fundo (`>= 4.5`) em modo claro e escuro para o `Input` sem borda (`tone="card"`), e espera explícita de visibilidade antes de `setOffline(true)` após `page.reload()` para eliminar corrida de carregamento no `mobile-safari`.

## Estratégia de validação

| Camada | O que verifica |
| --- | --- |
| Lint *type-aware* e verificação estática | Oxlint (`oxlint-tsgolint`), limites de linhas, fronteiras de imports/env, `format:check` e `typecheck` via `bun run check` |
| Testes unitários de contratos e frontend | Schemas Zod, transições da fila, projeção, locks, classificação de erros e cálculos |
| Integração HTTP do backend | NestJS (incluindo boot de DI), identidade verificada, autorização, Prisma e PostgreSQL |
| Integração SQL e checagem de catálogos | Invariantes do domínio, limites entre contas, comprovantes, `db:dataset:check` e `db:complementary:check` |
| Playwright | Fluxos visíveis pelo frontend estático e API, incluindo funcionamento offline, contraste e recuperação |
| GitHub Actions | Seleção incremental em `staging` e `main` (com fallback conservador) e validação completa manual (`workflow_dispatch`) |

Os testes de integração usam PostgreSQL isolado. A fixture local de Auth substitui o provedor externo de identidade, não o catálogo alimentar ou o banco da aplicação. Os testes de navegador incluem configurações desktop, Chromium mobile e WebKit mobile; casos individuais podem ser específicos de um navegador.

O showcase evita afirmações sem verificação sobre latência, percentuais de cobertura, disponibilidade em produção ou contagens fixas de testes aprovados. Esses dados exigem evidências de execução datadas e associadas à revisão correspondente da aplicação.

## Referência da PR 162

Conferido via `gh` em 12/12/2026: a promoção mais recente na `main` foi a PR [#162](https://github.com/gustavo867/tactical-calories/pull/162), integrada no commit `feb0202b693e5e5cf41cedab1f6b4ac94deb576a`. Na execução da pipeline associada ao HEAD pré-merge `aedef0d7dcf9383ac85f16229d3c657d03e0ba62` ([run 48912254817](https://github.com/gustavo867/tactical-calories/actions/runs/48912254817)):

- **Aprovados:** `Selecionar verificações`, `Validações de base` (Oxlint *type-aware*, `check:static`, `format:check`, `typecheck`, testes unitários, build, `db:dataset:check`, `db:complementary:check`, testes SQL e integração HTTP) e `Playwright mobile-safari`. `Supabase Preview` foi ignorado pela configuração.
- **Falha pontual observada:** `Playwright desktop` (283 aprovados, 49 ignorados, 1 falha) e `Playwright mobile` (303 aprovados, 29 ignorados, 1 falha) falharam exclusivamente em uma única assertion de `e2e/pwa-installation.spec.ts` que ainda esperava o hex antigo `#08783f` na tag `<meta name="theme-color">` após a PR #160 atualizar a cor primária para `#168049`, fazendo o gate `Validar aplicação` falhar nessa execução.

Esse resultado é datado e não representa CI reexecutada no showcase nem validação manual de deploy hospedado.

- Promoção e entregas incluídas: PRs [#160](https://github.com/gustavo867/tactical-calories/pull/160), [#161](https://github.com/gustavo867/tactical-calories/pull/161), [#162](https://github.com/gustavo867/tactical-calories/pull/162), [#163](https://github.com/gustavo867/tactical-calories/pull/163), [#164](https://github.com/gustavo867/tactical-calories/pull/164), [#165](https://github.com/gustavo867/tactical-calories/pull/165), [#166](https://github.com/gustavo867/tactical-calories/pull/166) e [#167](https://github.com/gustavo867/tactical-calories/pull/167).
- Promoções intermediárias na `main` entre a v0.7.0 e a PR #162: [#148](https://github.com/gustavo867/tactical-calories/pull/148) (v0.7.1), [#152](https://github.com/gustavo867/tactical-calories/pull/152) (v0.7.2, reunindo #150, #151 e #153), [#156](https://github.com/gustavo867/tactical-calories/pull/156) e [#159](https://github.com/gustavo867/tactical-calories/pull/159).
- Documentação e configurações consultadas na revisão confirmada: `README.md`, `DESIGN.md`, `.oxlintrc.json`, `scripts/ci/check-static.ts`, `docs/ci.md` e `AGENTS.md`.

## Referência anterior: v0.7.0

Conferido via `gh` em 08/11/2026: a promoção v0.7.0 foi integrada à `main` no commit `8f5a586480bca3ac2c049ad40b0c7d7531c4a734`, com execução completa aprovada no [run 42449310809](https://github.com/gustavo867/tactical-calories/actions/runs/42449310809) (HEAD pré-merge `f9768bb44837b078e95757bc13ab4fbca05adb87`).

- Entregas: PRs [#135](https://github.com/gustavo867/tactical-calories/pull/135), [#136](https://github.com/gustavo867/tactical-calories/pull/136) e [#137](https://github.com/gustavo867/tactical-calories/pull/137).
- CI: PRs [#139](https://github.com/gustavo867/tactical-calories/pull/139) e [#140](https://github.com/gustavo867/tactical-calories/pull/140).
- Promoção e correções: PRs [#142](https://github.com/gustavo867/tactical-calories/pull/142), [#143](https://github.com/gustavo867/tactical-calories/pull/143), [#144](https://github.com/gustavo867/tactical-calories/pull/144) e [#145](https://github.com/gustavo867/tactical-calories/pull/145).
- Documentação consultada no commit confirmado: `README.md`, `docs/backend-architecture.md`, `docs/ci.md`, `docs/validation/issue-133-ampliacao.md`, `docs/validation/issue-134.md`, `docs/validation/pr-142.md` e `docs/validation/pr-142-draft-concurrency.md`.
