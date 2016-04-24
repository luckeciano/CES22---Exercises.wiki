Este é o wiki do exercício 5: Proxy Application.

Vídeo explicativo: https://youtu.be/KzXk2Bkn1ZU

Neste exercício, foi requisitado a implementação de um serviço proxy que estabelecesse a comunicação entre um cliente (que envia uma requisição URL) e o servidor web (que, como resposta a requisição do cliente, envia uma página HTML). Logo, o Proxy é responsável por intermediar essa comunicação entre o cliente e o servidor web, estabelecendo a conexão e enviando dados tanto do cliente para o servidor (requisição) como do servidor para o cliente (resposta via página HTML).

Para isto, criou-se a classe WebRetriever, que possui como atributos, um Socket (para estabelecer um canal de comunicação servidor-cliente), OutputStream/InputStream, para leitura/impressão de dados do servidor e uma String webServer, cujo propósito é guardar o identificador do servidor web.
Nesta aplicação, o cliente foi simulado por meio do console de execução, a fim de facilitar o input do cliente. Isto impossibila, por exemplo, requisições de vários clientes simultaneamente. Para este caso, seria necessária a criação de um serviço multi-threading, que executaria a requisição GET e as respostas do servidor em threads independentes. Para ver a aplicação de multithreading, veja o Exercício 7: "Problema do Produtor e Consumidor".

A classe WebRetriever possui quatro métodos de grande importância: o construtor, pelo qual se cria o Socket de comunicação entre o servidor web e o cliente (o servidor web é dado como input no console; a porta utilizada é a 80, já padronizada dentro da aplicação); o método request(), que envia ao servidor web a requisição GET do cliente, a partir de um caminho dado por este; o método getResponse(), que retorna a resposta do servidor (página HTML); e, por fim, o método close(), que fecha o canal de comunicação (é de bastante importância para "liberar" a porta de comunicação).

Na main, estes métodos são utilizados: inicialmente, o cliente entra com a URL de requisição. Esta URL então é quebrada em duas partes. A primeira é o webServer, isto é, o identificador do servidor. Com o webServer, faz-se a comunicação cliente-servidor. Com a segunda parte da URL, envia-se a requisição GET para o servidor, com request(). Daí, com getResponse(), o servidor responde com a página HTML. Por fim, fecha-se o canal de comunicação, com close().

Três observações devem ser tomadas aqui: primeiramente, observe o tratamento de exceções - todos os métodos possuem tratamento de exceção, o que facilita na hora do diagnóstico de problemas de comunicação com o servidor ou de entrada/saída de dados.

Segundo, com o proxy é possível proibir a entrada em algum site, dando um grande uso para aplicações do tipo Proxy. Por exemplo, nesta aplicação, proibiu-se a comunicação com o Facebook. Na prática, isto impede que o usuário entre na rede social, o que pode ser bastante útil para determinadas situações (é o que ocorre na rede das salas do ITA, por exemplo!). 

Por último, vale notar que, nesta aplicação, o servidor retorna a primeira página HTML requisitada. Logo, se houver algum redirecionamento, o servidor web enviará como resposta uma "302 Message", e não o HTML da página requisitada.