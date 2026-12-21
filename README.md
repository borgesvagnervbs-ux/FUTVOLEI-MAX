# FUTVOLEI-MAX

Jogo de futvôlei para navegador e celular, feito em HTML, CSS e JavaScript puros. Não precisa de instalação nem de build.

## O que tem

- Partidas em 3D, com a câmera atrás do seu time, em duplas (2x2, o padrão) ou quarteto (4x4) contra a CPU.
- 20 praias famosas do mundo, algumas à noite. Antes de cada jogo, um mapa-múndi sorteia o país e mostra a bandeira, uma seta no local, o nome do país e a dupla rival.
- Toques só com pé, perna, coxa, peito ou cabeça. O círculo de ações tem Pular no centro e, em volta, Cabeça, Pé, Peito e Coxa. O boneco faz o movimento na tela, e a força depende de quanto tempo você segura o botão.
- Alvo na areia mostrando onde a bola vai cair.
- Jogadores com aparências e atributos diferentes, jogadas de ataque e defesa que evoluem, moedas, XP e campeonatos em chave.
- No celular: joystick virtual, botões em relevo que vibram, tela cheia na horizontal.
- Instalável como app (PWA) e funciona offline depois da primeira visita.

O progresso fica salvo no navegador do aparelho (localStorage).

## Controles no teclado

Setas ou WASD movem, espaço pula, E cabeça, Q pé, R peito, F coxa. Segure para dar força e solte na hora do toque. Segure ← ou → ao atacar para mirar.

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

Ao mudar o jogo, troque o nome do cache (`futvolei-v2`) em `sw.js` por um número novo para os celulares baixarem a versão atualizada.
