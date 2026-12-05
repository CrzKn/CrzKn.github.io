---
title: "String、StringBuilder（非线程安全）与 StringBuffer（线程安全）"
date: 2021-12-30T23:52:06+08:00
tags: ["java"]
source: "https://blog.csdn.net/weixin_57504474/article/details/122247418"
---

## 一、String

        String是java字符串常量。

String类是不可变类，一旦创建就不可更改，平时我们对其进行的赋值操作实际上是字符串拼接和内存指向的改变

如：

```
String n = "aaa";
n = "bbb";
System.out.println(n);
//打印出来的n为bbb
```

我们在进行对n赋值的时候，实际上是创建了一个bbb的新String对象，将地址指向了它

```
String str = "hello";
str = str +"world";
System.out.println(str);
// 打印出来的n为helloworld
```

![](img-01.png)

上面两种情况的操作都开辟了新的内存空间，生成了新的Spring对象，然后将地址指向新的Spring对象，这样不仅效率低下，而且浪费内存空间。为了避免这种情况，就需要用到Java的另外两个操作字符串的类：StringBuffer类和StringBuild类

## **二、StringBuffer 和 StringBuilder**

**StringBuffer 字符串变量（线程安全）  
StringBuilder 字符串变量（非线程安全）**

和 String 类不同的是，StringBuffer 和 StringBuilder 类的对象能够被多次的修改，并且不产生新的未使用对象。

由于 StringBuilder 比StringBuffer 有速度优势，大多数情况下建议使用 StringBuilder 类。但是在程序要求线程安全的情况下，则必须使用 StringBuffer 类。

## 三、区别

1.String：不可变字符串

  StringBulider：可变字符串，效率高，非线程安全

  StringBuffer：可变字符串，效率低，线程安全

2.运行速度：

StringBuilder > StringBuffer > String

3.适用场景：

        String：适用于少量的字符串操作的情况

        StringBuilder：适用于单线程下在字符缓冲区进行大量操作的情况

        StringBuffer：适用多线程下在字符缓冲区进行大量操作的情况

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/122247418)。
