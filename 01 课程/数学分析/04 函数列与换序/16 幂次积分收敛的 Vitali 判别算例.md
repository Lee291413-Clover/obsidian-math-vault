---
tags:
- math
- 数学分析
- 类型/定理
- 细讲
顺序: 75
出处: 数分.docx
原稿段: 294–297
---

Vitali收敛定理: $p\in[0,\infty)$ , $f_{n}\in L^{p}$ , $f_{n}\to f$ a.e.,then $\lim||f_{n}-f||_{p}=0$ iff

i): $\{|f_{n}|^{p}\}$ 一致可积: $\forall\varepsilon>0\exists\delta>0$ such that $\mu(E)<\delta\Rightarrow$ $\forall n$ , $\int_{E}|f_{n}|^{p}<\varepsilon$

ii): $\{|f_{n}|^{p}\}$ is tight: $\forall\varepsilon>0\exists\mu(A)<\infty$ such that $\forall n$ , $\int_{X\setminus A}|f_{n}|^{p}<\varepsilon$

( $\mu(X)<\infty\Rightarrow$ $\{|f_{n}|^{p}\}$ is tight,since $\int_{X\setminus X}|f_{n}|^{p}=0<\varepsilon$ )

> [!note] Remark
> 准确而言这里要求 $0<p<\infty$：$p\ge 1$ 时按通常的 $L^p$ 范数理解，$0<p<1$ 时则对应 $\int |f_n-f|^p\to 0$；而 $p=0$ 处无法按此公式定义范数。

## 直观理解

仅靠几乎处处收敛，质量仍可能通过两种方式逃逸：一是把越来越高的峰压进测度趋于 $0$ 的集合（如 $n^{1/p}\mathbf1_{(0,1/n)}$），二是保持高度与宽度不变而整体漂向无穷远（如 $\mathbf1_{(n,n+1)}$）。在实轴的 Lebesgue 测度下，这两列函数都逐点趋于 $0$，但它们的 $p$ 次积分恒为 $1$。原稿中的一致可积性与紧性（tightness）正好分别排除了这两种病态情形。

## 证明思路

将 $u_n=|f_n|^p$ 与 $v_n=|f_n-f|^p$ 都视为 $L^1$ 中的非负函数，利用基本不等式在 $u_n$ 与 $v_n$ 之间互相传递一致可积性与紧性，最后对几乎处处趋于 $0$ 的 $v_n$ 应用 $L^1$ 版本的[[28 Vitali 收敛定理|Vitali 收敛定理]]即可。

## 补证

记 $u_n:=|f_n|^p$、$v_n:=|f_n-f|^p$ 与 $C_p:=\max(1,2^{p-1})$，由幂函数的次加性可得双向控制：

$$
u_n \le C_p\bigl(v_n + |f|^p\bigr), \qquad v_n \le C_p\bigl(u_n + |f|^p\bigr).
$$

**Step 1（必要性）**　设 $\int_X v_n\to 0$。任给 $\varepsilon>0$，取 $N$ 使对一切 $n\ge N$ 有 $C_p\int_X v_n<\varepsilon/2$；再由 $|f|^p\in L^1$ 选取 $\delta_0>0$ 与有限测度集 $A_0$，使 $\mu(E)<\delta_0\Rightarrow C_p\int_E|f|^p<\varepsilon/2$ 且 $C_p\int_{X\setminus A_0}|f|^p<\varepsilon/2$。于是对一切 $n\ge N$：

$$
\int_E u_n \le C_p\int_X v_n + C_p\int_E |f|^p < \varepsilon, \qquad \int_{X\setminus A_0} u_n \le C_p\int_X v_n + C_p\int_{X\setminus A_0} |f|^p < \varepsilon.
$$

对前有限项 $u_1,\dots,u_{N-1}\in L^1$ 各自取小集阈值 $\delta_k$ 与有限测度集 $A_k$，令 $\delta=\min_{0\le k<N}\delta_k$、$A=\bigcup_{k=0}^{N-1}A_k$，即得整列 $\{u_n\}$ 的一致可积性与紧性。

**Step 2（验证 $f\in L^p$）**　反向证明时若未事先假定 $f\in L^p$，先由紧性取有限测度集 $A$ 使 $\sup_n\int_{X\setminus A}u_n\le 1$；再由一致可积性取 $\delta>0$ 使 $\mu(E)<\delta\Rightarrow\sup_n\int_E u_n\le 1$。在有限测度集 $A$ 上用 Egorov 定理挖去测度小于 $\delta$ 的 $E$，使 $f_n\rightrightarrows f$ 于 $A\setminus E$，从而存在 $N$ 使对一切 $n\ge N$ 在 $A\setminus E$ 上 $|f_n-f_N|\le 1$。将全空间拆为三块估计：

$$
\begin{aligned}
\int_X u_n &= \int_{X\setminus A} u_n + \int_E u_n + \int_{A\setminus E} |f_n|^p \\
&\le 1 + 1 + C_p\left(\int_{A\setminus E} |f_N|^p + \mu(A\setminus E)\right) < \infty \quad (n\ge N).
\end{aligned}
$$

由此 $\sup_n\int_X u_n<\infty$，再由 Fatou 引理立得

$$
\int_X |f|^p \le \liminf_{n\to\infty}\int_X u_n < \infty \implies f\in L^p.
$$

**Step 3（充分性）**　既然 $f\in L^p$，由第二个控制不等式知 $\{v_n\}$ 同样满足一致可积性与紧性，且 $v_n\to 0$ 几乎处处；应用 $L^1$ 版本的[[28 Vitali 收敛定理|Vitali 收敛定理]]即得

$$
\lim_{n\to\infty}\int_X |f_n-f|^p = \lim_{n\to\infty}\int_X v_n = 0.
$$

## 怎样往下检验

分别见[[14 一致可积性的高次矩判别（分析版）|一致可积性的高次矩判别（分析版）]]和[[15 紧性的控制函数与权重判别（分析版）|紧性的控制函数与权重判别（分析版）]]。

---
[[15 紧性的控制函数与权重判别（分析版）|上一页]]　·　[[数学分析导读|数学分析目录]]　·　[[01 变上限积分与瑕点处的极限|下一页]]　·　[数分.docx](file:///C:/Users/djh/Desktop/%E6%95%B0%E5%88%86.docx)
