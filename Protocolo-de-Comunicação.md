Um protocolo de comunicação é definido por uma regra a ser
seguida, de modo a tornar a comunicação mais clara. Imagine
uma comunicação feita através de rádio ou walkie-talkies,
por exemplo. Neste tipo de comunicação há regras a serem
seguidas, como o uso do alfabeto fonético para a
comunicação de letras, ou uso da expressão "Câmbio" ao fim
de cada mensagem e "Câmbio, desligo" ao fim da comunicação.

De forma similar, um protocolo de comunicação possui
expressões especiais com significados diferentes. Como são
os cabeçalhos de pacotes [TCP].

Uma forma simples de implementar expressões especiais é com
o uso de caracteres específicos que determinam o envio de um
comando, ao invés de uma mensagem.

Imagine, por exemplo, que há um comando para que o administrador
da sua sala de jogo dê início a uma nova rodada. Esse comando
pode ser identificado por uma palavra específica usada no início
de uma frase, mas é mais fácilmente identificado se houver um
caractere especial.

Nos scripts de exemplo há a implementação de um comando especial,
o [`\list`]. Quando o servidor recebe uma mensagem que começa por
`\list`, ao invés de exibir esta mensagem para o público, o
servidor apenas responde ao usuário solicitante com a lista de
pessoas conectadas ao servidor.

Você pode (e deve) implementar seu próprio protocolo de comunicação
contendo comandos significativos para o correto andamento das regras
na sua sala de jogo.

<!-- links --->

[`\list`]: https://github.com/aplneto/chatroom/blob/7cb14d8ed4a9eda7f4cd7153905fa7df917d19cb/chatroom/chat_room_server.py#L145
[TCP]: https://pt.wikipedia.org/wiki/Transmission_Control_Protocol