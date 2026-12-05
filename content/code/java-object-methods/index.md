---
title: "Object 类中常用方法"
date: 2022-05-01T15:45:50+08:00
tags: ["java"]
source: "https://blog.csdn.net/weixin_57504474/article/details/124527881"
---

| 方法 | 描述 |
| --- | --- |
| toString() | 返回该对象的字符串表示 |
| hashcode() | native方法，用于返回对象的哈希吗，主要使用在哈希表中，比如jdk中的 HashMap |
| equals() | 判断这两个对象是否是相同的 |
| getClass() | 返回此 Object 的运行时类 |
| `finalize()` | 当垃圾收集确定不再有对该对象的引用时，垃圾收集器在对象上调用该对象。 |
| `notify()` | 唤醒正在等待对象监视器的单个线程。 |
| `notifyAll()` | 唤醒正在等待对象监视器的所有线程。 |
| clone() | 创建并返回此对象的副本。 |
| wait() | 导致当前线程等待，直到另一个线程调用该对象的 [`notify()`](https://docs.oracle.com/en/java/javase/8/docs/api/java/lang/Object.html#notify--)方法或 [`notifyAll()`](https://docs.oracle.com/en/java/javase/8/docs/api/java/lang/Object.html#notifyAll--)方法。 |
| `wait(long timeout)` | 导致当前线程等待，直到另一个线程调用 [`notify()`](https://docs.oracle.com/en/java/javase/8/docs/api/java/lang/Object.html#notify--)方法或该对象的 [`notifyAll()`](https://docs.oracle.com/en/java/javase/8/docs/api/java/lang/Object.html#notifyAll--)方法，或者指定的时间已过。 |
| `wait(long timeout, int nanos)` | 导致当前线程等待，直到另一个线程调用该对象的 [`notify()`](https://docs.oracle.com/en/java/javase/8/docs/api/java/lang/Object.html#notify--)方法或 [`notifyAll()`](https://docs.oracle.com/en/java/javase/8/docs/api/java/lang/Object.html#notifyAll--)方法，或者某些其他线程中断当前线程，或一定量的实时时间。 |

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/124527881)。
