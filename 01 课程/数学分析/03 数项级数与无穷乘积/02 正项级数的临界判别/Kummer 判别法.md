---
tags:
- math
- 数学分析
- 类型/判别
- 细讲
出处: 数分.docx
原稿段: 188–192
理论块: 级数理论
理论代码: R
aliases:
- "07 Kummer 判别法"
- "04 Kummer 判别法"
块内顺序: 4
块内总数: 19
知识大类: "数项级数与无穷乘积"
大类序号: 3
专题: "正项级数的临界判别"
专题序号: 2
专题内顺序: 1
专题内总数: 4
---

6.Kummer判别法: $c_{n}>0$ , $\sum\limits\frac{1}{c_{n}}$ 发散, $K_{n}=c_{n}\frac{a_{n}}{a_{n+1}}-c_{n+1}$

$\underline{\lim}K_{n}>0\Rightarrow\sum\limits a_{n}$ 收敛, $\overline{\lim}K_{n}<0\Rightarrow\sum\limits a_{n}$ 发散

## 直观理解

要证明正项级数 $\sum a_n$ 收敛，若能找到一个非负数列 $u_n$，使其每步的递减量至少为 $\delta a_{n+1}$，那么 $\sum a_n$ 的部分和便受首项 $u_N/\delta$ 制约。原稿令 $u_n=c_na_n$，将相邻差 $u_n-u_{n+1}$ 除以 $a_{n+1}$ 即得到判别量 $K_n$。

## 证明思路

将 $K_n$ 乘回 $a_{n+1}$：$K_n$ 有正下界时，得到可伸缩相消的差分上界；$K_n$ 最终非正时，说明 $c_na_n$ 最终单调递增，从而得到 $a_n$ 与发散级数 $1/c_n$ 之间的下界比较。

## Proof:

**Step 1**

$$
\begin{aligned}&K_{n}\ge\delta>0\Rightarrow c_{n}a_{n}-c_{n+1}a_{n+1}\\&\quad \ge\delta a_{n+1}>0,\{c_{n}a_{n}\}\downarrow\end{aligned}
$$

有下界, $\mathop{\lim}\limits_{n\to\infty}c_{n}a_{n}=m$

> [!note]- Remark
> 由 $\liminf K_n>0$，先取 $0<\delta<\liminf K_n$，再选 $N$ 使 $n\ge N$ 后 $K_n\ge\delta$。

**Step 2**

$$
\sum\limits(c_{n}a_{n}-c_{n+1}a_{n+1})=c_{1}a_{1}-m\ge\sum\limits\delta a_{n+1}>0
$$

所以 $\sum\limits a_{n}$ 收敛

> [!note]- Remark
> 从 $N$ 开始求和即可，
>
> $$
> \delta\sum_{n=N}^ma_{n+1}\le c_Na_N-c_{m+1}a_{m+1}\le c_Na_N\text{。}
> $$
>
> 这一步没有用 $\sum 1/c_n$ 发散。

**Step 3**

$$
K_{n}\le0\Rightarrow c_{n}a_{n}\le c_{n+1}a_{n+1}\Rightarrow\frac{a_{n+1}}{a_{n}}\ge\frac{c_{n+1}^{-1}}{c_{n}^{-1}}
$$

所以 $\sum\limits a_{n}$ 发散

> [!note]- Remark
> 若 $\sum1/c_n$ 发散，且最终 $K_n\le0$，则 $c_na_n$ 最终递增，$a_n\ge c_Na_N/c_n$，故发散。原稿的 $\limsup K_n<0$ 是这一条件的特例。

## 怎样选权重

取 $c_n=n$ 时，$K_n=n(a_n/a_{n+1}-1)-1$，恰好还原为[[Raabe 判别法|Raabe 判别法]]；取 $c_n=n\ln n$ 时，$K_n=B_n-1+o(1)$，则回到[[Bertrand 判别法|Bertrand 判别法]]。实际选用权重时，可先挑一个拟作比较的发散正项级数，再取其通项的倒数作为 $c_n$。

更进一步，若已知 $\sum a_n$ 收敛，最理想的 $u_n$ 便是余和 $\sum_{j>n}a_j$，因为它恰好满足 $u_n-u_{n+1}=a_{n+1}$；因此只需估计余和与当前项的比值量级，即可将其作为 $c_n$ 的自然候选。

---

> **知识大类**　[[00 数项级数与无穷乘积总览|03 · 数项级数与无穷乘积]]
> **所属专题**　[[00 数项级数与无穷乘积总览#02 · 正项级数的临界判别|正项级数的临界判别]]　·　专题内顺序 **01 / 04**
> **专题路线**　上一篇：—　｜　下一篇：[[Raabe 判别法|02 · Raabe 判别法]]　｜　[[数学分析导读|返回专题地图]]
> **原稿**　[数分.docx](file:///C:/Users/djh/Desktop/%E6%95%B0%E5%88%86.docx)
