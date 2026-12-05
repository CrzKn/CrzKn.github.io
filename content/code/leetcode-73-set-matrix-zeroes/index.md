---
title: "矩阵置零（力扣 73）"
date: 2022-04-07T14:12:06+08:00
tags: ["leetcode", "算法"]
source: "https://blog.csdn.net/weixin_57504474/article/details/124015219"
---

## 一、题目描述

![](img-01.png)

## 二、思路

记录数组中为0的位置，定义两个boolean类型的数组，分别记录矩阵中哪行和哪列是否有0出现，然后遍历数组， 如果遍历到0，则该元素所在行和列的元素应都为0，将boolean数组中该位置设置为true，最后再遍历一次数组，将boolean数组标记的位置设置为0.

## 三、代码实现

```
class Solution {
    public void setZeroes(int[][] matrix) {
        int m = matrix.length;
        int n = matrix[0].length;
        //标记哪行元素存在0
        boolean[] anum = new boolean[m];
        //标记哪列元素存在0
        boolean[] bnum = new boolean[n];
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                //元素为0，将boolean数组设置为true
                if (matrix[i][j] == 0){
                   anum[i] = true;
                   bnum[j] = true;
                }
            }
        }
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                //设置0
                if (anum[i] || bnum[j]){
                    matrix[i][j] = 0;
                }
            }
        }
    }
}
```

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/124015219)。
