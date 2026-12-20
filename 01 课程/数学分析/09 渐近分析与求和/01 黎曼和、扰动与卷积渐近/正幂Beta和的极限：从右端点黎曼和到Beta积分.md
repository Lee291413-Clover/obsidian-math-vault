---
tags:
  - math
  - 数学分析
  - 类型/引理
  - 细讲
aliases:
  - Beta核的黎曼和
  - 幂次乘积和的极限
  - "07 正幂Beta和的极限：从右端点黎曼和到Beta积分"
理论块: 渐近分析理论
理论代码: A
块内顺序: 7
块内总数: 45
知识大类: "渐近分析与求和"
大类序号: 9
专题: "黎曼和、扰动与卷积渐近"
专题序号: 1
专题内顺序: 5
专题内总数: 6
---

## 命题

设实数 $p, q \ge 0$。将幂次 $k^p$ 与 $(n+1-k)^q$ 反向配对求和，则

$$
\lim_{n\to\infty} \frac{1}{n^{p+q+1}} \sum_{k=1}^{n} k^p (n+1-k)^q
= \int_{0}^{1} x^p (1-x)^q\,\mathrm{d}x
=: B(p+1, q+1). \tag{1}
$$

这里约定当 $p = 0$ 或 $q = 0$ 时，$0^0 = 1$，即相应的幂因子在闭区间 $[0,1]$ 上恒等于 $1$。

## 直观理解：

若把求和下标按 $x_k = k/n$ 缩放，那么 $k^p$ 与 $(n+1-k)^q$ 恰好落在区间 $[0,1]$ 的对称位置附近，归一化指数 $p + q + 1$ 一方面消去两个幂次的尺度 $n^p$ 与 $n^q$，另一方面留出一个步长因子 $\delta = 1/n$，把离散卷积和化作 Beta 核 $F(x) = x^p(1-x)^q$ 的积分逼近。

它与标准右端点黎曼和唯一的差异在于第二个因子发生了半步/一步下标错位：写的是 $1 - x_{k-1} = 1 - x_k + \delta$，而不是 $1 - x_k$。当 $p, q \ge 0$ 时，连续函数 $t \mapsto t^q$ 在 $[0,1]$ 上一致连续，单步位移 $\delta = 1/n$ 引发的纵向偏差随 $n \to \infty$ 一致归零，错位便在极限中消失。

## 证明

### Step 1：化为右端点黎曼和的错位形式

记步长 $\delta := 1/n$，分点 $x_k := k\delta$（$k = 0, 1, \dots, n$）。由 $k = n x_k$ 及 $n + 1 - k = n(1 - x_{k-1})$（其中 $x_{k-1} = x_k - \delta$），将 (1) 的左端改写为

$$
L_n := \frac{1}{n^{p+q+1}} \sum_{k=1}^{n} k^p (n+1-k)^q
= \frac{1}{n} \sum_{k=1}^{n} x_k^p (1 - x_{k-1})^q. \tag{2}
$$

作为参照，考虑连续函数 $F(x) := x^p (1-x)^q$（$x \in [0,1]$）在等距剖分上的右端点黎曼和：

$$
R_n := \frac{1}{n} \sum_{k=1}^{n} x_k^p (1 - x_k)^q
\longrightarrow \int_{0}^{1} x^p (1-x)^q\,\mathrm{d}x
= B(p+1, q+1) \qquad (n \to \infty). \tag{3}
$$

> [!note]- Remark
> 由于 $p, q \ge 0$，函数 $F(x) = x^p(1-x)^q$ 在闭区间 $[0,1]$ 上连续（在 $p=0$ 或 $q=0$ 时按约定取常值 $1$），因此必为 Riemann 可积，(3) 直接成立。若允许负幂，端点奇性会破坏连续性与有界性，需另作截断处理。

### Step 2：估计单步错位的幂差

作差 $L_n - R_n$ 并注意到 $1 - x_{k-1} = 1 - x_k + \delta$，得

$$
L_n - R_n = \frac{1}{n} \sum_{k=1}^{n} x_k^p \bigl[(1 - x_k + \delta)^q - (1 - x_k)^q\bigr]. \tag{4}
$$

固定 $t \in [0, 1-\delta]$，分三种情形估计非负差量 $\varphi(t) := (t + \delta)^q - t^q$：

- 当 $q = 0$ 时，$\varphi(t) \equiv 0$，此时 $L_n = R_n$；
- 当 $0 < q < 1$ 时，对 $t > 0$ 有 $\varphi'(t) = q\bigl[(t+\delta)^{q-1} - t^{q-1}\bigr] < 0$（因 $q - 1 < 0$），配合右连续性可知 $\varphi$ 在 $[0, \infty)$ 上递减，从而 $0 \le \varphi(t) \le \varphi(0) = \delta^q$（即次可加性）；
- 当 $q \ge 1$ 时，在 $[t, t+\delta] \subset [0,1]$ 上应用 Lagrange 中值定理，存在 $\xi \in (t, t+\delta)$ 使 $\varphi(t) = q \xi^{q-1} \delta$；因 $0 < \xi < 1$ 且 $q - 1 \ge 0$，有 $\xi^{q-1} \le 1$，故 $0 \le \varphi(t) \le q\delta$。

统一记 $r := \min(q, 1)$ 与 $C_q := \max(q, 1)$，则对一切 $q > 0$ 及 $t \in [0, 1-\delta]$ 均有

$$
0 \le (t + \delta)^q - t^q \le C_q \delta^r. \tag{5}
$$

> [!note]- Remark
> 指数 $r = \min(q, 1)$ 刻画了函数 $t \mapsto t^q$ 在原点附近的 Hölder 正则性：$q \ge 1$ 时为 Lipschitz 连续（指数 $1$），$0 < q < 1$ 时仅在 $0$ 附近满足 $q$-Hölder 连续。这里的估计本身并不依赖 $L_n$ 中的求和结构，只依赖单步偏移 $\delta$。

### Step 3：对错位差求和并取极限

若 $q = 0$，则 $L_n - R_n = 0$ 直接回到 (3)。若 $q > 0$，因 $p \ge 0$ 且 $0 < x_k \le 1$，有 $0 < x_k^p \le 1$。将 (5) 取 $t = 1 - x_k \in [0, 1-\delta]$ 代入 (4)，得

$$
0 \le L_n - R_n
\le \frac{1}{n} \sum_{k=1}^{n} 1 \cdot C_q \delta^r
= C_q n^{-r} \longrightarrow 0 \qquad (n \to \infty). \tag{6}
$$

由 (3) 与 (6) 相加，即得 $\lim_{n\to\infty} L_n = B(p+1, q+1)$。$\square$

> [!note]- Remark
> 本步的放缩是单边且逐项一致的：每个括号都非负，证明中并未利用不同项之间的抵消。在下方“补充”的望远镜优化里会看到，正因为没有提前丢弃相邻项的共享端点，误差上界实际上还可以直接压到 $1/n$。

## 证明的直观思路

直接把求和看成某个标准黎曼和会撞上障碍：两个幂因子分别取了右端点 $x_k$ 与左端点 $x_{k-1}$，并非同一个采样点。破局方式是引入真正的右端点黎曼和 $R_n$ 作桥梁，把偏差拆成 $\frac{1}{n}\sum x_k^p\bigl[(1-x_k+\delta)^q - (1-x_k)^q\bigr]$；利用 $t^q$ 在 $[0,1]$ 上的一致 Hölder 连续性，单个括号至多是 $O(\delta^{\min(q,1)})$，取平均后整体误差仍趋于零，无需对两个端点做精细匹配。

## 复盘

- **错位消解的通用模版**：处理形如 $\frac{1}{n}\sum f(x_k) g(x_{k-1})$ 的离散平均时，以 $\frac{1}{n}\sum f(x_k) g(x_k)$ 为参照，只要 $f$ 有界且 $g$ 一致连续，错位误差 $\le \lVert f \rVert_\infty \omega_g(1/n) \to 0$。
- **力量分工**：归一化指数 $p+q+1$ 负责对齐积分尺度；连续性负责 (3) 的 Riemann 可积性；Hölder 连续性负责 (6) 的错位归零。
- **对称性提示**：下标反转 $j = n+1-k$ 说明 $L_n(p,q) = L_n(q,p)$，因此在 Step 2 中总可先选定较光滑的那个指数来估计错位。

## 补充

### 1. 更锋利的望远镜误差界（$O(n^{-1})$ 覆盖全部 $q > 0$）

回到 (4)，其实无需在逐项估计中区分 $q < 1$ 与 $q \ge 1$。记 $t_k := 1 - x_k = (n-k)/n$，则 $t_k + \delta = t_{k-1}$，相邻项恰好首尾相接构成 [[望远镜求和]]：

$$
0 \le L_n - R_n
= \frac{1}{n} \sum_{k=1}^{n} x_k^p (t_{k-1}^q - t_k^q)
\le \frac{1}{n} \sum_{k=1}^{n} (t_{k-1}^q - t_k^q)
= \frac{t_0^q - t_n^q}{n}
= \frac{1}{n} \qquad (p \ge 0,\ q > 0).
$$

无论 $q$ 多接近 $0$，单步错位差 $L_n - R_n$ 始终满足 $0 \le L_n - R_n \le 1/n$，优于 Step 2 的 $C_q n^{-\min(q,1)}$。这是因为 $t^q$ 的总变差在 $[0,1]$ 上恒为 $1$，奇异导数集中在原点极窄邻域内，取平均时已被步长因子 $1/n$ 摊平。

### 2. 推广至反常 Beta 核（$p, q > -1$）与现代测度视角

当 $-1 < p < 0$ 或 $-1 < q < 0$ 时，$F(x) = x^p(1-x)^q$ 在端点无界，Riemann 判据失效，但 (1) 仍以反常积分形式成立。证明只需在端点处留出 $\varepsilon \in (0, 1/4)$ 的小窗口：

- **内区间** $\varepsilon \le x_k \le 1 - \varepsilon$：$F$ 在 $[\varepsilon/2, 1-\varepsilon/2]$ 上连续且有界导数，错位差仍为 $O_\varepsilon(n^{-1})$，该段和趋于 $\int_\varepsilon^{1-\varepsilon} x^p(1-x)^q\,\mathrm{d}x$；
- **左端窗口** $1 \le k < n\varepsilon$：充分大的 $n$ 使 $1 - x_{k-1} \in [1/2, 1]$，故 $(1-x_{k-1})^q \le \max(1, 2^{-q})$；当 $-1 < p < 0$ 时因 $x^p$ 递减，积分比较得

$$
\frac{1}{n} \sum_{1 \le k < n\varepsilon} x_k^p
\le \int_{0}^{\varepsilon} x^p\,\mathrm{d}x
= \frac{\varepsilon^{p+1}}{p+1} \longrightarrow 0 \qquad (\varepsilon \to 0^+);
$$

- **右端窗口** $n(1-\varepsilon) < k \le n$：经下标反转 $j = n+1-k$，同法受常数倍 $\frac{(2\varepsilon)^{q+1}}{q+1} \to 0$ 控制（取 $n > 1/\varepsilon$）。

从现代分析角度看，定义 $[0,1]$ 上的离散测度 $\mu_n := \frac{1}{n}\sum_{k=1}^n x_k^p(1-x_{k-1})^q \delta_{k/n}$，(1) 及其连续权推广意味着 $\mu_n$ 弱星收敛到绝对连续测度 $x^p(1-x)^q\,\mathrm{d}x$；同时借助 [[Beta 积分与递推]] 与 [[Beta 与 Gamma 积分]]，极限值可闭式写为 $\frac{\Gamma(p+1)\Gamma(q+1)}{\Gamma(p+q+2)}$。

| 参数范围 | 被积核 $x^p(1-x)^q$ 性态 | 归一化极限与机制 |
| :--- | :--- | :--- |
| $p, q \ge 0$ | $[0,1]$ 上连续（见 [[50 Riemann 可积的 Lebesgue 判据]]） | 收敛至 $B(p+1, q+1)$；$0 \le L_n - R_n \le 1/n$ |
| $p, q > -1$（含负幂） | 端点可积奇点，非 Riemann 可积 | 仍收敛至 $B(p+1, q+1)$；须先截断端点再令 $\varepsilon \to 0^+$ |
| $p = -1$ 或 $q = -1$ | 端点对数发散 | 发散（如 $p=-1, q=0$ 时为调和和 $H_n \sim \ln n$） |

## 自检

利用本节推广的 $p, q > -1$ 结论计算极限

$$
\lim_{n\to\infty} \sum_{k=1}^{n} \frac{1}{\sqrt{k(n+1-k)}}.
$$

此外，若把 $L_n$ 改为同时向内缩半步的 $\tilde{L}_n := \frac{1}{n}\sum_{k=1}^{n} \left(\frac{k-1/2}{n}\right)^p \left(\frac{n+1/2-k}{n}\right)^q$（取 $p = 0, q = 1/2$），试比较 $\tilde{L}_n - R_n$ 与本节 $L_n - R_n$ 的单调性差别。

> [!question]- 提示
> 第一问读出指数 $p, q$ 与 $p + q + 1$，再用换元 $x = \sin^2\theta$ 计算 $B(1/2, 1/2)$。第二问检查当 $p=0, q=1/2$ 时，$(1 - x_{k-1} - \delta/2)^{1/2}$ 与 $(1 - x_k)^{1/2}$ 的大小关系以及望远镜差分如何变形。

> [!tip]- 答案
> 第一问：$p = q = -1/2 > -1$，归一化指数 $p + q + 1 = 0$，恰好不需要额外除以 $n$ 的幂。极限为
>
> $$
> B\!\left(\frac{1}{2}, \frac{1}{2}\right)
> = \int_{0}^{1} \frac{\mathrm{d}x}{\sqrt{x(1-x)}}
> = \int_{0}^{\pi/2} \frac{2\sin\theta\cos\theta}{\sin\theta\cos\theta}\,\mathrm{d}\theta
> = \pi.
> $$
>
> 第二问：取 $p = 0, q = 1/2$ 时，$\frac{n+1/2-k}{n} = (1 - x_k) + \frac{\delta}{2} > 1 - x_k$，故 $\tilde{L}_n - R_n$ 仍逐项非负；而且对 $t_k = 1 - x_k$，因为 $t_k + \frac{\delta}{2} \le t_k + \delta = t_{k-1}$，仍有
>
> $$
> 0 \le \tilde{L}_n - R_n
> = \frac{1}{n}\sum_{k=1}^{n} \left[\left(t_k + \frac{\delta}{2}\right)^{1/2} - t_k^{1/2}\right]
> \le \frac{1}{n}\sum_{k=1}^{n} (t_{k-1}^{1/2} - t_k^{1/2})
> = \frac{1}{n}.
> $$
>
> 不过此时 $\tilde{L}_n$ 恰好是 $\int_0^1 (1-x)^{1/2}\,\mathrm{d}x = \frac{2}{3}$ 的中点黎曼和，它与积分真值 $B(1, 3/2) = 2/3$ 的偏差甚至小于 $L_n$ 与真值的偏差。

---

> **知识大类**　[[00 渐近分析与求和总览|09 · 渐近分析与求和]]
> **所属专题**　[[00 渐近分析与求和总览#01 · 黎曼和、扰动与卷积渐近|黎曼和、扰动与卷积渐近]]　·　专题内顺序 **05 / 06**
> **专题路线**　上一篇：[[交错和式的成对抵消与振荡控制|04 · 交错和式的成对抵消与振荡控制]]　｜　下一篇：[[Cauchy乘积型极限：幂次归一化剥离主项|06 · Cauchy乘积型极限：幂次归一化剥离主项]]　｜　[[数学分析导读|返回专题地图]]
