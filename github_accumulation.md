词汇：  
1. 仓库 repository
2. 跟踪 track
3. 暂存 stage (git add)
4. 提交 commit (git status 检查是否还有文件需要commit[也就是说找出所有当前文件夹下还没有commit的文件])
5. 推送 push
6. 提取 pull
7. 分支 master

查看commit历史：git log --oneline -p（查看文件差异） -2（最近两次commit） --graph（查看分支） --stat（统计信息） --since=2.weeks --since="2008-10-01" --before="2008-11-01"

在git下移除文件和改变命名：git rm 和 git mv，如果要移除，记得备份！在操作后git status会提示需要commit，那就git commit -m "remove or rename someFile"

做了这个，但是不懂什么意思
```bash
$ git checkout 2606b81
$ git branch
* (detached from 2606b81)
  master
```

```bash
$ git remote add ss-hello https://github.com/snow-stone/hello-world
$ git fetch ss-hello
# after this I didn't see any files in the repository hello-world
```

Git 又是怎么知道当前在哪一个分支上呢？ 也很简单，它有一个名为 HEAD 的特殊指针是一个指针，指向当前所在的本地分支（译注：将 HEAD 想象为当前分支的别名）
如果在当前分支下加入一个新分支：
```bash
$ git branch testing              # 在当前分支HEAD=2606b81上建立新分支testing
$ git status
HEAD detached from 2606b81
nothing to commit, working directory clean
$ git log --oneline --decorate # 当前分支所指对象 --decorate
c16854b (HEAD, testing) add 3rd linel
1811399 mv helloWorld.C helloWorld.cpp
1b68122 rm haha.text
2fe707c haha.text
2606b81 add text to project.tex
95be73c first deposit
$ vi project.tex                  # add 2nd line to project.tex 此处加入了第二行的cccc
$ git add project.tex ; git commit -m "add 2nd line" project.tex
[detached HEAD 09d91dc] add 2nd line
 1 file changed, 1 insertion(+), 1 deletion(-)
$ git log --decorate --oneline
09d91dc (HEAD) add 2nd line       # 这意味着 HEAD move forward 了 然而 testing 还在上一步的位置
c16854b (testing) add 3rd linel        
1811399 mv helloWorld.C helloWorld.cpp
1b68122 rm haha.text
2fe707c haha.text
2606b81 add text to project.tex
95be73c first deposit
$ git status
HEAD detached from 2606b81        # 为啥不是 c16854b 这个记录点？我并没有换 branch，所以应该还在master上
nothing to commit, working directory clean
$ git checkout testing            # 换到 testing 去看看
Warning: you are leaving 1 commit behind, not connected to
any of your branches:

  09d91dc add 2nd line

If you want to keep them by creating a new branch, this may be a good time
to do so with:                   # 我觉得在加入第二行的文字的之后就已经commit

 git branch new_branch_name 09d91dc

Switched to branch 'testing'
$ git status
On branch testing
nothing to commit, working directory clean
$ git checkout master            # 回到 master
Switched to branch 'master'
$ git status
On branch master
nothing to commit, working directory clean
$ git log --oneline --decorate --graph -2
* 2d0ef9c (HEAD, master) readme  # 这个玩意儿是我 fetch 来的，难道master被我搞掉了？！09d91dc 不复存在？！
* 2606b81 add text to project.tex
$ git log --oneline --decorate --graph --all  # 重新检查一下，09d91dc 真的没了！
* c16854b (testing) add 3rd linel                                        # 当前 testing
* 1811399 mv helloWorld.C helloWorld.cpp
* 1b68122 rm haha.text
* 2fe707c haha.text
| * 2d0ef9c (HEAD, master) readme                                        # 当前 master 绿色 HEAD 蓝色
|/
* 2606b81 add text to project.tex
* 95be73c first deposit
* ed52e41 (ss-hello/Notebook) Install Guide For GooglePinyin @ Linuxmint # 这一行的 ss-hello/Notebook 是红色
* 7e92e1f (ss-hello/master) Modify x                                     # 这一行的 ss-hello/master   是红色
*   4828e45 Merge branch 'master' of https://github.com/snow-stone/hello-world
|\
| *   192e543 Merge pull request #1 from snow-stone/readme-edits
| |\
| | * fa51529 19:36 I wrote Danearys Stormborn
| |/
| * eafeb92 Initial commit
* 52865d8 Add x
* 8691901 Add Readme.txt
```

`git log --oneline --decorate --graph --all` 会输出你的提交历史、各个分支的指向以及项目的分支分叉情况。
