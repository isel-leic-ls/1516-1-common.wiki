# Introdução #

* O [Git](http://git-scm.com/) é um sistema para controlo de versões de forma distribuída.

* Um _repositório_ armazena o historial das alterações realizadas sobre um conjunto de ficheiros e pastas. Esse historial é representada na forma de um grafo de _commits_:
  * Cada _commit_ representa um conjunto de alterações (inserções, remoções, alterações) realizado de forma atómica sobre o repositório. 
* Um _commit_ é caracterizado por:
  * Uma mensagem de texto, fornecida pelo utilizador, com a descrição das alterações realizadas.
  * Os _commit_ que representam a informação antes da alteração (arcos do grafo).

* Os repositórios podem ser _locais_ ou _remotos_.

* A manipulação dos repositório realiza-se através da aplicação consola `git`. 
  * Existe um [instalador](http://msysgit.github.io/) desta aplicação específico para para o _Windows_.
  * O primeiro parâmetro da aplicação `git` é designado por _comando_. A lista de comandos é apresentada através do comando `help`.

```
C:\work\LocalRepoName>git help
usage: git [--version] [--exec-path[=GIT_EXEC_PATH]] [--html-path]
           [-p|--paginate|--no-pager] [--no-replace-objects]
           [--bare] [--git-dir=GIT_DIR] [--work-tree=GIT_WORK_TREE]
           [-c name=value] [--help]
           COMMAND [ARGS]

The most commonly used git commands are:
   add        Add file contents to the index
   bisect     Find by binary search the change that introduced a bug
   branch     List, create, or delete branches
   checkout   Checkout a branch or paths to the working tree
   clone      Clone a repository into a new directory
   commit     Record changes to the repository
   diff       Show changes between commits, commit and working tree, etc
   fetch      Download objects and refs from another repository
   grep       Print lines matching a pattern
   init       Create an empty git repository or reinitialize an existing one
   log        Show commit logs
   merge      Join two or more development histories together
   mv         Move or rename a file, a directory, or a symlink
   pull       Fetch from and merge with another repository or a local branch
   push       Update remote refs along with associated objects
   rebase     Forward-port local commits to the updated upstream head
   reset      Reset current HEAD to the specified state
   rm         Remove files from the working tree and from the index
   show       Show various types of objects
   status     Show the working tree status
   tag        Create, list, delete or verify a tag object signed with GPG

See 'git help COMMAND' for more information on a specific command.
```