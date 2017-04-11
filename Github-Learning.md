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