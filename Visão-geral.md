# Visão geral do projeto

## Padrão utilizado

![State Pattern](https://refactoring.guru/images/patterns/content/state/state-en.png?id=c323fb8c54e2d57bebf4806c087afb07)

O padrão de projeto adotado no desenvolvimento será o State Pattern. Nele, é utilizado uma maquina de destados para determinar quais comportamentos serão executados de acordo com um determinado estado. O padrão encapsula os estados em classes separadas e delega as tarefas para o objeto que representa o estado atual.

## Como será implementado

O state pattern será utilizado para organizar e construir o flow do ciclo de gameplay, onde em cada estado referente ao jogo será delegado diferentes tipos de ações, como:
- Mostrar determinada UI
- Spawnar os jogadores
- Esperar outros jogadores estarem prontos
- Checar vitória
- etc

Será feito um controlador central que vai ser responsável por manter, mudar e atualizar esses estados. Além de manter outros clientes sincronizados, visto que somente o host poderá definir quando e pra qual estado deve ser mudado.

Para ilustrar o fluxo, imagine que um estado chamado `PreGameState` será responsável por sinalizar na interface que os jogadores estão na fase de "Lobby", além de ativar um botão somente na maquina do `Host` que permitirá com que ele inicie a partida.
Ao apertar esse botão, um novo estado entra em vigor chamado `LoadingState`, ao entrar em vigor, ele imediatamente começará a carregar os assets referentes a cena de gameplay, além de checar quando todos os jogadores estiverem carregado e iniciar outro estado quando isso ocorrer.

## Outros patterns e lógicas utilizadas

Será utilizado uma lógica de events contruída com `ScriptableObjects`, permitindo a fácil comunicação entre os sistemas e baixo acoplamento resultante.
Também serão utilizados Singletons para fácil acesso aos principais componentes.