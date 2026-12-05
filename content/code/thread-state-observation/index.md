---
title: "线程状态观测"
date: 2022-04-04T14:42:16+08:00
tags: ["并发编程", "java"]
source: "https://blog.csdn.net/weixin_57504474/article/details/123953237"
---

## 一、线程状态

![](img-01.png)

Java线程在运行生命周期中可能处于一下六种状态，在给定的一个时刻，线程只能处于其中一种状态

|  |  |
| --- | --- |
| 状态名称 | 说明 |
| NEW | 初始状态，线程被构建，但是还没有调用start（）方法 |
| RUNNABLE | 运行状态，java线程将操作系统中的就绪和运行两种状态统称作“运行中” |
| BLOCKED | 阻塞状态，表示线程阻塞于锁 |
| WAITING | 等待状态，表示线程进入等待状态，进入该状态表示当前线程需要等待其他线程做出一些特定动作（通知或中断） |
| TIME_WAITING | 超时等待状态，该状态不同于WAITING，它是可以在指定时间自行返回的 |
| TERMINATED | 终止状态，表示当前线程已经执行完毕 |

![](img-02.png)

注意：一旦线程死亡，就不能再次启动，线程只能启动一次

## 二、代码观测

```
public class TestState {
    public static void main(String[] args) throws InterruptedException {
        Thread thread = new Thread(() ->{
            for (int i = 0; i < 5; i++) {
                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
            System.out.println("......");
        });

        System.out.println(thread.getState());//NEW
        //启动线程
        thread.start();
        System.out.println(thread.getState());//RUN
        //只要线程不停止，就一直输出状态
        while (thread.getState() != Thread.State.TERMINATED){
            Thread.sleep(100);
            System.out.println(thread.getState());
        }
    }
}
```

![](img-03.gif)

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/123953237)。
