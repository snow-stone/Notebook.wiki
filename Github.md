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

查看commit历史：git log --oneline -p（查看文件差异） -2（最近两次commit） --graph（查看分支） --stat（统计信息） --since=2.weeks --since="2008-10-01" --before="2008-11-01"   

在git下移除文件和改变命名：git rm 和 git mv   

不想push的时候老输用户名密码：git config --global credential.helper cache　默认缓存上诉信息900s

```bash
$ git remote add ss-hello https://github.com/snow-stone/hello-world
$ git fetch ss-hello
# after this I didn't see any files in the repository hello-world fectch 貌似只取分支信息不取file, clone全取
```

fetch是从remote取出分支信息
```bash
$ git fetch origin
remote: Counting objects: 3, done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 1), reused 3 (delta 1), pack-reused 0
Unpacking objects: 100% (3/3), done.
From https://github.com/snow-stone/LatexNote
   950b361..9b07de7  master     -> origin/master
   #master  #origin/master

$ git branch
* (detached from origin/master)
  master
$ git log -2 --decorate
commit 9b07de764466ca5d0978a23fb5d8f59f277986fd (HEAD, origin/master, origin/HEAD)  # confirm that 9b07de7 is the SHA-1 for origin/master
Author: snow-stone <xxxxxxx@xxxxxxx.com>
Date:   Sun Oct 15 15:22:36 2017 +0200

    just for fun

commit 950b361d68e276286ca6616b3a1edc33a3547c4a (master)  # current branch (where HEAD is) is one commit ahead of master 950b361
Author: snow-stone <xxxxxxx@xxxxxxx.com>
Date:   Sun Oct 15 15:10:12 2017 +0200

    add entries

$ git checkout master
Previous HEAD position was 9b07de7... just for fun
Switched to branch 'master'
Your branch is behind 'origin/master' by 1 commit, and can be fast-forwarded.
  (use "git pull" to update your local branch)

$ git pull origin
Updating 950b361..9b07de7
Fast-forward
 README.md | 2 ++
 1 file changed, 2 insertions(+)

$ git log -2 --decorate
commit 9b07de764466ca5d0978a23fb5d8f59f277986fd (HEAD, origin/master, origin/HEAD, master)  # now that master and origin/master are the same
Author: snow-stone <xxxxxxx@xxxxxxx.com>
Date:   Sun Oct 15 15:22:36 2017 +0200

    just for fun

commit 950b361d68e276286ca6616b3a1edc33a3547c4a
Author: snow-stone <xxxxxxx@xxxxxxx.com>
Date:   Sun Oct 15 15:10:12 2017 +0200

    add entries

```
