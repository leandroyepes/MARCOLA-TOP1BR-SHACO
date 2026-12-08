# Treino do Assassino

Jogo de treino no navegador para o Marcos melhorar como jogador de assassino furtivo
(inspirado no estilo de jogo de um campeão de MOBA, mas com personagens e cenário originais).
Feito em HTML/CSS/JavaScript puro, com canvas 2D. Sem instalação: abre direto pelo link.

- Link publicado (GitHub Pages): https://leandroyepes.github.io/imagens_claude/
- Arquivo principal: `index.html` (página completa, fundo escuro, tudo em um arquivo)
- Imagens carregadas pelo CDN jsDelivr a partir deste repositório:
  `https://cdn.jsdelivr.net/gh/leandroyepes/imagens_claude@main/...`

## Estrutura do repositório

```
index.html                 jogo completo (HTML + CSS + JS)
README.md                  este arquivo
Black/                     sprites do assassino (jogador)
  Idle/ Walk/ Attack_1/ Attack_2/ Death/ Hurt/ Combat Stance/ Crouch Walk/ Victory pose/
  (cada pasta tem *-Sheet.png, um .gif e a pasta "PNG sequence")
Green/                     sprites da arqueira (inimiga)
  Idle/ Walk/ Attack/ Death/ Hurt/ Victory Pose/
m/                         tileset "Pixel Art Top Down - Basic" (Cainos)
  Texture/TX Tileset Grass.png, TX Tileset Stone Ground.png, TX Tileset Wall.png,
  TX Plant.png, TX Props.png, TX Struct.png, TX Shadow.png
  Scene Overview.png       imagem de exemplo do pacote
```

Sprite sheets usadas pelo jogo (quantidade de quadros entre parênteses):

| Chave      | Arquivo                                   | Quadros |
|------------|-------------------------------------------|---------|
| a_idle     | Black/Idle/idle-Sheet.png                 | 2 |
| a_walk     | Black/Walk/assassin_walk-Sheet.png        | 4 |
| a_attack   | Black/Attack_1/attack1-Sheet.png          | 4 |
| a_attack2  | Black/Attack_2/attack2-Sheet.png          | 5 |
| a_death    | Black/Death/death-Sheet.png               | 5 |
| a_hurt     | Black/Hurt/assassin_hurt-Sheet.png        | 6 |
| g_idle     | Green/Idle/Idle-Sheet.png                 | 3 |
| g_walk     | Green/Walk/Walk-Sheet.png                 | 4 |
| g_attack   | Green/Attack/Attack-Sheet.png             | 12 |
| g_death    | Green/Death/Death-Sheet.png               | 5 |
| g_hurt     | Green/Hurt/Hurt-Sheet.png                 | 6 |
| grass      | m/Texture/TX Tileset Grass.png            | tile 32×32 (recorte em 32,32) |
| stone      | m/Texture/TX Tileset Stone Ground.png     | tile 32×32 (recorte em 32,32) |

A largura de cada quadro é calculada em tempo de execução (largura da imagem ÷ quadros).
Todos os personagens são redimensionados para 60 px de altura (`TH=60`).

## Os quatro exercícios

1. **Pelas costas** — uma arqueira patrulha a rota com raio de visão (círculo laranja, 130 px).
   Se o jogador entrar visível, ela se vira e atira flechas a cada 1,3 s. Objetivo: usar o Q
   (teleporte + 3,5 s invisível) para aparecer atrás dela (zona verde) e atacar. Só golpes pelas
   costas pontuam (+3). Dura 45 s.
2. **Caixas na fuga** — arqueiras mais rápidas perseguem o jogador. 3 s de preparação para
   posicionar caixas com o W (3 cargas, recarga 2,5 s). A caixa arma em 0,8 s e dá medo (1,6 s).
   Objetivo: chegar à torre aliada à direita. Cada vitória sobe o nível (mais arqueiras, mais rápidas).
3. **Fuga com clone** — perseguidoras sempre vão atrás de quem estiver mais perto delas
   (reavaliam a cada 1,2 s). R invoca o clone (jogador fica 0,5 s invisível); apertar R de novo
   manda o clone para o cursor. O clone dura 18 s e explode ao ser atingido, dando medo em um
   raio de 90 px. +1 ponto cada vez que uma arqueira troca para o clone. Objetivo: chegar à torre.
4. **Batalha** — 2 a 4 arqueiras (sobe com o nível), 3 de vida cada, patrulhando e atirando.
   Todas as habilidades ativas. Vence ao eliminar todas.

## Regras de combate

- Jogador tem **3 de vida** (quadrados verdes acima da cabeça e na barra inferior).
  Cada flecha ou golpe tira 1; depois do dano há 0,8 s de invulnerabilidade (sprite pisca).
  Ao zerar: animação de morte e o exercício **reinicia sozinho no mesmo nível**.
- Ataque básico (espaço ou clique no inimigo, alcance 55 px): 1 de dano, 2 pelas costas.
- Q: teleporte de até 150 px até o cursor, 3,5 s invisível, recarga 6 s. Invisível não é visto
  nem perseguido.
- W: caixa a até 180 px, 3 cargas, recarga 2,5 s por carga. Medo + 1 de dano (dano só na Batalha).
- E: alvo mais próximo do cursor em 200 px. 1 de dano + lentidão 2 s; 2 de dano se o alvo tem
  1 de vida ("finalização"). Recarga 8 s.
- R: clone (ver exercício 3). Recarga 10 s (reduzida de propósito para treino). O clone tem
  2 de vida contra flechas. Na Batalha, a explosão também tira 1 de vida de quem está perto.

## Controles e interface

- Clique: andar. Cursor define o alvo de Q, W, E e do clone.
- Barra de habilidades no rodapé da tela (estilo MOBA): ícones Q/W/E/R desenhados em código,
  sweep escuro de recarga com contador, cargas do W, barra de duração do clone no R.
  Habilidades fora do exercício atual ficam apagadas. Os ícones também funcionam por clique.
- Botão "Começar" no centro da tela. Teclado só funciona depois de clicar dentro do jogo.
- Métricas abaixo do jogo: pontos, recorde, tempo/nível, tentativas.

## Decisões de design (contexto para continuar)

- Não usar personagens, nomes ou imagens do jogo original (direitos da Riot). Personagens e
  cenário são originais/de pacotes gratuitos; os ícones das habilidades são desenhos próprios.
- Rota do meio simplificada: faixa de pedra no centro, grama em volta, rio diagonal desenhado em
  código, duas torres desenhadas em código (azul à esquerda = aliada, vermelha à direita = inimiga).
- Os recortes de grama/pedra (32,32) foram escolhidos sem ver as imagens. Se houver bordas
  estranhas, ajustar `sx, sy` na função `buildBg()`.

## Como atualizar o jogo publicado

1. Editar `index.html` (ou pedir uma nova versão).
2. No GitHub: Add file > Upload files > enviar o `index.html` por cima do antigo > Commit changes.
3. O GitHub Pages republica em 1 a 3 minutos no mesmo link.

## Ideias para próximas sessões

- Trocar os ícones por PNGs 48×48 próprios (pasta `icons/`).
- Usar `TX Plant.png`, `TX Struct.png` e `TX Props.png` para arbustos, torres e objetos reais
  (precisa de capturas de tela das imagens para mapear as coordenadas).
- Adicionar a maga/bruxa do mesmo pacote como terceiro tipo de inimigo.
- Sons de habilidade, abate e dano.
- Histórico de recordes salvo no navegador (localStorage) e tela de resultado por sessão.
- Migrar para Phaser se o projeto crescer (sprites, colisão e som ficam mais simples).

## Créditos

- Cenário: "Pixel Art Top Down - Basic" (Cainos, itch.io).
- Sprites dos personagens: pacote gratuito do itch.io (preencher nome do artista e licença).