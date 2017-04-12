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
$ git branch testing # 在当前分支HEAD=2606b81上建立新分支testing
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
```

`git log --oneline --decorate --graph --all` 会输出你的提交历史、各个分支的指向以及项目的分支分叉情况。
