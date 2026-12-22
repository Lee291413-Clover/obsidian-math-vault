---
tags:
- math
- 实分析
- 类型/命题
- 细讲
顺序: 366
出处: 实分析.docx
原稿段: 1655–1662
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Proposition:**  $Y$ is complete $\Rightarrow$ $L(X,Y)$ is complete

## 直观理解

若 $Y$ 是 Banach 空间，则 $L(X,Y)$ 在[[11 有界线性算子与算子范数|算子范数]]下完备。没有要求 $X$ 完备，因为证明中取极限的对象是 $T_nx\in Y$。

## proof

**Step 1**

let $\{T_{n}\}$ be Cauchy in $L(X,Y)$ ,then $\forall x\in X$ $\{T_{n}x\}$ is Cauchy in $Y$ because

$m,n>N$ , $||T_{n}x-T_{m}x||\le||T_{n}-T_{m}||\cdot||x||\le\varepsilon||x||$

> [!note]- Remark
> 固定 $x$ 后 $\|x\|$ 是一个常数。给定实际希望的误差 $\eta$，可以用 $\varepsilon=\eta/(1+\|x\|)$ 选取下标。

**Step 2**

define $T:X\to Y$ by $\lim T_{n}x=Tx\in Y$ ,since $Y$ is complete, verify $T=\lim T_{n}$ is linear and

bounded, because a norm is continuous.

> [!note]- Remark
> 线性来自取极限，
>
> $$
> T(ax+by)=\lim_m(aT_mx+bT_my)=aTx+bTy\text{。}
> $$
>
> 有界性还须借助下一步的估计。

**Step 3**

$$
||T_{n}x-Tx||\mathop{=}\limits^{\text{范数连续}}\mathop{\lim}\limits_{m\to\infty}||T_{n}x-T_{m}x||\le\varepsilon||x||
$$

> [!note]- Remark
> 对固定的 $n>N$ 与 $x\in X$，利用[[04 范数的 Lipschitz 连续性|范数的 Lipschitz 连续性]]令 $m\to\infty$ 即可得到该式。再取定某个 $n_0>N$，由三角不等式有 $\|Tx\|\le\|T_{n_0}x\|+\|Tx-T_{n_0}x\|\le(\|T_{n_0}\|+\varepsilon)\|x\|$，故 $T\in L(X,Y)$。

**Step 4**

$$
\begin{aligned}&||T_{n}-T||=\mathop{\sup}\limits_{||x||=1}||T_{n}x-Tx||\le\varepsilon\\&\quad \Rightarrow T_{n}\mathop{\to}\limits^{||\cdot||}T\in L(X,Y)\end{aligned}
$$

## 证明的直观思路

先固定输入 $x$，利用 $Y$ 的完备性逐点定义极限 $Tx$；再回到原来的柯西不等式，固定一个下标并让另一个下标趋于无穷。这一步同时完成了两件事：证明极限算子 $T$ 有界，并保留在单位球上一致成立的误差估计。

## 复盘

单凭逐点收敛不足以推出算子范数收敛：例如 $\ell^2$ 上的坐标泛函 $T_nx=x_n$ 逐点趋于 $0$，但它在第 $n$ 个标准基向量上取值为 $1$，故 $\|T_n\|=1$。关键在于第一步中的下标 $N$ 与 $x$ 无关，从而保证了单位球上的一致误差界。

这一论证与[[02 函数空间一致度量的完备性（值域完备）|函数空间一致度量的完备性（值域完备）]]如出一辙，只是取上确界的范围换成了单位球，并多出一步验证逐点极限仍保持线性性。

---
[[11 有界线性算子与算子范数|上一页]]　·　[[实分析导读|实分析目录]]　·　[[13 线性泛函与连续对偶空间|下一页]]
