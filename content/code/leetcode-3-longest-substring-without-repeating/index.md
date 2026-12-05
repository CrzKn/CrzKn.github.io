---
title: "无重复字符的最长子串（力扣 3）"
date: 2022-03-28T15:54:24+08:00
tags: ["leetcode", "算法"]
source: "https://blog.csdn.net/weixin_57504474/article/details/123796824"
---

## 一、题目描述

![](img-01.png)

## 二、思路

本题可用滑动窗口来解答，从字符串的第一个字符开始遍历，遇到重复的停止，返回最大长度的字串

![](img-02.png)

1.使用两个指针代表字串的左右边界，一个代表字串起始位置，一个代表字串结束位置，从字符串的第一个位置开始遍历

2.有指针向后移动，遇到子串中包含的字符停止

3.一趟遍历完，将第一步选定字符的下一个字符作为起始位置

4.重复上面3个步骤，直到字符串遍历完，得到最大字串长度

## 三、代码实现

```
class Solution {
    public int lengthOfLongestSubstring(String s) {
        //用哈希集合来记录每个字符是否出现过
       Set<Character> ooc = new HashSet<Character>();
       int n = s.length();
       //右指针，初始值为-1，在左边界的左边，代表最长字串的结束位置
       int rk = -1;
       int ans = 0;
       //i代表字串起始位置
       for(int i = 0;i < n ;++i){
           //将第一个字符移除，把下一个字符作为字串的起始位置
           if(i != 0){
               ooc.remove(s.charAt(i-1));
           }
           //判断字串中是否包含遇到的字符
           while (rk+1 < n && !ooc.contains(s.charAt(rk + 1))){
               //如果没有相同字符，将字符添加到哈希集合中
                ooc.add(s.charAt(rk + 1));
                //右指针向后移动，继续遍历
                ++rk;
            }
            //返回最大字串的长度
           ans = Math.max(ans,rk - i + 1);
       }
       return ans;
    }
}
```

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/123796824)。
