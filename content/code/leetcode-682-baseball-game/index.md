---
title: "棒球比赛（力扣 682）"
date: 2022-03-26T09:43:20+08:00
tags: ["leetcode", "算法", "数据结构"]
source: "https://blog.csdn.net/weixin_57504474/article/details/123750579"
---

## 一、题目描述

![](img-01.png)

## 二、思路

使用list对字符串列表进行操作，定义一个sum记录得分，for each循环遍历数组，然后用switch循环判断，对 list 和 得分 进行操作

## 三、代码实现

```
class Solution {
    public int calPoints(String[] ops) {
        int sum = 0;
        List<Integer> list = new ArrayList<>();
        for(String op:ops){
            int n = list.size();
            switch(op.charAt(0)){
                //'+'list值为前两个节点的和，sum加上当前list节点的值
                case '+':
                sum += list.get(n-1) + list.get(n-2);
                list.add(list.get(n-1) + list.get(n-2));
                break;
                //'D'list值为前一个节点的二倍，sum加上当前list节点的值
                case 'D':
                sum += 2 * list.get(n-1);
                list.add(2 * list.get(n-1));
                break;
                //'C'list移除上一个节点，sum减去上一个节点
                case 'C':
                sum -= list.get(n-1);
                list.remove(n-1);
                break;
                //list值为遍历到的数组节点值，sum加上当前list节点的值
                default:
                sum += Integer.valueOf(op);
                list.add(Integer.valueOf(op));
                break;
            }
        }
        return sum;
    }
}
```

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/123750579)。
