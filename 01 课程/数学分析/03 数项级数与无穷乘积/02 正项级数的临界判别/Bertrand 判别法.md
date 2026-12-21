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
---

5.Bertrand判别法: $\mathop{\lim}\limits_{n\to\infty}n\ln n\left(\frac{a_{n}}{a_{n+1}}-1-\frac{1}{n}\right)=r$ , $r>1$ 收敛, $r<1$ 发散

## 直观理解

当 $a_n/a_{n+1}=1+1/n+o(1/n)$ 时，[[Raabe 判别法|Raabe 判别法]]停在临界值 $1$ 上。诸如 $1/n$、$1/(n\ln n)$ 与 $1/(n\ln^2 n)$ 都有相同的前两项展开，但只有最后一个收敛；因此必须先减去 $1+1/n$，向更精细的量级看去。

## 证明思路

依原稿思路，以 $b_n=1/[n(\ln n)^p]$ 为比较基准：其相邻倒比展开中恰好多出主项 $p/(n\ln n)$，将剩余量乘以 $n\ln n$ 即可分离出指数 $p$。

## Proof:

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

## 补全比较

由[[积分比较与凝聚判别|积分比较与凝聚判别]]，令 $u=\ln x$ 将对应积分化为 $\int u^{-p}\,du$，可知比较级数 $\sum b_n$ 恰在 $p>1$ 时收敛。

当 $r>1$ 时，取 $1<p<r$，则充分大的 $n$ 满足 $a_n/a_{n+1}>b_n/b_{n+1}$，于是 $a_n/b_n$ 最终递减且有 $a_n\le Cb_n$，级数收敛；当 $r<1$ 时，取 $r<p<1$ 使不等号反向，则 $a_n/b_n$ 最终递增并有正下界 $a_n\ge cb_n$（$c>0$），级数发散。

例如 $a_n=1/(n\ln^2n)$ 对应 $r=2$，故收敛；若落在临界值 $r=1$，还可进一步与 $1/[n\ln n(\ln\ln n)^p]$ 比较。需注意原稿中的 $a_n=1/[n(\ln n)^{r+o(1)}]$ 仅刻画了累积量级，由它反推逐项相邻比时仍可能因振荡而失效。

---

> **知识大类**　[[00 数项级数与无穷乘积总览|03 · 数项级数与无穷乘积]]
> **所属专题**　[[00 数项级数与无穷乘积总览#02 · 正项级数的临界判别|正项级数的临界判别]]　·　专题内顺序 **04 / 04**
> **专题路线**　上一篇：[[Gauss 判别法|03 · Gauss 判别法]]　｜　下一篇：—　｜　[[数学分析导读|返回专题地图]]
> **原稿**　[数分.docx](file:///C:/Users/djh/Desktop/%E6%95%B0%E5%88%86.docx)
