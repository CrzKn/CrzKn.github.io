---
title: "两数之和 II - 输入有序数组（力扣 167）"
date: 2022-04-04T11:04:57+08:00
tags: ["leetcode", "算法"]
source: "https://blog.csdn.net/weixin_57504474/article/details/123950011"
---

## 一、题目描述

![](img-01.png)

## 二、思路

因为数组是有序的,定义头尾双指针遍历数组，定义一个sum = num[i]+num[j]的值与目标值比较；如果相等，直接返回 i 和 j 的下标；如果目标值大，将尾指针向前移动使 sum 变小;如果目标值小，头指针向后移动，使 sum 变大

## 三、代码实现

```
class Solution {
    public int[] twoSum(int[] numbers, int target) {
       for(int i= 0,j = numbers.length-1;i < j;){
           //与目标值做比较
           int sum = numbers[i] + numbers[j];
           if(sum == target){
               //注意数组的下标是从1开始，返回下标的时候要+1
               return new int[]{i+1,j+1};
           }else if(sum > target){
               j--;
           }else{
               i++;
           }
       }
       return null;
    }
}
```

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/123950011)。
