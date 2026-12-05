---
title: "注解防止重复提交（拦截器）"
date: 2023-06-29T10:44:46+08:00
tags: ["注解", "Spring Boot", "Redis"]
source: "https://blog.csdn.net/weixin_57504474/article/details/131451437"
---

## 一、前言

        上次使用了Spring Aop + 自定义注解实现了Redis防止重复提交的操作，这次换一种方式，防止重复提交的逻辑是相同的，还是采用 用户token + 接口url 进行唯一表示[注解实现防止重复提交(Aop)_crazyK.的博客-CSDN博客](https://blog.csdn.net/weixin_57504474/article/details/131440048 "注解实现防止重复提交(Aop)_crazyK.的博客-CSDN博客")

## 二、实现

### 创建注解

首先创建一个防止重复提交的注解

```java
@Documented
@Target({ElementType.TYPE,ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
public @interface NoRepeatSubmit2 {
    int lockTime() default 5;
}
```

注解参数不懂的小伙伴可以移步这篇文章:[java自定义注解_crazyK.的博客-CSDN博客](https://blog.csdn.net/weixin_57504474/article/details/124035256 "java自定义注解_crazyK.的博客-CSDN博客")

### 创建拦截器

这里主要是继承 HandlerInterceptorAdapter 重写它的 preHandle 方法，通过反射在方法和类上寻找注解，然后进行防止重复提交的逻辑

```java
@Component
public class SubmitInterceptor extends HandlerInterceptorAdapter {

    @Autowired
    private RedisTemplate<String,Object> redisTemplate;

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response,
                             Object handler)throws Exception{
        HandlerMethod handlerMethod = (HandlerMethod) handler;

        //通过反射在方法上寻找注解
        NoRepeatSubmit2 permission = handlerMethod.getMethodAnnotation(NoRepeatSubmit2.class);
        if (permission == null){
            //方法不存在则在类上寻找注解
            permission = handlerMethod.getBeanType().getAnnotation(NoRepeatSubmit2.class);
        }
        if (permission == null){
            //没有注解直接跳过拦截
            return true;
        }
        int time = permission.lockTime();
        HttpServletRequest httpServletRequest = HttpContextUtils.httpServletRequest();
        String token = request.getHeader("token");
        String url = request.getRequestURL().toString();
        String sign = url+"/"+token;
        Boolean key=redisTemplate.hasKey(sign);
        if (key){
            throw new Exception("请勿重复提交");
        }
        redisTemplate.opsForValue().set(sign,sign,time, TimeUnit.SECONDS);
        return  true;
    }
}
```

### 注册拦截器

```java
@Configuration
public class WebMvcConfig implements WebMvcConfigurer {

    @Autowired
    private SubmitInterceptor submitInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry){
        registry.addInterceptor(submitInterceptor).addPathPatterns("/**");
    }

}
```

### 

最后在方法上加上此注解

## 三、测试

首先向 redis 中插入 一条 key为crazyk，value为csdn的数据

![](img-01.png)

redis中也写入了

![](img-02.png)

然后再提交一次

![](img-03.png)

进入后端查看，系统抛出我们自己定义的异常

![](img-04.png)

代码已同步至Gitee：[RedisBoot: springboot集成redis](https://gitee.com/kan-peizhen_admin_admin/redis-boot.git "RedisBoot: springboot集成redis")

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/131451437)。
