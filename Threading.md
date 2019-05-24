## Threading

De forma simples, [threads] são processos do sistema. Apesar de parecer
bem simples, esta é uma definição bastante precisa do que são threads.
Pense da seguinte forma, quando você executa um programa, está, na
verdade iniciando um processo responsável pelo comportamento do programa.
Imagine este processo como sendo o script principal do programa que pode,
quando necessário, realizar a chamada de métodos e objetos de scripts
auxiliares ou essenciais para a sua correta execução. Desta forma, cada
instância do programa aberto, ou cada programa aberto, representa um
processo em execução.

Embora o exemplo acima seja verdadeiro, muitos programas dividem sua
execução em um número de processos diferentes, onde cada processo é
responsável por uma funcionalidade do programa. Este é o conceito de
threading, dividir a execução de um programa em vários processos
diferentes.

![gerenciador de tarefas]

O conceito de threading é especialmente importante quando você quer que
o seu script ou programa realize mais de uma tarefa ao mesmo tempo.

Um servidor, por exemplo, não pode atender um cliente por vez, devendo
resolver múltiplas conexões de diversos clientes.

## Exemplo

No script [Threading_example.py] você pode ver a execução simultânea de
três funções diferentes, bastando para isso executar a função `main()`.

<!-- Links -->
[threads]: https://canaltech.com.br/produtos/o-que-e-thread/
[gerenciador de tarefas]: https://img.ibxk.com.br/materias/3567/71453.jpg?w=700
[Threading_example.py]: https://github.com/aplneto/chatroom/blob/master/Threading_example.py