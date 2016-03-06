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
