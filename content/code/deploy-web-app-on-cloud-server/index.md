---
title: "云服务器部署 Web 项目"
date: 2022-03-22T20:52:41+08:00
tags: ["运维", "Linux"]
source: "https://blog.csdn.net/weixin_57504474/article/details/123668788"
---

## 一、前言

首先我们的服务器里需要有tomcat，没安装过的小伙伴需要先在服务器上安装一下tomcat

仙人指路：[CentOS部署tomcat_crazyK.的博客-CSDN博客](https://blog.csdn.net/weixin_57504474/article/details/123656658?spm=1001.2014.3001.5501 "CentOS部署tomcat_crazyK.的博客-CSDN博客")

## 二、进行部署

1.进入到tomcat/apache-tomcat-8.5.77/webapps/ROOT目录下

![](img-01.png)

在浏览器中输入我们的服务器IP地址加 :8080 进行访问，我们访问的其实是/apache-tomcat-8.5.77/webapps/ROOT目录下的index.jsp文件

![](img-02.png)

2.将自己的网页复制到/apache-tomcat-8.5.77/webapps/ROOT目录下

然后将index.jsp文件用mv命令重命名

![](img-03.png)

 再将我们自己的网页改为index.html

![](img-04.png)

 在在浏览器中输入我们的服务器IP地址加 :8080 进行访问

![](img-05.png)

 被我们改为index.jsp.bak的tomcat网页同样可以访问

![](img-06.png)

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/123668788)。
