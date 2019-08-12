Welcome to the zhubao wiki!

1、git clone https://github.com/zhubaoxiang/zhubao/
克隆一个远程分支至本地
2、git init
git初始化本地已有项目，准备提交远程
3、git remote add origin https://github.com/zhubaoxiang/zhubao/
git添加远程仓库地址
4、git pull origin master:master
从远程分支拉取master分支并与本地master分支合并
5、git push -u origin master
提交本地分支到远程分支
一个完整的提交文件如下：
git add test.py
git commit -m '初始化git项目'
git push -u origin master