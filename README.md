# O Último Turno em Porto Neblina

Jogo de terror de sobrevivência em **2D visão lateral (side-scroller)** desenvolvido na **Godot Engine 4** com foco em **mobile (Android)**, além de prototipagem jogável em **HTML5** para testes rápidos no navegador.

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
- **Tablet de Direcionamento:** Permite abrir um mapa esquemático do setor e enviar um pulso/sinal para um ponto selecionado, atraindo ou direcionando a criatura para longe da sua rota com custo/recarga e risco tático.

- **Lanterna de Dínamo:** Feixe dinâmico (`PointLight2D` + `LightOccluder2D` na Godot 4) com bateria limitada e recarga manual por manivela.
- **Esconderijos em Plano de Fundo:** Portas e cabines permitem recuar para camadas traseiras do cenário e reduzir a deteção.
- **IA Reativa a Som e Luz:** A ameaça responde a passos, recarga do dínamo, portas e feixe direto da lanterna.
- **Áudio Atmosférico e Procedural:** Áudio estéreo/direcional e sons procedurais (no protótipo HTML via Web Audio API / na Godot via `AudioStreamPlayer2D`).
- **Controlos Touch (Mobile) e Teclado:** Pensado para ecrã tátil no telemóvel sem poluir a leitura visual do cenário.

---

## Organização do Projeto

```text
├── scenes/          # Cenas (.tscn) — Main, Player, Níveis e UI
├── scripts/         # Lógica em GDScript (movimento, lanterna, IA, atos)
├── assets/
│   ├── sprites/     # Personagem (Arthur) e folhas de animação
│   ├── textures/    # Madeira, concreto, túneis, água, nevoeiro e painéis
│   └── audio/       # Efeitos sonoros e ambiência
├── web/             # Protótipo HTML autocontido (index.html)
└── README.md
