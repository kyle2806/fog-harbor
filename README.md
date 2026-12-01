# Porto Neblina 3D (`fog-harbor`)

Protótipo/jogo 3D em HTML5 com **Three.js (r128)**, desenvolvido com auxílio do **Claude**, voltado à estética retrô com CRT, neblina e controles touch/mobile.

O projeto ainda está em desenvolvimento e a proposta é que o jogo final seja bem maior do que este protótipo.

Disponível em dois formatos para diferentes formas de jogar:
* **HTML (`porto-neblina-3d.html`):** versão para rodar direto no navegador (PC ou mobile).
* **APK:** pacote compilado para instalar e jogar diretamente no celular Android.

## Atmosfera e Visual
* **Estética retrô / CRT:** renderização em canvas com `image-rendering: pixelated`, ajuste de contraste/saturação/sépia, scanlines e vinheta (`#crt`).
* **Feedback de impacto:** flash/vinheta vermelha na tela (`#hit`) ao sofrer dano.
* **Cutscenes e narrativa:** canvas secundário (`#cs`) para cenas/animações com legendas (`#csl`), botão de pular (`#skip`) e um **Diário** (`#diary`) acessível por overlay (`#ov`).
* **Áudio:** suporte a som ambiente (ex.: som de mar em `SD.mar`).

## Mecânicas e Controles
* **HUD e mensagens:** barra superior de status (`#hud`), avisos centrais (`#msg`) e dicas de contexto/ação (`#act`).
* **Ações principais (touch):**
  * **FOGO (`#fire`):** disparar / atacar.
  * **AGIR (`#use`):** interagir com elementos ou ações contextuais.
  * **DIÁRIO (`#diary`):** abrir/fechar registros e textos na sobreposição (`#ov`).
* **Movimentação / toque:** área principal configurada com `touch-action: none` para evitar rolagem/gestos acidentais durante o gameplay, enquanto o overlay (`#ov`) permite rolagem vertical (`pan-y`).

## Estrutura do Projeto
* `porto-neblina-3d.html` — estrutura HTML, estilos da interface/HUD/CRT, carregamento do Three.js via CDN e lógica do jogo embutida (versão de navegador).
* **Build Android (APK)** — versão empacotada para dispositivos móveis Android.

## Como Jogar
* **No navegador (HTML):** abra o arquivo `porto-neblina-3d.html` em um navegador moderno (de preferência via servidor local, como `npx serve` ou *Live Server*, para evitar bloqueios de áudio/assets).
* **No celular (APK):** transfira o arquivo `.apk` para o aparelho Android, permita a instalação de fontes desconhecidas se solicitado e instale o jogo.
* 
