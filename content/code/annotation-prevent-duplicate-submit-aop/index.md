---
title: "注解实现防止重复提交（AOP）"
date: 2023-06-28T17:27:07+08:00
tags: ["注解", "AOP", "Spring Boot", "Redis"]
source: "https://blog.csdn.net/weixin_57504474/article/details/131440048"
---

## 一、前言

书接上回，上次实现了springboot整合redis，在使用过程中就避免不了重复提交的场景。[springboot整合redis_crazyK.的博客-CSDN博客](https://blog.csdn.net/weixin_57504474/article/details/131437643?spm=1001.2014.3001.5501 "springboot整合redis_crazyK.的博客-CSDN博客")

重复提交的场景：

- 用于用户误操作，多次点击表单提交按钮
- 由于网速等原因造成页面卡顿，用户重复刷新提交页面
- 恶用户如利用postman等工具重复恶意提交表单

为了防止以上情况的出现需要自定义一个注解来完成防止重复提交操作

## 二、实现

1.创建一个注解

```java
/**
 * 自定义注解防止表单重复提交
 */
@Documented
@Target({ElementType.TYPE,ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
public @interface NoRepeatSubmit {
    int lockTime() default 5;
}
```

注解参数不懂的小伙伴可以移步这篇文章:[java自定义注解_crazyK.的博客-CSDN博客](https://blog.csdn.net/weixin_57504474/article/details/124035256 "java自定义注解_crazyK.的博客-CSDN博客")

2.创建Http请求工具类，用于在切面时获取token使用

```java
public class HttpContextUtils {
    public static HttpServletRequest httpServletRequest(){
        return ((ServletRequestAttributes) Objects.requireNonNull(RequestContextHolder.getRequestAttributes())).getRequest();
    }
}
```

3.项目中加入SpringAop依赖

```XML
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-aop</artifactId>
        </dependency>
```

4.创建切面，将切点注册为自定义的注解，唯一表示采用接口url+token的形式，户每发起第一次添加请求，会经过界面，在切面获取信息后组装起来存入Redis，当用户后续发起请求时，首先判断Redis中是否缓存了这个key，如果缓存了，则证明已经提交，于是反馈给前端，如果不存在，证明没有提交，则存入Redis。

```java
@Component
@Aspect
public class NoRepeatSubmitAspect {
    @Autowired
    private RedisTemplate<String,Object> redisTemplate;

    @Pointcut("@annotation(repeatSubmit)")
    public void pointcutNoRepeat(NoRepeatSubmit repeatSubmit){};
    @Around("pointcutNoRepeat(noRepeatSubmit)")
    public Object doNoRepeat(ProceedingJoinPoint point, NoRepeatSubmit noRepeatSubmit) throws Throwable {
        int i=noRepeatSubmit.lockTime();
        HttpServletRequest httpServletRequest = HttpContextUtils.httpServletRequest();
        String token = httpServletRequest.getHeader("token");
        String url = httpServletRequest.getRequestURL().toString();
        String sign = url+"/"+token;
        Boolean key=redisTemplate.hasKey(sign);
        if (key){
            throw new Exception("请勿重复提交");
        }
        redisTemplate.opsForValue().set(sign,sign,i, TimeUnit.SECONDS);
        return  point.proceed();
    }
}
```

## 三、测试

将我们自定义的注解加到对应方法上

![](img-01.png)

先向redis中插入一条key为crazyk，value为csdn的数据

![](img-02.png)

![](img-03.png)

提交成功，然后在向redis中存入相同的数据后端会抛出我们在切面自定义的异常

![](img-04.png)

代码已同步至Gitee：[RedisBoot: springboot集成redis](https://gitee.com/kan-peizhen_admin_admin/redis-boot.git "RedisBoot: springboot集成redis")

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/131440048)。
