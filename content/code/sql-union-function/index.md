---
title: "SQL union() 函数"
date: 2022-09-29T16:28:12+08:00
tags: ["数据库", "MySQL"]
source: "https://blog.csdn.net/weixin_57504474/article/details/127108894"
---

### 描述

        union 函数用于对两个或者多个sql查询结果进行取并集操作。

注意： union 取的并集中，sql查询返回的结果，必须拥有相同的列，列的类型也必须相同

### UNION()

        对两个或者多个 sql查询结果取并集操作，并会过滤掉重复数据

### UNION ALL()

        对两个或者多个 sql查询结果取并集操作，不会过滤掉重复数据

### 使用示例

#### 场景

有两张班级表class1和class2，查询两个班级中的得分，取并集

 class1![](img-01.png)

 class2![](img-02.png)

#### 1.UNION()

```sql
SELECT score
FROM class1
UNION
SELECT score
FROM class2
```

result:

![](img-03.png)

#### 2.UNION ALL()

```sql
SELECT score
FROM class1
UNION ALL
SELECT score
FROM class2
```

![](img-04.png)

### leeCode 1956 丢失的员工信息

#### 题目描述

![](img-05.png)

![](img-06.png)

#### 使用UNION函数取并集

```sql
select e.employee_id 
from Employees e 
where employee_id not in
(select employee_id from Salaries)
union
select employee_id from Salaries
where employee_id not in 
(select employee_id from Employees)
order by employee_id
```

####

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/127108894)。
