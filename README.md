# Batalha de Elementos

Jogo em console desenvolvido em C/C++

# Sobre o projeto

Batalha de Elementos é um jogo de batalha baseado em cartas inspirado no mini-game Card-Jitsu, do Club Penguin (2005), criado pela New Horizon Interactive — mas inclui diversas adaptações e simplificações para fins didáticos.

# Principais características

- Desenvolvido em C/C++
- Jogo de 2 jogadores
- As rodadas são definidas pela quantidade de cartas na mão
- Cada carta tem:
  > Um tipo de elemento (🔥 Fogo, 🌱 Planta, 💧 Água)

  > Um valor numérico
- Não é necessário vencer com os três elementos diferentes
- Cada carta só pode ser usada uma única vez

# Como jogar
Escolha o número de cartas, esse número determina o total de rodadas.

## Geração das cartas
O jogo cria automaticamente as cartas de cada jogador, respeitando variedade de elementos e valores.

## Rodadas
Em cada rodada, ambos os jogadores escolhem uma carta da sua mão (não reutilizável).

O vencedor da rodada é definido por regras de vantagem elemental:

🔥 FOGO vence 🌱 PLANTA

🌱 PLANTA vence 💧 ÁGUA

💧 ÁGUA vence 🔥 FOGO

Se os elementos forem iguais, vence quem tiver maior valor numérico.

## Vitória final
Após todas as rodadas, o jogador que ganhou mais disputas é declarado vencedor da partida.
