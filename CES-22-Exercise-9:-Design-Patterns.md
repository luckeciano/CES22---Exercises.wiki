Vídeo de explicação no Youtube: https://www.youtube.com/watch?v=s2LmP9cixK0


O Exercício 9 tem como requisito a implementação, em um projeto genérico, de três modelos de Padrões de Projeto. Neste projeto, desenvolveu-se um modelador de Robô com o uso de Bridge, Factory e Mediator.

Um modelador de Robô consiste em uma abstração para a criação de um robô físico. Em outras palavras, este projeto criará as partes do corpo de um robô específico a partir das suas medidas reais. 
Este tipo de projeto está presente em categorias simuladas de futebol de robô (Soccer2D Simulation, Soccer3D Simulation). Nestas competições, os times competidores devem criar um "modelo de mundo", que consiste na abstração da bola, campo e landmarks e robôs. Portanto, este projeto foca na criação do modelo do robô.

No projeto, existe a possibilidade de criação de dois robôs: Robô Nao e Robô Bioloid. A criação deu um robô consiste na criação das partes de seu corpo (braço, perna, tronco e cabeça). Estes são modelados por algumas medidas (a cabeça, por exemplo, é considerada esférica e modelada a partir de um raio). As medidas utilizadas são fictícias e servem apenas para demonstrar a construção das partes do corpo.
Além da construção do robô, criou-se um sistema de comunicação entre estes. Um robô pode enviar uma mensagem para uma lista de outros agentes (robôs), o que pode ser conferido no console, ao executar o projeto.

--USO DOS DESIGN PATTERNS--
A Bridge foi utilizada para a criação das partes do corpo do robô. Basicamente, necessitou-se desacoplar a abstração da implementação, isto é, tornar independente a criação das partes do corpo (braço, perna, cabeça, tronco) da implementação para cada tipo de robô (Nao, Bioloid). Se não fosse utilizado este padrão de projeto, seria necessário implementar a criação de mais classes (BraçoNao, BraçoBioloid, PernaNao, PernaBioloid, etc). Além disso, a Bridge é vantajosa por que caso se queira adicionar outro tipo de robô, basta criar sua implementação, independente da abstração. Por outro lado, se quiser detalhar mais o corpo do robô (por exemplo, criar uma abstração para as mãos), basta criar esta nova abstração e completar as implementações, sem necessidade de criar outras classes.

A Factory foi utilizada para criar o robô em si. Basicamente, necessita-se que a classe Model ("Cliente Modelador") "fabrique" robôs, mas que não faça isso diretamente pelos construtores dos robôs. Com a Factory, o Model cria uma RobotFactory e fabrica todos os seus robôs por meio dela, independente dos construtores de cada um. Isto facilita o trabalho do Model, ao unificar as construções dos robôs, sem necessitar acesso direto ao construtor de cada classe.

Por último, o Mediator foi utilizado para a comunicação entre os robôs. Basicamente, seria bastante dispendioso se cada tipo de robô tivesse que estabelecer uma interface de comunicação dentro da sua própria classe com os outros tipos de robôs (por exemplo, dentro da classe NaoRobot, criar métodos communicateWithNao() e communicateWithBioloid(), fazendo o mesmo dentro da classe BioloidRobot). Seria bem pouco reutilizável e, caso houvesse mais um tipo de robô, teria que modificar todas as classes. Com o Mediator, por outro lado, a comunicação é "concentrada" na classe mediadora de comunicação (CommunicationMediator), que gera uma lista dos agentes e, a partir de uma mensagem lançada por um robô, todos os outros dentro desta lista a receberão.

Como estatística, foram implementadas 16 Classes (sendo 3 classes de testes de unidade, para testar o funcionamento da  bridge, mediator e factory) e duas interfaces (interface de implementação das partes do corpo e interface do mediator).

O uso de design patterns tornou o software bem mais flexível a mudanças. Isto é extremamente importante para grandes projetos de software, garantindo escalabilidade e um alto nível de modularização de seus componentes.

O esquema na imagem "Diagrama.jpg" mostra a diagramação em UML das classes do projeto, bem como referência para cada padrão de projeto utilizado.


