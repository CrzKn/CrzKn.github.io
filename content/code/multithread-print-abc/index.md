---
title: "多线程交替打印 ABC"
date: 2023-06-29T11:09:55+08:00
tags: ["并发编程", "java"]
source: "https://blog.csdn.net/weixin_57504474/article/details/131452410"
---

常见题型多线程交替打印，持续更新

## ReentrantLock + 变量

```java
public class PrintABC {
    private final static Lock lock = new ReentrantLock();
    private static int state = 1;
    public static void main(String[] args) {
        for (int i = 0; i < 10; i++) {
            new Thread(()->{printA();},"1").start();
            new Thread(()->{printB();},"2").start();
            new Thread(()->{printC();},"3").start();
        }
    }
    
    public static void printA(){
        try {
            lock.lock();
            while (state == 1){
                System.out.println(Thread.currentThread().getName() + "A");
                state++;
            }
        }catch (Exception e){
            e.printStackTrace();
        }finally {
            lock.unlock();
        }
    }

    public static void printB(){
        try {
            lock.lock();
            while (state == 2){
                System.out.println(Thread.currentThread().getName() + "B");
                state++;
            }
        }catch (Exception e){
            e.printStackTrace();
        }finally {
            lock.unlock();
        }
    }

    public static void printC(){
        try {
            lock.lock();
            while (state == 3){
                System.out.println(Thread.currentThread().getName() + "C");
                state = 1;
            }
        }catch (Exception e){
            e.printStackTrace();
        }finally {
            lock.unlock();
        }
    }
}
```

## 类锁

```java
public class PrintABC2 {
    public static void main(String[] args) {
        for (int i = 0; i < 10; i++) {
            new Thread(()->{printA();},"1").start();
            new Thread(()->{printB();},"2").start();
            new Thread(()->{printC();},"3").start();
        }
    }

    public static void printA(){
        synchronized (PrintABC2.class){
            System.out.println(Thread.currentThread().getName() + "A");
        }
    }
    public static void printB(){
        synchronized (PrintABC2.class){
            System.out.println(Thread.currentThread().getName() + "B");
        }
    }
    public static void printC(){
        synchronized (PrintABC2.class){
            System.out.println(Thread.currentThread().getName() + "C");
        }
    }
}
```

## ReentrantLock +  Condition

```java
public class PrintABC3 {
    private static int state = 1;
    private static Lock lock = new ReentrantLock();
    private static Condition condition1 = lock.newCondition();
    private static Condition condition2 = lock.newCondition();
    private static Condition condition3 = lock.newCondition();
    public static void main(String[] args) {
        for (int i = 0; i < 10; i++) {
            new Thread(()->{printA();},"1").start();
            new Thread(()->{printB();},"2").start();
            new Thread(()->{printC();},"3").start();
        }
    }

    public static void printA(){
        lock.lock();
        try {
            while (state != 1){
                condition1.await();
            }
            System.out.println(Thread.currentThread().getName() + "A");
            state = 2;
            condition2.signal();
        }catch (Exception e){
            e.printStackTrace();
        }finally {
           lock.unlock();
        }
    }

    public static void printB(){
        lock.lock();
        try {
            while (state != 2){
                condition2.await();
            }
            System.out.println(Thread.currentThread().getName() + "B");
            state = 3;
            condition3.signal();
        }catch (Exception e){
            e.printStackTrace();
        }finally {
            lock.unlock();
        }
    }

    public static void printC(){
        lock.lock();
        try {
            while (state != 3){
                condition3.await();
            }
            System.out.println(Thread.currentThread().getName() + "C");
            state = 1;
            condition1.signal();
        }catch (Exception e){
            e.printStackTrace();
        }finally {
            lock.unlock();
        }
    }
}
```

##

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/131452410)。
