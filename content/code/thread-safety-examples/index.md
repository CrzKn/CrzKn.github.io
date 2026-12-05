---
title: "两个线程不安全样例"
date: 2022-04-10T12:00:35+08:00
tags: ["并发编程", "java"]
source: "https://blog.csdn.net/weixin_57504474/article/details/124074230"
---

## 一、模拟买票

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
            buy();
        }
    }
    //买票
    private void buy() throws InterruptedException {
        if (ticket <= 0){
            flag = false;
            return;
        }
        Thread.sleep(1000);
        System.out.println(Thread.currentThread().getName()+"拿到"+ticket--);
    }
}
```

![](img-01.png)

## 二、模拟银行取钱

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
```

![](img-02.png)

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/124074230)。
