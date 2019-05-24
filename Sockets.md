## Sockets
Um [soquete] (socket) de rede é o ponto final de uma comunicação através
de uma rede. Apesar de estarem intimamente ligados, sockets e portas
são estruturas abstratas diferentes, mas podem ser confundidos dados
determinados aspectos.

![telefone-de-lata]

Tendo como base a figura acima, um socket seria como cada uma das
extremidades de um telefone de lata, sendo a internet o fio condutor
da mensagem.
Uma vez estabelecida a conexão entre dois sockets, os pares podem
se comunicar através destes, enviando mensagem para a outra ponta e
recebendo mensagens da sua.
Normalmente é necessário um protocolo, isto é, um conjunto de regras
para permitir que a conexão seja feita de forma clara. Imagine,
por exemplo, que se ambos os meninos do exemplo anterior tentarem 
falar ao mesmo tempo, a mensagem transportada pelo fio acabará se
perdendo.
Embora isto seja parcialmente verdade com sockets, APIs de socket,
comumente, abstraem a necessidade de implementação manual de
protocolos, felizmente Python é uma delas.

[Exemplo básico](https://wiki.python.org.br/SocketBasico)

<!-- links -->

[telefone-de-lata]: http://4.bp.blogspot.com/-DgUpGaEku-w/UFOMT8BDi0I/AAAAAAAAAW4/Wl3mXVIFbRM/s1600/IMAGEM+-+telefone-de-lata.jpeg
[soquete]: https://pt.wikipedia.org/wiki/Soquete_de_rede