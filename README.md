# fog-Harbor (`fog-harbor`)

Protótipo/jogo 3D em HTML5 com **Three.js (r128)** em arquivo único (`porto-neblina-3d.html`), voltado a controles touch/mobile e experiência visual retrô com estética de CRT e neblina.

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
* `porto-neblina-3d.html` — estrutura HTML, estilos da interface/HUD/CRT, carregamento do Three.js via CDN e lógica do jogo embutida.

> **Nota:** o arquivo atual contém o código principal e os assets embutidos em um único `.html`. Conforme o projeto crescer, vale separar `css/`, `js/` e `assets/`.

## Como Executar
1. Baixe ou clone o repositório.
2. Abra `porto-neblina-3d.html` em um navegador moderno (de preferência via servidor local, como `npx serve` ou extensão *Live Server*, para evitar restrições de assets/áudio).
