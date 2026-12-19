---
tags:
- math
- 实分析
- 类型/命题
- 细讲
顺序: 56
出处: 实分析.docx
原稿段: 385–390
---

第一类Cantor set: $0<a_{n}<1$ , $C_{n}$ 每一段区间去掉正中间比例为 $a_{n}$ 的一段开区间, $C=\bigcap\limits_{1}^{\infty} C_{n}$

记作 $C=C(a_{1},a_{2},...)$ ,then $m(C)=\prod\limits_{1}^{\infty}(1-a_{n})>0\iff\sum\limits_{1}^{\infty} a_{n}<\infty$

第二类Cantor set:: $0<a_{n}<1$ , $C_{n}$ 每一段区间去掉正中间长度相同的一段,去掉的总长为 $a_{n}$

$C=\bigcap\limits_{1}^{\infty} C_{n}$ ,记作 $C={C'}(a_{1},a_{2},...)$ ,then $m(C)=1-\sum\limits_{1}^{\infty} a_{n}$

第二类还需每个有限部分和 $\sum_{k=1}^n a_k<1$，否则中途就没有足够长的区间继续删。

## 看图比较

![[B-image747.jpeg]]

自上而下观察，进入第二步删除时已经剩下两段。若第一步先删去 $1/3$，第二步仍取 $a_2=1/3$：按第一类规则，第二步共删去 $(2/3)(1/3)=2/9$；按第二类规则，第二步则总共删去 $1/3$（两段各删 $1/6$）。可见同一列参数在两类规则下对应的并不是同一个集合。

## 证明思路

只需追踪第 $n$ 步剩余集合的总长度 $L_n$：按比例删除得到乘法递推，按总长删除得到减法递推；对于第一类，再取对数将无穷乘积的收敛性化为非负级数的收敛性。

## 补证

记第 $n$ 步剩余集合 $C_n$ 的总长度为 $L_n=m(C_n)$，初值 $L_0=m([0,1])=1$。

**Step 1**　**第一类广义 Cantor 集（按比例删去）。** 第 $n$ 步从 $C_{n-1}$ 的每一段区间正中删去比例为 $a_n$ 的开区间，故保留比例为 $1-a_n$，得到乘法递推：

$$
L_n=(1-a_n)L_{n-1}=\prod_{k=1}^{n}(1-a_k).
$$

因 $C_0\supseteq C_1\supseteq\cdots$ 且 $m(C_0)=1<\infty$，由测度的上连续性得

$$
m(C)=\lim_{n\to\infty}L_n=\prod_{k=1}^{\infty}(1-a_k).
$$

对 $L_n>0$ 取负对数，将无穷乘积的收敛性化为非负项级数的收敛性：

$$
-\log L_n=\sum_{k=1}^{n}-\log(1-a_k) \implies \Biggl(m(C)>0 \iff \sum_{k=1}^{\infty}-\log(1-a_k)<\infty\Biggr).
$$

利用积分表示 $-\log(1-t)=\int_0^t\frac{ds}{1-s}$ 对 $t\in(0,1)$ 与 $t\in(0,1/2]$ 分别做上下界放缩：

$$
\begin{aligned}
t\in(0,1) &\implies -\log(1-t)=\int_0^t\frac{ds}{1-s}\ge t, \\
t\in\bigl(0,\tfrac{1}{2}\bigr] &\implies -\log(1-t)=\int_0^t\frac{ds}{1-s}\le 2t.
\end{aligned}
$$

- 必要性：若 $\sum_{k=1}^\infty -\log(1-a_k)<\infty$，由下界立得 $\sum_{k=1}^\infty a_k<\infty$。
- 充分性：若 $\sum_{k=1}^\infty a_k<\infty$，则 $a_k\to 0$，存在 $N$ 使 $k\ge N$ 时 $a_k\le 1/2$，从而 $-\log(1-a_k)\le 2a_k$，故 $\sum_{k=1}^\infty -\log(1-a_k)<\infty$，即 $m(C)>0$，参见[[21 无穷乘积与对数|无穷乘积与对数]]。

**Step 2**　**第二类广义 Cantor 集（按总长删去）。** 第 $n$ 步开始前，$C_{n-1}$ 由 $2^{n-1}$ 个等长且两两不交的闭区间组成，每段长为 $\ell_{n-1}=L_{n-1}/2^{n-1}$；该步在每段正中删去长为 $a_n/2^{n-1}$ 的开区间。每段删后留下两段非退化闭区间的充要条件为

$$
\frac{a_n}{2^{n-1}}<\frac{L_{n-1}}{2^{n-1}} \iff a_n<L_{n-1}=1-\sum_{k=1}^{n-1}a_k \iff \sum_{k=1}^{n}a_k<1.
$$

在此条件下，$L_n$ 满足减法递推，再由测度的上连续性令 $n\to\infty$：

$$
L_n=L_{n-1}-a_n=1-\sum_{k=1}^{n}a_k \implies m(C)=\lim_{n\to\infty}L_n=1-\sum_{k=1}^{\infty}a_k.
$$

## 从中造出一个反例

在第二类构造中取 $a_n=2^{-n-1}$，则最终剩余测度为 $1-\sum_{n=1}^\infty 2^{-n-1}=1/2$。同时第 $n$ 级每段区间长度不超过 $2^{-n}\to0$，故极限集仍不含任何非退化区间——这是一个具有正测度的无处稠密闭集，常称为胖 Cantor 集；而由[[13 Steinhaus 定理|Steinhaus 定理]]可知，它的差集 $C-C$ 却包含原点附近的开区间。

这说明“每一小块长度趋于零”并不能推出总长度趋于零，因为块数在同步倍增。若要在两类构造之间换算参数，第一类在第 $n$ 步实际删去的总长恰好等于 $a_n\prod_{k<n}(1-a_k)$。

---
[[14 三分 Cantor 集|上一页]]　·　[[实分析导读|实分析目录]]　·　[[16 Cantor–Lebesgue 函数|下一页]]　·　[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)
