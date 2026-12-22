---
tags:
- math
- 实分析
- 类型/定义
- 细讲
顺序: 47
出处: 实分析.docx
原稿段: 278–282
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## definition

Measures on a real line

eg. Borel measures on $\mathcal{B}_{\mathbb{R}}$ :

Suppose $\mu$ is finite,def分布函数 $F(x)=\mu((-\infty,x])$ , $F$ 显然 $\uparrow$ 且右连续

$$
\mu((a,b])=F(b)-F(a)
$$

## 直观理解

### 怎么读这个定义

可以把 $F(x)$ 理解为从 $-\infty$ 一直累积到 $x$（且包含 $x$ 本身）的总质量。例如在 $-1$ 与 $2$ 两处分别放置 $3$ 和 $5$ 个单位的点质量，那么 $F$ 在三段上依次取 $0,3,8$，于是 $\mu((-1,2])=8-3=5$；若把左端点 $-1$ 也算进去，结果就会变成 $8$。这正是必须在开头约定好区间左开右闭的原因。

## proof

**Step 1**　**验证区间增量公式与单调性。** 对任意 $a<b$，将半直线 $(-\infty,b]$ 作不交分解，利用有限可加性：

$$
(-\infty,b]=(-\infty,a]\sqcup(a,b] \implies \mu\bigl((-\infty,b]\bigr)=\mu\bigl((-\infty,a]\bigr)+\mu\bigl((a,b]\bigr).
$$

由于 $\mu$ 是有限测度，$F(a)=\mu((-\infty,a])<\infty$，移项作差即得区间增量公式；再由测度的非负性立得单调递增：

$$
\mu\bigl((a,b]\bigr)=F(b)-F(a)\ge 0 \implies F(a)\le F(b).
$$

**Step 2**　**验证右连续性与左极限跳跃。** 任取单调下降列 $x_n\downarrow x$，对应的半直线递减交于 $(-\infty,x]$：

$$
(-\infty,x_1]\supseteq(-\infty,x_2]\supseteq\cdots,\qquad \bigcap_{n=1}^{\infty}(-\infty,x_n]=(-\infty,x].
$$

因首项 $\mu((-\infty,x_1])<\infty$，由[[19 测度的上下连续性与集合极限|上连续性]]即得右连续性：

$$
\lim_{n\to\infty}F(x_n)=\lim_{n\to\infty}\mu\bigl((-\infty,x_n]\bigr)=\mu\bigl((-\infty,x]\bigr)=F(x).
$$

对照地，若取严格递增列 $x_n\uparrow x$（$x_n<x$），则由下连续性可得左极限与单点测度的关系：

$$
\bigcup_{n=1}^{\infty}(-\infty,x_n]=(-\infty,x) \implies F(x-)=\lim_{n\to\infty}F(x_n)=\mu\bigl((-\infty,x)\bigr),
$$

于是 $F(x)-F(x-)=\mu((-\infty,x])-\mu((-\infty,x))=\mu(\{x\})$。

## 证明的直观思路

单看区间增量，无法辨认两个相差常数的函数。先把分布函数固定为左半直线的测度，才有一个自然的归一化约定。

函数增量对应两条左半直线之差；而要判断单侧连续性，只需看半直线随端点单调逼近时，极限集合是否仍包含该端点。

## 复盘

### 为什么先假设有限

若 $\mu$ 是通常的 Lebesgue 测度，每条左半直线的测度都是 $+\infty$，直接相减没有意义。尽管如此，长度测度依然有对应的增量函数 $F(x)=x$；要把有限测度与局部有限的无限测度统一起来，只需改以某个固定点（如 $0$）为基准计算有向增量，详见[[03 Lebesgue–Stieltjes 测度|Lebesgue–Stieltjes 测度]]。

## 高阶/现代视角

### 分布函数的连续点与概率测度的弱收敛

为什么比较一列概率分布时，遇到极限分布的跳跃点，常常不要求分布函数收敛？

设 $\mu_n,\mu$ 是实线上的概率测度。若对每个有界连续函数 $\varphi$ 都有 $\int\varphi\,d\mu_n\to\int\varphi\,d\mu$，称 $\mu_n$ **弱收敛**于 $\mu$。记相应分布函数为 $F_n,F$。半直线的指示函数恰好在端点 $x$ 不连续，可以先用两条折线从上下逼近它。

下方的折线在 $x-\delta$ 以前恒为 $1$，从 $x-\delta$ 到 $x$ 降至零，以后恒为零。上方的折线向右平移 $\delta$。分别积分，先让 $n\to\infty$，得到
$$
F(x-\delta)\le\liminf_nF_n(x)
\le\limsup_nF_n(x)\le F(x+\delta).
$$
再令 $\delta\downarrow0$，两端相差的恰是[[04 分布函数跳跃与单点测度|单点质量]] $\mu(\{x\})$。所以只要 $F$ 在 $x$ 连续，就有 $F_n(x)\to F(x)$。

例如 $\delta_{1/n}$ 弱收敛于 $\delta_0$，因为 $\varphi(1/n)\to\varphi(0)$，但 $F_n(0)=0$，$F(0)=1$。从右侧靠近端点的质量，整个过程中都没有进入 $(-\infty,0]$。

---
[[46 添加一个可测集时的测度扩张|上一页]]　·　[[实分析导读|实分析目录]]　·　[[02 区间增量诱导的 Stieltjes 预测度|下一页]]
