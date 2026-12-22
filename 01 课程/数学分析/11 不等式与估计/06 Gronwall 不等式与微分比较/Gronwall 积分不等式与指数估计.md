---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 方法/积分因子
  - 细讲
aliases:
  - "Gronwall积分不等式：积分因子把积分上界化成指数因子"
  - Gronwall积分不等式
  - "01 Gronwall积分不等式：积分因子把积分上界化成指数因子"
  - "19 Gronwall积分不等式：积分因子把积分上界化成指数因子"
理论块: 不等式理论
理论代码: N
块内顺序: 19
块内总数: 60
知识大类: "不等式与估计"
大类序号: 11
专题: "Gronwall 不等式与微分比较"
专题序号: 6
专题内顺序: 1
专题内总数: 9
顺序: 499
---

## theorem

设 $\alpha,\beta,\mu\in C[a,b]$，$\beta\ge0$，并且
$$
\mu(t)\le\alpha(t)+\int_a^t\beta(s)\mu(s)\,ds
\qquad(a\le t\le b). \tag{1}
$$
记 $B(t)=\int_a^t\beta(s)\,ds$，证明：
$$
\mu(t)\le\alpha(t)+\int_a^t\beta(s)\alpha(s)e^{B(t)-B(s)}\,ds. \tag{3}
$$
若进一步 $\alpha$ 在 $[a,b]$ 上非降，则
$$
\mu(t)\le\alpha(t)e^{B(t)}. \tag{4}
$$

## 直观理解

积分不等式难在未知函数 $\mu(t)$ 同时出现在不等号两侧：既在左端被直接比较，又在右端被放进积分号内逐点累积。如果把右端积分整体视为累积量 $F(t)$，自反馈就化为 $F'(t)-\beta(t)F(t)\le \beta(t)\alpha(t)$，再乘以指数积分因子，就能把这种“自己控制自己”的增长锁进显式指数上界中。

## proof

**Step 1**　令 $B(t)=\int_a^t\beta$、$F(t)=\int_a^t\beta\mu$。则 $F\in C^1[a,b]$，$F'=\beta\mu$，并且
$$
\mu(t)\le\alpha(t)+F(t). \tag{2}
$$

**Step 2**　为了消去乘积 $\beta F$，令
$$
C(t)=e^{-B(t)}F(t)-\int_a^t\beta(s)\alpha(s)e^{-B(s)}\,ds.
$$
利用 $B'=\beta$ 求导，再用 (2)：
$$
C'(t)=e^{-B(t)}\bigl(F'(t)-\beta(t)F(t)-\beta(t)\alpha(t)\bigr)
=\beta(t)e^{-B(t)}\bigl(\mu(t)-\alpha(t)-F(t)\bigr)\le0.
$$
又 $C(a)=0$，故 $C(t)\le0$，即
$$
F(t)\le e^{B(t)}\int_a^t\beta(s)\alpha(s)e^{-B(s)}\,ds.
$$
把此式代入 (2)，得到只含已知函数的显式界
$$
\mu(t)\le\alpha(t)+\int_a^t\beta(s)\alpha(s)e^{B(t)-B(s)}\,ds. \tag{3}
$$

> [!note]- Remark
> $\beta\ge0$ 正是在 $C'(t)$ 这一步维持了最后的不等号方向。若 $\beta$ 允许变号，即使 $F$ 仍有定义，乘以 $\beta$ 后也会翻转局部不等号，导致无法再由 $C'\le0$ 推出全局上界。

**Step 3**　若 $\alpha$ 非降，则对 $a\le s\le t$ 有 $\alpha(s)\le\alpha(t)$，可以把它从积分中换成终点的值：
$$
\begin{aligned}
\mu(t)
&\le\alpha(t)+\alpha(t)\int_a^t\beta(s)e^{B(t)-B(s)}\,ds\\
&=\alpha(t)+\alpha(t)\left[-e^{B(t)-B(s)}\right]_{s=a}^{s=t}
=\alpha(t)e^{B(t)}.
\end{aligned} \tag{4}
$$

> [!note]- Remark
> 这一步少不得 $\beta\ge0$ 和 $\alpha$ 的非降性。比如在 $[0,1]$ 上取 $\alpha(t)=1-t$、$\beta\equiv1$、$\mu\equiv1$，则 (1) 的右端是 $1-t+t=1$，原不等式取等号；但在 $t=1$，(3) 仍得到 $\mu(1)\le1$，若硬把过去的 $\alpha(s)$ 换成 $\alpha(1)$ 却会得到 $1\le0$。没有单调性时，可靠的是 (3)；若只求粗界，记 $M=\sup_{[a,T]}\alpha$，可在 $[a,T]$ 上得到 $\mu(t)\le M e^{B(t)}$。
>
> 界 (4) 也是锐的：对任意常数 $c$（特别地 $c\ge0$）取 $\alpha\equiv c$、$\mu(t)=ce^{B(t)}$，则
> $$
> \alpha(t)+\int_a^t\beta(s)\mu(s)\,ds
> =c+c\int_a^t B'(s)e^{B(s)}\,ds=ce^{B(t)}=\mu(t),
> $$
> 所以 (1) 与 (4) 可以同时取等号。

## 证明的直观思路

最天真的做法是把不等式 (1) 反复代回自身：将 $\mu(s)\le\alpha(s)+\int_a^s\beta\mu$ 代入右端积分，得到二重积分、三重积分……这样虽然也能凑出无穷级数，但当 $\alpha$ 不是常数时，多层嵌套积分很难化简为干净的封闭形式。

转折在于把右端积分整体封装为 $F(t)=\int_a^t\beta\mu$。由于 $F'=\beta\mu$，原不等式立即退化为一阶线性微分不等式 $F'-\beta F\le\beta\alpha$。此时用一阶线性常微分方程的标准积分因子 $e^{-B(t)}$ 乘在两侧，左侧就恰好化为全导数 $(e^{-B}F)'$，而减去 $\int_a^t\beta\alpha e^{-B}$ 后，再也不用对 $\alpha$ 做任何单调性假设，直接积分即可完成分离。

## 复盘

1. **积分化微分的封装技巧**：面对 $\mu(t)\le\alpha(t)+\int_a^t\beta\mu$ 这类 Volterra 型积分不等式，引入累积原函数 $F(t)=\int_a^t\beta\mu$ 是把“积分反馈”转化为“一阶微分不等式”的标准入口。
2. **一般界 (3) 与单调简化界 (4) 的分水岭**：(3) 对任意连续函数 $\alpha$ 均成立；只有当 $\alpha$ 非降（或至少能用上界常数替换）时，积分核 $\beta(s)e^{B(t)-B(s)}$ 才刚好积出 $e^{B(t)}-1$ 并与前项 $\alpha(t)$ 抵消成 $\alpha(t)e^{B(t)}$。

## 补充

[[Peano 存在定理与解的极大延拓|Peano 存在定理与解的极大延拓]]中，线性增长条件通过积分不等式排除了有限时间发散。

对参数变化先用积分不等式证明连续依赖，再由[[标量微分方程的比较定理与最大最小解|严格比较]]证明终值随参数严格单调。

### 古典视角：Picard 逐次逼近与 Volterra 算子的 Neumann 级数

在古典积分方程理论中，定义线性的 Volterra 积分算子
$$
(T\varphi)(t)=\int_a^t\beta(s)\varphi(s)\,ds.
$$
由于 $\beta\ge0$，算子 $T$ 具有保序性（即 $\varphi\le\psi\implies T\varphi\le T\psi$）。因此可对 $\mu\le\alpha+T\mu$ 直接进行迭代：重复代入 $N$ 次后，有
$$
\mu(t)\le\sum_{n=0}^{N-1}(T^n\alpha)(t)+(T^N\mu)(t).
$$
利用 $B'(s)=\beta(s)$ 与分部/换元归纳可得
$$
(T^n 1)(t)=\int_a^t\beta(s)\frac{B(s)^{n-1}}{(n-1)!}\,ds=\frac{B(t)^n}{n!},
$$
从而余项满足 $|(T^N\mu)(t)|\le\|\mu\|_\infty\frac{B(t)^N}{N!}\to0$（$N\to\infty$）。当 $\alpha$ 非降时，结合 $\alpha(s)\le\alpha(t)$ 直接得到
$$
\mu(t)\le\alpha(t)\sum_{n=0}^\infty\frac{B(t)^n}{n!}=\alpha(t)e^{B(t)}.
$$
对一般的 $\alpha$，交换求和与积分次序，同样能把 Neumann 级数 $\sum_{n=0}^\infty(T^n\alpha)(t)$ 精确求和为 (3) 中的预解核形式 $\alpha(t)+\int_a^t\beta(s)\alpha(s)e^{B(t)-B(s)}\,ds$。

## 推广

### 若积分上限超过当前点

给定 $t>0$。若连续正函数 $f$ 满足 $f(x)\ge r\int_0^{x+t} f$ 对一切 $x>0$ 成立，$r>0$，则 $r\le1/(et)$。令 $F(x)=\int_0^x f$，$u=F'/F$，$m=\inf_{x>0}u(x)$。此时
$$
u(x)\ge r\frac{F(x+t)}{F(x)}
=r\exp\left(\int_x^{x+t}u\right)\ge re^{tm}.
$$
取下确界得 $r\le me^{-tm}\le1/(et)$。取 $f(x)=e^{x/t}$，则 $F(x+t)/(et)=e^{x/t}-1/e$，故临界值可达，且 $\int_0^\infty f=\infty$。关键在于取对数导数后，超前的比值由同一个未知函数的下界控制。

## 高阶/现代视角

### 跳跃时刻应该代入哪一侧的值

先看离散不等式。若 $a,c_j,u_j\ge0$ 且 $u_n\le a+\sum_{j<n}c_j u_j$，令 $v_n=a+\sum_{j<n}c_j u_j$，则
$$
v_{n+1}=v_n+c_nu_n\le(1+c_n)v_n,\qquad
u_n\le a\prod_{j<n}(1+c_j).
$$
这与连续情形的指数因子如何拼接？设 $\beta$ 连续，非负函数 $v$ 在有限个跳点之间绝对连续且满足 $v'\le\beta v$，在跳点 $t_j$ 满足
$$
v(t_j+)-v(t_j-)\le c_jv(t_j-).
$$
每段上用积分因子，每个跳点处乘 $1+c_j$。取 $v$ 的右连续代表，设初始时刻 $s$ 不是跳点，便有
$$
v(t)\le v(s)\exp\!\left(\int_s^t\beta(r)\,dr\right)
\prod_{s<t_j\le t}(1+c_j).
$$
原子质量 $c_j$ 乘的是**跳前值**。若把条件改成 $v(t_j+)-v(t_j-)\le c_jv(t_j+)$，当 $0\le c_j<1$ 时因子变成 $1/(1-c_j)$，当 $c_j\ge1$ 时甚至没有上界。比如跳前为一，$c_j=1/2$，两种约定给出的上界分别为 $3/2$ 和 $2$。所以把普通积分换成含原子的测度积分时必须同时规定这一侧的取值。

## 可提炼出的技术和思想

若已先得到一个可导函数的单侧导数界，右端连续，[[辅助函数反推法与乘积求导|反推辅助函数]]允许先对右端取原函数，再用中值定理比较两端。这样无需另证左边的导数黎曼可积。

若初始界是常数，连续代入右边的积分项，会遇到按时间排列的多个变量。[[从有序积分区域看迭代中的阶乘|有序积分区域]]说明了指数展开中的阶乘从何而来，也说明积分权可以随时间变化。

## 注意

### 零点处的临界幂次

设 $f$ 在 $[0,1]$ 连续，在零点有任意阶右导数且各阶导数和函数值都为零，$F(x)=\int_0^x f$。若 $|xf(x)|\le C|F(x)|$，$C>0$，则
$$
\left(x^{-2C}F^2\right)'=2x^{-2C-1}(xfF-CF^2)\le0 .
$$
由 Peano 余项，对每个正整数 $n$ 都有 $f(x)=o(x^n)$，故 $x^{-2C}F^2\to0$。非负函数从零开始递减，只能恒为零。

将左端改为 $|x^{1+\delta}f(x)|$，$\delta>0$ 时取
$$
F(x)=e^{-C/(\delta x^\delta)},\qquad f(x)=Cx^{-1-\delta}F(x)\quad(x>0),
$$
并在零点补零。各次求导都只出现有限个幂函数与同一指数的乘积，故仍完全平坦，却处处取等号。这说明加重奇异性后，零初值不再保证唯一性。

## 应用和例子

**练习**

设 $\alpha,\beta,\mu\in C[a,b]$，$\beta\ge0$，且满足**逆向积分不等式**
$$
\mu(t)\le\alpha(t)+\int_t^b\beta(s)\mu(s)\,ds\qquad(a\le t\le b).
$$
若 $\alpha$ 在 $[a,b]$ 上非增，证明：
$$
\mu(t)\le\alpha(t)\exp\left(\int_t^b\beta(s)\,ds\right)\qquad(a\le t\le b).
$$

> [!question]- 提示
>
> 令 $\tilde B(t)=\int_t^b\beta(s)\,ds$ 与 $G(t)=\int_t^b\beta(s)\mu(s)\,ds$，注意此时 $\tilde B'(t)=-\beta(t)$、$G'(t)=-\beta(t)\mu(t)$，构造 $C(t)=e^{-\tilde B(t)}G(t)-\int_t^b\beta(s)\alpha(s)e^{-\tilde B(s)}\,ds$ 并检查 $C'(t)$ 的符号。

> [!tip]- 答案
>
> 记 $\tilde B(t)=\int_t^b\beta$、$G(t)=\int_t^b\beta\mu$，则 $\tilde B'=-\beta$、$G'=-\beta\mu$，且 $\mu\le\alpha+G$。令
> $$
> C(t)=e^{-\tilde B(t)}G(t)-\int_t^b\beta(s)\alpha(s)e^{-\tilde B(s)}\,ds,
> $$
> 求导得
> $$
> C'(t)=e^{-\tilde B(t)}\bigl(G'(t)+\beta(t)G(t)+\beta(t)\alpha(t)\bigr)
> =\beta(t)e^{-\tilde B(t)}\bigl(\alpha(t)+G(t)-\mu(t)\bigr)\ge0.
> $$
> 因 $C(b)=0$ 且 $t\le b$，故 $C(t)\le0$，即
> $$
> G(t)\le e^{\tilde B(t)}\int_t^b\beta(s)\alpha(s)e^{-\tilde B(s)}\,ds.
> $$
> 当 $\alpha$ 非增时，对 $t\le s\le b$ 有 $\alpha(s)\le\alpha(t)$，代回 $\mu(t)\le\alpha(t)+G(t)$ 得
> $$
> \mu(t)\le\alpha(t)+\alpha(t)\int_t^b\beta(s)e^{\tilde B(t)-\tilde B(s)}\,ds
> =\alpha(t)+\alpha(t)\left[e^{\tilde B(t)-\tilde B(s)}\right]_{s=t}^{s=b}
> =\alpha(t)e^{\tilde B(t)}.
> $$

### 零点处不能先除以自变量

设 $f$ 在 $[0,1]$ 二阶可导，$f(0)=0$ 且 $xf''+2f'=f$。令 $u=xf$，则 $u''=f$ 连续且 $u(0)=u'(0)=0$。两次积分得到
$$
x f(x)=\int_0^x(x-t)f(t)\,dt,\qquad
|f(x)|\le\int_0^x|f(t)|\,dt .
$$
由零初值的积分比较得 $f=0$。把 $x$ 吸收到未知函数中，避免了对奇异系数 $1/x$ 直接套用唯一性定理。

> [[00 不等式与估计总览|11 · 不等式与估计]]　›　[[00 不等式与估计总览#06 · Gronwall 不等式与微分比较|Gronwall 不等式与微分比较]]　·　专题内顺序 **01 / 09**

---
[[数学分析导读|数学分析导读]]　·　[[Peano 存在定理与解的极大延拓|下一页]]
