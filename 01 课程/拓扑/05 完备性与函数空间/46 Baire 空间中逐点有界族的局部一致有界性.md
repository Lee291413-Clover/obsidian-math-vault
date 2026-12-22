---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 289
---

## proposition

设 $X$ 是 Baire 空间，$X=\bigcup_{n\ge1}F_n$，每个 $F_n$ 闭，则 $\bigcup_n\operatorname{int}F_n$ 开且稠密。于是逐点有界的连续实值函数族在一个稠密开集的每一点附近一致有界。

## 证明

**Step 1**

由于 $F_n$ 闭，$F_n\setminus\operatorname{int}F_n$ 是闭且无内点的集合，而
$$
X\setminus\bigcup_n\operatorname{int}F_n
\subseteq\bigcup_n(F_n\setminus\operatorname{int}F_n).
$$
由[[44 Baire 空间的两种等价定义|Baire 性的等价定义]]，右边不含非空开集。

**Step 2**

设函数族为 $\mathcal F$，则
$$
F_n=\bigcap_{f\in\mathcal F}\{x:|f(x)|\le n\}\quad\text{闭},\qquad
X=\bigcup_n F_n .
$$
对每个 $x\in\operatorname{int}F_n$，该内部就是共同邻域，上界为 $n$。

## 证明的直观思路

逐点上界可以依赖点，直接把这些上界取最大值往往得到无穷。把目标改为在任意开集里找一小块有共同界的区域，就能用可数个整数描述所有可能的上界。

## 复盘

结论不保证处处局部一致有界。在 $\mathbb R$ 上取 $f_n(t)=n(1-n^2|t-1/n|)_+$，每点只有有限多项非零，但原点的任一邻域都含无穷多个峰顶。与[[28 逐点有界与一致有界|等度连续时的局部估计]]相比，此处缺少共用的连续模。

## 高阶/现代视角

**一致有界原理究竟需要多少个点上的估计？** 设 $E$ 为 Banach 空间，$\mathcal T$ 为从 $E$ 到赋范空间 $F$ 的连续线性算子族。称可数个无处稠密集的并为第一纲集。考虑
$$
A=\{x:\sup_{T\in\mathcal T}\|Tx\|<\infty\}
=\bigcup_{m\ge1}\underbrace{\bigcap_{T\in\mathcal T}\{x:\|Tx\|\le m\}}_{A_m}.
$$
若 $A$ 不是第一纲集，某个闭集 $A_m$ 就必有内点。于是存在 $B(a,r)\subseteq A_m$。由[[45 Baire 范畴定理#怎样从逐点有界得到统一估计|一致有界原理中的平移与伸缩]]，
$$
\|u\|\le1\quad\Longrightarrow\quad
\frac r2\|Tu\|=\|T(a+\tfrac r2u)-Ta\|\le2m,\qquad
\sup_{T\in\mathcal T}\|T\|\le4m/r.
$$
这样反而有 $A=E$。若算子范数无界，则每个 $A_m$ 都无内点，因此逐点无界的点集 $\bigcap_m(E\setminus A_m)$ 是稠密 $G_\delta$ 集。

仅要求 $A$ 稠密还不够。在零列空间 $c_0$ 上令 $T_nx=nx_n$，则 $\|T_n\|=n$。虽然每条有限支撑序列都属于 $A$，且这样的序列稠密，全族在 $x_n=1/\sqrt n$ 这条零列上却已无界。

## 可提炼出的技术和思想

[[Baire 闭覆盖与一致估计|闭覆盖中的整数]]可以表示统一上界，也可以表示从第几项起误差足够小。只要能用更大的整数替代原来的选择，就有希望把随点变化的量变成可数个选项。若还想从一个开集上的界推出单位球上的界，需要另外用到取差和缩放。

## 应用和例子

把函数列的尾部误差也写成闭集条件，便能从局部一致控制推到[[50 振幅、连续点集与 Baire 第一类函数|振幅、连续点集与 Baire 第一类函数]]中的稠密连续点。

---
[[45 Baire 范畴定理|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[47 Baire 性的局部判据与 Gδ 子空间|下一页]]
