# 文件状态
+ **untrack 未跟踪**
+ **unmodified 未修改**
+ **modified 已修改**
+ **staged 已暂存**
+ ![image-20261207092452470](assets/image-20261207092452470.png)


# *git*
+ **git init 创造文件  **

  + 暂存区 和 最新提交（`HEAD`）不同的文件：`Changes to be committed`。

  + 工作区 和 暂存区不同的文件：`Changes not staged for commit`。
  + 从没被 git 跟踪的新文件：`Untracked files`。
+ git status 查看工作区 暂存区状态
+ git ls-tree -r --name-only HEAD 查看当前版本库中的文件。
+ git ls-files 列出的是暂存区里**所有被跟踪的文件的名字**，不管它们和最新提交有没有差异；`git status` 只报告"有差异"的部分。
+ git add 添加到暂存区
+ git commit -m 提交暂存区文件
+ git commit -am 暂存并提交
+ 
+ git log 查看提交的内容

  + git log --oneline 简洁版
+ git reflog 回退操作
+ ![image-20261207092601314](assets/image-20261207092601314.png)
+ git reset 回退版本

  + git rest --soft
    + 回退到某一个版本，将刚刚commit的文件回退到暂存区，保留工作区和暂存区的所有修改内容。
  + git reset --hard
    + 回退到某一个版本，丢弃工作区和暂存区的所有修改内容。
  + git reset --mixed
    + 回退到某一个版本，保留工作区，但丢弃暂存区的所有修改内容。
+ ![image-20261207092634456](assets/image-20261207092634456.png)
+ 
+ git diff
+ ![image-20261207092421478](assets/image-20261207092421478.png)
+ `git diff`：工作区 对比 暂存区。
+ `git diff --staged`（等价于 `git diff --cached`）：暂存区 对比 `HEAD`。
+ `git diff HEAD`：工作区 对比 `HEAD`。

  + git diff  版本号 版本号 也可用 HEAD~ HEAD 前比后 （head~2，3 都可以）
+ git rm 删除
+ git rm--cached 删除暂存区。
+ ![image-20261209102451381](assets/image-20261209102451381.png)
+ git ignore
+ ![image-20261209112619300](assets/image-20261209112619300.png)
+ git branch 创造分支
+ git checkout -b 创建并切换到这个分支
+ git branch -m 修改。。名称为。。 
+ git switch 切换名称
+ git log --oneline --graph --decorate --all查看图
+ alias graph="git log --oneline --graph --decorate --all"用graph代替
+ git merge 合并分支到当前分支
+ git merge --abort 
+ git branch -d dev 删除已被合并的分支
+ git branch -D dev 强制删除
+ dev feat 

### 合并冲突
+ ![image-20261209150751429](assets/image-20261209150751429.png)
+ 


### rebase
+ ![image-20261209152015626](assets/image-20261209152015626.png)
+ ![image-20261209152030901](assets/image-20261209152030901.png)
+ ![image-20261209155126949](assets/image-20261209155126949.png)




## bash操作 

+ 

+ echo "内容" > 文件名 （可以创造文件）

+ ![image-20261207092703317](assets/image-20261207092703317.png)

+ cat 文件名              查看文件内容

+ ls 查看文件夹
  + ls -a 查看隐藏的文件夹
  + ls -altr查看所有文件

+ vi 修改文件 先按insert 然后修改 再按esc 再输入：wq

+ cp 复制文件
+ cp "/c/Users/aoi/Desktop/md/如何成为go学长.md" .

## github
### aoi-a233

