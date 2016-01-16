##Serviços

A aplicação desenvolvida baseia-se no tratamento de pedidos, que resultam na execução de tarefas e apresentação de informação à origem do pedido.

Um serviço é a entidade que representa um determinado pedido. Implementa a lógica, trata da recolha e inserção de informação na base de dados e sabe como a informação deve ser apresentada.

Como é natural surgirem novos peido numa API, houve a preocupação de criar uma base suficientemente dinâmica para que a adição de novos serviços fosse o mais simples e rápida possível.
Esta dinâmica foi conseguida com recurso às _Anotações Java_. Na estrutura da aplicação existem classes específicas que representam um determinado grupo de pedidos e que contém apenas os métodos para os serviços desses pedidos. Por sua vez, cada método é marcado com a anotação _Template_ que indica à aplicação que se trata de um serviço. No arranque da aplicação, através da inspecção das classes, os comandos marcados com a anotação são procurados e adicionados a uma lista que será utilizada pelo Router sempre que recebe um novo pedido.


***


[Voltar](Home)