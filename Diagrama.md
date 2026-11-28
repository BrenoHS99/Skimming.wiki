# Diagrama de classes

O diagrama de classes do Skimming foi atualizado a partir do código do jogo. Ele mostra como o jogador, as habilidades, a câmera, os elementos do cenário e o sistema de texto se relacionam.

> **Imagem:** inserir aqui o diagrama de classes do jogo (arquivo PDF ou PNG de alta resolução).

## Jogador e habilidades

A classe **ControladorJogador** é o centro do diagrama. Ela guarda a velocidade de caminhada e de corrida, a força do pulo, o multiplicador de movimento no ar e a informação de contato com o chão, e executa a morte (`Defeat`) e o registro de checkpoints (`SetCheckpoint`). Ela utiliza as classes de habilidades:

- **Planar:** [[Mecânicas Planar]]
- **ControladorTeleporte:** [[Mecânicas Teleporte]]
- **ControladorDash:** [[Mecânicas Impulso]] (o nome da classe mantém o termo “Dash” do código)

## Câmera

- **PosicaoCamera:** define a posição da câmera na cabeça de Diana.
- **CameraPrimeiraPessoa:** orienta a câmera conforme o movimento do mouse.

Veja [[Mecânicas Câmera]].

## Cenário interativo

A classe **CenarioInterativo** agrupa os elementos do cenário (relação de agregação, 1 para 0..*): **CorrenteDeAr**, **PlataformaVoadora**, **PontoDeControle**, **Cogumelo** e **CristalDeDash**. Cada um se relaciona com o jogador:

| Elemento | Relação com o jogador | Página |
|---|---|---|
| CorrenteDeAr | interfere no planar | [[Mecânicas Correntes de ar]] |
| PlataformaVoadora | transporta o jogador | [[Mecânicas Plataformas voadoras]] |
| PontoDeControle | registra o checkpoint | [[Mecânicas Morte e pontos de controle]] |
| Cogumelo | impulsiona o jogador e recupera o impulso | [[Mecânicas Cogumelos e cristais]] |
| CristalDeDash | recupera o impulso | [[Mecânicas Cogumelos e cristais]] |

## Texto e tutorial

- **CaixaDeTexto:** solicita a exibição de uma mensagem quando o jogador entra em contato com um objeto.
- **InterfaceTexto:** cria a caixa de texto na tela.
- **ControladorTutorial:** utiliza a InterfaceTexto para conduzir o tutorial.

Veja [[Mecânicas Caixas de texto]].