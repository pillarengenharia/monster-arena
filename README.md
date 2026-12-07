# MONSTER ARENA

Jogo de montar monster trucks, caminhões, caminhonetes e escavadeiras com blocos (estilo Lego) e dirigir na arena.

## Como publicar (uma vez só)

1. No GitHub, abra este repositório e vá em **Settings > Pages**.
2. Em **Build and deployment**, escolha **Deploy from a branch**, branch **main** e pasta **/ (root)**. Salve.
3. Depois de 1 ou 2 minutos o endereço aparece no topo da página do Pages, algo como
   `https://pillarengenharia.github.io/monster-arena/`.

## Como abrir no iPhone

1. Abra o endereço acima no **Safari**.
2. Toque no botão de compartilhar (o quadrado com a seta) e escolha **Adicionar à Tela de Início**.
3. Vai aparecer o ícone do MONSTER ARENA na tela. Abrindo por ele, o jogo ocupa a tela inteira, como um app.

Depois da primeira abertura o jogo funciona até sem internet. Os caminhões guardados na **Garagem** ficam salvos no próprio aparelho.

## Arquivos

- `index.html`: o jogo inteiro (3D em WebGL, sem bibliotecas externas)
- `manifest.webmanifest` e `icons/`: nome e ícone do app
- `sw.js`: deixa o jogo abrir sem internet
