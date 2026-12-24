# FUTVOLEI-MAX

Jogo de futvôlei para navegador e celular, feito em HTML, CSS e JavaScript puros. Não precisa de instalação nem de build.

## O que tem

- Partidas em 3D, com a câmera atrás do seu time, em duplas (2x2, o padrão) ou quarteto (4x4) contra a CPU.
- 22 praias famosas do mundo, algumas à noite. Os Estados Unidos têm três: Havaí, Califórnia (Santa Monica, com o píer) e Miami (South Beach, com os hotéis art déco). Ao tocar em jogar, a praia já fica definida, e no mapa-múndi um aviãozinho sai do país do seu jogador e pousa no país sede. Aparecem a bandeira, o nome do país e a dupla rival.
- Toques só com pé, perna, coxa, peito ou cabeça. O círculo de ações tem Pular no centro e, em volta, Cabeça, Pé, Peito e Coxa. O boneco faz o movimento na tela, e a força depende de quanto tempo você segura o botão.
- Alvo na areia mostrando onde a bola vai cair.
- No início você escolhe 1 de 5 jogadores (homens e mulheres), todos no nível 1, cada um com uma nacionalidade.
- Elenco de 101 jogadores, desbloqueados um por um com moedas. Os mais avançados já chegam com nível, jogadas e atributos (Velocidade, Pulo, Chute, Cabeceio, Coxa, Peito e Força) mais altos.
- Saque pelo chão: o jogador segura a bola com as duas mãos, faz um montinho de areia com o pé, coloca a bola em cima e chuta. Uma linha em parábola com um alvo no fim mostra onde o saque vai cair, e abaixo de 40% de força a bola não passa da rede.
- Botão Ataque: apertado antes do toque, manda a bola para o outro lado no 1º, 2º ou 3º toque. Sem ele, a bola fica com a sua dupla.
- Jogadores destros e canhotos: o pé bom aparece na lista de skills e muda o chute, a coxa e o lado do saque.
- Ataque de peito e coxa com alcance realista: perto da rede a bola cai logo do outro lado, no pulo vai um pouco mais fundo e de longe não passa.
- Comemorações: cada jogador do elenco tem a sua, feita no fim de cada set. Quem vence o jogo se abraça antes de comemorar.
- Tela VS antes da partida, com o rosto e o nome dos jogadores dos dois lados.
- Jogo em até 3 sets: os dois primeiros até 18 pontos e o terceiro até 15, sempre com 2 de diferença (Iguais e Vantagem na reta final).
- Troca de lado a cada set: de um lado o mar (com surfistas nas praias de dia), do outro o calçadão com prédios, quiosques, árvores, pedestres, corredores, ciclistas e carros.
- Jogadas de ataque e defesa que evoluem, moedas, XP e campeonatos em chave.
- No celular: joystick virtual, botões em relevo que vibram, tela cheia na horizontal.
- Instalável como app (PWA) e funciona offline depois da primeira visita.

O progresso fica salvo no navegador do aparelho (localStorage).

## Controles no teclado

Setas ou WASD movem, espaço pula, E cabeça, Q pé, R peito, F coxa, X liga o ataque. No saque, as setas movem o alvo. Segure para dar força e solte na hora do toque. Segure ← ou → ao atacar para mirar.

## Publicar com GitHub Pages

1. No GitHub, abra **Settings > Pages**.
2. Em **Source**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`.
3. Salve. Em alguns minutos o jogo fica em `https://borgesvagnervbs-ux.github.io/FUTVOLEI-MAX/`.

## Instalar no celular

Abra o endereço do GitHub Pages no celular.
- **Android (Chrome)**: menu ⋮ > **Instalar app** ou **Adicionar à tela inicial**.
- **iPhone (Safari)**: botão Compartilhar > **Adicionar à Tela de Início**.

## Arquivos

| Arquivo | Para que serve |
| --- | --- |
| `index.html` | O jogo inteiro (telas, motor 3D, controles e salvamento) |
| `manifest.json` | Nome, ícone e modo tela cheia do app |
| `sw.js` | Service worker que guarda o jogo para funcionar offline |
| `icon-192.png`, `icon-512.png` | Ícones do app |

Ao mudar o jogo, troque o nome do cache (`futvolei-v10`) em `sw.js` por um número novo para os celulares baixarem a versão atualizada.

## Estilo visual

Tudo é desenhado por código no canvas, em estilo de ilustração de quadrinhos: contorno de nanquim, cor chapada, sombra e brilho recortados.

- `drawBody` monta cada atleta a partir de um esqueleto 3D. `poseOf` define as poses (corrida, chute, voadora, coxa, cabeça, peito, saque, carrinho) e `tones` calcula sombra e brilho a partir das cores do jogador.
- `drawScene3` desenha as praias e o calçadão em camadas (fundo, meio e frente).
- Em aparelhos lentos, a partida reduz a resolução sozinha.
