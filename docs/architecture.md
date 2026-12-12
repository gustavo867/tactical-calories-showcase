# Arquitetura

[Voltar ao showcase](../README.md) · [English](architecture.en.md)

A aplicação separa interface estática, réplica local, API autenticada e banco de dados. A persistência offline é uma responsabilidade explícita da aplicação e não depende de cache de respostas autenticadas da API.

```mermaid
flowchart TB
    subgraph Device["Navegador / PWA instalada"]
        UI["React + Next.js: exportação estática"]
        SW["Service Worker: arquivos estáticos"]
        DB[("IndexedDB: réplica e fila por conta")]
        SYNC["Sincronização em primeiro plano"]
        UI -->|"ações locais suportadas"| DB
        SW -->|"arquivos da aplicação em cache"| UI
        DB <-->|"ler pendências / aplicar confirmação"| SYNC
    end

    UI -->|"API HTTPS na mesma origem"| API["API NestJS"]
    SYNC -->|"verificar sessão, carregar estado, enviar operações"| API
    API <-->|"Google OAuth / verificar identidade"| AUTH["Supabase Auth"]
    API --> PRISMA["Prisma: identidade verificada no escopo da transação"]
    PRISMA --> PG[("PostgreSQL: funções SQL, RLS e comprovantes")]
    CONTRACTS["Schemas Zod + tipos TypeScript compartilhados"] -.-> UI
    CONTRACTS -.-> API
```

## Responsabilidades

**Frontend.** O Next.js exporta arquivos estáticos, sem executar handlers de sessão no servidor. O navegador usa a API NestJS na mesma origem para operações autenticadas. A interface distingue persistência local de confirmação remota. Fronteiras estáticas no Oxlint e em `scripts/ci/check-static.ts` impedem que `frontend/src` importe clientes `@supabase/*`, `@prisma/*`, `prisma` ou `pg`, ou referencie variáveis e segredos de servidor/banco.

**Réplica local.** O IndexedDB mantém estado confirmado, catálogo autorizado e operações pendentes em partições por conta. O estado exibido é uma projeção das pendências sobre os dados confirmados. O rascunho da seleção de vários alimentos é separado: pode ser recuperado localmente, mas não representa consumo enfileirado nem é sincronizado entre dispositivos.

**Service Worker.** Mantém o cache dos arquivos da aplicação. Respostas autenticadas da API e tráfego OAuth ficam fora desse cache; os dados da conta são gerenciados pela réplica.

**Backend.** O NestJS conduz o Google OAuth por meio do Supabase Auth e verifica a identidade antes de acessar dados da conta. Tokens de autenticação ficam em cookies HttpOnly; o JavaScript recebe um perfil mínimo da conta. Contratos Zod compartilhados validam os dados trocados.

**Banco de dados.** O Prisma abre transações com claims derivados da sessão verificada. Funções SQL aplicam regras de domínio e mutações transacionais, com segurança por linha (RLS) protegendo os dados de cada conta. O navegador não se conecta diretamente ao PostgreSQL, e verificações estáticas proíbem o uso de `DIRECT_URL` no código de runtime (`backend/src`, `api`, `frontend/src`).

## Design System e arquitetura de interface (Bento Moderno iOS)

Na PR [#160](https://github.com/gustavo867/tactical-calories/pull/160) (promovida à `main` pela PR [#162](https://github.com/gustavo867/tactical-calories/pull/162)), toda a camada visual foi unificada sob o Design System documentado em `DESIGN.md` (**Direção C — Bento Moderno iOS**) e sincronizado com `frontend/src/styles/globals.css` e `frontend/src/app/layout.tsx`:

- **Tokens semânticos e tipografia:** fundo cinza-esverdeado suave (`#F1F5F2`), cartões Bento brancos sem borda (`#FFFFFF`) com sombras difusas (`--shadow-bento` e `--shadow-bento-sm`), texto principal e pílulas ativas em alto contraste (`#111D16`), ação principal (`#168049`) e secundária (`#E4F2EA` / `#168049`), acento azul-celeste exclusivo para hidratação (`#E8F4FD` / `#124C80`) e cores dedicadas por macronutriente (`Proteínas #168049`, `Carboidratos #E5940A`, `Gorduras e Água #1E78C8`). A fonte `Plus Jakarta Sans` é carregada via `next/font/google` (auto-hospedada na exportação estática), usando `tabular-nums` em todas as métricas.
- **Primitivos e navegação:** componentes compartilhados em `frontend/src/components/ui/` (`Button`, `Card` com `tone="water"`, `Input` com `tone="card"` e `tone="water"`, `Progress` por macro, `Badge` e `MacroTile`), marca unificada (símbolo TC + capivara + wordmark), dock flutuante mobile com pílula ativa escura (`#111D16`) e FAB verde (`52 × 52`) e barra lateral desktop (`256 px`).
- **Ergonomia mobile-first (`390 px`) e desktop (`1280 px`):** no celular, a tela **Hoje** posiciona o saldo de calorias e o cartão azul-celeste de água (com botões `+200 ml`, `+300 ml` e `+500 ml` acessíveis em um toque) acima da dobra, seguidos pelos três `MacroTile` em linha e pelos cards de refeições; no desktop, o saldo calórico e a hidratação ficam lado a lado ao lado da barra lateral de `256 px`, com as refeições organizadas em duas colunas.
- **Separação entre visual e domínio:** o redesign abrangeu `/login`, `/hoje`, `/buscar`, `/alimentos`, `/adicionar`, `/agua`, `/historico`, `/perfil`, `/meus-alimentos` e `/refeicoes-favoritas` sem alterar contratos Zod, persistência no IndexedDB, regras de autorização ou atributos de acessibilidade.

## Fluxo de uma ação offline suportada

1. Após a preparação online da conta, a pessoa registra uma ação individual do diário sem conexão. Quando um perfil local ativo já existe no dispositivo, o diário abre imediatamente com verificação de sessão em segundo plano (PR [#156](https://github.com/gustavo867/tactical-calories/pull/156)), evitando bloqueio na tela de carregamento.
2. Uma transação IndexedDB persiste a operação na partição da conta. A projeção local a torna visível; falhas de gravação não informam que o salvamento foi concluído.
3. Ao reconectar, voltar ao aplicativo, abri-lo ou solicitar sincronização manual, o remetente adquire o lock da conta e revalida a sessão.
4. As operações pendentes são enviadas em ordem, com identificadores e payloads originais.
5. O PostgreSQL aplica a operação e grava seu comprovante na mesma transação, ou devolve um conflito recuperável.
6. Na confirmação, o cliente remove apenas a operação reconhecida, atualiza o estado confirmado e projeta a fila restante, incluindo ações criadas durante a requisição.

O servidor verifica a conta esperada além da sessão. Uma sessão expirada preserva as pendências para reautenticação; trocar de conta não transfere esse trabalho para a nova conta.

## Concorrência e recuperação

Web Locks coordenam a sincronização entre abas. Quando indisponíveis, um lease no IndexedDB funciona como alternativa. O BroadcastChannel avisa as outras abas para reler o estado. Esses mecanismos reduzem envios simultâneos; os comprovantes no banco garantem repetição segura mesmo quando o cliente reenvia uma operação.

Respostas de bootstrap são validadas e comparadas à versão do estado confirmado capturada antes da requisição. Uma resposta antiga que chega depois de uma confirmação mais nova não pode sobrescrever esse estado atualizado.

Conflitos no histórico de metas ou nas referências nutricionais pausam a fila para resolução explícita. Uma versão não substitui silenciosamente a outra.

## Catálogo e identidade das referências

A v0.7.0 preserva os 597 alimentos e IDs TACO e acrescenta 19 referências curadas USDA SR Legacy, totalizando 616. As migrations são aditivas: o ID global do alimento permanece estável, enquanto o par `source_key` e `source_id` textual distingue códigos de fontes diferentes. A atribuição aparece no detalhe, e os metadados de origem permitem conferir os lotes com o arquivo oficial USDA. TBCA permaneceu pesquisa, sem dados incorporados.

Busca e registro não consultam uma API nutricional externa. A API entrega o catálogo autorizado completo no bootstrap; novos alimentos alteram `catalogRevision` e passam a integrar a réplica após sincronização. O catálogo já sincronizado pode ser pesquisado offline, sem ampliar as ações de escrita suportadas offline.

## Reutilização, edição e autoria sem alterar o passado

Além do atalho “Copiar refeição de ontem” a partir do card de destino, a revisão permite escolher a data e a refeição de origem (PR [#152](https://github.com/gustavo867/tactical-calories/pull/152)), reutilizando o fluxo com origem e destino explícitos e snapshots históricos; abrir ou cancelar a revisão não cria consumo, e o cancelamento devolve o foco ao acionador. A remoção de alimentos dentro do modal de refeição mantém o diálogo aberto com os avisos de Desfazer/Tentar novamente dentro dele (PR [#148](https://github.com/gustavo867/tactical-calories/pull/148)), e a edição de um registro alimentar foca inicialmente o campo **Quantidade** quando disponível (PR [#159](https://github.com/gustavo867/tactical-calories/pull/159)).

“Meus alimentos” lista os alimentos ativos privados e públicos criados pela conta. A autorização no backend e no banco restringe a edição ao autor, preservando ID e visibilidade. A edição pública atualiza a referência para novos consumos, sem recalcular registros e bases nutricionais anteriores; alimentos públicos não podem ser excluídos. O fluxo exige conexão e sincronização prévia das pendências. Referências alteradas antes de sincronizar um consumo continuam passando pela recuperação explícita de `food_changed`.

## Hospedagem

O projeto privado possui configuração para servir o frontend exportado e a API NestJS na Vercel, com Supabase fornecendo Auth e PostgreSQL. O diagrama descreve o projeto da aplicação. Não certifica o estado de um deploy hospedado, a configuração OAuth ou os headers de cache em produção.
