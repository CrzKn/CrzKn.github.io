---
title: "CentOS 部署 Tomcat"
date: 2022-03-22T16:38:04+08:00
tags: ["Linux", "运维"]
source: "https://blog.csdn.net/weixin_57504474/article/details/123656658"
---

#### 1.首先去tomcat官网上下载一个Linux的tomcat安装包

![](img-01.png)

 链接附上   [Apache Tomcat® - Welcome!](https://tomcat.apache.org/ "Apache Tomcat® - Welcome!")

#### 2.打开XShell，cd / 到自己的根目录，然后创建一个存放压缩包的文件夹

![](img-02.png)

#### 3.将本地的压缩包上传到服务器

先用yum下载Linux的上传下载功能

命令：yum -y install lrzsz

![](img-03.png)

 使用 rz 命令将压缩包上传到服务器

![](img-04.png)

![](img-05.png)

#### 4.解压tomcat压缩包

命令： tar -zxvf  压缩包名

也可以解压到其他目录：tar -zxvf 压缩包名  -C  路径

![](img-06.png)解压后进入apache-tomcat-8.5.77中 查看一下

![](img-07.png)

 5.启动tomcat

进入到apache-tomcat-8.5.77的bin目录下

![](img-08.png)

sh命令启动脚本

![](img-09.png)

![](img-10.png)

启动成功

然后在浏览器上输入我们云服务器的IP地址，后面加上 :8080,如：12.16.124:8080

![](img-11.png)

 如果无法访问记得在安全组中添加8080端口

完成

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/123656658)。
