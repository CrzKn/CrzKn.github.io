---
title: "类加载器"
date: 2022-03-20T20:42:32+08:00
tags: ["JVM"]
source: "https://blog.csdn.net/weixin_57504474/article/details/123619931"
---

---

## 一、类加载器

#### **类加载器的作用**：

简单得说类加载器就是用于实现类的加载动作。

绝大多数Java程序都会使用到以下3个系统提供的类加载器来进行加载。

#### **1**.**启动类加载器**

        这个类加载器负责加载存放在 \lib目录，或者被-Xbootclasspath参数所指定的路径中存放的，而且是Java虚拟机能够 识别的类库加载到虚拟机的内存中。启动类加载器无法被Java程序直接引用，用户在编写自定义类加载器时， 如果需要把加载请求委派给引导类加载器去处理，那直接使用null代替即可。

![](img-01.png)

#### **2.扩展类加载器**

这个类加载器是在类sun.misc.Launcher$ExtClassLoader 中以Java代码的形式实现的。它负责加载\lib\ext目录中，或者被java.ext.dirs系统变量所 指定的路径中所有的类库。

![](img-02.png)

#### **3.应用程序类加载器**

这个类加载器由 sun.misc.Launcher$AppClassLoader来实现。由于应用程序类加载器是ClassLoader类中的getSystem-ClassLoader()方法的返回值，所以有些场合中也称它为“系统类加载器”。它负责加载用户类路径上所有的类库，开发者同样可以直接在代码中使用这个类加载器。如果应用程序中没有 自定义过自己的类加载器，一般情况下这个就是程序中默认的类加载器。

## 二、操作实例

假如有一个Cat类，然后在Cat类中new三个Cat的对象，下图展示Cat类通过类加载器加载的图示。

![](img-03.png)

然后我们打印一下三个cat对象的hashcode()

```
public class Cat {
    public static void main(String[] args) {
        Cat cat1 = new Cat();
        Cat cat2 = new Cat();
        Cat cat3 = new Cat();

        System.out.println(cat1.hashCode());
        System.out.println(cat2.hashCode());
        System.out.println(cat3.hashCode());
    }
}
```

![](img-04.png)

        这是因为new 的Cat对象是在堆里分别开辟了三个内存空间，所以三个对象的地址不同

然后用反射获取一下三个cat对象的类信息

```
public class Cat {
    public static void main(String[] args) {
        Cat cat1 = new Cat();
        Cat cat2 = new Cat();
        Cat cat3 = new Cat();

        System.out.println(cat1.hashCode());
        System.out.println(cat2.hashCode());
        System.out.println(cat3.hashCode());

        Class<? extends Cat> aClass1 = cat1.getClass();
        Class<? extends Cat> aClass2 = cat1.getClass();
        Class<? extends Cat> aClass3 = cat1.getClass();

        System.out.println(aClass1.hashCode());
        System.out.println(aClass2.hashCode());
        System.out.println(aClass3.hashCode());
    }
}
```

![](img-05.png)

三个对象的类信息地址相同是因为我们new的这三个对象本质上就是下图的Cat类

![](img-06.png)

         Java为我们提供了一个ClassLoader类，就是类加载器，我们可以通过getClassLoader()方法来查看加载类的类加载器。

```
//此实例中仅需要一个对象即可
public class Cat {
    public static void main(String[] args) {
        Cat cat1 = new Cat();
        
        Class<? extends Cat> aClass1 = cat1.getClass();
        
        ClassLoader classLoader = aClass1.getClassLoader();
        System.out.println(classLoader);
        System.out.println(classLoader.getParent());
        System.out.println(classLoader.getParent().getParent());
    }
}
```

![](img-07.png)

         其中AppClassLoader是应用类加载器；ExtClassLoader是扩展类加载器；而第三行打印的启动类加载器为空。

        为空无非就是两种情况，一是不存在，另一种是java程序获取不到。肯定不可能是第一种不存在的情况，rt.jar在lib目录里，那就是获取不到了，是因为java底层是由C/C++写的，所以java程序无法获取。

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/123619931)。
