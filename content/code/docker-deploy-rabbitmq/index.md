---
title: "Docker 部署 RabbitMQ"
date: 2023-06-29T16:43:59+08:00
tags: ["Docker", "消息队列", "运维"]
source: "https://blog.csdn.net/weixin_57504474/article/details/131459327"
---

## 拉取镜像

我部署的是3.8版本的

```bash
docker pull rabbitmq:3.8
```

## 启动容器

```bash
docker run -d --hostname my-rabbit --name rabbitmq --restart always -e RABBITMQ_DEFAULT_USER=admin -e RABBITMQ_DEFAULT_PASS=admin -p 15672:15672 -p 5672:5672 --privileged=true rabbitmq:3.8
```

启动后查看容器状态

```bash
docker ps -a | grep rabbitmq
```

![](img-01.png)

## 进入容器

```bash
docker exec -it rabbitmq bash
```

## 安装rabbitmq管理页面

该命令需要在rabbitmq容器中执行

```bash
rabbitmq-plugins  enable  rabbitmq_management
```

exit退出容器

访问 ip地址+端口 进入rabbitmq管理页面 eg:localhost:15672

![](img-02.png)

## 管理页面视图不显示问题

进入rabbitmq容器中

```bash
docker exec -it rabbitmq bash
```

 切换目录

```bash
cd /etc/rabbitmq/conf.d/
```

修改 management_agent.disable_metrics_collector = false

```bash
echo management_agent.disable_metrics_collector = false > management_agent.disable_metrics_collector.conf
```

exit退出容器

重启容器

```bash
docker restart rabbitmq
```

![](img-03.png)

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/131459327)。
