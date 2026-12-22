---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 积分不等式
  - 细讲
状态: 待审
created: 2026-12-18
updated: 2026-12-18
理论块: 不等式理论
理论代码: N
aliases:
- "46 反向Cauchy不等式：有界正函数用点态均值完成上下夹逼"
- "03 反向Cauchy不等式：有界正函数用点态均值完成上下夹逼"
块内顺序: 3
块内总数: 60
知识大类: "不等式与估计"
大类序号: 11
专题: "Young、Hölder、Minkowski 与乘积估计"
专题序号: 1
专题内顺序: 6
专题内总数: 12
顺序: 468
---

## theorem

设 $f,g\in C[a,b]$，$g(x)\ge 0$ 且 $0<m\le f(x)\le M$。记 $U=\int_a^b f(x)g(x)\,dx$，$V=\int_a^b\frac{g(x)}{f(x)}\,dx$，$G=\int_a^b g(x)\,dx$，则
 $$
 G^2\le UV\le\frac{(M+m)^2}{4mM}G^2.
 $$

## 直观理解

通常的 Cauchy–Schwarz 不等式只保证乘积 $UV$ 不会小于 $G^2$；但当正函数 $f$ 被上下界 $0<m\le f\le M$ 夹住时，$f$ 既不会跑到无穷大，也不会贴近零导致倒数 $1/f$ 爆炸。这意味着正、倒两种加权平均的乘积不可能无限拉开，上界被端点比值 $M/m$ 牢牢锁在 $\frac{(M+m)^2}{4mM}G^2$ 以内。

## proof

**Step 1**　用 Cauchy–Schwarz 证明下界 $G^2\le UV$ 并刻画取等条件

由 $g\ge 0$ 与 $f>0$，将 $G$ 拆写为 $\int_a^b\sqrt{f(x)g(x)}\cdot\sqrt{\frac{g(x)}{f(x)}}\,dx$，应用 Cauchy–Schwarz 不等式立刻得
$$
G^2\le\left(\int_a^b f(x)g(x)\,dx\right)\left(\int_a^b\frac{g(x)}{f(x)}\,dx\right)=UV.
$$
当 $g$ 恒不为零时，下界取等当且仅当 $\sqrt{fg}$ 与 $\sqrt{g/f}$ 成比例，即在 $g>0$ 的支撑上 $f$ 恒为常数。

**Step 2**　利用 $(f-m)(M-f)\ge 0$ 导出线性组合控制

因为 $m\le f(x)\le M$，逐点有 $(f(x)-m)(M-f(x))\ge 0$。展开并除以正数 $f(x)$，得
$$
M+m-f(x)-\frac{mM}{f(x)}\ge 0.
$$
两边乘以非负权 $g(x)\ge 0$ 后在 $[a,b]$ 上积分，即得
$$
(M+m)G\ge U+mMV. \tag{1}
$$

**Step 3**　结合 AM–GM 导出上界并分析最坏情况逼近

对两个非负数 $U$ 与 $mMV$ 应用算术–几何均值不等式（AM–GM），并代入 $(1)$：
$$
\sqrt{mM\,UV}\le\frac{U+mMV}{2}\le\frac{M+m}{2}G.
$$
两边平方并除以 $mM>0$，即得上界
$$
UV\le\frac{(M+m)^2}{4mM}G^2.
$$
若要在连续函数类中逼近上界，需同时让 Step 2 的点态不等式与 Step 3 的 AM–GM 趋于取等：即让 $f$ 在一半 $g$-测度上接近 $M$、另一半上接近 $m$（中间用极窄光滑过渡带连接），此时 $U\approx\frac{M+m}{2}G$，$V\approx\frac{M+m}{2mM}G$，乘积趋于 $\frac{(M+m)^2}{4mM}G^2$，故常数最佳。

> [!note]- Remark　$g\ge 0$ 与 $m>0$ 边界条件的重要性
> 1. **权函数非负性**：$g$ 的符号不能随意丢弃，Step 1 开平方与 Step 2 乘 $g$ 保持不等号方向都依赖 $g\ge 0$。
> 2. **远离零的下界**：若 $m=0$，允许 $f$ 贴近零，倒数积分 $V$ 可发散，同时上界系数 $\frac{(M+m)^2}{4mM}$ 也趋于无穷；若 $m=M$，上下界重合为 $G^2$。

## 证明的直观思路

1. **把倒数非线性压成线性包络**：直接估计 $\int fg\int g/f$ 很难下手，但二次不等式 $(f-m)(M-f)\ge 0$ 除以 $f$ 后，把 $1/f$ 变成了 $f$ 的一次线性上界 $\frac{M+m-f}{mM}$，从而把两个积分捆绑成同一个和 $U+mMV$。
2. **AM–GM 完成和向积的转换**：拿到和的上界 $(M+m)G\ge U+mMV$ 后，AM–GM 自动将“和”压成“积” $\sqrt{mM\,UV}$，一气呵成。

## 复盘

- **核心机制**：点态乘积 $(f-m)(M-f)\ge 0$ 化为 $f+\frac{mM}{f}\le M+m$ + 积分后用 AM–GM。
- **极值趋势**：$f$ 在两半 $g$-质量上分别取端点值 $M$ 与 $m$ 的阶梯极限。
- **易错点**：在 Step 3 对 $U$ 与 $mMV$ 用 AM–GM 时忘记把 $mM$ 带入乘积，导致常数配平出错。

## 补充

### 古典视角：Schweitzer 不等式（1914）与 Kantorovich 不等式（1948）

当权函数 $g\equiv 1$ 时，本命题正是 Pál Schweitzer（1914）建立的经典反向 Cauchy 不等式：$\left(\int_a^b f\right)\left(\int_a^b\frac{1}{f}\right)\le\frac{(M+m)^2}{4mM}(b-a)^2$。1948 年 Leonid Kantorovich 将其推广到一般非负权与正定算子谱分布（即 Kantorovich 不等式），并在最优化理论中证明：若正定矩阵的特征值落在 $[m,M]$ 内，最速下降法每一步迭代的能量衰减比不超过 $\left(\frac{M-m}{M+m}\right)^2=1-\frac{4mM}{(M+m)^2}$，直接确立了条件数 $\kappa=M/m$ 对一阶算法收敛速度的控制。

## 高阶/现代视角

### 现代视角：凸包割线控制与两点极值分布

从现代凸几何的视角来看，由于函数 $t\mapsto 1/t$ 在 $(0,\infty)$ 上严格凸，在区间 $[m,M]$ 上其图像完全位于连接两端点 $(m,1/m)$ 与 $(M,1/M)$ 的弦下方，这正是点态不等式 $\frac{1}{f}\le\frac{M+m-f}{mM}$ 的几何本质。若把 $d\mu=\frac{g(x)\,dx}{G}$ 视为概率测度，则问题等价于在支撑集含于 $[m,M]$ 的所有概率分布中最大化 $\mathbb{E}[f]\mathbb{E}[1/f]$；由于目标关于两点边际具有拟凸性，极值必在质量集中于边界端点 $\{m,M\}$ 的两点 Bernoulli 分布上取到，且当两点权重各取 $1/2$ 时达到最大比值 $\frac{(M+m)^2}{4mM}$。

## 应用和例子

**练习**

1. 如果把问题中的权函数 $g\equiv 1$ 固定，区间为 $[0,1]$，且 $f$ 只能取 $m$ 和 $M$ 两个值（设为阶梯函数），取 $f$ 在 $[0,t]$ 上为 $M$、在 $[t,1]$ 上为 $m$，当 $t$ 取何值时 $UV$ 达到最大？
2. 本篇与反向 Cauchy–Schwarz 估计中的因子 $\frac{M-m}{M+m}$ 有什么精确的代数恒等式联系？

> [!question]- 提示
> 把 $U,V$ 写成 $t$ 的一次式，再展开乘积。第二问用 $(M+m)^2-(M-m)^2$ 联系两种常数。

> [!tip]- 答案
> 1. 此时 $U=tM+(1-t)m$，$V=\frac{t}{M}+\frac{1-t}{m}$，乘积 $UV=1+t(1-t)\frac{(M-m)^2}{mM}$。当 $t=\frac{1}{2}$（两段测度相等）时 $t(1-t)$ 取最大，此时 $UV=1+\frac{(M-m)^2}{4mM}=\frac{(M+m)^2}{4mM}$。
> 2. 注意到 $\frac{(M+m)^2}{4mM}-1=\frac{(M-m)^2}{4mM}$，或者写成倒数形式 $1-\frac{4mM}{(M+m)^2}=\left(\frac{M-m}{M+m}\right)^2$。两者都由条件数 $\kappa=M/m$ 唯一决定。

> [[00 不等式与估计总览|11 · 不等式与估计]]　›　[[00 不等式与估计总览#01 · Young、Hölder、Minkowski 与乘积估计|Young、Hölder、Minkowski 与乘积估计]]　·　专题内顺序 **06 / 12**

---
[[正定函数的有限求和判据与卷积积分|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[指数与其倒数的乘积积分：二重积分中的均值对称化|下一页]]
