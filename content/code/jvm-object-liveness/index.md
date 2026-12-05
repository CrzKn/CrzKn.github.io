---
title: "对象已死？"
date: 2022-03-18T13:18:44+08:00
tags: ["JVM"]
source: "https://blog.csdn.net/weixin_57504474/article/details/123571335"
---

---

        在堆里存放着Java中几乎所有对象，垃圾回收器在对堆进行回收之前，会先判断堆中的对象哪些还活着，哪些已经死去（不可再被任何途径使用的对象）。

## 一、引用计数算法

在对象中添加一个计数器，每当有一个地方引用它时，计数器值就加一；当引用失效时，计数器值就减一；任何计数器值为零的对象就是不可再被只用的。

![](img-01.png)

当n的执指向为空时，取消对a的引用，计数器值变为0

![](img-02.png)

引用技术算法虽然占用了一些额外的内存空间来进行计数，但其原理简单，判定效率高，大多数情况下都是一个不错的算法。

## 二、可达性分析算法

        这个算法的思路就是通过一系列称为“CG Roots”的根对象作为起始节点集，从这些节点开始，根据引用关系向下搜索，搜索搜过的路程称为“引用链”，如果某个对象到CG Roots间没有任何引用链相连，或者用下图来说的话就是从CG Roots到这个对象不可达时，则此对象不可能再被使用。

![](img-03.png)

        在Java体系里，固定可作为 CG Roots的对象包括一下几种:

**·**在虚拟机栈（栈帧中的本地变量表）中引用的对象，譬如各个线程被调用的方法对战中使用到的参数、局部变量、临时变量等。

**·**   在方法区中类静态属性引用的对象，譬如Java类中的引用类型静态变量。

**·**   在方法区中常量引用的对象，譬如字符串常量池里的引用。

**·**   在本地方法栈中JNI引用的对象。

**·**Java虚拟机内部的引用，如基于基本类型对应的Class对象，一些常驻的异常对象等，还有系统类加载器。

**·**反应Java虚拟机内部情况的JMXBean、JVMTI中注册的回调、本地代码缓存等。

## 三、Java中的引用

        在JDK1.2版以后，Java对引用的概念进行了扩充，将引用分为强引用、软引用、弱引用和虚引用4种，这4种引用强 度依次逐渐减弱。

### 3.1强引用

        强引用是最传统的“引用”的定义，是指在程序代码之中普遍存在的引用赋值，即类似“Object obj=new Object()”这种引用关系。无论任何情况下，只要强引用关系还存在，垃圾收集器就永远不会回 收掉被引用的对象。

### 3.2软引用

        软引用是用来描述一些还有用，但非必须的对象。只被软引用关联着的对象，在系统将要发生内存溢出异常前，会把这些对象列进回收范围之中进行第二次回收，如果这次回收还没有足够的内存， 才会抛出内存溢出异常。在JDK 1.2版之后提供了SoftReference类来实现软引用。

```
public class SoftReference<T> extends Reference<T> {

    /**
     * Timestamp clock, updated by the garbage collector
     */
    static private long clock;

    /**
     * Timestamp updated by each invocation of the get method.  The VM may use
     * this field when selecting soft references to be cleared, but it is not
     * required to do so.
     */
    private long timestamp;

    /**
     * Creates a new soft reference that refers to the given object.  The new
     * reference is not registered with any queue.
     *
     * @param referent object the new soft reference will refer to
     */
    public SoftReference(T referent) {
        super(referent);
        this.timestamp = clock;
    }

    /**
     * Creates a new soft reference that refers to the given object and is
     * registered with the given queue.
     *
     * @param referent object the new soft reference will refer to
     * @param q the queue with which the reference is to be registered,
     *          or <tt>null</tt> if registration is not required
     *
     */
    public SoftReference(T referent, ReferenceQueue<? super T> q) {
        super(referent, q);
        this.timestamp = clock;
    }

    /**
     * Returns this reference object's referent.  If this reference object has
     * been cleared, either by the program or by the garbage collector, then
     * this method returns <code>null</code>.
     *
     * @return   The object to which this reference refers, or
     *           <code>null</code> if this reference object has been cleared
     */
    public T get() {
        T o = super.get();
        if (o != null && this.timestamp != clock)
            this.timestamp = clock;
        return o;
    }

}
```

可以看到源码中提供了一个get方法，来获取对象属性

```
public class testReference {
    public static void main(String[] args) {
        SoftReference<String> st = new SoftReference<>(new String("软引用"));
        System.out.println(st.get());
        //此时内存没有溢出，对st进行回收
        System.gc();
        System.out.println(st.get());
    }
}
```

![](img-04.png)

回收失败

### 3.3弱引用

        弱引用也是用来描述那些非必须对象，但是它的强度比软引用更弱一些，被弱引用关联的对象只 能生存到下一次垃圾收集发生为止。当垃圾收集器开始工作，无论当前内存是否足够，都会回收掉只被弱引用关联的对象。在JDK 1.2版之后提供了WeakReference类来实现弱引用。

```
public class testReference {
    public static void main(String[] args) {
        WeakReference<String> st = new WeakReference<>(new String("弱引用"));
        System.out.println(st.get());
        //对st进行回收
        System.gc();
        System.out.println(st.get());
    }
}
```

![](img-05.png) 回收成功

### 3.4虚引用

        虚引用也称为“幽灵引用”或者“幻影引用”，它是最弱的一种引用关系。一个对象是否有虚引用的 存在，完全不会对其生存时间构成影响，也无法通过虚引用来取得一个对象实例。为一个对象设置虚 引用关联的唯一目的只是为了能在这个对象被收集器回收时收到一个系统通知。在JDK 1.2版之后提供 了PhantomReference类来实现虚引用。

## 四、生存还是死亡

        要真正宣告一个对象死亡，至少要经历两次标记过程：如果对象在进行可达性分析后发现没 有与GC Roots相连接的引用链，那它将会被第一次标记，随后进行一次筛选，筛选的条件是此对象是 否有必要执行finalize()方法。假如对象没有覆盖finalize()方法，或者finalize()方法已经被虚拟机调用 过，那么虚拟机将这两种情况都视为“没有必要执行”。

        当对象变成(GC Roots)不可达时，GC会判断该对象是否覆盖了finalize方法，若未覆盖，则直接将其回收。否则，若对象未执行过finalize方法，将其放入F-Queue队列，由一低优先级线程执行该队列中对象的finalize方法。执行finalize方法完毕后，GC会再次判断该对象是否可达，若不可达，则进行回收，否则，对象“复活”。

下面演示一个对象自救的过程:

```
/**
 * 此代码演示了两点：
 * 1.对象可以在被GC时自我拯救。
 * 2.这种自救的机会只有一次，因为一个对象的finalize()方法最多只会被系统自动调用一次
 * @author zzm
 */
 class FinalizeEscapeGC {
    public static FinalizeEscapeGC SAVE_HOOK = null;
    public void isAlive() {
        System.out.println("yes, i am still alive :)");
    }
    @Override
    protected void finalize() throws Throwable {
        super.finalize();
        System.out.println("finalize method executed!");
        FinalizeEscapeGC.SAVE_HOOK = this;
    }
    public static void main(String[] args) throws Throwable {
        SAVE_HOOK = new FinalizeEscapeGC();
//对象第一次成功拯救自己
        SAVE_HOOK = null;
        System.gc();
// 因为Finalizer方法优先级很低，暂停0.5秒，以等待它
        Thread.sleep(500);
        if (SAVE_HOOK != null) {
            SAVE_HOOK.isAlive();
        } else {
            System.out.println("no, i am dead :(");
        }
// 下面这段代码与上面的完全相同，但是这次自救却失败了
        SAVE_HOOK = null;
        System.gc();
// 因为Finalizer方法优先级很低，暂停0.5秒，以等待它
        Thread.sleep(500);
        if (SAVE_HOOK != null) {
            SAVE_HOOK.isAlive();
        } else {
            System.out.println("no, i am dead :(");
            System.out.println("2");
        }
    }
}
```

![](img-06.png)

从结果看出，对象第一次自救成功，第二次失败，原因是一个对象的 finalize（）方法最多只会被系统调用一次

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/123571335)。
