---
tags:
- math
- 数学分析
- 类型/判别
- 细讲
出处: 数分.docx
原稿段: 184–187
理论块: 级数理论
理论代码: R
aliases:
- "10 Bertrand 判别法"
- "07 Bertrand 判别法"
块内顺序: 7
块内总数: 19
知识大类: "数项级数与无穷乘积"
大类序号: 3
专题: "正项级数的临界判别"
专题序号: 2
专题内顺序: 4
专题内总数: 4
顺序: 87
原稿链接: "[数分.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%95%B0%E5%88%86.docx)"
---

## theorem

5.Bertrand判别法: $\mathop{\lim}\limits_{n\to\infty}n\ln n\left(\frac{a_{n}}{a_{n+1}}-1-\frac{1}{n}\right)=r$ , $r>1$ 收敛, $r<1$ 发散

## 直观理解

当 $a_n/a_{n+1}=1+1/n+o(1/n)$ 时，[[Raabe 判别法|Raabe 判别法]]停在临界值 $1$ 上。诸如 $1/n$、$1/(n\ln n)$ 与 $1/(n\ln^2 n)$ 都有相同的前两项展开，但只有最后一个收敛；因此必须先减去 $1+1/n$，向更精细的量级看去。

## proof

**Step 1**

与 $\sum\limits_{2}^{\infty}\frac{1}{n(\ln n)^{p}}$ 作比较

$$
\begin{aligned}&\frac{x_{n}}{x_{n+1}}=1+\frac{1}{n}+\frac{r}{n\ln n}+o(\frac{1}{n\ln n})\\&\quad \iff x_{n}=\frac{1}{n(\ln n)^{r+o(1)}}\end{aligned}
$$

> [!note]- Remark
> 同[[Raabe 判别法|Raabe 判别法]]，等价号反向不普遍成立。给右端乘一个在 $1$ 与 $2$ 间来回振荡的因子，不改变 $(\ln n)^{o(1)}$ 这一量级，却会改变相邻比。

**Step 2**

$$
\begin{aligned}&\frac{(n+1)\ln^{p}(n+1)}{n\ln ^{p}n}\sim\left(1+\frac{1}{n}\right)\left(\frac{\frac{1}{n}+\ln n}{\ln n}\right)^{p}\\&\quad \sim\left(1+\frac{1}{n}\right)\left(1+\frac{p}{n\ln n}\right)\\&\quad =1+\frac{1}{n}+\frac{p}{n\ln n}+o(\frac{1}{n\ln n})\end{aligned}
$$

> [!note]- Remark
> 不能单凭两个趋于 $1$ 的式子等价就读出次项。这里实际用 $\ln(n+1)=\ln n+1/n+O(n^{-2})$ 和 $(1+u)^p=1+pu+O(u^2)$，所以余项确实是 $o(1/(n\ln n))$。

**Step 3**　参照级数的比较

由[[积分比较与凝聚判别|积分比较与凝聚判别]]，令 $u=\ln x$ 将对应积分化为 $\int u^{-p}\,du$，可知比较级数 $\sum b_n$ 恰在 $p>1$ 时收敛。

当 $r>1$ 时，取 $1<p<r$，则充分大的 $n$ 满足 $a_n/a_{n+1}>b_n/b_{n+1}$，于是 $a_n/b_n$ 最终递减且有 $a_n\le Cb_n$，级数收敛；当 $r<1$ 时，取 $r<p<1$ 使不等号反向，则 $a_n/b_n$ 最终递增并有正下界 $a_n\ge cb_n$（$c>0$），级数发散。

## 证明的直观思路

依原稿思路，以 $b_n=1/[n(\ln n)^p]$ 为比较基准：其相邻倒比展开中恰好多出主项 $p/(n\ln n)$，将剩余量乘以 $n\ln n$ 即可分离出指数 $p$。

## 复盘

$1/n$ 是相邻项之比偏离 $1$ 的第一项，到了这一阶仍无法判断，就继续比较余量与 $1/(n\ln n)$。参照级数中对数的指数，正是这一阶的系数。

## 推广

### 临界点的可和误差

若 $a_n>0$ 且从 $n=N\ge2$ 起有
$$
\frac{a_n}{a_{n+1}}\le 1+\frac1n+\frac1{n\ln n}+b_n,\qquad
\sum_{n\ge N}|b_n|<\infty,
$$
则 $\sum a_n$ 发散。事实上，$\ln u\le u-1$ 给出
$$
\ln\frac{a_N}{a_{m+1}}
\le\sum_{n=N}^m\left(\frac1n+\frac1{n\ln n}+|b_n|\right)
\le C+\ln m+\ln\ln m .
$$
最后一步对两个递减正函数用积分比较。于是 $a_{m+1}\ge c/(m\ln m)$。这里真正需要的是误差的各段前缀和有统一上界，甚至可以不要求绝对可和。

## 其它视角

### 对数形式

对正项级数 $\sum a_n$，从 $n\ge2$ 起记 $Q_n=\ln n\,(n\ln(a_n/a_{n+1})-1)$。若 $\liminf Q_n>1$，取 $1<p<\liminf Q_n$。则当 $N$ 充分大、$m\ge N$ 时，
$$
\ln\frac{a_N}{a_{m+1}}
\ge\sum_{n=N}^m\left(\frac1n+\frac p{n\ln n}\right)
=\ln m+p\ln\ln m+O(1) .
$$
末步由[[积分比较与凝聚判别|单调函数与积分之差有界]]得到。于是 $a_{m+1}\le C/[m(\ln m)^p]$，级数收敛。若 $\limsup Q_n<1$，改取 $\limsup Q_n<p<1$，反向比较便得 $a_{m+1}\ge c/[m(\ln m)^p]$，故发散。乘积型通项常能直接写出这个对数差，不必先还原相邻比。

## 注意

估计 $a_n=1/[n(\ln n)^{r+o(1)}]$ 仅刻画了累积量级，由它反推逐项相邻比时仍可能因振荡而失效。

## 应用和例子

例如 $a_n=1/(n\ln^2n)$ 对应 $r=2$，故收敛；若落在临界值 $r=1$，还可进一步与 $1/[n\ln n(\ln\ln n)^p]$ 比较。

> [[00 数项级数与无穷乘积总览|03 · 数项级数与无穷乘积]]　›　[[00 数项级数与无穷乘积总览#02 · 正项级数的临界判别|正项级数的临界判别]]　·　专题内顺序 **04 / 04**

---
[[Gauss 判别法|上一页]]　·　[[数学分析导读|数学分析导读]]
