---
title: "寻找重复数（力扣 287）"
date: 2022-04-05T12:31:58+08:00
tags: ["leetcode", "算法"]
source: "https://blog.csdn.net/weixin_57504474/article/details/123967391"
---

## 一、题目描述

![](img-01.png)

## 二、思路

计数法，新定义一个数组cnt，遍历数组nums，在下标为数组nums[i]的cnt中记录nums数组中元素的出现次数

cnt数组的下标对应nums数组的元素

![](img-02.png)

## 

## 三、代码实现

```
class Solution {
    public int findDuplicate(int[] nums) {
        int[] cnt = new int[nums.length+1];
        for (int i = 0; i < nums.length; i++) {
            //计数
            cnt[nums[i]]++;
            //出现次数大于1，返回数组元素
            if (cnt[nums[i]] > 1){
                return nums[i];
            }
        }
        return 0;
    }
}
```

##

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/123967391)。
