---
title: "Spring AOP"
date: 2022-02-06T23:04:39+08:00
tags: ["Spring", "AOP"]
source: "https://blog.csdn.net/weixin_57504474/article/details/122802669"
---

## 一、简介

在软件业，AOP为Aspect Oriented Programming的缩写，意为：面向切面编程，通过预编译方式和运行期间动态代理实现程序功能的统一维护的一种技术。AOP是OOP的延续，是软件开发中的一个热点，也是Spring框架中的一个重要内容，是函数式编程的一种衍生范型。利用AOP可以对业务逻辑的各个部分进行隔离，从而使得业务逻辑各部分之间的耦合度降低，提高程序的可重用性，同时提高了开发的效率。

二、适用场景

- 日志记录 & 日志框架
  - 入参打印
    - 用户、时间、那个方法、传了那些参数
  - 出参打印
    - 用户、时间、那个方法、返回那些内容
- 权限验证、登陆验证
- 全局异常处理
- 浏览记录
- ...

## 三、核心概念

**切面（Aspect）**

切面由切点和增强组成，它既包括了横切逻辑的定义，也包括了连接点的定义，SpringAOP就是将切面所定义的横切逻辑织入到切面所制定的连接点中。

**连接点（ Joinpoint）**

程序执行过程中的某一行为， 例如， MemberService .get 的调用或者MemberService .delete 抛出异常等行为。=> getUser

**切入点（Pointcut）**

匹配连接点的断言，在 AOP 中通知和一个切入点表达式关联。切面中的所有通知所关注的连接点，都由切入点表达式来决定。

**通知（Advice）**

“切面”对于某个“连接点”所产生的动作。其中，一个“切面”可以包含多个“Advice”。

**前置通知（Before Advice）**

在某连接点（JoinPoint）之前执行的通知，但这个通知不能阻止连接点前的执行。例如，TestAspect 中的 doBefore 方法。

**后置通知（After Advice）**

当某连接点退出的时候执行的通知（不论是正常返回还是异常退出）。

例如，ServiceAspect 中的 returnAfter 方法，所以 Teser 中调用 UserService.delete 抛出异常时，returnAfter 方法仍然执行。

**返回后通知（After Return Advice）**

在某连接点正常完成后执行的通知，不包括抛出异常的情况。

**环绕通知（Around Advice）【使用的最多的】**

包围一个连接点的通知，类似 Web 中 Servlet 规范中的 Filter 的 doFilter 方法。可 以在方法的调用前后完成自定义的行为， 也可以选择不执行。

例如，ServiceAspect 中的 around 方法。

**异常通知（After Throwing Advice）**

在 方 法 抛 出 异 常 退 出 时 执 行 的 通 知 。

**目标对象（Target Object）**

被一个或者多个切面所通知的对象。例如，AServcieImpl 和 BServiceImpl，当然在实际运行时，Spring AOP 采用代理实现，实际 AOP 操作的是 TargetObject 的代理对象。

**织入（Weaving）**

织入就是将增强添加到对目标类具体连接点上的过程。

织入是一个形象的说法，具体来说，就是生成代理对象并将切面内容融入到业务流程的过程。

**代理类（Proxy）**

 一个类被AOP织入增强后，就产生了一个代理类。

**集成**

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

## 四、Spring Aop实现

首先用@Asoect创建切面类（这里使用表达式定义切点）

```
@Slf4j
// 切面注解   => 声明是一个切面
@Aspect
// 声明是一个Bean组件
@Component
public class ExpressionAop {

    //定义切点，注解作为切入点
    @Pointcut("execution(public * com.qcby.demo.proxyaop.controller..*.*(..))")
    public void viewRecordsPoinCut() {

    }
  

    @Before("viewRecordsPoinCut()")
    public void before(JoinPoint joinPoint) throws Throwable {
        log.info("进入Before通知....");
    }

    @After("viewRecordsPoinCut()")
    public void after(JoinPoint joinPoint) throws Throwable {
        log.info("进入After通知....");
    }

    @AfterReturning("viewRecordsPoinCut()")
    public void afterReturning(JoinPoint joinPoint) throws Throwable {
        log.info("进入AfterReturning通知....");
    }

    @AfterThrowing("viewRecordsPoinCut()")
    public void afterThrowing(JoinPoint joinPoint) throws Throwable {
        log.info("进入AfterThrowing通知....");
    }

    @Around("viewRecordsPoinCut()")
    public Object around(ProceedingJoinPoint joinPoint) throws Throwable {
        log.info("进入Around通知....=>前置增强");
        /**
         * 进行业务操作
         */
        //从切面织入点处通过反射机制获取织入点处的方法
        MethodSignature signature = (MethodSignature) joinPoint.getSignature();
        //获取切入点所在的方法
        Method method = signature.getMethod();
        log.info("method-name:{}",method.getName());

        //获取切入点方法参数
        Object[] objects = joinPoint.getArgs();
        String[] paramNames =  signature.getParameterNames();
        Map<String,Object> map = new HashMap<>();
        for (int i =0;i<paramNames.length;i++){
            map.put(paramNames[i],objects[i]);
        }
        log.info("入参：{}",map);
        // 执行目标方法  获取返回值
        Object r = joinPoint.proceed();
        log.info("出参：{}",r);

        log.info("进入Around通知....=>后置增强=>出参：{}",r);

        return r;
    }

}
```

@Before： 标识一个前置增强方法，相当于BeforeAdvice的功能.  
@After： final增强，不管是抛出异常或者正常退出都会执行.  
@AfterReturning： 后置增强，似于AfterReturningAdvice, 方法正常退出时执行.  
@AfterThrowing： 异常抛出增强，相当于ThrowsAdvice.  
@Around： 环绕增强，相当于MethodInterceptor.

写一个测试类

```
@RestController
@RequestMapping("test")
@Slf4j
public class TestController {
    @RequestMapping
    public ResultJson view(Long id){
        log.info("===============>id:{}",id);
        return ResultJson.ok(id);
    }
}
```

运行  
![](img-01.png)

![](img-02.png)

经过调试可以看到参数列表和参数值都被装进了map中

![](img-03.png)

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/122802669)。
