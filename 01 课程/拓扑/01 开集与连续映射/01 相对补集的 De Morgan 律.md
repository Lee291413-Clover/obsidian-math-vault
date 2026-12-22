---
tags:
- math
- 拓扑
- 类型/公式
顺序: 1
出处: 拓扑.docx
原稿段: 1–2
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## proposition

De Morgan: $B\setminus\cup A_{i}=\cap(B\setminus A_{i})$ $B\setminus\cap A_{i}=\cup(B\setminus A_{i})$

## proof

**Step 1**　

$$
x\notin\bigcup_i A_i\iff \forall i,\ x\notin A_i\iff x\in\bigcap_i(B\setminus A_i)\text{。}
$$

**Step 2**　

$$
x\notin\bigcap_i A_i\iff \exists i,\ x\notin A_i\iff x\in\bigcup_i(B\setminus A_i)\text{。}
$$

以后取 $B=X$，就能将开集的任意并、有限交翻译成闭集的任意交、有限并。见[[09 拓扑的三条公理|拓扑的三条公理]]。

## 证明的直观思路

固定一点 $x\in B$。$x$ 属于并集表示它至少属于某个 $A_i$，属于交集则表示它属于每一个 $A_i$；对这两种量词分别取否定即可。

## 复盘

全称量词与存在量词在取否定时互换。这里始终先固定 $x\in B$，因此每次取补都要以 $B$ 为全集。若把右端的补集改为关于 $X$ 的补集，就可能多出 $B$ 以外的点。

---
[[拓扑导读|拓扑目录]]　·　[[02 像与原像的集合运算性质|下一页]]
