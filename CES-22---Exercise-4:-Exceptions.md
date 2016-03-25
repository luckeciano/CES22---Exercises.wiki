Exceptions

Neste exercício, modificou-se a calculadora proposta no exercício 1 para torná-la mais robusta, por meio do tratamento de 
exceções. Foram adicionadas duas exceções, sendo que uma foi criada ("InvalidDigitReadException", filha de IOException).

Basicamente, os dois tratamentos foram:

1) Tratamento ArithmeticException, no caso de divisão por zero;

2) Tratamento InvalidDigitReadException: Para leitura dos dígitos no input da calculadora;

Com estas modificações, evitamos erros relacionados a uma das operações da calculadora e outra relacionada a leitura no Console, tornando a aplicação mais resistente. 