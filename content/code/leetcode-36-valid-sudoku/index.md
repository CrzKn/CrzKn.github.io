---
title: "有效的数独（力扣 36）"
date: 2022-04-07T13:19:43+08:00
tags: ["leetcode", "算法"]
source: "https://blog.csdn.net/weixin_57504474/article/details/124013667"
---

## 一、题目描述

![](img-01.png)

## 二、思路

有效数独满足以下三个条件：

1.同一个数字在每一行只能出现一次；

2.同一个数字在每一列只能出现一次；

3.同一个数字在每一个小九宫格只能出现一次。

所以我们定义三个数组，分别记录每一行、每一列、每个小九宫格中每个数字的出现次数，若每个数字都只出现一次，则数独有效

## 三、代码实现

```
class Solution {
    public boolean isValidSudoku(char[][] board) {
        //记录每行每个数字出现次数
        int[][] rows = new int[9][9];
        //记录每列每个数字出现次数
        int[][] columns = new int[9][9];
        //记录一个九宫格中每个数字的出现次数
        int[][][] subboxes = new int[3][3][9];
        for (int i = 0; i < 9; i++) {
            for (int j = 0; j < 9; j++) {
                char c = board[i][j];
                if (c != '.') {
                    int index = c - '0' - 1;
                    //记录，出现次数+1
                    rows[i][index]++;
                    columns[j][index]++;
                    subboxes[i / 3][j / 3][index]++;
                    //如果任意一个数字出现一次以上数独就不有效
                    if (rows[i][index] > 1 || columns[j][index] > 1 || subboxes[i / 3][j / 3][index] > 1) {
                        return false;
                    }
                }
            }
        }
        return true;
    }
}
```

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/124013667)。
