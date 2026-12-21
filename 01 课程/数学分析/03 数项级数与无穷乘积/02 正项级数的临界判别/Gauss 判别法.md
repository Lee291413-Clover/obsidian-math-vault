---
tags:
- math
- 数学分析
- 类型/判别
- 细讲
出处: 数分.docx
原稿段: 193–196
理论块: 级数理论
理论代码: R
aliases:
- "09 Gauss 判别法"
- "06 Gauss 判别法"
块内顺序: 6
块内总数: 19
知识大类: "数项级数与无穷乘积"
大类序号: 3
专题: "正项级数的临界判别"
专题序号: 2
专题内顺序: 3
专题内总数: 4
---

7.Gauss判别法: $\frac{a_{n}}{a_{n+1}}=\lambda+\frac{\mu}{n}+O(\frac{1}{n^{1+\varepsilon}})$

(d’Alembert): $\lambda>1$ 收敛, $\lambda<1$ 发散

(Raabe): $\lambda=1$ 时, $\mu>1$ 收敛, $\mu<1$ 发散

## 证明思路

逐级检视展开的各项：先看常数项 $\lambda$ 能否使比值脱离 $1$；若 $\lambda=1$，再考察 $1/n$ 项系数 $\mu$；当两者同时处于临界值 $1$ 时，余项 $O(n^{-1-\varepsilon})$ 远小于 $1/(n\ln n)$，从而落入 Bertrand 判别法的发散区间。

## 前两种情形的补证

**Step 1（$\lambda\ne 1$：归约到比值判别法）**　由展开式直接取极限得 $\lim_{n\to\infty}\frac{a_{n+1}}{a_n}=\frac{1}{\lambda}$。

- 若 $\lambda>1$，取 $q\in(1/\lambda,1)$，则存在 $N$ 使对一切 $n\ge N$ 有

$$
\frac{a_{n+1}}{a_n} < q < 1 \implies a_n \le a_N q^{n-N},
$$

由 d'Alembert 比值判别法知 $\sum a_n$ 收敛。

- 若 $\lambda<1$，则当 $n$ 充分大时 $\frac{a_{n+1}}{a_n}>1$，通项最终严格递增且远离 $0$：

$$
a_{n+1} > a_n \quad (\forall n\ge N) \implies a_n \not\to 0,
$$

故 $\sum a_n$ 发散。

**Step 2（$\lambda=1,\ \mu\ne 1$：归约到 Raabe 判别法）**　当 $\lambda=1$ 时，代入展开式计算 Raabe 判别量：

$$
n\left(\frac{a_n}{a_{n+1}} - 1\right) = \mu + O\!\left(\frac{1}{n^\varepsilon}\right) \xrightarrow{n\to\infty} \mu.
$$

直接由[[Raabe 判别法|Raabe 判别法]]立得：$\mu>1$ 时级数收敛，$\mu<1$ 时级数发散。

## 原稿中的临界情形

**Step 1**

(Bertrand): $\lambda=\mu=1$ 时发散:因为 $\forall$ fixed $\varepsilon>0$ , $\frac{1}{n^{1+\varepsilon}}=\frac{1}{n}\cdot\frac{1}{n^{\varepsilon}}<\frac{1}{n}\cdot\frac{1}{\ln n}$ ( $n\to\infty$ )

> [!note]- Remark
> 当 $\lambda=\mu=1$ 时套用[[Bertrand 判别法|Bertrand 判别法]]：余项乘以 $n\ln n$ 为 $O\bigl((\ln n)/n^\varepsilon\bigr)\to0<1$，故级数必发散。

## 回看证明

例如 $a_n=1/(n+1)$ 的倒比为 $1+1/n+O(n^{-2})$，在临界情形下立即判得发散。注意余项必须强于 $O(n^{-1-\varepsilon})$：若仅写成 $o(1/n)$，则无法排除 $2/(n\ln n)$ 这类高阶修正，便会把收敛级数误判为发散。

---

> **知识大类**　[[00 数项级数与无穷乘积总览|03 · 数项级数与无穷乘积]]
> **所属专题**　[[00 数项级数与无穷乘积总览#02 · 正项级数的临界判别|正项级数的临界判别]]　·　专题内顺序 **03 / 04**
> **专题路线**　上一篇：[[Raabe 判别法|02 · Raabe 判别法]]　｜　下一篇：[[Bertrand 判别法|04 · Bertrand 判别法]]　｜　[[数学分析导读|返回专题地图]]
> **原稿**　[数分.docx](file:///C:/Users/djh/Desktop/%E6%95%B0%E5%88%86.docx)
