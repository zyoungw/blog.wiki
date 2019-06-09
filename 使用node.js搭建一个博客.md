《Node.js实战》 电子工业出版社

1 在bash环境运行
DEBUG=blog node ./bin/www
或
npm start

2 安装momgodb,并且在系统环境配置环境变量

3 在mongodb文件夹下，新建blog文件夹，作为博客内容的存储目录

4 进入到mongodb/bin目录，运行
mongod --dbpath ../blog/

从而启动数据库

5 可以全局安装supervisor模块。从而，每当我们保存修改的文件时，supervisor都会自动帮我们重启应用。
npm i -g supervisor
运行：
supervisor app

6 使用Robomongo

Robomongo 是一个基于shell的跨平台开源MongoDB管理工具。提供语法高亮、自动完成、差别视图等。
下载安装后，运行blog。
初次打开Robomongo, 单击create按钮创建一个名为blog（自定义名字）的数据库链接（默认监听 localhost:27017），单击connect按钮就连接到数据库了。

7 使用markdown


