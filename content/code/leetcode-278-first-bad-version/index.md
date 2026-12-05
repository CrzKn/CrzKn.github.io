---
title: "第一个错误的版本（力扣 278）"
date: 2022-04-02T15:53:53+08:00
tags: ["leetcode", "算法"]
source: "https://blog.csdn.net/weixin_57504474/article/details/123922143"
---

## 一、题目描述

![](img-01.png)

## 二、思路

        注意这道题不能用for循环暴力解法，会超出时间限制。时间复杂度最低的方法是二分查找，

用题目中给出的方法判断，然后不断调整边界。

## 三、代码实现

```
/* The isBadVersion API is defined in the parent class VersionControl.
      boolean isBadVersion(int version); */

public class Solution extends VersionControl {
    public int firstBadVersion(int n) {
        int left = 1;
        int right = n;
        //循环直至左右区间相同
        while(left < right){
            //防止计算溢出
            int mid = left + (right - left)/2;
            if(isBadVersion(mid)){
                //答案在[left,mid]中
                right = mid;
            }else{
                //答案在[mid+1,right]中
               left = mid + 1;
            }
        }
        return left;
    }
}
```

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/123922143)。
