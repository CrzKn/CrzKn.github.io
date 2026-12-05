---
title: "盛水最多的容器（力扣 11）"
date: 2022-03-24T16:03:50+08:00
tags: ["leetcode", "算法"]
source: "https://blog.csdn.net/weixin_57504474/article/details/123713507"
---

## 一、题目描述

![](img-01.png)

## 二、思路

## 

根据题目意思就是给了一个数组，数组中每个元素的值就是边界的高度，求最大面积

盛水的面积 = 边界高度 x 两边界的距离

将数组两端定义为边界，通过while循环前后遍历数组，当一边的边界小时，小的边界向另一边移动，返回最大面积

## 三、代码实现

```
class Solution {
    public int maxArea(int[] height) {
      if(height.length < 2){
          return 0;
        }
        int i = 0;
        int j = height.length - 1;
        int max = 0;
        while(i <j){
            int area = (j - i)*Math.min(height[i],height[j]);
            max = Math.max(max,area);
            if(height[i] < height[j]){
                i++;
            }else{
                j--;
            }
        }
        return max;

    }
}
```

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/123713507)。
