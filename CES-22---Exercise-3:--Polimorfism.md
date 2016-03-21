Exercise 3 - Polimorfism

No projeto Polimorfism, implementei um simples exemplo para explicar como funciona o polimorfismo entre uma classe abstrata e classes concretas, por meio de um exemplo de operações matemáticas. Também cito o polimorfismo por sobrecarga de método, que ocorre dentro de uma mesma classe.

Questionamento: Qual a vantagem de se utilizar de polimorfismo para manutenção de código?

Primeiramente, imagine a implementação de operações matemáticas em uma linguagem não orientada a objetos. O que aconteceria seria que a função teria que receber como argumento um indicativo da operação desejada (uma string, por exemplo) e, na implementação da função, haveria um switch (ou uma série de if's) que vinculariam a string identificadora da operação com o respectivo retorno.

Existem várias consequências ruins desta prática. Primeiro, o código fica ruim de ler, pois todo caso de polimorfismo (lembre-se que em um projeto podem existir várias situações como esta - ou até mesmo dentro do mesmo método) teria que construir uma operação switch. Além disso, podem existir outros métodos que precisem executar o mesmo comportamento, o que levaria, mais uma vez, a duplicar o código da operação switch.
Além disso, imagine se for necessário implementar outra operação. Neste caso, todos os switchs teriam que ser modificados,  o que gastaria muito tempo. Imagine isso em um projeto de milhões de linhas de código: é inviável.
Portanto, o polimorfismo auxilia na manutenção do código por que reduz a implementação repetitiva de operações e auxilia na organização das classes, uma das grandes vantagens do uso de orientação a objetos.
Além disso, a orientação a objetos auxilia na refatoração do código, atividade muito comum para manter a arquitetura de um software, principalmente aqueles de modelagem ágil.