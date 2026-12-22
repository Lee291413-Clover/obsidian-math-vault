---
tags:
- math
- 实分析
- 类型/推论
- 细讲
顺序: 282
出处: 实分析.docx
原稿段: 1298–1299
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Corollary:**  $f\in L^{1}(m)\Rightarrow F(x)=\int_{-\infty}^{x} f(t)dt\in \mathrm{NBV}$ and is absolutely continuous, ${F'}=f$ a.e.

conversely $F\in \mathrm{NBV}$ is absolutely continuous $\Rightarrow{F'}\in L^{1}(m)$ and $F(x)=\int_{-\infty}^{x}{F'}(t)dt$

## 直观理解

要在整条实线上用导数的不定积分 $F(x)=\int_{-\infty}^x F'(t)\,dt$ 精确还原函数 $F$，需要两类彼此独立的条件：其一，不能遗漏跳跃或奇异连续增量，这由绝对连续性保证；其二，必须固定左端 $-\infty$ 处的起始高度，这由归一化条件 $F(-\infty)=0$ 决定。

## proof

**Step 1**　证明正向：由 $f\in L^1(m)$ 定义有限复 Borel 测度 $\nu$，并验证 $F$ 的性质：

$$
\nu(E):=\int_E f(t)\,dt\quad (E\in\mathcal B_{\mathbb R})
\implies |\nu|(\mathbb R)=\int_{\mathbb R}|f|\,dm<\infty,\quad \nu\ll m.
$$

按定义有 $F(x)=\int_{-\infty}^x f(t)\,dt=\nu((-\infty,x])$。由[[34 NBV 与 Stieltjes 测度|NBV 与 Stieltjes 测度]]，得 $F\in\mathrm{NBV}$ 且其唯一对应的 Stieltjes 测度为 $\mu_F=\nu$；进而由 $\mu_F=\nu\ll m$ 与[[46 函数与 Stieltjes 测度绝对连续性的等价性|函数与 Stieltjes 测度绝对连续性的等价性]]，知 $F$ 在 $\mathbb R$ 上绝对连续。最后对单侧收缩区间 $E_r=(x,x+r]$ 或 $(x-r,x]$ 应用[[11 Lebesgue 微分定理|Lebesgue 微分定理]]，得

$$
F'(x)=\lim_{r\downarrow 0}\frac{\nu(E_r)}{m(E_r)}=\lim_{r\downarrow 0}\frac{1}{m(E_r)}\int_{E_r} f(t)\,dt=f(x)\qquad (m\text{-a.e.}).
$$

**Step 2**　证明反向：设 $F\in\mathrm{NBV}$ 且 $F$ 绝对连续。首先由[[46 函数与 Stieltjes 测度绝对连续性的等价性|函数与 Stieltjes 测度绝对连续性的等价性]]将函数的绝对连续性转化为测度的绝对连续性，再套用[[43 NBV 函数的导数与测度的绝对连续部分|NBV 函数的导数与测度的绝对连续部分]]即得

$$
\begin{aligned}
F\in\mathrm{NBV}\;\text{且绝对连续} &\implies \mu_F\ll m\\
&\implies F'\in L^1(m),\qquad F(x)=\mu_F((-\infty,x])=\int_{-\infty}^x F'(t)\,dt.
\end{aligned}
$$

## 证明的直观思路

把 $f\in L^1(m)$ 视作某个有限复测度的密度，把 $F$ 视作该测度的分布函数。正向直接由测度构造与微分定理推出 $F$ 的性质；反向则利用绝对连续性等价于 $\mu_F\ll m$，从而消去 Lebesgue 分解中的奇异部分。

## 复盘

### 条件的作用

若去掉 $F(-\infty)=0$，则由导数积分只能还原到相差一个常数；若去掉全局有界变差条件，例如 $F(x)=x$ 在 $\mathbb{R}$ 上绝对连续，但 $F'=1$ 在整条实线上并不可积。

---
[[46 函数与 Stieltjes 测度绝对连续性的等价性|上一页]]　·　[[实分析导读|实分析目录]]　·　[[48 绝对连续与积分还原|下一页]]
