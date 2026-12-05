---
title: "移动零（力扣 283）"
date: 2022-04-04T09:00:04+08:00
tags: ["leetcode", "算法"]
source: "https://blog.csdn.net/weixin_57504474/article/details/123948518"
---

## 一、题目描述

![](img-01.png)

## 二、思路

        设置一个index记录数组中非零数的个数，循环遍历数组；如果遍历到的数不是0，则将该数放到下标为index的位置，index+1;循环遍历之后，index表示非0的个数，再次遍历数组，从index开始，后面的数字应全都是0

## 三、代码实现

```
class Solution {
    public void moveZeroes(int[] nums) {
   if (nums == null || nums.length <= 1) {
            return;
        }
        int index = 0;
        for (int i = 0; i < nums.length; i++) {
            //不为0，将该数放到index位置，index+1
            if (nums[i] != 0) {
                nums[index] = nums[i];
                index++;
            }
        }
        //遍历之后index之后的数应全为0
        for (int i = index; i < nums.length; i++) {
            nums[i] = 0;
        }
    }
}
```

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/123948518)。
