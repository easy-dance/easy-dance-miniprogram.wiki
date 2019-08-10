# git基本操作

## 1.初始化仓库

将当前作为git仓库，只需要将它初始化。输入下面的指令，当前目录会出现一个.git文件

```bash
git init
```

也可以直接初始化文件夹作为你的git仓库

```bash
git init myGit
```

## 2.克隆仓库

```bash
git clone [src]
例如，
git clone https://github.com/easy-dance/easy-dance-miniprogram.git
```

## 3.连接远程主机

```bash
git remote add origin [src]
例如，
git remote add origin https://github.com/easy-dance/easy-dance-miniprogram.git
```

## 4.安装仓库后的初始化配置

即配置和修改个人信息

```bash
// 配置用户账号信息
git config --global user.name 'gitHub name'
git config --global user.email 'gitHub email'
```

## 5.项目开发流程（以我们的小程序为例）

将仓库克隆到本地后：

>注：及时更新本地仓库，保持本地线与远程线的一致性

1. 在本地创建一个分支
2. 在远程仓库创建一个同名分支
3. 将本地的代码推到远程的同名分支上
4. 提交一个pull request
5. code review,由管理员测试、合并到Master上

> 下面对这些步骤进行逐一介绍

### 5.1 在本地创建分支

```bash
git branch [分支名]
如， git branch Ducky
```

如果你想删除该分支

```bash
git branch -d [分支名]
如， git branch -d Ducky
```

这样，我们就在本地创建一个名为 *Ducky* 的分支啦,我们在本地写代码在这个分支写哦

### 5.2 在远程创建一个同名分支

```bash
git push origin [本地已存在的分支名]
如， git push origin Ducky
```

如果你想删除该远程分支

```bash
git push origin --delete [分支名]
或者
git push origin :[分支名]
如， git push origin --delete [Ducky]
||   git push origin :Ducky
```

### 5.3 推代码

```bash
1.git add [修改的文件名]
2.git commit -m '说明'
3.git push origin [你的远程分支名]
```

例如，我在本地新建并编辑了一个新文件demo.txt，那么我将依次输入下面这些命令

```bash
$ git add demo.txt
$ git commit -m '新建了demo.txt'
$ git push origin Ducky
```

这样子我的文件就被push到远程仓库的Dukcy分支上了
下面，我要在github里提交一个pull request（简称pr）

### 5.4 提交pr

![4](images/4.jpg)
注意一定要选择至少一名reviewer，否则pr提交是错误的
code reviewer们经过讨论，如果觉得可以，就由管理员merge上去

### 5.5 修改git commit信息（windows系统）
- 1.使用 git commit --amend 命令（修改最近一次提交的注释信息），会进入到vim 编辑器    
- 2.按下字母键 c（此时进入编辑状态），可以开始修改注释信息    
- 3.按下Esc (退出编辑状态)； 接着连按两次大写字母Z，你会惊喜的发现，终于保存好退出来了！    
 
### 5.6 切换分支及合并分支

```bash
切换分支：git checkout [branch-name]
合并指定分支到当前分支：git merge [branch-name]
```
### 5.7 git merge后悔了怎么办？
第一步：git checkout到你要恢复的那个分支上
```
git checkout branch-name
```
第二步：git reflog查出要回退到merge前的版本号
```
git reflog
```
第三步：git reset --hard [版本号]
```
git reset --hard f82cfd2
```

以上，就是git的操作流程和常用命令，欢迎补充

常用命令可参考
https://www.cnblogs.com/chenwolong/p/GIT.html

[若想了解更多，点击这里](https://www.git-scm.com/book/zh/v2/%E8%B5%B7%E6%AD%A5-%E5%85%B3%E4%BA%8E%E7%89%88%E6%9C%AC%E6%8E%A7%E5%88%B6)
