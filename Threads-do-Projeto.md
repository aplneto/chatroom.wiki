Embora o projeto seja P2P, neste tutorial entenda como "servidor"
o usuário que cria uma nova sala de jogo e como "cliente" o usuário
que se junta a uma sala de jogo existente.

## Threads do Projeto

Para o projeto, as threads são relativamente simples.

### Servidor

O servidor precisa de uma thread para gerenciar cada nova conexão,
isto é, toda vez que um novo jogador se conectar à sala criada, o
servidor deve tratar individualmente cada conexão. Lembre-se que,
uma vez que uma função é chamada, o algoritmo permanece "preso" na
execução da função até que seu fluxo termine, seguindo então o fluxo
de execução normal.

Para "pular" todo o fluxo de exceução de uma função, isto é, para
continuar executando o algoritmo enquanto a função executa
simultâneamente é necessária a criação de uma Thread para a execução
da função.

### Cliente

O cliente, por outro lado, precisa apenas de dois processos, o processo
de envio de informação pelo socket e o processo de recebimento de
informação através do mesmo.

## Exemplos
Você pode encontrar exemplos destas funcionalidades no módulo [chatroom],
neste mesmo reposiório. Veja os scripts [chatroom_client.py] e
[chatroom_server.py] para exemplos de implementação de cliente e servidor,
respectivamente, através do uso de threads.

<!-- links --->
[chatroom]: https://github.com/aplneto/chatroom/tree/master/chatroom
[chatroom_client.py]: https://github.com/aplneto/chatroom/blob/master/chatroom/chat_room_client.py
[chatroom_server.py]: https://github.com/aplneto/chatroom/blob/master/chatroom/chat_room_server.py