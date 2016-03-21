Welcome to the CES22---Exercises wiki!

--- Java Calculator ---  
Neste projeto, implementou-se uma calculadora com interface com usuário, utilizando desenvolvimento orientado a testes (TDD).

Classes:
CalculatorEngine: armazena os números e os operadores e efetua a operação.  
-- Atributos: keep (primeiro operando), value (segundo operando), toDo (operação);  
-- Métodos:  
   --- binaryOperation(): Gerencia os atributos e a operação;  
   --- add(): Operação de soma;  
   --- subtract(): Operação de subtração;  
   --- multiply(): Operação de multiplicação;  
   --- divide (): Operação de divisão;  
   --- compute(): Computa o valor da operação;  
   --- clear (): Limpa os atributos para uma nova operação;  
   --- display (): Retorna o valor da tela da calculadora;  
   --- CalculatorEngine(): Construtor da classe;  
   --- digit(): Insere um novo dígito ao número.  

CalculatorInput: Desenvolve a interface com o usuário;  
-- Atributos: stream (BufferedReader) e engine (CalculatorEngine);  
-- Métodos:  
   --- CalculatorInput(CalculatorEngine e): Construtor da classe. Inicializa os atributos;  
   --- run(): Loop infinito que gera a interação com o usuário;  
  
UnitTests: Testes unitários da classe CalculatorEngine  
-- Métodos:  
   --- setUp(): Inicializa os valores dos atributos de CalculatorEngine para cada caso de teste;  
   --- test*(): Para cada método da classe CalculatorEngine, desenvolveu-se um teste de acordo com os requisitos do
sistema (no caso, da calculadora). A partir destes unit tests foram implementados os métodos (seguindo o TDD). 



--- Triangle: Subclass ---  
Neste segundo exercício, implementou-se a classe Triangle, subclasse de Shape. De maneira semelhante às classes Circle e Square, a classe Triangle possui um construtor que inicializa um objeto Shape e um método calculateArea() que sobrescreve o método da classe pai, para se ajustar a essa nova figura geométrica.   
Logo, o uso de subclasses pode facilitar a introdução de novas modificações pelo fato de que aumenta o nível de especificidade das classes no software, de modo a melhor se ajustar aos diferentes tipos que queira se representar. Neste caso, a criação das subclasses Circle, Square e Triangle aumentou o nível de especificidade ao representarem três figuras geométricas específicas e a implementar o cálculo de área para cada uma (algo que a superclasse Shape não seria capaz de fazer, pois cada figura possui uma maneira diferente de calcular sua área).
