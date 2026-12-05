# O Último Turno em Porto Neblina

Jogo de terror de sobrevivência em **2D visão lateral (side-scroller)**, concebido como um **protótipo/jogo em HTML5 autocontido** jogável diretamente no navegador (desktop e telemóvel touch), com áudio procedural e carregamento dinâmico de sprites e texturas.

---

## Premissa

Assumes o papel de **Arthur**, um técnico de manutenção noturno enviado a **Porto Neblina**, um farol e estação meteorológica isolada após o desaparecimento de toda a equipa anterior. Sem armas de fogo, a sobrevivência depende de observação, gestão da lanterna de dínamo, esconderijos em plano de fundo, escuta direcional e leitura do ambiente.

A estação regista uma frequência anómala vinda de uma fossa oceânica logo abaixo do recife — uma voz que repete frases do quotidiano segundos antes de acontecerem na estação.

---

## Estrutura em 5 Atos

- **Ato I — O Cais e a Sala de Controle:** Chegada sob nevoeiro denso, inspeção do rádio e da sala de controlo, e descoberta da descida exposta pela maré baixa.
- **Ato II — Alojamentos e Geradores:** Restauração de energia por setores evitando a presença hostil com esconderijos no plano de fundo e controlo de luz/som.
- **Ato III — O Porão do Cabo:** Túneis industriais húmidos com a mecânica de **memória espacial**, onde regressar pelo mesmo caminho altera portas, luzes e presenças.
- **Ato IV — A Subida da Torre:** Ascensão vertical pelos lances do farol enquanto o nevoeiro e silhuetas cercam o perímetro.
- **Ato V — A Escolha do Transmissor:** Dois finais possíveis (*Protocolo de Corte* vs. *Protocolo de Resposta*) com consequências diretas.

---

## Mecânicas Principais

- **Lanterna de Dínamo:** Feixe dinâmico com bateria limitada, oscilação quando fraca e recarga manual por manivela (com custo sonoro/tático).
- **Tablet de Direcionamento:** Abre um mapa esquemático do setor para enviar um pulso/sinal a um ponto selecionado, atraindo ou direcionando a criatura com recarga/cooldown e risco se estiver demasiado perto.
- **Esconderijos em Plano de Fundo:** Portas e cabines permitem recuar para camadas traseiras do cenário e reduzir a deteção.
- **Memória Espacial (Ato III):** Regista o trajeto do jogador e reage quando este recua pelo mesmo caminho, alterando luzes, portas ou presenças.
- **IA Reativa a Som e Luz:** A ameaça responde a passos, recarga do dínamo, pulso do tablet, portas e feixe da lanterna.
- **Áudio 100% Procedural (Web Audio API):** Sons de passos por tipo de piso, clique da lanterna, dínamo, estática/vozes da frequência, tensão e direção estéreo da entidade sem depender de ficheiros de áudio externos.
- **Controlos Touch (Mobile) e Teclado:** Botões na tela para telemóvel e atalhos no teclado para testes rápidos no computador.

---

## Organização do Projeto

```text
├── web/
│   └── index.html   # Jogo/protótipo HTML5 autocontido (HTML + CSS + JS + Web Audio)
├── assets/
│   ├── sprites/     # Personagem (Arthur) e folhas de animação lateral
│   └── textures/    # Madeira, concreto, túneis, água, nevoeiro e painéis
└── README.md
