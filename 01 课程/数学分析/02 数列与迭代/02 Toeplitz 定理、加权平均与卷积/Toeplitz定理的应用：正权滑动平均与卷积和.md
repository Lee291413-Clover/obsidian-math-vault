---
tags:
  - math
  - 数学分析
  - 类型/例题
  - 细讲
aliases:
  - 正权反序平均的极限
  - 非负可和核的卷积
  - "02 Toeplitz定理的应用：正权滑动平均与卷积和"
  - "04 Toeplitz定理的应用：正权滑动平均与卷积和"
理论块: 极限理论
理论代码: L
块内顺序: 4
块内总数: 53
知识大类: "数列与迭代"
大类序号: 2
专题: "Toeplitz 定理、加权平均与卷积"
专题序号: 2
专题内顺序: 2
专题内总数: 7
顺序: 31
---

## proposition

设实（或复）数列 $a_n\to a$（$n\to\infty$）。

1. **正权反序平均**：设 $p_k>0$（$k\ge 1$），部分和 $S_n=\sum_{k=1}^n p_k$ 满足 $\lim_{n\to\infty}\dfrac{p_n}{S_n}=0$。则

$$
\lim_{n\to\infty}\frac{p_n a_1+p_{n-1}a_2+\cdots+p_1 a_n}{S_n}=a.
$$

2. **非负可和核的卷积**：设 $b_k\ge 0$（$k\ge 1$）且级数 $\sum_{k=1}^\infty b_k=S<\infty$。则

$$
\lim_{n\to\infty}\bigl(a_n b_1+a_{n-1}b_2+\cdots+a_1 b_n\bigr)=aS.
$$

## 直观理解

这两个公式看似都在做“倒序配对”，实则在测度与算子视角下刻画了同一种现象：**卷积算子把紧支集或可和权重作用在收敛数列 $a\in c$ 上时，输出在无穷远处的极限如何被总质量接管**。第一问是归一化到总质量 $1$ 的移动概率平均，第二问则是未归一化的 $\ell^1$ 核作用——总权重本身已收向有限常数 $S$，因此不必再除以任何随 $n$ 增长的尺度因子。

更值得玩味的是“反序”与“正序”的几何张力。在第一问里，权重 $p_1$ 始终贴着序列最靠后的项 $a_n$，权重 $p_n$ 则被甩向最靠前的 $a_1$；正因如此，即便 $S_n$ 收敛于有限数（如 $p_k=k^{-2}$），只要 $p_n/S_n\to 0$，任意固定前项 $a_k$ 的份额仍会衰减到 $0$，全部质量随下标 $n$ 一起滑向无穷远点 $\infty$。相比之下，正序平均 $\frac{1}{S_n}\sum_{k=1}^n p_k a_k$ 的移动质量要逃往 $\infty$，恰好需要相反的条件 $S_n\to+\infty$。

## proof

沿用 [[Toeplitz定理：趋集中的加权平均保持极限|Silverman–Toeplitz 定理]] 的记号，将有限和补零视为下三角矩阵 $T=(t_{nk})$（$k>n$ 时 $t_{nk}=0$）。

**Step 1**　验证正权反序平均的 Toeplitz 条件

令 $t_{nk}=p_{n-k+1}/S_n$（$1\le k\le n$），于是第一问的左端即 $\sum_{k=1}^n t_{nk}a_k$。显然 $t_{nk}>0$，且每行和恒为

$$
\sum_{k=1}^n t_{nk}=\frac{1}{S_n}\sum_{k=1}^n p_{n-k+1}=\frac{S_n}{S_n}=1.
$$

固定 $k\ge 1$，记 $m=n-k+1$。当 $n\ge k$ 时 $1\le m\le n$，因 $p_j>0$ 故部分和递增，有 $S_n\ge S_m>0$，从而

$$
0<t_{nk}=\frac{p_m}{S_n}\le\frac{p_m}{S_m}.
$$

当 $n\to\infty$ 时 $m\to\infty$，由假设 $p_m/S_m\to 0$，夹逼准则推出 $\lim_{n\to\infty}t_{nk}=0$。按非负情形的 Silverman–Toeplitz 定理，即得第一问结论。

> [!note]- Remark
> 此处全程只用到 $S_n$ 的单调递增，完全不要求 $p_k$ 单调。反过来，若对一切 $a\in c$ 该反序平均都收敛于 $\lim a_k$，取 $a=e_1$ 就迫使 $t_{n,1}=p_n/S_n\to 0$，所以 $p_n/S_n\to 0$ 实际上是该反序平均**正则的充要条件**。

**Step 2**　归一化非负可和核并处理退化情形

对于第二问，若 $S=0$，非负性 $b_k\ge 0$ 迫使所有 $b_k=0$，卷积恒为 $0=aS$，结论平凡。

若 $S>0$，令 $t_{nk}=b_{n-k+1}/S$（$1\le k\le n$）。则 $t_{nk}\ge 0$，行和满足

$$
\sum_{k=1}^n t_{nk}=\frac{1}{S}\sum_{j=1}^n b_j\longrightarrow \frac{S}{S}=1\qquad(n\to\infty).
$$

对每个固定的 $k\ge 1$，因级数 $\sum_{j=1}^\infty b_j$ 收敛必有通项 $b_j\to 0$，故当 $n\to\infty$ 时 $n-k+1\to\infty$，于是

$$
t_{nk}=\frac{b_{n-k+1}}{S}\longrightarrow 0.
$$

再次套用 Silverman–Toeplitz 定理，得

$$
\frac{a_n b_1+a_{n-1}b_2+\cdots+a_1 b_n}{S}=\sum_{k=1}^n t_{nk}a_k\longrightarrow a.
$$

两边同乘 $S$，即证 $\sum_{k=1}^n a_{n-k+1}b_k\to aS$。$\square$

> [!note]- Remark
> 退化情形 $S=0$ 单独拆开，避免除以零。若改用一般的带号或复可和核 $b=(b_k)\in\ell^1(\mathbb{N})$（不假设 $b_k\ge 0$），只需取 $t_{nk}=b_{n-k+1}$：此时 $\sup_n\sum_{k=1}^n\lvert t_{nk}\rvert\le\lVert b\rVert_{\ell^1}<\infty$、逐列 $b_{n-k+1}\to 0$、行和 $\sum_{j=1}^n b_j\to S=\sum_{j=1}^\infty b_j$，由 [[反向Toeplitz视角：逐列收敛加行和一致有界|Kojima–Schur 判据]]（也可直接将 $a_k$ 拆为 $a+(a_k-a)$）同样推出 $(a*b)_n\to aS$。

## 证明的直观思路

直接把 $a_n$ 换算成 $a+\varepsilon_n$ 硬拆，虽也能手算，但容易在双下标 $n-k+1$ 与 $k$ 之间漏掉“固定列究竟对应哪个部分和”的细节。借用 Silverman–Toeplitz 矩阵语言后，只需检查每行非负和的极限与固定列的衰减：第一问借 $S_n\ge S_{n-k+1}$ 把移动分母缩回标准比值 $p_m/S_m$；第二问借收敛级数通项趋零自然消去固定列，再乘回总质量 $S$ 即可。

## 复盘

- **下标对称与衰减来源**：反序配对把固定列 $k$ 映成高下标 $m=n-k+1$，因此逐列趋零都由权序列尾项控制（第一问靠 $p_m/S_m\to 0$，第二问靠 $b_m\to 0$）。
- **正则性与总质量的分离**：第一问自带行和 $1$，重点在核验 $p_n/S_n\to 0$；第二问自带一致 $\ell^1$ 界与通项趋零，最终极限仅多乘一个有限总质量 $S$。
- **可迁移模板**：遇到带离散卷积 $(a*b)_n$ 的极限时，先看是否有一列在 $\ell^1$ 中或经部分和归一化后满足正则矩阵条件。

## 补充

普通平均的极限还决定对数平均的极限。[[Cesàro 平均、对数平均与慢振荡条件|平均法的逆向问题]]进一步说明，增加怎样的振荡条件才能恢复单项极限。

### 正序平均 vs 反序平均：正则条件对照表

设 $p_k>0$，$S_n=\sum_{k=1}^n p_k$。下表对比同一权重列在正序与反序两种配对下的正则性：

| 典型权重 $p_k$ | $S_n$ 行为 | $p_n/S_n$ 行为 | 正序 $\frac{1}{S_n}\sum p_k a_k$（需 $S_n\to\infty$） | 反序 $\frac{1}{S_n}\sum p_{n-k+1} a_k$（需 $p_n/S_n\to 0$） |
| --- | --- | --- | --- | --- |
| $p_k=k^\alpha$（$\alpha>-1$） | $\sim\frac{n^{\alpha+1}}{\alpha+1}\to\infty$ | $\sim\frac{\alpha+1}{n}\to 0$ | 正则 | 正则 |
| $p_k=2^k$ | $2^{n+1}-2\to\infty$ | $\to\frac{1}{2}\ne 0$ | 正则 | **非正则**（权重集中于 $a_1$） |
| $p_k=k^{-2}$ | $\to\frac{\pi^2}{6}<\infty$ | $\to 0$ | **非正则**（质量留在有限项） | 正则（质量滑向 $a_n,a_{n-1},\dots$） |

### 推论与锐界：Mertens 定理及条件收敛反例

- **两行证明 Mertens 定理**：设 $\sum_{k=1}^\infty u_k=U$ 收敛、$\sum_{k=1}^\infty v_k=V$ **绝对收敛**，记 $U_m=\sum_{i=1}^m u_i$。Cauchy 乘积部分和可交换求和次序写成

$$
W_n=\sum_{k=1}^n\sum_{j=1}^k u_{k-j+1}v_j=\sum_{j=1}^n v_j U_{n-j+1}.
$$

对 $a_m=U_m\to U$ 与 $b_j=v_j\in\ell^1$ 应用第二问的带号 $\ell^1$ 版本，立即得 $W_n\to UV$（对比 [[重排、二重级数与柯西乘积]]）。

- **绝对可和不能弱化为条件收敛**：若仅假设 $\sum_{k=1}^\infty b_k=S$ 条件收敛而 $b\notin\ell^1$，结论失效。取 $a_k=b_k=(-1)^{k-1}/\sqrt{k}$：此时 $a_n\to 0$ 且 $\sum b_k$ 按 Leibniz 判据收敛，但由 AM–GM 不等式 $\sqrt{k(n-k+1)}\le\frac{n+1}{2}$，

$$
\left\lvert\sum_{k=1}^n a_{n-k+1}b_k\right\rvert=\sum_{k=1}^n\frac{1}{\sqrt{k(n-k+1)}}\ge\frac{2n}{n+1}\ge 1\quad(n\ge 1),
$$

故卷积不趋于 $aS=0$。

### 平均趋零时，单项还可能很大吗

设 $a_k>0$，$S_n=\sum_{k=1}^n a_k=o(n)$。把 $a_{2^j}$ 取为 $1$，其余取为 $1/k$，就能看出 $a_n$ 未必趋零。若再有
$$
a_{m+n}\le F(a_m,a_n),\qquad \lim_{u,v\downarrow0}F(u,v)=0,
$$
结论便成立。对 $\varepsilon>0$ 取 $\delta>0$ 使 $0<u,v<\delta$ 时 $F(u,v)<\varepsilon$。若 $a_n\ge\varepsilon$，每种拆分 $n=k+(n-k)$ 中至少一项不小于 $\delta$，从而
$$
2S_{n-1}=\sum_{k=1}^{n-1}(a_k+a_{n-k})\ge(n-1)\delta .
$$
这对充分大的 $n$ 不可能成立。关键在于一个大项会迫使此前出现一批大项。

若仅知 $a_k\ge0,\ S_n/n\to L<\infty$，仍有 $a_n/n\to0$，因为 $a_n=S_n-S_{n-1}$。将最大值分成有限头部及满足 $a_k\le\varepsilon k$ 的尾部，得 $\max_{k\le n}a_k/n\to0$。故每个 $p>1$ 都满足
$$
\frac1{n^p}\sum_{k=1}^n a_k^p
\le\left(\frac{\max_{k\le n}a_k}n\right)^{p-1}\frac{S_n}n\longrightarrow0.
$$

## 高阶/现代视角

### 现代分析视角：$\ell^1$ 对 $c$ 的卷积作用与生成函数求值

若将下标平移为 $0$ 起始，因果卷积 $(b*a)_n=\sum_{j=0}^n b_j a_{n-j}$ 把 $\ell^1(\mathbb{N}_0)$ 变成一个交换 Banach 代数，并使 $c$ 成为其 Banach 模：由离散 Young 不等式有 $\lVert b*a\rVert_\infty\le\lVert b\rVert_{\ell^1}\lVert a\rVert_\infty$，且零极限子空间 $c_0$ 在卷积下封闭（$\ell^1*c_0\subseteq c_0$）。第二问的复核版本正是说：极限泛函 $\Lambda_\infty(a)=\lim a_n$ 在卷积作用下满足乘性关系

$$
\Lambda_\infty(b*a)=\widehat{b}(1)\,\Lambda_\infty(a),\qquad \widehat{b}(z):=\sum_{j=0}^\infty b_j z^j.
$$

这可以看作“序列卷积”与“生成函数在 $z=1$ 处求值”的相容性（详见 [[生成函数的系数渐近：指数修正与平方根主项]] 与概率测度上的 [[11 有限测度的卷积]]）。特别地，取 $p_k\equiv 1$ 时 $p_n/S_n=1/n\to 0$，第一问退化为算术平均；更一般地，在群/半群上与正则概率核做卷积总是平滑并传递无穷远行为。

## 可提炼出的技术和思想

- [[Toeplitz定理：趋集中的加权平均保持极限]]：两问的充要性判定与有符号 $\ell^1$ 推广都直接立足于此。
- [[两个趋零序列的卷积：绝对可和尾项控制整体]]：将第二问中 $b\in\ell^1$ 替换为“随 $n$ 变化的 $\ell^1$ 有界核”，并转向 $c_0$ 情形。
- [[重排、二重级数与柯西乘积]]：Mertens 定理是第二问在部分和序列上的直接体现。
- [[生成函数的系数渐近：指数修正与平方根主项]]：复核版本 $\Lambda_\infty(b*a)=\widehat{b}(1)\Lambda_\infty(a)$ 在奇点分析中的实际用处。

## 应用和例子

**练习**

在第一问中，如果将条件 $p_n/S_n\to 0$ 替换成“$\sum_{n=1}^\infty p_n=+\infty$”，对所有收敛数列 $a_n\to a$ 是否仍一定有 $\frac{1}{S_n}\sum_{k=1}^n p_{n-k+1}a_k\to a$？若将权重改成 $p_k=k!$，正序与反序平均各自怎样表现？用 $\widehat{\mathbb{N}}$ 上的弱星收敛描述这两种极限行为。

> [!question]- 提示
> 检验 $t_{n,1}=p_n/S_n$ 在 $p_k=k!$ 时趋于什么；再看正序时每个固定列 $p_k/S_n$ 是否趋于 $0$。

> [!tip]- 答案
> **不成立。** $\sum p_n=+\infty$ 只保证正序平均正则，反序平均还必须满足 $p_n/S_n\to 0$。取 $p_k=k!$ 时 $S_n=\sum_{k=1}^n k!\sim n!$，于是
>
> $$
> \frac{p_n}{S_n}=\frac{n!}{S_n}\longrightarrow 1,\qquad \frac{p_{n-j}}{S_n}\longrightarrow 0\quad(j\ge 1).
> $$
>
> 这意味着反序平均的测度 $\mu_n^{\mathrm{rev}}=\sum_{k=1}^n\frac{p_{n-k+1}}{S_n}\delta_k$ 在 $\sigma(c^*,c)$ 下弱星收敛于 **$\delta_1$**（几乎所有权重停在 $a_1$ 上，极限是 $a_1$ 而非 $a$）；而正序平均的测度 $\mu_n^{\mathrm{fwd}}=\sum_{k=1}^n\frac{p_k}{S_n}\delta_k$ 则有 $\frac{p_n}{S_n}\to 1$、固定列 $\frac{p_k}{S_n}\to 0$，它弱星收敛于 **$\delta_\infty$**（且直接取到极限 $a$，实质上与 $\delta_n$ 渐近重合）。

### 二项平均

设 $a_k\to L$，$0<p<1$ 固定。对每个固定的 $k$，
$$
t_{nk}=\binom nk p^k(1-p)^{n-k}
=O_k(n^k(1-p)^n)\to0,\qquad \sum_{k=0}^n t_{nk}=1 .
$$
由非负权的 Toeplitz 定理，$\sum_{k=0}^nt_{nk}a_k\to L$。参数也可随 $n$ 变化，只要 $0\le p_n\le1$ 且 $np_n\to\infty$。这是因为当 $n>2k$ 时，
$$
t_{nk}\le\frac{(np_n)^k}{k!}\exp(-np_n/2)\to0.
$$
若 $p_n=1/n$，则第零列趋于 $e^{-1}$，取 $a_k=\mathbf1_{\{k=0\}}$ 即见结论失效。

> [[00 数列与迭代总览|02 · 数列与迭代]]　›　[[00 数列与迭代总览#02 · Toeplitz 定理、加权平均与卷积|Toeplitz 定理、加权平均与卷积]]　·　专题内顺序 **02 / 07**

---
[[Toeplitz定理：趋集中的加权平均保持极限|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[Cesàro 平均、对数平均与慢振荡条件|下一页]]
