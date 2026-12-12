# Notas das capturas

[Voltar ao showcase](../../README.md) · [English](README.en.md)

## Capturas do redesign Bento Moderno iOS (PR #162)

As capturas `bento-*.png` mostram a interface atualizada na **Direção C — Bento Moderno iOS** (PR [#160](https://github.com/gustavo867/tactical-calories/pull/160), publicada na `main` pela PR [#162](https://github.com/gustavo867/tactical-calories/pull/162) em `feb0202b693e5e5cf41cedab1f6b4ac94deb576a`). Foram geradas com Playwright Chromium sobre a exportação estática `frontend/out` equivalente ao `frontend/src` dessa revisão confirmada na `main`, respondendo localmente às rotas `/v1/*` com registros ilustrativos compatíveis com os schemas Zod da aplicação.

Todas as imagens foram inspecionadas visualmente antes da publicação; não exibem e-mails, credenciais nem identificadores reais de conta. Para a captura offline (`bento-offline-mobile.png`), um registro de água (`+300 ml`) foi feito na fila local de `/hoje` com as rotas `/v1/**` e `navigator.onLine` desconectadas, seguido de navegação na interface para `/perfil` exibindo a barra de status persistente.

| Arquivo no showcase | Rota e viewport | Conteúdo |
| --- | --- | --- |
| [bento-dashboard-desktop.png](bento-dashboard-desktop.png) | `/hoje` · `1280 × 860` | Barra lateral Bento (`256 px`), saldo de calorias, cartão azul-celeste de água, 3 `MacroTile` e refeições em 2 colunas |
| [bento-dashboard-mobile.png](bento-dashboard-mobile.png) | `/hoje` · `390 × 844` | Saldo calórico e cartão de água com atalhos rápidos acima da dobra, `MacroTile` em linha e dock flutuante com FAB |
| [bento-water-mobile.png](bento-water-mobile.png) | `/agua` · `390 × 844` | Progresso de hidratação azul-celeste, botões rápidos e entrada personalizada |
| [bento-search-mobile.png](bento-search-mobile.png) | `/buscar` · `390 × 844` | Busca com campo flutuante, atalhos de adição rápida/favoritas e resumo da seleção |
| [bento-food-detail-mobile.png](bento-food-detail-mobile.png) | `/alimentos` · `390 × 844` | Detalhe de alimento USDA SR Legacy (*Tilápia*) e informações nutricionais |
| [bento-profile-mobile.png](bento-profile-mobile.png) | `/perfil` · `390 × 844` | Barra de sincronização concluída, acessos para *Meus alimentos* e *Refeições favoritas* e metas diárias |
| [bento-offline-mobile.png](bento-offline-mobile.png) | `/perfil` (offline) · `390 × 844` | Barra de status após ação local offline (*“Salvo neste dispositivo; aguardando sincronização. (1)”*) |
| [bento-login-desktop.png](bento-login-desktop.png) | `/login` · `1280 × 800` | Prévia Bento ilustrativa de calorias, hidratação e macronutrientes ao lado do login Google |
| [bento-history-desktop.png](bento-history-desktop.png) | `/historico` · `1280 × 800` | Filtros de período/métrica e gráfico de calorias por dia |
| [bento-my-foods-desktop.png](bento-my-foods-desktop.png) | `/meus-alimentos` · `1280 × 800` | Itens próprios *Privado* e *Público* com edição pelo autor e exclusão restrita ao item privado |

## Capturas anteriores de validação (v0.7.0 e iterações prévias)

As capturas históricas abaixo foram preservadas sem alterações visuais para manter o registro das versões anteriores de desenvolvimento e validação da aplicação. Rótulos de navegação e estilos visuais pertencem às respectivas iterações anteriores ao redesign Bento.

| Arquivo no showcase | Caminho de origem no projeto privado | Conteúdo |
| --- | --- | --- |
| [daily-dashboard-desktop.png](daily-dashboard-desktop.png) | `docs/screenshots/meal-cards/desktop.png` | Painel diário anterior ao redesign Bento |
| [meal-actions-desktop.png](meal-actions-desktop.png) | `docs/screenshots/issue-100-diario-desktop.png` | Copiar refeição, salvar favorita, observações e consumo de água |
| [food-search-mobile.png](food-search-mobile.png) | `docs/validacao/issue-102/issue-102-busca-390.png` | Busca de alimentos e resumo da seleção |
| [favorite-meals-mobile.png](favorite-meals-mobile.png) | `docs/screenshots/refeicoes-favoritas/mobile.png` | Combinação de refeição salva e ações de gestão |
| [offline-food-entry-mobile.png](offline-food-entry-mobile.png) | `docs/evidence/issue-116-offline-mobile.png` | Registro individual offline ao lado de uma seleção cuja confirmação exige conexão |
| [catalog-tilapia-desktop.png](catalog-tilapia-desktop.png) | `docs/evidence/issue-133-ampliacao/tilapia-desktop.png` | Tilápia preparada, fonte USDA e prévia de 50 g no desktop (v0.7.0) |
| [catalog-tilapia-mobile.png](catalog-tilapia-mobile.png) | `docs/evidence/issue-133-ampliacao/tilapia-mobile.png` | Mesmo fluxo no celular (v0.7.0) |
| [catalog-mustard-desktop.png](catalog-mustard-desktop.png) | `docs/evidence/issue-133/mostarda-desktop.png` | Mostarda preparada com atribuição USDA no desktop (v0.7.0) |
| [catalog-mustard-mobile.png](catalog-mustard-mobile.png) | `docs/evidence/issue-133/mostarda-mobile.png` | Mesmo fluxo no celular (v0.7.0) |
| [copy-yesterday-desktop.png](copy-yesterday-desktop.png) | `.codex/tmp/issue-132-shortcut.png`, PR #136 | Atalho no card de almoço da data selecionada (v0.7.0) |
| [copy-yesterday-review-desktop.png](copy-yesterday-review-desktop.png) | `.codex/tmp/issue-132-final.png`, PR #136 | Revisão com origem em 01/10 e destino em 02/10/2026 (v0.7.0) |
| [my-foods-desktop.png](my-foods-desktop.png) | `docs/validation/assets/issue-134.png` | Edição de itens próprios públicos e privados (v0.7.0) |

Os caminhos de origem documentam a procedência; não é necessário acessar o repositório privado para visualizar as imagens deste showcase. Nenhum histórico do repositório original, relatório de testes ou exportação de dados de usuários foi copiado. As imagens demonstram telas da aplicação, sem comprovar deploy hospedado, interação contínua ou uso em dispositivo físico.
