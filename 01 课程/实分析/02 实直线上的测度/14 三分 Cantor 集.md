---
tags:
- math
- 实分析
- 类型/定义
- 细讲
顺序: 55
出处: 实分析.docx
原稿段: 381–384
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## 命题

Cantor Set

$C_{0}=[0,1]$ , $C_{n+1}=\frac{1}{3}C_{n}\cup(\frac{1}{3}C_{n}+\frac{2}{3})$ , $C=\bigcap\limits_{1}^{\infty} C_{n}$

if $x\in C$ ,then $x$ 的3进制只用{0,2}表示

C是紧集,C是完全集(每个点都是极限点),C完全不连通C和 $\mathbb{R}$ 等势,C无处稠密( $\operatorname{int}(\overline{C})=\varnothing$ )

## 直观理解

### 怎样从图形读出三进制

第一步保留下来的 $[0,1/3]$ 与 $[2/3,1]$ 分别对应三进制第一位取 $0$ 和 $2$；在每一段中继续选择左三分之一或右三分之一，就决定了第二位。迭代 $n$ 步后，由序列 $(a_1,\ldots,a_n)\in\{0,2\}^n$ 选定的闭区间恰好是

$$
\left[\sum_{k=1}^n a_k3^{-k},\ \sum_{k=1}^n a_k3^{-k}+3^{-n}\right],\qquad a_k\in\{0,2\}.
$$

注意三进制刻画说的是“存在只用 $0,2$ 的表示”：例如 $1/3=0.1_3=0.0222\ldots_3$，前一种写法虽含 $1$，后一种却只含 $0,2$，所以这个端点被保留在 $C$ 中。

## proof

**Step 1**　**建立 $\{0,2\}^{\mathbb N}$ 与 $C$ 的双射（三进制刻画）。** 对任一无穷序列 $a=(a_k)_{k=1}^\infty\in\{0,2\}^{\mathbb N}$，记第 $n$ 级保留闭区间为

$$
I_n(a)=\left[\sum_{k=1}^{n}a_k 3^{-k},\ \sum_{k=1}^{n}a_k 3^{-k}+3^{-n}\right]\subseteq C_n.
$$

这些区间嵌套递减且长度 $m(I_n(a))=3^{-n}\to 0$，由闭区间套定理其交集恰为单点：

$$
\bigcap_{n=1}^{\infty}I_n(a)=\left\{\sum_{k=1}^{\infty}a_k 3^{-k}\right\}\subseteq\bigcap_{n=1}^{\infty}C_n=C.
$$

据此定义映射 $\Phi:\{0,2\}^{\mathbb N}\to C$，$\Phi(a)=\sum_{k=1}^\infty a_k 3^{-k}$。
- 满射性：对任意 $x\in C=\bigcap_{n=1}^\infty C_n$，每级 $C_n$ 是 $2^n$ 个两两不交的闭区间之并，故 $x$ 在每级落入唯一保留区间 $I_n(a_1,\dots,a_n)$，由嵌套性这些数字拼成唯一序列 $a\in\{0,2\}^{\mathbb N}$ 且 $\Phi(a)=x$。
- 单射性：若 $a\ne b$，设首次分歧发生在第 $m$ 位（$a_m\ne b_m$），则 $I_m(a)\cap I_m(b)=\varnothing$，故 $\Phi(a)\ne\Phi(b)$。

**Step 2**　**证明 $C$ 是紧集且为完全集。** 每个 $C_n$ 是有限个闭区间之并，故 $C=\bigcap_{n=1}^\infty C_n$ 是 $[0,1]$ 中的闭子集，从而有界闭即紧集。为证无孤立点，任取 $x\in C$ 及其第 $n$ 级所属保留闭区间 $I_n=[u_n,v_n]$（长 $3^{-n}$）。注意所有保留闭区间的端点在后续构造中永远不被删去，故 $u_n,v_n\in C$；选其中不同于 $x$ 的端点记为 $y_n$，则

$$
y_n\in C\setminus\{x\},\qquad |y_n-x|\le v_n-u_n=3^{-n}\to 0.
$$

因此 $x$ 是 $C$ 的极限点，$C$ 闭且无孤立点，即为完全集。

**Step 3**　**证明 $C$ 完全不连通且无处稠密。** 任取两点 $x<y$ 属于 $C$，设它们对应的三进制序列在第 $m$ 位首次分歧（$a_m=0,\,b_m=2$），则第 $m$ 级被删去的中间开区间 $G_m$ 恰好位于 $I_m(a)$ 与 $I_m(b)$ 之间，取其中一点 $c\in G_m\subseteq\mathbb R\setminus C$ 即有

$$
C=\bigl(C\cap(-\infty,c)\bigr)\sqcup\bigl(C\cap(c,\infty)\bigr),\qquad x<c<y.
$$

故 $x,y$ 不能属于同一个连通子集，$C$ 的连通分支全为单点，即完全不连通。同时任意非退化区间 $(u,v)$ 只要包含 $C$ 中两点就必包含上述间隙点 $c\notin C$，因此 $C$ 不含任何非空开区间；因 $C$ 闭，立得

$$
\operatorname{int}(\overline C)=\operatorname{int}(C)=\varnothing,
$$

即 $C$ 无处稠密。

**Step 4**　**计算基数与 Lebesgue 测度。** 由 Step 1 的双射 $\Phi:\{0,2\}^{\mathbb N}\xrightarrow{\sim}C$ 直接得到基数：

$$
|C|=\bigl|\{0,2\}^{\mathbb N}\bigr|=2^{\aleph_0}=|\mathbb R|.
$$

另一方面，$C_n$ 是 $2^n$ 个两两不交、每段长 $3^{-n}$ 的闭区间之并，满足 $C_0\supseteq C_1\supseteq\cdots$ 且 $m(C_0)=1<\infty$，由[[18 测度的上下连续性与集合极限|上连续性]]得

$$
m(C)=\lim_{n\to\infty}m(C_n)=\lim_{n\to\infty}\left(\frac{2}{3}\right)^n=0.
$$

## 证明的直观思路

可以把第 $n$ 级剩余集合同时从两个视角来看：数量上有 $2^n$ 个分枝，足以编码全部二元无穷序列；几何上每段长度仅为 $3^{-n}$，既能分离任意两个不同点，又使总长度 $(2/3)^n$ 趋于零。$C$ 的拓扑、基数与测度性质均可从这两个数字直接读出。

## 复盘

### 从同一个集合看到的区别

“没有孤立点”说明每个点任意近处都有集合中的其他点，而“完全不连通”则说明没有任何两个不同点能同属一个连通子集——这两条看似矛盾的性质竟能同时成立。可见势的大小、连通性与测度分别受不同机制支配。

在这些性质里，零测度最依赖每一步删去的具体长度比例，详见[[15 两种广义 Cantor 集的测度|两种广义 Cantor 集的测度]]。

---
[[13 Steinhaus 定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[15 两种广义 Cantor 集的测度|下一页]]
