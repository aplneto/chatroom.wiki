## Estruturas de Controle

As Estruturas de Controle vão ajudar a identificar os usuários e
suas permissões na sala.

Imagine, por exemplo, que para poder se conectar a sua sala de jogo
é necessário que um cliente forneça uma senha. É importante, então,
manter separados os clientes que efetivamente se conectaram a sua
sala dos clientes que ainda não forneceram a senha.

Esse tipo de estrutura é usado únicamente do lado do servidor. No
exemplo [chatroom_server.py], um [dicionário] foi usado para o
controle de usuários efetivamente conectados a sala de bate-papo.

Note que, uma vez iniciada a thread que resolve [cada conexão] de
usuário, os pares conectados ficam presos em um outro método
responsável pela [autenticação] do usuário. Apenas quando um nome
de usuário válido é fornecido, a execução do método de
autenticação é finalizada e o usuário pode, de fato, enviar e
receber mensagens dos outros usuários na sala.

A estrutura de dados usada para controle vai depender do objetivo
da sua aplicação. Se a ordem dos usuários importa, uma estrutura
linear como uma lista, pilha ou fila é a melhor escolha, se o que
importa é uma forma fácil de identificar o usuário, como um
nickname, por exemplo, o melhor é usar um dicionário indexado por
esse valor.

[dicionário]: https://github.com/aplneto/chatroom/blob/7cb14d8ed4a9eda7f4cd7153905fa7df917d19cb/chatroom/chat_room_server.py#L239
[cada conexão]: https://github.com/aplneto/chatroom/blob/7cb14d8ed4a9eda7f4cd7153905fa7df917d19cb/chatroom/chat_room_server.py#L124
[autenticação]: https://github.com/aplneto/chatroom/blob/7cb14d8ed4a9eda7f4cd7153905fa7df917d19cb/chatroom/chat_room_server.py#L214