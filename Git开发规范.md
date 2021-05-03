### 日志提交规范

Git日志提交规范 (待完成)

### Git Ignore 规范

为了避免将不必要的文件提交到仓库中，需要我们在每个工程的根目录下里面编写正确的.gitignore 文件。  
由于Java和前端工程目录结构、编译内容等不一致的原因，我们需要根据前后端的不同编写不同的.gitignore文件。

* .gitignore for java project
* .gitignore for web project

### 分支开发流程
![](https://github.com/chencailiang/images/blob/main/demo/github_flow.png)
* 创建特性分支：当你要开发一个新功能的时候，从master分支创建一个特性分支，`git checkout -b [fixture-branch-name] `
* 在新分支上提交代码，参考Git提交的日志规范，`git add [files]; git commit -m 'commit messages'`  
* 与主干同步，`git fetch origin; git rebase origin/master`  
* 合并 commit（该步骤可选）  
* 将代码push到远程仓库，`git push`  
* 如果该特性分支所有功能开发完成，在 github.com 上提交 `Merge Request`，`Merge Request` 的目的分支是 `master`  
* 开发负责人进行代码审核，审核通过后方可以执行`Merge`操作，审核未通过的，提交审核反馈内容  
* `Merge`成功后删除特性分支  
>为了保护master分支不被破坏，需要将 master 分支设置为保护的分支：Settings -> Repository -> Protected Branches

### 分支命名规范

>分支命名采用[issue-id-][issue-name]

* issue-id：可选，表示 gitlab 中的 issue 编号
* issue-name：以中划线连接的英文短语，表示该分支对应的Feature的概述，必填  

保留的分支名称，严禁个人使用：  
* master*
* dev*
* release*
* test*
* snapshot*
* prod*
* production*
* tag*  
>*是通配符

示例：
```
git checkout -b 123-add-user-management-service // 正确

git checkout -b 'xiongzhijun'  // 错误，不能用个人的名字作为分支

git checkout -b 'dev' // 错误，dev 是保留分支名称
```

### Git工程强制设置

