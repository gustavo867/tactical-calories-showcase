# Tour animado do produto

[Voltar ao showcase](../../README.md) · [English](README.en.md)

O arquivo [product-tour.gif](product-tour.gif) apresenta seis quadros compostos a partir das capturas Bento Moderno iOS da `main` (PR [#162](https://github.com/gustavo867/tactical-calories/pull/162)), com duração total de 24 segundos (4 segundos por quadro) e repetição automática. Os títulos em cada quadro estão em português e inglês.

1. Diário Bento no desktop: `assets/screenshots/bento-dashboard-desktop.png`.
2. Diário mobile e hidratação Bento azul-celeste: `assets/screenshots/bento-dashboard-mobile.png` e `assets/screenshots/bento-water-mobile.png`.
3. Busca no catálogo TACO + USDA e detalhe nutricional: `assets/screenshots/bento-search-mobile.png` e `assets/screenshots/bento-food-detail-mobile.png`.
4. Persistência offline por conta e status de sincronização: `assets/screenshots/bento-offline-mobile.png` e `assets/screenshots/bento-profile-mobile.png`.
5. Histórico de consumo e vigência de metas por data: `assets/screenshots/bento-history-desktop.png`.
6. Meus alimentos (privados e públicos): `assets/screenshots/bento-my-foods-desktop.png`.

O GIF é uma apresentação das capturas locais geradas sobre a exportação estática da `main` (`feb0202b693e5e5cf41cedab1f6b4ac94deb576a`), não uma gravação de sessão contínua. Não há cliques simulados nem transições fabricadas. Consulte as [notas de origem e PNGs completos](../screenshots/README.md).

A animação tem 960 × 720 pixels, utiliza a fonte `Plus Jakarta Sans` e exibe as telas inteiras dentro da moldura do tour sem alterar valores ou controles da interface. Cada quadro foi composto em Playwright Chromium, quantizado por quadro para paleta de 256 cores via *median-cut* e codificado em GIF89a com compressão LZW; todos os seis quadros decodificados foram inspecionados após a geração.
