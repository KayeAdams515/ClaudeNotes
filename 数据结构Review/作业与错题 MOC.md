---
title: 作业与错题 MOC
course: 数据结构Review
tags: [MOC, 作业, 错题]
aliases: []
---

# 作业与错题 MOC

| 章节 | 作业次数 | 题数 | 错题数 | 高频错因 |
| :--- | :---: | :---: | :---: | :--- |
| [[C1 作业与错题]] | 1 | 17 | 4 | ADT 三元组与算法混淆、Partial Ordering 错配 Tree、枚举 $2^n$ 模型、等比嵌套循环求和混淆轮数与 `i` 值、递归栈空间误作总调用次数 $2^n$、递推展开 $T(n/2)$ 漏缩放 $cn$（另含 3 道圈题：数据四级层级、算法 5 特征 vs. 4 评价标准、ADT 拼写） |
| [[C2 作业与错题]] | 1 | 10 | 2 | 单链表原地反转 `suc = p->next` 放循环外/尾导致空指针崩溃（含空表与单结点边界及圈题）、独立函数 `destroyList` 误写未声明变量 `tail = nullptr` |
| [[C3 作业与错题]] | 1 | 10 | 4 | 固定增量 $+10$ 扩容误判为 $\Theta(n)$（另含圈题 `amortized` 均摊辨析）、中缀转 RPN 过程画成逆向操作数栈而非运算符栈、`double_capacity` 误删新数组 `tmp_array` 与拼写笔误、非递归前序遍历 4 处 C++ 坑（缺空树判空、`stack<TreeNode>` 漏 `*`、`st.pop(p)` 误传参、`print(p)` 伪代码） |
| [[C4 作业与错题]] | 1 | 9 | 3 | 混淆显式 `queue_size` 判满与哨兵空位浪费；环形数组队列 5 处实现坑（`double_capacity` 拷贝下标而非元素、`push` 漏取模越界、`array.empty()` 误调裸指针、`throw(underflow)` 缺 `()`、成员变量误写 `array_size`）；`treeBFS` 4 处 C++ 坑（缺空树判空、`Queue` 漏模板参数与句号笔误、`pop()` 无返回值、`print(p)` 伪代码） |
