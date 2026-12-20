---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 细讲
aliases:
  - 经典乘积极限结论
  - 加权级数收敛推出未加权部分和乘权重为零
  - "05 加权级数收敛：Abel变换把未加权部分和压到趋零因子"
  - "14 加权级数收敛：Abel变换把未加权部分和压到趋零因子"
理论块: 级数理论
理论代码: R
块内顺序: 14
块内总数: 19
知识大类: "数项级数与无穷乘积"
大类序号: 3
专题: "交错级数、Abel 变换与振荡求和"
专题序号: 4
专题内顺序: 5
专题内总数: 6
---

## 命题

设实数列 $(a_n)$ 满足 $a_1 \ge a_2 \ge \cdots \ge 0$ 且 $\lim_{n\to\infty} a_n = 0$，$(b_n)$ 为实数列（或复数列）。若级数 $\sum_{n=1}^{\infty} a_n b_n$ 收敛，则

$$
a_n \sum_{j=1}^{n} b_j \longrightarrow 0 \qquad (n \to \infty). \tag{1}
$$

特别地，取 $a_n = 1/n$ 可得 Kronecker 引理的常用特例：若 $\sum_{n=1}^{\infty} b_n / n$ 收敛，则 $(b_1 + b_2 + \cdots + b_n)/n \to 0$。

## 直观理解：

命题并不要求 $\sum b_n$ 收敛，甚至不要求 $\sum a_n b_n$ 绝对收敛；真正阻止 $b_1 + \cdots + b_n$ 以 $1/a_n$ 的速度发散的，是带权尾段和的一致微小性与权重单调下降之间的耦合。

若直接对每一项用 $\lvert b_j \rvert = \lvert a_j b_j \rvert / a_j$ 放缩，三角不等式会破坏正负振荡，把条件收敛的尾段和换成发散的 $\sum \lvert a_j b_j \rvert$。改用尾段部分和 $C_j = \sum_{i=N+1}^{j} a_i b_i$ 后，相邻项的抵消被先期保存下来；再乘以递减权重 $a_j$ 的倒数 $1/a_j$ 做分部求和，增加的权重系数恰为单调递增序列，从而使绝对值估计退化为望远镜相消，最终把放大倍率精确锁定在 $1/a_n$ 的常数倍以内。

若把 $c_n = 1/a_n \uparrow +\infty$ 视作尺度因子，这就是经典的 **Kronecker 引理**：加权后依然收敛的数列，其未加权累计和相对于尺度因子 $c_n$ 必然是小量 $o(c_n)$。而且这个结论完全不依赖 $a_n$ 的衰减快慢。

## 证明

### Step 1：退化情形排除与 Cauchy 尾段截断

若存在 $N_0 \ge 1$ 使得 $a_{N_0} = 0$，则由 $a_n$ 单调非负可知对一切 $n \ge N_0$ 都有 $a_n = 0$，此时 $a_n \sum_{j=1}^{n} b_j = 0$，(1) 平凡成立。以下假设每个 $a_n > 0$。

任给 $\varepsilon > 0$。由于 $\sum_{i=1}^{\infty} a_i b_i$ 收敛，由 Cauchy 准则存在正整数 $N$，使得对一切 $j \ge N+1$，尾段部分和满足

$$
C_j := \sum_{i=N+1}^{j} a_i b_i, \qquad \lvert C_j \rvert \le \varepsilon \quad (j \ge N+1). \tag{2}
$$

为使边界项形式统一，补记 $C_N := 0$。

> [!note]- Remark
> 此处只需尾段部分和满足 $\lvert C_j \rvert \le \varepsilon$，并不涉及 $\sum \lvert a_i b_i \rvert < \infty$。把截断起点设为 $N+1$ 并令 $C_N = 0$，是为了让后续的 $a_j b_j = C_j - C_{j-1}$ 从 $j = N+1$ 起无缝成立，避免在端点处单独讨论。

### Step 2：分部求和与同号望远镜估计

固定任意 $n > N$。利用 $a_j > 0$ 将 $b_j$ 写作 $(C_j - C_{j-1})/a_j$，对 $j = N+1, \dots, n$ 执行 [[分部求和法（Abel 变换）]]：

$$
\begin{aligned}
\sum_{j=N+1}^{n} b_j
&= \sum_{j=N+1}^{n} \frac{C_j - C_{j-1}}{a_j} \\
&= \frac{C_n}{a_n} - \frac{C_N}{a_{N+1}} + \sum_{j=N+1}^{n-1} C_j \left(\frac{1}{a_j} - \frac{1}{a_{j+1}}\right) \\
&= \frac{C_n}{a_n} + \sum_{j=N+1}^{n-1} C_j \left(\frac{1}{a_j} - \frac{1}{a_{j+1}}\right).
\end{aligned} \tag{3}
$$

（当 $n = N+1$ 时，末项视作空和 $0$。）因为 $(a_j)$ 为正且单调递减，对每个 $j$ 均有 $\frac{1}{a_j} - \frac{1}{a_{j+1}} \le 0$，即所有差分系数同号。对 (3) 取绝对值并代入 $\lvert C_j \rvert \le \varepsilon$，差分翻号后构成 [[望远镜求和]]：

$$
\begin{aligned}
\left\lvert \sum_{j=N+1}^{n} b_j \right\rvert
&\le \frac{\lvert C_n \rvert}{a_n} + \sum_{j=N+1}^{n-1} \lvert C_j \rvert \left(\frac{1}{a_{j+1}} - \frac{1}{a_j}\right) \\
&\le \frac{\varepsilon}{a_n} + \varepsilon \sum_{j=N+1}^{n-1} \left(\frac{1}{a_{j+1}} - \frac{1}{a_j}\right) \\
&= \frac{\varepsilon}{a_n} + \varepsilon \left(\frac{1}{a_n} - \frac{1}{a_{N+1}}\right) \\
&= \varepsilon \left(\frac{2}{a_n} - \frac{1}{a_{N+1}}\right).
\end{aligned} \tag{4}
$$

> [!note]- Remark
> 第 (4) 步正是单调性唯一发力的位置：$\lvert 1/a_j - 1/a_{j+1} 
vert = 1/a_{j+1} - 1/a_j$ 使内部项逐一抵消，不会积累出随 $n$ 增长的额外总变差。反观这一步骤，若将“单调递减”放宽为“$\lvert a_n 
vert \sum_{k=1}^{n-1} \lvert a_{k+1}^{-1} - a_k^{-1} 
vert$ 一致有界”，估计同样可以闭合，这正是下文“补充”中 Toeplitz 算子视角的准确边界。

### Step 3：乘回权重消除刻度并拆分首尾

将 (4) 两端同乘正数 $a_n$，原本未知增长速度的因子 $1/a_n$ 恰好被完全抵消：

$$
a_n \left\lvert \sum_{j=N+1}^{n} b_j \right\rvert
\le \varepsilon \left(2 - \frac{a_n}{a_{N+1}}\right)
\le 2\varepsilon. \tag{5}
$$

最后把全部部分和拆成固定的前 $N$ 项与已受控的尾段，由三角不等式得

$$
\left\lvert a_n \sum_{j=1}^{n} b_j \right\rvert
\le a_n \left\lvert \sum_{j=1}^{N} b_j \right\rvert + a_n \left\lvert \sum_{j=N+1}^{n} b_j \right\rvert
\le a_n \left\lvert \sum_{j=1}^{N} b_j \right\rvert + 2\varepsilon. \tag{6}
$$

固定 $N$ 后，$\left\lvert \sum_{j=1}^{N} b_j \right\rvert$ 是与 $n$ 无关的常数；因 $a_n \to 0$，对 (6) 关于 $n \to \infty$ 取上极限即有

$$
\limsup_{n\to\infty} \left\lvert a_n \sum_{j=1}^{n} b_j \right\rvert \le 2\varepsilon.
$$

由 $\varepsilon > 0$ 的任意性，极限 (1) 成立。$\square$

> [!note]- Remark
> 首尾拆分的分工非常清晰：尾段和用 Cauchy 一致小与单调望远镜控制在 $2\varepsilon$ 以内；前 $N$ 项即便量级极大，只要 $N$ 固定，就必定被 $a_n \to 0$ 压向零。这里 $a_n \to 0$ 与单调递减分别承担“抹去有限历史”与“消除尾段振荡放大”两项独立任务。

## 证明的直观思路

天真做法是直接把 $\lvert \sum_{j=N+1}^n b_j \rvert$ 放成 $\sum_{j=N+1}^n \lvert a_j b_j \rvert / a_j$，这会立刻丢失级数条件收敛自带的正负抵消，导致右侧无法收口。破局点在于先把带权尾段和 $C_j = \sum_{i=N+1}^j a_i b_i$ 当成整体，借 $b_j = (C_j - C_{j-1})/a_j$ 做一次分部求和，把权重变化转移到递增数列 $1/a_j$ 的差分上；同号差分经过望远镜相消后仅余 $2/a_n$ 的量级，乘回 $a_n$ 恰将未知刻度消去，最后用 $a_n \to 0$ 消除前 $N$ 项的固定历史。

## 复盘

- **力量分工**：Cauchy 准则负责提取一致小的尾段和 $\lvert C_j \rvert \le \varepsilon$；单调递减确保差分 $\frac{1}{a_{j+1}} - \frac{1}{a_j} \ge 0$ 同号望远镜相消；$a_n \to 0$ 负责抹掉固定开头 $a_n \sum_{j=1}^N b_j$。
- **与 Dirichlet/Abel 判别法的对偶关系**：[[Abel 变换与振荡求和]]、[[Abel 引理与部分和估计]] 和 [[Abel 与 Dirichlet 判别法]] 是用“$a_n \downarrow 0$ + 未加权部分和有界”推出 $\sum a_n b_n$ 收敛；本定理则反过来，用“$a_n \downarrow 0$ + $\sum a_n b_n$ 收敛”约束未加权部分和的增长速率不超过 $o(1/a_n)$。
- **常数不依赖于衰减速度**：因子 $2$ 是绝对常数，与 $a_n$ 是按 $1/\ln n$ 慢速衰减还是按 $2^{-n}$ 指数衰减毫无关系。

## 补充

### 1. 现代分析升维：Toeplitz 算子重构与全变差充要条件

设 $a_n \in \mathbb{C} \setminus \{0\}$ 且 $a_n \to 0$。令 $S_k := \sum_{j=1}^{k} a_j b_j$（$S_0 := 0$），则“$\sum_{n=1}^{\infty} a_n b_n$ 收敛”等价于部分和序列 $S = (S_k)$ 属于收敛数列空间 $c$。对 $k=1,\dots,n$ 将 $b_k = (S_k - S_{k-1})/a_k$ 代入并做 Abel 变换，可得

$$
\begin{aligned}
a_n \sum_{k=1}^{n} b_k
&= a_n \left(\frac{S_n}{a_n} + \sum_{k=1}^{n-1} S_k \left(\frac{1}{a_k} - \frac{1}{a_{k+1}}\right)\right) \\
&= S_n - \sum_{k=1}^{n-1} t_{n,k} S_k,
\end{aligned}
$$

其中下三角矩阵权重为 $t_{n,k} := a_n \left(\frac{1}{a_{k+1}} - \frac{1}{a_k}\right)$（$1 \le k \le n-1$），$k \ge n$ 时 $t_{n,k} = 0$。核验 [[Toeplitz定理：趋集中的加权平均保持极限|Toeplitz 定理]] 的三条判据：

- **逐列趋零**：固定 $k$ 后，因 $a_n \to 0$ 有 $t_{n,k} \to 0$。
- **行和趋一**：$\sum_{k=1}^{n-1} t_{n,k} = a_n \left(\frac{1}{a_n} - \frac{1}{a_1}\right) = 1 - \frac{a_n}{a_1} \to 1$。
- **行 $\ell^1$ 范数一致有界**：当 $a_n > 0$ 单调递减时 $t_{n,k} \ge 0$，于是 $\sum_{k=1}^{n-1} \lvert t_{n,k} \rvert = 1 - \frac{a_n}{a_1} \le 1$。

因此若 $S_k \to S$，则 $\sum_{k=1}^{n-1} t_{n,k} S_k \to S$，进而 $a_n \sum_{k=1}^{n} b_k = S_n - \sum_{k=1}^{n-1} t_{n,k} S_k \to S - S = 0$。

这一视角立刻把“单调递减”推广为精确的**有界变差充要条件**：对 $a_n \neq 0$ 且 $a_n \to 0$，线性泛函列 $\Lambda_n(S) := S_n - \sum_{k=1}^{n-1} t_{n,k} S_k \in c^*$ 在范数 $\|\cdot\|_\infty$ 下的算子范数恰为 $\|\Lambda_n\| = 1 + \sum_{k=1}^{n-1} \lvert t_{n,k} \rvert$（取 $x_k = \overline{\operatorname{sgn}(-t_{n,k})}$（$k<n$）、$x_n=1$、$x_k=0$（$k>n$）即可在 $c_0 \subset c$ 上达到该上确界）。由 [[10 线性泛函与连续对偶空间]] 与 [[26 逐点有界与一致有界]]（Banach–Steinhaus 定理），结论 (1) 对一切使 $\sum a_n b_n$ 收敛的数列 $(b_n)$ 成立，当且仅当

$$
\sup_{n \ge 2} \lvert a_n \rvert \sum_{k=1}^{n-1} \left\lvert \frac{1}{a_{k+1}} - \frac{1}{a_k} \right\rvert < \infty.
$$

### 2. 连续型与概率论接口

- **Stieltjes 分部积分连续版**：若 $a:[1,\infty) \to (0,\infty)$ 单调递减至 $0$，且反常积分 $\int_1^{\infty} a(t)b(t)\,\mathrm{d}t$ 收敛，记 $F(t) = \int_1^t a(s)b(s)\,\mathrm{d}s$，配合 [[37 有界变差的分部积分]] 可得 $a(T)\int_1^T b(t)\,\mathrm{d}t = F(T) - a(T)\int_1^T F(t)\,\mathrm{d}(1/a(t)) \to 0$。
- **强大数定律的关键跳板**：在 [[06 强大数定律]] 的 Kolmogorov 经典证明中，先由方差条件 $\sum_{n=1}^{\infty} \operatorname{Var}(X_n)/n^2 < \infty$ 借助级数收敛定理推出 $\sum (X_n - \mathbb{E}X_n)/n$ 几乎处处收敛，随后一步正是取 $a_n = 1/n$ 代入本命题，立刻得到 $\frac{1}{n}\sum_{k=1}^n (X_k - \mathbb{E}X_k) \to 0$ a.s.。

### 3. 尖锐反例与假设边界

| 被削弱的条件 | 具体构造 | 结果与机制 |
| :--- | :--- | :--- |
| 去掉单调性 | $a_{2m-1}=1/m^3,\ b_{2m-1}=m$; $a_{2m}=1/m,\ b_{2m}=0$ | $a_n \to 0$ 且 $\sum a_n b_n = \sum 1/m^2 = \pi^2/6$ 绝对收敛，但 $a_{2m}\sum_{j=1}^{2m} b_j = (m+1)/2 \to +\infty$；此时 $\lvert a_{2m} \rvert \sum_{k=1}^{2m-1} \lvert a_{k+1}^{-1} - a_k^{-1} \rvert \sim m^3/4 \to \infty$ |
| 去掉 $a_n \to 0$ | $a_n \equiv c > 0$，$b_1 = 1$，$b_n = 0$（$n \ge 2$） | $\sum a_n b_n = c$ 收敛，但 $a_n \sum_{j=1}^n b_j = c \neq 0$；一般地若 $a_n \downarrow c>0$，极限为 $c\sum_{j=1}^\infty b_j$ |
| 尝试逆命题 | $a_n = 1/n$，$b_n = 1/\ln(n+1)$（$n \ge 1$） | $b_n \to 0$ 故 $(b_1+\cdots+b_n)/n \to 0$，但 $\sum_{n=1}^{\infty} \frac{1}{n\ln(n+1)} = +\infty$ 发散 |

## 自检

假设把条件“$a_1 \ge a_2 \ge \cdots > 0$ 单调递减”改为“$a_n > 0$，$a_n \to 0$，且满足几何型衰减 $a_{n+1} \le q a_n$（其中常数 $0 < q < 1$）”，再放宽到“$a_n$ 仅在偶数项处满足 $a_{2m} \le q a_{2m-2}$，但在奇数项处允许局部反弹为 $a_{2m-1} = 2 a_{2m-2}$”：命题 (1) 在后一种含局部反弹的情形下是否依然成立？请用全变差条件判定。

> [!question]- 提示
> 在含局部反弹的情形下，计算从 $k=2j-2$ 到 $k=2j-1$ 再到 $k=2j$ 的两段倒数差 $\left\lvert \frac{1}{a_{2j-1}} - \frac{1}{a_{2j-2}} \right\rvert$ 与 $\left\lvert \frac{1}{a_{2j}} - \frac{1}{a_{2j-1}} \right\rvert$，并与单调递减时的 $\frac{1}{a_{2j}} - \frac{1}{a_{2j-2}}$ 比较常数倍。

> [!tip]- 答案
> 依然成立。令 $c_j := a_{2j} > 0$，题设表明 $c_j \le q c_{j-1}$ 且 $a_{2j-1} = 2 c_{j-1}$。对于每一对 $(2j-2, 2j-1, 2j)$，两段倒数差的绝对值之和为
>
> $$
> \left\lvert \frac{1}{2c_{j-1}} - \frac{1}{c_{j-1}} \right\rvert + \left\lvert \frac{1}{c_j} - \frac{1}{2c_{j-1}} \right\rvert
> = \frac{1}{2c_{j-1}} + \left(\frac{1}{c_j} - \frac{1}{2c_{j-1}}\right)
> = \frac{1}{c_j}.
> $$
>
> 再加上 $\frac{1}{c_j} \ge \frac{1}{q c_{j-1}}$，对 $j = 1, \dots, m$ 求和得到
>
> $$
> \sum_{k=1}^{2m-1} \left\lvert \frac{1}{a_{k+1}} - \frac{1}{a_k} \right\rvert
> = O\!\left(\sum_{j=1}^{m} \frac{1}{c_j}\right)
> \le \frac{C}{c_m} \sum_{r=0}^{m-1} q^r
> \le \frac{C}{(1-q) c_m}.
> $$
>
> 由于 $a_{2m} = c_m$ 且 $a_{2m+1} = 2c_m$，对一切 $n$ 均有 $\lvert a_n \rvert \sum_{k=1}^{n-1} \lvert a_{k+1}^{-1} - a_k^{-1} \rvert$ 一致有界，因此由补充节的全变差判据可知命题 (1) 仍成立。
>
> 反之，若去掉几何衰减 $a_{2j} \le q a_{2j-2}$ 而改为慢衰减 $a_{2j} = 1/j$ 却仍保留固定比例反弹 $a_{2j-1} = 2/j$，则每步多出的反弹损耗为 $\frac{1}{2c_{j-1}} \approx j/2$，累计之和为 $\Theta(m^2)$，乘以 $a_{2m} = 1/m$ 后为 $\Theta(m) \to \infty$，全变差条件破裂，结论随之失效。

---

> **知识大类**　[[00 数项级数与无穷乘积总览|03 · 数项级数与无穷乘积]]
> **所属专题**　[[00 数项级数与无穷乘积总览#04 · 交错级数、Abel 变换与振荡求和|交错级数、Abel 变换与振荡求和]]　·　专题内顺序 **05 / 06**
> **专题路线**　上一篇：[[Abel 与 Dirichlet 判别法|04 · Abel 与 Dirichlet 判别法]]　｜　下一篇：[[三次对称和：调和级数的缺项差|06 · 三次对称和：调和级数的缺项差]]　｜　[[数学分析导读|返回专题地图]]
