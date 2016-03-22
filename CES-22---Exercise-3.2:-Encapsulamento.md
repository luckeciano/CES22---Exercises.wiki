Exercício 3.2: Encapsulamento 

Encapsulamento é o processo de proteger os membros de uma classe (atributos e métodos), permitindo somente que os membros necessários (públicos) sejam acessados.



Quais as vantagens de utilizar encapsulamento para a classe Time implementada no código do Exercício 3.2?

Existe uma série de vantagens de utilizar o encapsulamento. 

Facilidade de manutenção: podemos modificar a classe Time e seus atributos e os possíveis usuários desta classe continuarão podendo utilizá-la independente desta alteração

Uso do objeto: o objeto t da classe Time é disponibilizado ao usuário com toda a sua funcionalidade sem este precisar conhecer o funcionamento interno da classe

Implementações futuras com a classe Time são aceleradas, uma vez que os usuários não precisam, necessariamente, saber como os objetos são constituídos internamente.

Por fim, uma grande vantagem do encapsulamento é que você pode garantir a varidadedas informações em setters. Na classe Time, os setters garantem que o horário armazenado no objeto seja válido, algo que não aconteceria se os atributos fossem públicos.


