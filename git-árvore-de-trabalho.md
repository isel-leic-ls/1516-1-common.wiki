## Árvore de trabalho e _Staging Area_ ##

* No exemplo anterior, o conteúdo da pasta `LocalRepoName`, i.e. ficheiros e sub-pastas com excepção da pasta `.git`, é designado por _árvore de trabalho_ (_working tree_).

* A manipulação dos ficheiros e pastas (e.g. edição, criação e remoção) realiza-se sempre sobre a árvore de trabalho e nunca directamente sobre o repositório. A manipulação do repositório é realizado através da aplicação `git`.

* A actualização da informação no repositório, ou seja a criação de um novo _commit_, é realizada em duas fases:
  * Em primeiro lugar, as alterações que se pretendem reflectir no repositório são adicionas à _staging area_ (aka. _index_), através do comando `add`.
  * Em segundo lugar, as alterações registadas na _staging area_ são adicionadas ao repositório, de forma atómica, através do comando `commit`. Note-se que o termo _commit_ tem dois significados:
    * Designa o _comando_ para adicionar alterações ao repositório.
    * Designa o conjunto de informação, presente no repositório, que descreve essas alterações.

* A existência do _staging area_ apresenta várias vantagens:
  * Controlo fino sobre as alterações da árvore de trabalho que são reflectidas no repositório.
  * Definição incremental das alterações com inserção atómica no repositório.