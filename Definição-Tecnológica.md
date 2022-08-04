# Game Engine

A engine utilizada para criação do game é a Unity, uma famosa engine que pode ser utilizada de maneira gratúita para desenvolvimento de jogos 2D ou 3D, além de aplicações para web, mobile e console.

Sendo uma das mais famosas do mercado, A Unity conta com diversas funcionalidades para ajudar no desenvolvimento do game, tendo ferramentas para renderizar, pre-selecionar, escrever shaders e muito mais. Por toda essa popularidade, ela é hoje uma das mais ensinadas de forma gratúita na internet e a primeira escolha de muitos iniciantes e ate veteranos na área.

# Multiplayer Engine

Para a implementação de um multiplayer fast paced, preciso e de fácil integração, será utilizada a Fusion, uma multiplayer engine desenvolvida pela Photon/ExitGames que conta com uma logistica de transferência de estado por intervalos fixos chamados de ticks. Ela apresenta duas topologias, a utilizada nesse projeto foi a topologia de Cliente servidor, mais especificamente em modo Host, quando algum jogador faz o papel do server também.

A Fusion utiliza-se do envio de inputs ao servidor por parte dos clientes a cada tick, dizendo assim como a simulação deve reagir. Clientes recebem um snapshot contendo toda a informação necessária sobre objetos importantes para recriar o jogo a cada tick.

