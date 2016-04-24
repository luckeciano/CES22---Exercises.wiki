Exercício 6: Interface Gráfica da Calculadora

Explicação do projeto no Youtube: https://www.youtube.com/watch?v=uSNzAeqo_EY

Neste projeto, desenvolveu-se a interface de usuário da calculadora. Utilizou-se o Java Swing - pacote com classes em Java
para implementação de interface gráfica.
Observando o código - CalculatorUI.java - percebe-se que se trata de um código extenso comparado a de outras classes do próprio projeto. Contudo, este foi rapidamente desenvolvido pelo uso do plug-in windows builder. Trata-se de um plug-in do Eclipse que possui uma interface para desenvolver a UI, de maneira que o código é gerado automaticamente. Desta maneira, utilizou-se o Windows Builder para implementar o design de UI.

No desenvolvimento, gerou-se botões para os números, operações, resultado e clear. Toda a aplicação tinha como background a classe CalculatorEngine, desenvolvida em projetos anteriores. Basicamente, ao acionar um botão, este fazia a ação correspondente e mostrava no campo de texto ("display"). No caso dos números, utilizava o método "digit()". No caso das operações, os métodos add(), subtract(), multiply() e divide(). No clear, chamava o método clear(). E, por fim, o botão de resultando chamava compute().

A interface gráfica foi desenvolvida para funcionar da maneira que funcionava a calculadora com o CalculatorInput(), desenvolvida anteriormente. Contudo, sugere-se algumas novas implementações, como outras funções matemáticas (radiciação, exponenciação), números conhecidos (euler, pi) e, por fim, melhorias na engine (display que mostra toda a operação e não apenas o valor atual, resultados em ponto flutuante para divisões não exatas, etc).

O uso da interface gráfica é de grande importância para projetos de software, por se tornar muito intuitivo seu uso e melhorar drasticamente a experiência do usuário ao utilizá-lo. Atualmente, times desenvolvedores de software prezam muito por esta experiência proporcionada não só pela UI como também pelo funcionamento intuitivo do software, levando o time a sempre recrutar designers de UI e UX. 