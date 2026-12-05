---
title: "SQL left() 函数"
date: 2022-09-28T11:19:50+08:00
tags: ["数据库", "MySQL"]
source: "https://blog.csdn.net/weixin_57504474/article/details/127085035"
---

### 函数简介

返回从字符串开始位置指定数量的字符(包含空格)。

### 函数语法

```
LEFT(string_expression, count)
```

***string_expression*** 表示字符串，这个参数可以是数据库表的列名，字符串，也可以是某一函数的返回结果。

***count*** 是整数， 表示从字符串开始位置到结束，返回的字符数量。

### 函数描述

LEFT 返回从字符串开始的指定字符数量。

LEFT 不填充字符串；

LEFT 可以做模糊查询。

如果指定的字符数大于字符串中的字符数，则LEFT 返回该字符串。

如果传递给任何一个参数一个NULL值， LEFT返回NULL。

### 使用示例

#### 场景

有一张sys_user表，表中记录了四条数据

![](img-01.png)

#### 1.查询用户名中包含abcd的用户(模糊查询)

```sql
SELECT * 
from sys_user
WHERE LEFT(user_name,4) = 'abcd';
```

result:

![](img-02.png)

#### 2.验证给LEFT函数传空参数的返回结果

```sql
SELECT * 
from sys_user
WHERE LEFT(null,4) = 'abcd';
```

result:

![](img-03.png)

#### 3.给LEFT 函数参数传函数返回结果

```sql
SELECT LEFT(CONCAT('Hello', 'World'),10);
```

result:

![](img-04.png)

### leecode  1873. 计算特殊奖金

#### **题目描述**

![](img-05.png)

#### 使用LEFT函数解答

```sql
select employee_id,
(CASE WHEN MOD(employee_id,2) != 0 AND LEFT(name,1) != 'M' THEN salary
      WHEN MOD(employee_id,2) = 0 OR LEFT(name,1) = 'M' THEN 0 END) bonus
from Employees
order by employee_id
```

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/127085035)。
