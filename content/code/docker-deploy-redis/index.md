---
title: "Docker 部署 Redis"
date: 2023-06-28T17:46:50+08:00
tags: ["Docker", "Redis", "运维"]
source: "https://blog.csdn.net/weixin_57504474/article/details/131441809"
---

## 一、拉取镜像

```bash
docker search redis
```

![](img-01.png)

我部署的是redis6.0，使用docker pull 拉取镜像

```bash
docker pull redis:6.0
```

 拉取成功后使用docker image查看镜像

```bash
docker images | grep redis
```

![](img-02.png)

## 二、创建挂载目录

在 /opt 目录下创建redis的 conf 和 data 目录

```bash
sudo mkdir /opt/redis/conf
sudo mkdir /opt/reids/data
```

创建redis的配置文件redis.conf

```bash
#bind 127.0.0.1  
port 6379  
protected-mode no 
daemonize no 

databases 16 
requirepass xxx
```

这是我redis的配置文件，也可以使用weget去redis官网下载配置文件模版

```bash
wget http://download.redis.io/redis-stable/redis.conf
```

## 三、创建redis容器

```bash
docker run -d -p 16379:6379 --name redis \
-v /opt/redis/conf/redis.conf:/etc/redis/redis.conf \
-v /opt/redis/data/:/data \
redis:6.0 redis-server /etc/redis/redis.conf
```

启动完成后使用docker ps 查看容器

```bash
docker ps | grep redis
```

![](img-03.png)

## 四、测试

使用docker exec 命令进入到容器中

```bash
docker exec -it redis /bin/bash
```

 进入redis中

```bash
redis-cli
```

然后登陆

```bash
auth [Your Password]
```

![](img-04.png)

使用set命令进行简单测试

![](img-05.png)

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/131441809)。
