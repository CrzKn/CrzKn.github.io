---
title: "两数之和 IV - 输入二叉搜索树（力扣 653）"
date: 2022-04-14T14:24:54+08:00
tags: ["leetcode", "数据结构", "算法"]
source: "https://blog.csdn.net/weixin_57504474/article/details/124171059"
---

## 一、题目描述

![](img-01.png)

## 二、思路

```
利用HashSet记录二叉树中每个节点的值，在深度优先遍历时，判断Set集合中是否存在 k - 节点值 的值
如果存在返回true,否则，将遍历到的节点值放入到Set集合中
```

## 三、代码实现

```
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    Set<Integer> set = new HashSet<>();
    public boolean findTarget(TreeNode root, int k) {
        if(root == null){
            return false;
        }
        if(set.contains(k - root.val)){
            return true;
        }
        set.add(root.val);
        return findTarget(root.left,k) || findTarget(root.right,k);
    }
}
```

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/124171059)。
