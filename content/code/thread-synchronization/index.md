---
title: "线程同步机制"
date: 2022-04-10T12:18:01+08:00
tags: ["并发编程", "java"]
source: "https://blog.csdn.net/weixin_57504474/article/details/124073854"
---

---

## 一、线程同步机制

- 处理多线程问题时，多个线程访问同一个对象，并且某些线程还想修改这个对象。这时需要线程同步，线程同步是一种等待机制，多个县农村需要同时访问此对象的线程进入这个对象的等待池形成队列，等待前面线程使用完毕，下一个线程再使用
- 解决方法：队列和锁 保证线程同步的安全性
- 由于同一进程的多个线程共享一块存储空间，在带来方便的同时，也带来了访问冲突问题，为了保证数据在方法中被访问时的正确性，在访问时加锁机制synchronized，当一个线程获取到对象的排他锁，独占资源，其他线程必须等待，使用后释放锁即可，存在以下问题

  - 一个线程持有锁会导致其他所有需要此锁等待线程挂起
  - 在多线程竞争下，加锁，释放锁会导致比较多的上下文切换和调度延时，引起性能问题
  - 如果一个优先级高的线程等待一个优先级低的线程释放锁会导致优先级倒置，引起性能问题

## 二、同步方法

- 我们可以通过private关键字来保证数据对象只能被方法访问，所以只需要针对方法提出一套机制，就是synchronized关键字，包括两种用法：synchronized方法和synchronized块

  - 同步方法

    ```
    public synchronized void method(int args){}
    ```
- synchronized方法控制对“对象”的访问，每个对象对应一把锁，每个synchronized放啊都必须获得调用该方法的对象的锁才能执行，否则线程会阻塞，方法一旦执行，就独占该锁，知道方法返回后才释放锁，后面被阻塞的线才能获得这个锁，继续执行

  - 缺陷：若将一个大的方法申明为synchronized将会影响效率

**用同步方法将不安全样例改进**

**样例见**[两个线程不安全样例_crazyK.的博客-CSDN博客](https://blog.csdn.net/weixin_57504474/article/details/124074230?spm=1001.2014.3001.5501 "两个线程不安全样例_crazyK.的博客-CSDN博客")

```
public class UnSafeBuyTicket {
    public static void main(String[] args) {
        BuyTicket buyTicket = new BuyTicket();
        new Thread(buyTicket,"我").start();
        new Thread(buyTicket,"你们").start();
        new Thread(buyTicket,"黄牛党").start();
    }
}
class BuyTicket implements Runnable{
    //票
    private int ticket = 10;
    boolean flag = true;
    @SneakyThrows
    @Override
    public void run() {
        while (flag){
            //在这里让线程休眠是因为sleep方法不会释放锁，如果不改变sleep方法的位置,会出现一个人把所有票都买完的情况
            Thread.sleep(100);
            buy();
        }
    }
    //买票,synchronized同步方法
    private synchronized void buy() throws InterruptedException {
        if (ticket <= 0){
            flag = false;
            return;
        }
        System.out.println(Thread.currentThread().getName()+"拿到"+ticket--);
    }
}
```

## ![](img-01.png)

## 三、同步块

- 同步块

  ```
  synchronized (Obj){}
  ```
- Obj称之为同步监视器

  - Obj可以说任何对象，但是推荐使用共享资源作为同步监视器
  - 同步方法中无需指定同步监视器，因为同步方法的同步监视器就是this，就是这个对象本身，或者是calss
- 同步监视器的执行过程

  - 第一个线程访问，锁定同步监视器，执行其中代码
  - 第二个线程访问，发现同步监视器被锁定，无法访问
  - 第一个线程访问完毕，介绍同步监视器
  - 第二个线程访问，发现同步监视器还没有锁，然后锁定并访问

**用同步方法将不安全样例改进**

**样例见**[两个线程不安全样例_crazyK.的博客-CSDN博客](https://blog.csdn.net/weixin_57504474/article/details/124074230?spm=1001.2014.3001.5501 "两个线程不安全样例_crazyK.的博客-CSDN博客")

```
public class UnSafeBank {
    public static void main(String[] args) {
        Account account = new Account(100,"信用卡");
        Bank you = new Bank(account,50,"你");
        Bank me = new Bank(account,100,"我");
        you.start();
        me.start();
    }
}
//账户
class Account{
    int money;
    String name;

    public Account(int money, String name) {
        this.money = money;
        this.name = name;
    }
}
//银行
class Bank extends Thread{
    //账户
    Account account;
    //取了多少钱
    int drawMoney;
    //现在手里有多少钱
    int nowMoney;

    public Bank(Account account, int drawMoney, String name) {
        super(name);
        this.account = account;
        this.drawMoney = drawMoney;
    }
    //取钱
    @SneakyThrows
    public void run(){
        synchronized (account){
            //判断有没有钱
            if (account.money - drawMoney < 0){
                System.out.println(Thread.currentThread().getName()+"：您的余额不足！");
                return;
            }
            Thread.sleep(1000);
            //银行卡内余额  = 余额 - 取出的钱
            account.money = account.money - drawMoney;
            //用户手里的钱
            nowMoney = nowMoney + drawMoney;
            System.out.println(account.name+"余额为："+account.money);
            System.out.println(this.getName()+"手里的钱"+nowMoney);
        }
    }
}
```

![](img-02.png)

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/124073854)。
