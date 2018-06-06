Welcome to the iOS_Jenkins_Setting wiki!

************************************************************************
GitHub 上传Demo步骤：

1、	cd到你的本地项目根目录下，执行git命令
git init
2、	将项目的所有文件添加到仓库中
git  add  .
如果想添加某个特定的文件，只需把 . 换成特定的文件名即可
3、	将add 的文件commit 到仓库
git commit –m “注释语句”
4、	去github 上创建自己的Repository ，创建成功后复制链接
例如复制的为：https://github.com/LYJ0314/SGQRCodeTool
5、	重点：将本地的仓库关联到github上
git remote add origin https://github.com/LYJ0314/SGQRCodeTool
6、	上传本地代码
git push –u origin master

************************************************************************

