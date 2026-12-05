---
title: "docker-compose 安装部署"
date: 2022-12-19T18:30:30+08:00
tags: ["Docker", "运维"]
source: "https://blog.csdn.net/weixin_57504474/article/details/128376088"
---

## 一、前言

        docker compose 给容器做单机编排的。Docker-Compose项目是Docker官方的开源项目，负责实现对Docker容器集群的快速编排。

      docker compose是docker的独立产品，因此安装docker compose之前需要安装docker，[Centos部署Docker_crazyK.的博客-CSDN博客_centos部署docker](https://blog.csdn.net/weixin_57504474/article/details/126619471 "Centos部署Docker_crazyK.的博客-CSDN博客_centos部署docker")

## 二、安装

 首先下载docker compose的安装包，有以下两种方式：

1.从github上下载docker compose的二进制文件安装

```bash
sudo curl -L https://github.com/docker/compose/releases/download/1.16.1/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
```

2.去官网下载安装包后上传

![](img-01.png)

将下载好的安装包上传至服务器

把下载好的安装包重命名

```bash
mv docker-compose-linux-x86_64 docker-compose
```

给docker-compose 添加可执行权限

```bash
chmod 777 docker-compose
```

![](img-02.png)

将docker-compsoe移动至/usr/bin下，切记！一定要执行这一步，本人在这里踩了好几次坑

```bash
mv docker-compose /usr/bin/
```

 使用docker compose -v 查看版本

```bash
docker-compose -v
```

![](img-03.png)

至此docker compose 安装完成

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/128376088)。
