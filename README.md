# Tactical Calories

**Português** · [English](README.en.md)

**Um diário de alimentação e hidratação que continua funcionando quando a conexão falha.**

Tactical Calories é um projeto pessoal full stack: uma aplicação web responsiva e instalável para acompanhar refeições, calorias, macronutrientes, consumo de água e metas diárias. Combina uma interface React com API NestJS e PostgreSQL, além de réplica local e fila persistente para as ações disponíveis offline.

Este repositório apresenta o produto e suas decisões de engenharia. O código-fonte da aplicação é mantido privado.

**React · Next.js · TypeScript · NestJS · PostgreSQL · Prisma · Zod · Oxlint · Playwright**

[LinkedIn](https://www.linkedin.com/in/gustavo-santana-83ba611a6/) · [GitHub](https://github.com/gustavo867)

## Demonstração rápida

![Tour animado do diário Bento desktop e mobile, hidratação azul-celeste, busca TACO e USDA, status offline, histórico e Meus alimentos](assets/demo/product-tour.gif)

GIF de 24 segundos montado com capturas reais das telas do redesign Bento Moderno iOS na `main`. É uma apresentação de telas, sem simular cliques ou uma sessão contínua. [Origem e contexto](assets/demo/README.md).

## Destaques da última promoção (PR #162)

- **Design System e redesign Bento Moderno iOS (PR #160):** identidade unificada em `DESIGN.md` (*Direção C*), fonte `Plus Jakarta Sans`, fundo `#F1F5F2`, cartões Bento brancos sem borda com sombras suaves, cartão de hidratação azul-celeste no topo (`+200 ml`, `+300 ml`, `+500 ml`), 3 `MacroTile` em linha, dock flutuante mobile com pílula ativa `#111D16` e barra lateral desktop de `256 px` em todas as telas.
- **Oxlint *type-aware* e regras arquiteturais estáticas (PRs #161 e #163):** migração de ESLint para `.oxlintrc.json` + `oxlint-tsgolint` (`--type-aware --deny-warnings --report-unused-disable-directives`), *override* pontual de DI no NestJS (`emitDecoratorMetadata`) e verificador `scripts/ci/check-static.ts` integrado ao `bun run check`.
- **Base funcional consolidada na `main` (v0.7.0–v0.7.2, #156 e #159):** catálogo local de 616 alimentos (597 TACO + 19 referências USDA curadas), cópia de refeição com escolha de data e refeição de origem além do atalho de ontem, edição de alimentos públicos pelo autor, abertura imediata do diário com verificação de sessão em segundo plano para perfis locais e seleção incremental de CI também em `main`.

Atualizado com base na `main` do produto em 12/12/2026, após o merge da PR [#162](https://github.com/gustavo867/tactical-calories/pull/162) (commit `feb0202`). [Referências e limites da validação](docs/engineering.md#referência-da-pr-162).

## Arquitetura em 30 segundos

```mermaid
flowchart LR
    UI["React + Next.js / PWA"] <-->|"réplica e fila por conta"| LOCAL[("IndexedDB")]
    UI <-->|"API e sincronização em primeiro plano"| API["NestJS"]
    API -->|"Prisma + transações"| DB[("PostgreSQL")]
    API <-->|"identidade"| AUTH["Supabase Auth / Google"]
```

O Service Worker guarda os arquivos estáticos; o IndexedDB persiste dados e pendências por conta. O NestJS verifica a sessão antes de aplicar as operações no PostgreSQL. A primeira preparação exige conexão, e a sincronização ocorre com o aplicativo aberto. [Arquitetura completa](docs/architecture.md).

## Quatro decisões técnicas principais

1. **Repetir sem duplicar.** IDs estáveis e comprovantes gravados na mesma transação do consumo permitem reenviar uma operação cuja resposta se perdeu sem registrar a refeição duas vezes.
2. **Resolver conflitos explicitamente.** Revisões de metas e hashes nutricionais detectam alterações remotas; a interface preserva a pendência para revisão, e os registros históricos mantêm os valores usados no consumo.
3. **Isolar a fila de cada conta.** Partições no IndexedDB, revalidação da sessão em segundo plano para perfis locais e verificação da conta esperada impedem que pendências de uma conta sejam enviadas pela sessão de outra.
4. **Aplicar o Design System por tokens e promover regras de arquitetura para a CI.** Tokens semânticos em `DESIGN.md` e `globals.css` padronizam a interface pelos primitivos de UI, enquanto Oxlint *type-aware* e `scripts/ci/check-static.ts` garantem limites de linhas, isolamento de banco/segredos no frontend e conformidade automática na pipeline.

[Estudos de engenharia e testes](docs/engineering.md).

[Conheça o produto](#conheça-o-produto) · [Arquitetura](docs/architecture.md) · [Desafios de engenharia](docs/engineering.md) · [Desenvolvimento com IA](#desenvolvimento-com-ia)

## Motivação

Registrar uma refeição deve continuar sendo possível durante uma falha de conexão. O desafio de engenharia é persistir as alterações locais, conciliá-las com a conta posteriormente e deixar clara a diferença entre “salvo neste dispositivo” e “sincronizado com a conta”.

O projeto explora esse problema de ponta a ponta: persistência no navegador, contratos de API, transações no banco, recuperação de conflitos e testes automatizados de navegador.

## Funcionalidades

- Registro de alimentos, calorias, macronutrientes, hidratação, observações por refeição e metas com vigência por data.
- Busca no catálogo curado TACO e USDA e cadastro de alimentos pessoais, privados ou compartilhados explicitamente, com edição pelo autor.
- Quantidades em gramas, porções e medidas caseiras personalizadas, com revisão de seleções de vários alimentos.
- Cópia de refeições (com atalho de ontem ou escolha de data e refeição de origem) e combinações favoritas reutilizáveis, preservando os valores nutricionais originais.
- Histórico de consumo e das metas vigentes em cada dia.
- Login Google, abertura imediata para perfis locais com verificação de sessão em segundo plano e instalação como Progressive Web App (PWA).
- Persistência offline das ações individuais de diário suportadas, com sincronização após reconexão e verificação da conta.

## Conheça o produto

![Diário Bento Moderno iOS no desktop com saldo de calorias, cartão azul-celeste de água, macronutrientes e refeições em duas colunas](assets/screenshots/bento-dashboard-desktop.png)

A interface está em português brasileiro. As capturas principais mostram o redesign **Bento Moderno iOS** gerado a partir da exportação estática da `main` (`feb0202`) com registros ilustrativos validados pelos schemas da aplicação. Consulte as [notas das capturas](assets/screenshots/README.md) para procedência e contexto.

<table>
  <tr>
    <th>Diário mobile Bento</th>
    <th>Hidratação azul-celeste</th>
    <th>Persistência offline</th>
  </tr>
  <tr>
    <td valign="top"><img src="assets/screenshots/bento-dashboard-mobile.png" width="260" alt="Diário mobile Bento com saldo calórico, cartão azul-celeste de água com botões rápidos, três MacroTile e dock flutuante"></td>
    <td valign="top"><img src="assets/screenshots/bento-water-mobile.png" width="260" alt="Tela de hidratação Bento azul-celeste com progresso do dia, atalhos rápidos e entrada personalizada"></td>
    <td valign="top"><img src="assets/screenshots/bento-offline-mobile.png" width="260" alt="Tela de perfil mostrando barra de status offline com alteração salva no dispositivo aguardando sincronização"></td>
  </tr>
  <tr>
    <td>Saldo calórico, hidratação em 1 toque e dock flutuante.</td>
    <td>Acompanhamento de água com atalhos e valor personalizado.</td>
    <td>Pendências salvas localmente até a reconexão.</td>
  </tr>
</table>

<details>
<summary>Mais telas do redesign Bento Moderno iOS (PR #162)</summary>

![Tela de login Bento no desktop com prévia ilustrativa de calorias, água e macros ao lado do botão Google](assets/screenshots/bento-login-desktop.png)

<table>
  <tr>
    <th>Busca de alimentos</th>
    <th>Catálogo USDA</th>
    <th>Perfil e sincronização</th>
  </tr>
  <tr>
    <td valign="top"><img src="assets/screenshots/bento-search-mobile.png" width="260" alt="Busca de alimentos no celular com campo flutuante e resumo da seleção"></td>
    <td valign="top"><img src="assets/screenshots/bento-food-detail-mobile.png" width="260" alt="Detalhe da tilápia no celular com fonte USDA FoodData Central SR Legacy e tabela por 100 g"></td>
    <td valign="top"><img src="assets/screenshots/bento-profile-mobile.png" width="260" alt="Perfil online mostrando sincronização concluída, Meus alimentos, Refeições favoritas e metas"></td>
  </tr>
</table>

![Histórico no desktop com filtros de período e gráfico de calorias por dia](assets/screenshots/bento-history-desktop.png)

![Meus alimentos no desktop com badges Privado e Público, edição pelo autor e exclusão apenas no privado](assets/screenshots/bento-my-foods-desktop.png)

</details>

<details>
<summary>Capturas anteriores de validação (v0.7.0: catálogo USDA, cópia de ontem e modo offline)</summary>

<img src="assets/screenshots/catalog-tilapia-mobile.png" width="300" alt="Captura anterior de validação: tilápia no celular com fonte USDA SR Legacy e prévia nutricional para 50 g">

Capturas preservadas de validação da v0.7.0 (iterações visuais anteriores ao redesign Bento): [Versão desktop](assets/screenshots/catalog-tilapia-desktop.png) · [Mostarda no desktop](assets/screenshots/catalog-mustard-desktop.png) · [Mostarda no celular](assets/screenshots/catalog-mustard-mobile.png) · [Refeições favoritas](assets/screenshots/favorite-meals-mobile.png).

![Captura anterior de validação: card de almoço com a ação Copiar refeição de ontem](assets/screenshots/copy-yesterday-desktop.png)

![Captura anterior de validação: revisão da cópia com almoço de 1 de outubro como origem e 2 de outubro como destino](assets/screenshots/copy-yesterday-review-desktop.png)

![Captura anterior de validação: detalhe do alimento com opção de registro individual offline](assets/screenshots/offline-food-entry-mobile.png)

</details>

## Arquitetura e tecnologias

O frontend é uma **exportação estática do Next.js**. O NestJS controla a autenticação e a API na mesma origem; o acesso ao PostgreSQL usa Prisma. O IndexedDB armazena a réplica local da conta e as operações pendentes. Um Service Worker mantém o cache dos arquivos estáticos da aplicação.

| Camada             | Tecnologias e responsabilidades                                                                          |
| ------------------ | -------------------------------------------------------------------------------------------------------- |
| Interface          | React, Next.js, TypeScript e Design System Bento Moderno iOS (`DESIGN.md`, tokens e `Plus Jakarta Sans`) |
| Persistência local | IndexedDB; estado confirmado, operações pendentes e isolamento por conta                                 |
| PWA                | Manifest e Service Worker; aplicação instalável e abertura offline após preparação                       |
| API                | NestJS; verificação de sessão, autorização, validação e sincronização                                    |
| Contratos          | Schemas Zod e tipos TypeScript compartilhados entre frontend e backend                                   |
| Dados              | Prisma, PostgreSQL, migrations SQL versionadas, transações e segurança por linha (RLS)                   |
| Identidade         | Google OAuth via Supabase Auth, mediado pelo backend                                                     |
| Qualidade          | Oxlint + `oxlint-tsgolint` (*type-aware*), `check:static`, unitários, integração HTTP, SQL e Playwright  |
| Entrega            | Workspace Bun, GitHub Actions e configuração de deploy para Vercel e Supabase                            |

Veja o [diagrama de arquitetura e o fluxo de sincronização](docs/architecture.md).

## Testes e entrega

A aplicação privada inclui testes para perda de resposta e repetição, troca de conta, sessão expirada, conflitos de metas e referências alimentares, falhas de gravação no IndexedDB, concorrência entre abas e respostas de bootstrap desatualizadas. Localmente e na CI, `bun run check` unifica Oxlint *type-aware*, `scripts/ci/check-static.ts`, `format:check` e `typecheck`.

Os testes de integração HTTP usam a API NestJS e um PostgreSQL isolado, com uma fixture local de autenticação. O Playwright exercita o frontend exportado e a API em configurações desktop, mobile e WebKit mobile. A emulação de navegador móvel não comprova cobertura em iPhone físico.

O GitHub Actions aplica seleção incremental conservadora (comparando `merge-base..checkout`) tanto em PRs para `staging` quanto em PRs para `main`. Em `main`, a seleção desacopla banco/integração (`db`, incluindo `db:complementary:check` e `db:dataset:check`) dos grupos Playwright (`skip`, `selected` ou `full`, com interseção segura para `mobile-safari`), mantendo fallback conservador para execução completa diante de mudanças compartilhadas ou incertas e execução manual (`workflow_dispatch`) com toda a suíte. Alterações somente documentais podem dispensar jobs da aplicação; caches de downloads Bun e de compilação Next.js permanecem separados do artifact atual. [Referências e evidência na `main`](docs/engineering.md#referência-da-pr-162), sem alegação de economia medida.

## Desenvolvimento com IA

Neste projeto, utilizei **assistentes de desenvolvimento baseados em IA — incluindo Codex e Antigravity —** para planejamento, implementação, depuração e revisão de código. O projeto também contém um fluxo de orquestração com escopo de tarefas, definição dos arquivos de cada executor, seleção de modelos e requisitos de revisão e verificação.

Minha responsabilidade é definir o comportamento do produto, avaliar as alterações propostas e validar o resultado com os contratos e testes da aplicação. Alterações geradas por IA passam pelos mesmos requisitos de revisão e verificação das demais mudanças.

A assistência de IA faz parte do processo de desenvolvimento. As funcionalidades documentadas da aplicação não incluem análise nutricional por modelos de IA ou recomendações alimentares geradas por IA.

## Escopo offline e limitações

- O primeiro login e a preparação da conta exigem conexão. Após essa preparação, o diário local e o catálogo sincronizado ficam disponíveis offline, e perfis locais ativos abrem o diário imediatamente enquanto a sessão é verificada em segundo plano.
- As ações individuais suportadas usam a fila persistente. Confirmação em lote, registro por medida caseira, reutilização de refeições, gestão de refeições favoritas, edição de alimentos próprios e exclusão/desfazer exigem conexão e sincronização prévia das pendências individuais.
- A sincronização acontece em primeiro plano, após verificar a sessão. Não há garantia de sincronização em segundo plano com a janela fechada.
- As pendências dependem do armazenamento do navegador; limpeza ou expurgo podem removê-las.

## Sobre este repositório

Este é um showcase de documentação e capturas de tela, sem distribuição executável da aplicação. Não contém código-fonte da aplicação, credenciais, registros privados de contas ou o histórico Git original. A configuração de deploy do projeto privado não é apresentada aqui como uma demonstração pública validada.

Criado por [Gustavo Santana](https://github.com/gustavo867).
