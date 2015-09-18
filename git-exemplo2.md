## Exemplo: criação de ficheiros na cópia de trabalho e adição ao repositório ##

* Criar um ficheiro de texto na raiz da cópia de trabalho

```
c:\work\LocalRepoName>echo line1 > file1.txt
```

* Observar o estado da árvore de trabalho

```
C:\work\LocalRepoName>git status
# On branch master
#
# Initial commit
#
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#
#       file1.txt
nothing added to commit but untracked files present (use "git add" to track)
```

* O resultado do comando anterior apresenta duas informações importantes:
  * O fichero `file1.txt` está no estado _untracked_, i.e., não está a ser considerado para futuros _commits_ (não está presente no _index_).
  * Caso seja realizado uma acção de _commit_, nenhuma alteração será realizada no repositório.

* Para que um ficheiro seja considerado, é necessário adicioná-lo ao _index_ através do comando `add`.

```
git add file1.txt
```

* A nova observação do estado da árvore de trabalho apresenta

```
C:\work\LocalRepoName>git status
# On branch master
#
# Initial commit
#
# Changes to be committed:
#   (use "git rm --cached <file>..." to unstage)
#
#       new file:   file1.txt
#
```

* A mensagem anterior indica que existe um novo ficheiro, cujo conteúdo será inserido no repositório na realização dum _commit_.

* Se alteramos o ficheiro `file1.txt` e observarmos os estado da árvore de trabalho, constata-se o seguinte:

```
C:\work\LocalRepoName>echo line2 >>file1.txt

C:\work\LocalRepoName>type file1.txt
line1
line2

C:\work\LocalRepoName>git status
# On branch master
#
# Initial commit
#
# Changes to be committed:
#   (use "git rm --cached <file>..." to unstage)
#
#       new file:   file1.txt
#
# Changed but not updated:
#   (use "git add <file>..." to update what will be committed)
#   (use "git checkout -- <file>..." to discard changes in working directory)
#
#       modified:   file1.txt
#
```

* O comando `status` informa que existem alterações ao ficheiro `file1.txt` que não serão reflectidas no repositório. A justificação é a seguinte: o comando `commit` usa o estado do ficheiro quando o comando de `add` é realizado e não o estado actual do ficheiro. Para garantir que o `commit` usa o estado actual, é necessário realizar previamente um `add`.

```
C:\work\LocalRepoName>git add file1.txt
```

* Para adicionar as alterações ao repositório usa-se o comando `commit`. O parâmetro `-m` serve para definir o texto descritivo do commit.

```
C:\work\LocalRepoName>git commit -m "Texto descritivo do commit"
[master (root-commit) b3a159d] Texto descritivo do commit
 1 files changed, 2 insertions(+), 0 deletions(-)
 create mode 100644 file1.txt
```

* O comando `log` mostra os _commits_ presentes no repositório

```
C:\work\LocalRepoName>git log
commit b3a159dc18c86dd81854524988f7d4f73505c3f5
Author: Pedro Felix <xxxxxx@xxxxxxx.xxx>
Date:   Wed Sep 21 11:22:05 2011 +0100

    Texto descritivo do commit
```` 

* Cada _commit_ é identificado por um string de 160 bits ("b3a159dc18c86dd81854524988f7d4f73505c3f5" no exemplo anterior).

* O comando `commit` aceita o parâmetro `-a` para automaticamente adicionar ao índice todas as alterações presentes na árvore de trabalho. Apenas alterações sobre ficheiros já presentes no índice são consideradas, i.e., novos ficheiros ou pastas não são considerados. O exemplo seguinte ilustra este aspecto.

```
C:\work\LocalRepoName>echo line3 >> file1.txt

C:\work\LocalRepoName>echo line1 >> file2.txt

C:\work\LocalRepoName>git commit -a -m "mensagem do segundo commit"
[master f741c4d] mensagem do segundo commit
 1 files changed, 1 insertions(+), 0 deletions(-)
```
Note-se que apenas um ficheiro (`file1.txt`) foi alterado no repositório. O ficheiro `file2.txt`não foi considerado porque não e encontra no _index_.