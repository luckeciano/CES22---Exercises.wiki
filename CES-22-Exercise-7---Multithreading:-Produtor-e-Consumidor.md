Exercise 7: Multithreading: Produtor e Consumidor

Neste exercício, desenvolvemos o problema do produtor e consumidor. Trata-se de um sistema onde os produtores inserem itens em um buffer compartilhado, enquanto os consumidores retiram. A disciplina envolvida é: Os produtores só inserem itens quando o buffer estar vazio, e os consumidores só retiram quando este está cheio. O desafio é organizar as inserções e retiradas de itens para um buffer compartilhado por todos. Para isto, utiliza-se multithreading, técnica de processamento paralelo.

Primeiramente, desenvolveu-se a classe Consumidor e Produtor. Basicamente, são classes que possuem atributos semelhantes (identificador, buffer e total a consumir/a produzir). A diferença está na execução da thread: enquanto o consumidor tentará retirar itens da pilha até completar o seu total a consumir, o produtor tentará inserir itens na pilha até completar o total a produzir (para mais detalhes, veja o código comentado).
Note que ambas as classes são derivadas da classe Thread, de maneira que cada produtor ou consumidor funcionará em uma thread diferente.

Posteriormente, desenvolveu-se o buffer compartilhado - classe que opera com inserções e deleções feitas pelos produtores e consumidores. Aqui que deve-se utilizar os recursos de multithreading, uma vez que deve-se sincronizar o acesso ao recurso compartilhado. No desenvolvimento dos métodos get e set, esta sincronização é desenvolvida - basicamente, um produtor ou consumidor em espera terá sua thread adormecida. Quando não estiver em espera, este consumidor ou produtor executará sua operação e acordará todas as threads adormecidas, de maneira que a próxima execute sua operação. Atenção especial à implementação dos métodos: eles são syncrhonized.

A main, dentro da classe buffer, simula dois produtores e dois consumidores. Espera-se da saída do console algo como:


Produtor #2 : colocou 0

Produtor #2 esperando...

Produtor #1 esperando...

Consumidor #1 consumiu: 0

Consumidor #1 esperando...

Consumidor #2 esperando...

Produtor #1 : colocou 0

Produtor #1 esperando...

Produtor #2 esperando...

Consumidor #2 consumiu: 0

Consumidor #2 esperando...

Consumidor #1 esperando...

Produtor #2 : colocou 1

Produtor #2 esperando...

Produtor #1 esperando...

Consumidor #1 consumiu: 1

Consumidor #2 esperando...

Consumidor #1 concluído!

Produtor #1 : colocou 1

Produtor #1 esperando...

Produtor #2 esperando...

Consumidor #2 consumiu: 1

Consumidor #2 esperando...

Produtor #2 : colocou 2

Produtor #2 esperando...

Produtor #1 esperando...

Consumidor #2 consumiu: 2

Consumidor #2 esperando...

Produtor #1 : colocou 2

Produtor #1 esperando...

Produtor #2 esperando...

Consumidor #2 consumiu: 2

Consumidor #2 esperando...

Produtor #2 : colocou 3

Produtor #2 esperando...

Produtor #1 esperando...

Consumidor #2 consumiu: 3

Consumidor #2 esperando...

Produtor #1 : colocou 3

Produtor #1 esperando...

Produtor #2 esperando...

Consumidor #2 consumiu: 3

Consumidor #2 esperando...

Produtor #2 : colocou 4

Produtor #1 esperando...

Produtor #2 concluido!

Consumidor #2 consumiu: 4

Consumidor #2 esperando...

Produtor #1 : colocou 4

Produtor #1 concluido!

Consumidor #2 consumiu: 4

Consumidor #2 concluído!

Observe, por fim, que esta saída não é a única possível. Na verdade, cada execução do projeto pode resultar em uma saída diferente. Isso ocorre pelo fato de que as threads são chamadas de maneira aleatória em Java. Quando o método wait() na classe Buffer é executado, a Thread que está acessando ele fica em estado de espera. Quando o método notifyAll() é chamado, TODAS as Thread que estão em espera são acordadas e executadas.

Portanto, o recurso de multithreading é bastante interessante para casos que se faz necessário paralelizar processos, bem como sincronizar o acesso a algum recurso compartilhado. Para aplicações Web, por exemplo, faz-se de grande necessidade para estabelecer comunicação entre servidores e clients.