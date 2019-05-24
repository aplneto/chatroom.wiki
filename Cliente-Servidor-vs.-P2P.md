# Cliente-Servidor vs. P2P
Numa conexão cliente-servidor os papéis dos envolvidos na comunicação
estão previamentedeterminados. Isto é, o Servidor presta um serviço e
o cliente consome este serviço.

Lembre dos sites de hospedagem e downlolad de arquivos, por exemplo.
Os servidores armazenam os arquivos e os clientes acessam os
servidores para fazer o download destes arquivos ou para hospedarem
novos arquivos.

Já numa conexão P2P o papel de cliente e servidor não está previamente
definido e esses papéis podem se alternar entre os pares conectados.
Pense numa aplicação de compartilhamento via torrent, por exemplo.
Neste tipo de aplicação as pessoas que baixam os arquivos, tipicamente,
também podem enviar outros arquivos, ou mesmo trechos de um arquivo
cujo download ainda não tenha sido concluído.

[Mais informações](http://ptcomputador.com/Networking/other-computer-networking/78747.html)

## No Projeto
Seguindo a lógica de P2P aplicada ao projeto, é fácil imaginar uma
estrutura onde as pessoas conectadas ao jogo recebem a opção de
juntar-se a uma sala criada previamente por um amigo, ou criar uma
nova sala.

Embora seja necessário a divulgação do endereço (IP e porta) de uma
nova sala para que os amigos possam se juntar, apenas a
possibilidade da alternância de papéis já caracteriza a prestação
desse serviço como P2P.