---
title: "字符串的排列（力扣 567）"
date: 2022-04-07T09:50:12+08:00
tags: ["leetcode", "算法"]
source: "https://blog.csdn.net/weixin_57504474/article/details/124006299"
---

## 一、题目描述

![](img-01.png)

## 二、思路

        使用滑动窗口，定义两个int类型的数组，用来记录s1和s2两个字符串中每个字符出现的次数，将字符串中的字符转为ascii码，减去 'a' 的偏移，先遍历s1的长度个字符，如果条件不成立，则用滑动窗口对s2进行操作。

## 三、代码实现

```
class Solution {
    public boolean checkInclusion(String s1, String s2) {
        int n = s1.length();
        int m = s2.length();
        if (n > m){
            return false;
        }
        //cnt1和cnt2记录两个字符串中各字符出现的次数
        int[] cnt1 = new int[26];
        int[] cnt2 = new int[26];
        //先判断前n个
        for (int i = 0;i < n;i++){
            ++cnt1[s1.charAt(i) - 'a'];
            ++cnt2[s2.charAt(i) - 'a'];
        }
        if (Arrays.equals(cnt1,cnt2)){
            return true;
        }
        //窗口滑动cnt2，每滑动一次就对cnt1和cnt2进行判断
        for (int i = n;i < m;i++){
            ++cnt2[s2.charAt(i) - 'a'];
            --cnt2[s2.charAt(i - n) - 'a'];
            if (Arrays.equals(cnt1,cnt2)){
                return true;
            }
        }
        return false;
    }
}
```

##

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/124006299)。
