---
title: "删除排序链表中的重复元素（力扣 83）"
date: 2022-04-08T10:00:02+08:00
tags: ["leetcode", "数据结构", "算法"]
source: "https://blog.csdn.net/weixin_57504474/article/details/124034162"
---

## 一、题目描述

![](img-01.png)

## 二、思路

        遍历链表，判断当前元素是否与下一个元素值相同，如果相同，则，丢弃当前元素，将下一个元素作为当前元素，递归返回结果。

## 三、代码实现

```
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode() {}
 *     ListNode(int val) { this.val = val; }
 *     ListNode(int val, ListNode next) { this.val = val; this.next = next; }
 * }
 */
class Solution {
    public ListNode deleteDuplicates(ListNode head) {
        //递归出口
        if(head == null || head.next == null){
            return head;
        }
        //如果有重复元素
        if(head.val == head.next.val){
            //当前节点丢弃，将下一个节点作为头节点
            head = deleteDuplicates(head.next);
        }else{
            //遍历节点的下一个节点
            head.next = deleteDuplicates(head.next);
        }
        return head;
    }
}
```

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/124034162)。
