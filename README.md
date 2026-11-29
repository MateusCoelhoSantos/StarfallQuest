# Starfall Quest

Jogo 2D de corrida sem fim feito com Godot 4.4. Pule, desvie dos obstáculos, colete estrelas e tente bater o seu recorde.

## Como funciona

- Cogumelos, olhos voadores e outros obstáculos surgem pelo caminho
- A velocidade aumenta durante a partida
- A pontuação cresce enquanto você sobrevive, e as estrelas coletadas são contadas à parte
- O recorde fica salvo localmente
- Ao encostar em um perigo, o jogo acaba

## Controles

| Ação | Comando |
| --- | --- |
| Pular | Espaço, seta para cima ou botão esquerdo do mouse |
| Descer mais rápido | Seta para baixo |

## Como executar

1. Instale o [Godot 4.4](https://godotengine.org/download/archive/).
2. Clone o repositório: `git clone https://github.com/MateusCoelhoSantos/StarfallQuest.git`
3. No Godot, importe o arquivo `project.godot`.
4. Pressione **F5** para jogar.

## Estrutura

| Pasta | Conteúdo |
| --- | --- |
| `Scenes/` | Cenas do jogo |
| `Scripts/` | Código em GDScript |
| `Actors/` | Cena do jogador |
| `Assets/` | Imagens e fontes |
| `Build/` | Versão exportada para web |
