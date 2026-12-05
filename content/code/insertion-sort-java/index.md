---
title: "八大排序之插入排序（Java 实现）"
date: 2022-03-10T15:02:59+08:00
tags: ["算法", "java"]
source: "https://blog.csdn.net/weixin_57504474/article/details/123401760"
---

### 一、插入排序原理（从小到大）

插入排序（英语：Insertion Sort）是一种简单直观的排序算法。它的工作原理是通过构建有序序列，对于未排序数据，在已排序序列中从后向前扫描，找到相应位置并插入。插入排序在实现上，在从后向前扫描过程中，需要反复把已排序元素逐步向后挪位，为最新元素提供插入空间。

![](img-01.png)

## 二、代码实现

```
public static void main(String[] args) {
        int[] nums = new int[]{1,3,7,2,4,8,6};
        quickSort(nums);
        System.out.println(Arrays.toString(nums));
    }
    public static void Sort(int[] nums){
        int j = 0;
        for(int i = 1;i < nums.length;i++){
            int temp = nums[i];
            for(j = i - 1;j >= 0;j--){
                if (nums[j] > temp){
                    nums[j+1] = nums[j];
                }else {
                    break;
                }
            }
            nums[j+1] = temp;
        }
    }
```

![](img-02.png)

---

> 本文最初发布于 CSDN，[查看原文](https://blog.csdn.net/weixin_57504474/article/details/123401760)。
