---
title: "二叉树的层序遍历（力扣 102）"
date: 2022-04-11T13:41:39+08:00
tags: ["leetcode", "数据结构", "算法"]
source: "https://blog.csdn.net/weixin_57504474/article/details/124096897"
---

## 一、题目描述

![](img-01.png)

## 二、思路

## ![](img-02.png)

此题可以借助队列来做，先将二叉树的根节点入队，然后重复以下步骤直到队列为空：节点入队，节点的左子节点入队，节点的右子节点入队。

        因为题中要求返回一个二元数组，树的每一个层级是数组的一元，定义一个list，在遍历队列时，可以根据队列的大小进行循环，将节点的值装进list中，遍历完成后，树的每一个层级就是数组的一元。

![](img-03.png)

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
    public List<List<Integer>> levelOrder(TreeNode root) {
        //返回结果
        List<List<Integer>> res = new ArrayList<>();
        if(root == null){
            return res;
        }
        //操作队列
        Queue<TreeNode> queue = new LinkedList<>();
        //根节点入队
        queue.add(root);
        while(!queue.isEmpty()){
            //一层的结果
            List<Integer> level = new ArrayList<>();
            int levelCount = queue.size();
            for(int i = 0;i < levelCount;i++){
                //节点出队
                TreeNode node = queue.remove();
                //左子节点入队
                if(node.left != null){
                    queue.add(node.left);
                }
                //右子节点入队
                if(node.right != null){
                    queue.add(node.right);
                }
                level.add(node.val);
            }
            res.add(level);
        }
        return res;
    }
}
```

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/124096897)。
