# Acesso a estados anteriores de ficheiros #

* O comando `checkout` coloca na árvore de trabalho o conteúdo de um _commit_ passado. Considere o seguinte exemplo

```
C:\work\LocalRepoName>type file1.txt
line1
line2
line3

C:\work\LocalRepoName>git log
commit f741c4de062741c4cbe54e25c7c03da8690db6bb
Author: Pedro Felix <pmhsfelix@gmail.com>
Date:   Wed Sep 21 11:39:55 2011 +0100

    mensagem do segundo commit

commit b3a159dc18c86dd81854524988f7d4f73505c3f5
Author: Pedro Felix <pmhsfelix@gmail.com>
Date:   Wed Sep 21 11:22:05 2011 +0100

    Texto descritivo do commit

C:\work\LocalRepoName>git checkout b3a159dc
Note: checking out 'b3a159dc'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by performing another checkout.

If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -b with the checkout command again. Example:

  git checkout -b new_branch_name

HEAD is now at b3a159d... Texto descritivo do commit

C:\work\LocalRepoName>type file1.txt
line1
line2
```

* Observa-se o seguinte:
  * O estado actual do ficheiro `file1.txt` é constituído por três linhas.
  * Existem dois _commits_ presentes no repositório e identificados por "f741c4de..." e por "b3a159dc..."
  * O comando `git checkout b3a159dc` actualiza a árvore de trabalho com o conteúdo do _commit_ "b3a159dc...". Note-se que o ficheiro `file1.txt` passa a ter apenas duas linhas.