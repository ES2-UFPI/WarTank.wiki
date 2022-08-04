# Página de Detalhamento dos Modulos

## Camada de Renderização 
* Responsável por renderizar todas as informações importantes para o jogador, ou seja, mapa da arena, o personagem selecionado, o personagem do adversário e os projéteis.
<p align="center">
<img src="https://user-images.githubusercontent.com/45106472/182742165-890aa771-3dfa-4dd4-a0d1-d34ad440701c.jpeg" height ="400" width="500">
</p>

## Camada de comunicação
* Responsável por utilizar de uma topologia cliente servidor em que o servidor também é uma instância jogável (host). Além de também ser responsável por transmitir as informações necessárias para rodar o jogo em cada cliente.
<p align="center">
<img src="https://user-images.githubusercontent.com/45106472/182742119-f1aa7d56-e22a-4a8f-8022-548aa5c65576.jpeg" height ="400" width="500">
</p>

## Camada de lógica 
* Essa camada é responsável por realizar todos os cálculos de movimentação dos tanques e os demais objetos que estão na cena, também é responsável por detectar os comandos(inputs) de interação dos usuários com o tanque e reagir a eles.
<p align="center">
<img src="https://user-images.githubusercontent.com/45106472/182744761-5ec3c83c-4b7f-4235-88af-1235e5f77065.jpeg" height ="400" width="500">
</p>

## Camada de Persistência
* A camada de persistência oferece uma camada mais abstrata para realizar consultas SQL no banco de dados.

