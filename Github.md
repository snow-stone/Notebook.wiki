## Projects
Project 里面有三列可以做记录 To do, In progress, Done. 里面的各个子Note(还可以是issue和pull request)叫作Card.可以拽着这些卡片在三个栏里面以记录下工作进程.每一个card里面可以引用Issues(当然是同一个repository才行啦)，引用方式为`#8`若为8号Issue.

## Filters
善用filters，例如把某Issue从某project里面删除了，那在默认栏里就找不到这个Issue的卡片了，在filter里面用`is:issue`所有是issue的条目就都出来啦.Filter应该还可以嵌套.

## Sources
[git-recipes中文附有实用指南](https://github.com/geeeeeeeeek/git-recipes/wiki)   
[git中文](https://git-scm.com/book/zh/v2/Git-%E5%88%86%E6%94%AF-%E5%88%86%E6%94%AF%E7%9A%84%E6%96%B0%E5%BB%BA%E4%B8%8E%E5%90%88%E5%B9%B6)   
[github方方面面](https://github.com/xirong/my-git/blob/master/how-to-use-github.md)   
[github中文cheatsheet](https://github.com/tiimgreen/github-cheat-sheet/blob/master/README.zh-cn.md)   
[markdown好例子](https://gist.github.com/fanfeilong/9974180)   
[markdown好例子](https://github.com/guodongxiaren/README)

## Typical work flow
```bash
$ git add ** (file or folder)
$ git status
$ git commit -m '****'
$ git push Notebook
# or 
$ git push Notebook master

$ git pull Notebook # get update from remote without cloning all
$ git reset HEAD <file> # get file unstaged

# 通过SHA来找相应commit
$ git show a2c25061 # 记得得在相应的repository里面查找，全部信息包括diff
$ git show a2c25061 --stat # 只显示commit信息，没大段diff
```
 
## Github
词汇：  
1. 仓库 repository
2. 跟踪 track
3. 暂存 stage (git add)
4. 提交 commit (提交就会留下快照(trace/snapshot) 用 git status 检查是否还有文件需要commit[也就是说找出所有当前文件夹下还没有commit的文件])
5. 推送 push (至远端)　[git push origin branch1:branch2] 把本地的branch1分支推到origin并命名为branch2
6. 提取 pull
7. 分支 branch (master 主分支 HEAD 当前指针) [git branch] 查看分支
8. 检出 checkout (git checkout -b someBranch 做两件事 1. **在当前HEAD处**创建someBranch [git branch someBranch] 2. 让HEAD指向someBranch [git checkout someBranch])   
9. 错误的commit回滚 `$ git revert <SHA-1>`
10. 移除并未暂存的文件 git clean -f，务必确定不再需要这些文件，操作过后‵nothing to commit, working directory clean‵

查看commit历史：git log --oneline -p（查看文件差异） -2（最近两次commit） --graph（查看分支） --stat（统计信息） --since=2.weeks --since="2008-10-01" --before="2008-11-01"   

在git暂存区移除文件和重命名：git rm 和 git mv   

不想push的时候老输用户名密码：git config --global credential.helper cache　默认缓存上诉信息900s

```bash
$ git remote add ss-hello https://github.com/snow-stone/hello-world
$ git fetch ss-hello
# after this I didn't see any files in the repository hello-world fectch 貌似只取分支信息不取file, clone全取
```

解释 `git fetch`
```bash
# (之前clone了仓库，所以remote叫origin），现在remote上面的branch又更新了，用fetch从remote取出 origin/master branch
$ git fetch origin
remote: Counting objects: 3, done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 1), reused 3 (delta 1), pack-reused 0
Unpacking objects: 100% (3/3), done.
From https://github.com/snow-stone/LatexNote
   950b361..9b07de7  master     -> origin/master
   #master  #origin/master

# 有几个branch？
$ git branch
* (detached from origin/master)
  master
# origin/master 分支
$ git log -2 --decorate    # confirm that 9b07de7 is the SHA-1 for origin/master
commit 9b07de764466ca5d0978a23fb5d8f59f277986fd (HEAD, origin/master, origin/HEAD)  
Author: snow-stone <xxxxxxx@xxxxxxx.com>
Date:   Sun Oct 15 15:22:36 2017 +0200

    just for fun

commit 950b361d68e276286ca6616b3a1edc33a3547c4a (master)  # current branch (where HEAD is) is one commit ahead of master 950b361
Author: snow-stone <xxxxxxx@xxxxxxx.com>
Date:   Sun Oct 15 15:10:12 2017 +0200

    add entries

# HEAD 回 master 分支
$ git checkout master
Previous HEAD position was 9b07de7... just for fun
Switched to branch 'master'
Your branch is behind 'origin/master' by 1 commit, and can be fast-forwarded.
  (use "git pull" to update your local branch)

# 合并分支 此处 git merge 不行，不知道为啥
$ git pull origin
Updating 950b361..9b07de7
Fast-forward
 README.md | 2 ++
 1 file changed, 2 insertions(+)

$ git log -2 --decorate           # now that master and origin/master are the same
commit 9b07de764466ca5d0978a23fb5d8f59f277986fd (HEAD, origin/master, origin/HEAD, master)  
Author: snow-stone <xxxxxxx@xxxxxxx.com>
Date:   Sun Oct 15 15:22:36 2017 +0200

    just for fun

commit 950b361d68e276286ca6616b3a1edc33a3547c4a
Author: snow-stone <xxxxxxx@xxxxxxx.com>
Date:   Sun Oct 15 15:10:12 2017 +0200

    add entries

```
