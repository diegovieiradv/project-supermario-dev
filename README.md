# Jump Mario

Mini-jogo de navegador feito para praticar animações CSS, eventos em JavaScript e detecção simples de colisão. O personagem pula sobre canos e abóboras enquanto o cenário se move.

![Banner que aparece na tela inicial de Jump Mario](assets/2x1_SuperMarioHub.jpg)

*Arte usada na abertura; não é captura da partida.*

[Abrir a demonstração no GitHub Pages](https://diegovieiradv.github.io/project-supermario-dev/)

## Como jogar

Abra [`index.html`](index.html) e clique em **Start Game**. A partida começa ao abrir [`game.html`](game.html). Use uma tecla ou toque na tela para pular. Ao colidir, aparece a imagem de fim de jogo; recarregue a página para tentar novamente.

## Como foi feito

- **HTML:** páginas separadas para abertura e partida.
- [**CSS**](styles.css): animações de pulo, cenário, nuvens e obstáculos com `@keyframes`, além de ajustes para dimensões e orientações diferentes.
- [**JavaScript**](script.js): eventos de teclado e toque, temporizadores e comparação da posição do personagem com os obstáculos.

É um protótipo local, sem placar, fases ou backend. O script também tenta conectar uma área de toque que não existe no HTML; isso gera um erro no console depois de já registrar os controles gerais de teclado e toque.

## Créditos

Exercício de fã, não oficial. Personagens e artes do universo Mario são de seus respectivos titulares. Consulte a [licença do código](LICENSE).
