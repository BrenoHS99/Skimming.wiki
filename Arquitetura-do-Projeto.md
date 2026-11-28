Componentes

A arquitetura do Skimming organiza os sistemas responsáveis pela movimentação do jogador, interação com o cenário, progressão das fases e funcionamento da interface.

O projeto é desenvolvido na Unity, utilizando scripts em C# para implementar as mecânicas e os comportamentos dos objetos.

INSERIR IMAGEM DO DIAGRAMA DE CLASSES

Sistema do Jogador

O sistema do jogador é responsável pelo controle de Diana durante a experiência.

Suas principais funcionalidades incluem:

- Movimentação básica.
- Corrida.
- Pulo.
- Dash.
- Planar.
- Teleporte.
- Interação com elementos do cenário.

INSERIR CAPTURA DOS SCRIPTS DO JOGADOR

Sistema de Movimentação

O sistema de movimentação controla o deslocamento do personagem e suas habilidades de parkour.

As habilidades são utilizadas para atravessar obstáculos e alcançar diferentes áreas dos percursos.

O sistema também considera as condições de ativação e recuperação das habilidades.

INSERIR CAPTURA DOS SCRIPTS DE MOVIMENTAÇÃO

Cenário Interativo

O cenário interativo reúne os objetos que modificam ou auxiliam a movimentação do jogador.

Entre os elementos utilizados no projeto estão:

- Cristais.
- Correntes de ar.
- Plataformas voadoras.
- Elementos de impulso.
- Objetos específicos das fases.

Esses elementos permitem criar diferentes desafios de parkour e ampliar as possibilidades de movimentação.

INSERIR CAPTURA DOS SCRIPTS DOS ELEMENTOS INTERATIVOS

Sistema de Checkpoint e Derrota

O sistema de checkpoint permite que o jogador retorne a um ponto de retomada após uma falha.

As condições de derrota incluem cair do percurso ou entrar em contato com elementos configurados como derrota.

Após a derrota, o jogador retorna ao checkpoint aplicável.

INSERIR CAPTURA DOS SCRIPTS DE CHECKPOINT E DERROTA

Sistema de Interface

A interface apresenta informações necessárias durante a movimentação.

Entre os elementos registrados estão os indicadores de disponibilidade das habilidades de dash, planar e teleporte.

INSERIR IMAGEM DA INTERFACE DO JOGO

Diagrama de Classes

O diagrama de classes representa a estrutura dos sistemas e as relações entre as classes utilizadas no projeto.

Ele serve como referência para compreender a organização do código e as responsabilidades de cada classe.

INSERIR IMAGEM DO DIAGRAMA DE CLASSES ATUALIZADO

Organização do Projeto

O projeto utiliza a estrutura padrão de diretórios da Unity.

Pasta| Conteúdo
"Assets"| Cenas, scripts, modelos, materiais e demais recursos
"Packages"| Pacotes e dependências do projeto
"ProjectSettings"| Configurações do projeto Unity