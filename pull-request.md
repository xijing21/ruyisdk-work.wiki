明白了，你的PR是通过squash merge方式合入的，这种情况下本地分支和远程main分支的历史确实会出现分歧。以下是清理旧分支并开启新任务的完整步骤：

## 清理旧分支
1. 首先确保你在main分支上：
```bash
git checkout main
```
2. 重置本地main分支到与远程完全一致（PR如果通过squash merge方式合入时，这是关键步骤）：
```bash
git reset --hard origin/main
```
这个命令会丢弃本地main分支上的所有提交，使其与远程main完全一致。
3. 删除旧的特性分支：
```bash
git branch -D <branch-name>  # 使用-D强制删除旧的本地分支
```
4. 如果需要，也可以删除远程分支（如果之前推送过）：
```bash
git push <your-own-remote> --delete <remote-branch-name>
```
## 开启新的代码任务
1. 确保main分支代码与origin main一致：
```bash
git branch -a # 核查是否在main分支上
git pull origin main  # 拉取最新代码
```

2. 创建并切换到新分支：
```bash
git checkout -b new-feature-branch
#git checkout -b new-feature-branch main  # 基于main创建新分支
   
```

3. 现在可以开始在新分支上工作了：
```bash
# 进行你的代码修改
git add .
git commit -s -m "feat: 添加新功能"
git push <your-own-remote> <local-new-feature-branch>:<remote-new-feature-branch> 
#git push <your-own-remote> <local-new-feature-branch>:<remote-new-feature-branch> --force
#git push <your-own-remote> <local-new-feature-branch>:<remote-new-feature-branch> --force-with-lease
```
## 验证步骤
完成后，你可以验证一下：
```bash
git branch -a  # 确认旧分支已删除，新分支存在
git log --oneline -5  # 确认历史记录干净
```

---
# 检查远程分支日志
```
git log --oneline <your-own-remote>/<remote-feature-branch> 
```

为了避免每次都要指定，你可以设置默认的 pull 行为：
```
# 设置默认使用 rebase
git config --global pull.rebase true

# 或者设置默认使用 merge
git config --global pull.rebase false

# 或者设置默认只使用快进
git config --global pull.ff only

```

---
要将git rebase -i HEAD~3的默认编辑器从nano修改为vim，可以通过修改Git的全局配置来实现。以下是具体方法：
执行以下命令将Git的默认编辑器设置为vim：
```
git config --global core.editor "vim"
```
这个命令会修改Git的全局配置文件，将core.editor选项设置为vim。
如果你想验证修改是否成功，可以使用以下命令查看当前的全局配置：
```
git config --global --list
```
在输出结果中，你应该能看到core.editor=vim这一行，表示修改已经成功。
设置完成后，当你执行git rebase -i HEAD~3或其他需要打开编辑器的Git命令时，系统会默认使用vim而不是nano作为编辑器。

