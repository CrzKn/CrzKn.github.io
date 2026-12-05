---
title: "将有序数组转换为二叉搜索树（力扣 108）"
date: 2022-03-03T15:15:10+08:00
tags: ["leetcode", "算法", "数据结构"]
source: "https://blog.csdn.net/weixin_57504474/article/details/123254366"
---

## 一、题目描述

![](img-01.png)

## 二、思路

由题目可知给出的数组是二叉树的中序遍历（根左右），所以数组中间的数是二叉树的根节点，从这个点出发，每次选择数组最中间的数作为根节点进行构建,假如给定数组是[,-3-2,-1,0,1,2,3]，下面进行图解

1.将数组的中间数字0作为根节点，数组被分成了两部分

![](img-02.png)

2.继续递归调用此方法,-2和2分别构建成了左孩子和右孩子的根节点，同样孩子节点也被分成了两部分

![](img-03.png)

 3.继续递归

![](img-04.png)

三、代码实现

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
    public TreeNode sortedArrayToBST(int[] nums) {
        return helper(nums,0,nums.length - 1);
    }
    public TreeNode helper(int[] nums,int left,int right){
        if(left > right){
            return null;
        }
        int mid = (left + right)/2;
        TreeNode root = new TreeNode(nums[mid]);
        root.left = helper(nums,left,mid - 1);
        root.right = helper(nums,mid + 1,right);
        return root;
    } 
}
```

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/123254366)。
