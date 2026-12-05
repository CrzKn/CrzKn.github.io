---
title: "守护线程（Daemon）"
date: 2022-04-10T10:17:40+08:00
tags: ["并发编程", "java"]
source: "https://blog.csdn.net/weixin_57504474/article/details/124073663"
---

- 线程分为用户线程和守护线程
- 虚拟机必须确保用户执行完毕
- 虚拟机不用等待守护线程执行完毕
- 如，后台记录操作日志，监控内存，垃圾回收等

```
public class TestDaemon {
    public static void main(String[] args) {
        God god = new God();
        You you = new You();
        Thread thread = new Thread(god);
        thread.setDaemon(true);//默认fasle，为用户线程
        thread.start();
        new Thread(you).start();
    }

}
//守护线程
class God implements Runnable{
    @Override
    public void run() {
        while (true){
            System.out.println("线程守护你");
        }
    }
}
//用户线程
class You implements Runnable{
    @Override
    public void run() {
        for (int i = 0; i < 365; i++) {
            System.out.println("你的线程开心的执行");
        }
        System.out.println("你的线程没了");
    }
}
```

![](img-01.png)

 从运行结果可以看到，用户线程已经执行完毕，守护线程孩还在执行

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/124073663)。
