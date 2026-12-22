---
tags:
  - math
  - 数学分析
  - 类型/例题
  - 细讲
aliases:
  - 二项式系数按模k分类
  - 单位根滤波求子列和
  - "37 单位根筛：模k余数类的组合系数占比"
  - "05 单位根筛：模k余数类的组合系数占比"
理论块: 多项式理论
理论代码: P
块内顺序: 5
块内总数: 5
知识大类: "渐近分析与求和"
大类序号: 9
专题: "组合和、生成函数与近整数现象"
专题序号: 10
专题内顺序: 1
专题内总数: 6
顺序: 420
---

## proposition

设整数 $k\ge 1$，$p\in\{0,1,\ldots,k-1\}$。对正整数 $n$，记

$$
S_{n,p}=\sum_{j=0}^{n-1}\binom{kn}{p+jk},
$$

即 $kn$ 次二项式系数中下标满足 $m\equiv p\pmod k$ 且 $m<kn$ 的项之和（当 $1\le p\le k-1$ 时包含全部模 $k$ 余 $p$ 的项；当 $p=0$ 时不含最高次项 $\binom{kn}{kn}=1$）。则

$$
\lim_{n\to\infty}\frac{S_{n,p}}{2^{kn}}=\frac{1}{k}.
$$

## 直观理解

二项式系数的总和 $\sum_{m=0}^{N}\binom{N}{m}=2^N$ 一目了然，可一旦隔 $k$ 项挑出一类下标，组合表达式便失去简单的闭合形式，单靠组合恒等式很难直接看出各个余数类为何会分走恰好 $\frac{1}{k}$ 的总质量。

真正的转机来自“频域换视角”：在下标空间里，模 $k$ 同余是一条离散跳步约束；借 $k$ 次单位根做离散傅里叶展开后，跳步求和化为 $k$ 个频率的叠加。除零频率外，其余频率对应单位圆上两点之和的幂次，模长严格缩进单位圆内，随幂次 $kn$ 增大呈指数级熄灭；唯一留存的零频率与余数 $p$ 无关，从而迫使每一类占比均收向 $\frac{1}{k}$。

## proof

**Step 1**　补齐端点并用单位根筛化为频域和

记 $T_{n,p}$ 为所有满足 $0\le m\le kn$ 且 $m\equiv p\pmod k$ 的 $\binom{kn}{m}$ 之和。当 $1\le p\le k-1$ 时，这些下标恰为 $p+jk$（$0\le j\le n-1$），故 $T_{n,p}=S_{n,p}$；当 $p=0$ 时，$T_{n,0}$ 仅比 $S_{n,0}$ 多出 $m=kn$ 一项 $\binom{kn}{kn}=1$。统一写作

$$
S_{n,p}=T_{n,p}-\mathbf{1}_{\{p=0\}}.
$$

取本原 $k$ 次单位根 $\zeta=e^{2\pi i/k}$。对任意整数 $m$，等比求和得离散正交恒等式

$$
\frac{1}{k}\sum_{r=0}^{k-1}\zeta^{r(m-p)}
=\begin{cases}
1, & m\equiv p\pmod k,\\[4pt]
0, & m\not\equiv p\pmod k.
\end{cases}
$$

将该指示函数代入 $T_{n,p}$，交换有限和并套用二项式定理：

$$
T_{n,p}
=\sum_{m=0}^{kn}\binom{kn}{m}\cdot\frac{1}{k}\sum_{r=0}^{k-1}\zeta^{r(m-p)}
=\frac{1}{k}\sum_{r=0}^{k-1}\zeta^{-rp}\sum_{m=0}^{kn}\binom{kn}{m}\zeta^{rm}
=\frac{1}{k}\sum_{r=0}^{k-1}\zeta^{-rp}(1+\zeta^r)^{kn}.
$$

> [!note]- Remark
> 若 $m\not\equiv p\pmod k$，公比 $q=\zeta^{m-p}\ne 1$ 而 $q^k=1$，故 $\sum_{r=0}^{k-1}q^r=\frac{1-q^k}{1-q}=0$。这里刻意使用频率下标 $r$ 而非 $j$，避免与题面中的 $p+jk$ 重名；当 $k=1$ 时只有 $r=0$ 一项，展开依然成立。

**Step 2**　分离零频率与非零频率的指数衰减

在 $T_{n,p}$ 的频域展开中，零频率 $r=0$ 一项恰为 $\frac{2^{kn}}{k}$。两边同除以 $2^{kn}$ 后分离该主项：

$$
\frac{T_{n,p}}{2^{kn}}-\frac{1}{k}
=\frac{1}{k}\sum_{r=1}^{k-1}\zeta^{-rp}\left(\frac{1+\zeta^r}{2}\right)^{kn}.
$$

当 $k\ge 2$ 时，对每个 $1\le r\le k-1$ 提取半角相位：

$$
\frac{1+\zeta^r}{2}
=e^{\pi i r/k}\,\frac{e^{-\pi i r/k}+e^{\pi i r/k}}{2}
=e^{\pi i r/k}\cos\frac{\pi r}{k}.
$$

![[数分09-37 单位根的弦长与半角公式.svg]]

由 $0<\frac{\pi r}{k}<\pi$ 可知 $\left|\cos\frac{\pi r}{k}\right|\le\cos\frac{\pi}{k}<1$。按三角不等式放缩得显式误差界：

$$
\left|\frac{T_{n,p}}{2^{kn}}-\frac{1}{k}\right|
\le\frac{1}{k}\sum_{r=1}^{k-1}\left|\cos\frac{\pi r}{k}\right|^{kn}
\le\frac{k-1}{k}\left(\cos\frac{\pi}{k}\right)^{kn}.
$$

> [!note]- Remark
> 几何上看，$1$ 与 $\zeta^r$ 是单位圆上的两个相异点，其中点 $\frac{1+\zeta^r}{2}$ 必严格位于单位开圆盘内。更重要的是非零频率只有固定的 $k-1$ 个，无需对无穷多个频率做一致控制。当 $k=1$ 时空和为 $0$，上式左端恒为零。

**Step 3**　扣除边界修正项并取极限

对 $k\ge 2$，结合 Step 1 与 Step 2 得

$$
\left|\frac{S_{n,p}}{2^{kn}}-\frac{1}{k}\right|
\le\left|\frac{T_{n,p}}{2^{kn}}-\frac{1}{k}\right|+\frac{\mathbf{1}_{\{p=0\}}}{2^{kn}}
\le\frac{k-1}{k}\left(\cos\frac{\pi}{k}\right)^{kn}+\frac{1}{2^{kn}}\longrightarrow 0\qquad(n\to\infty).
$$

当 $k=1$ 时仅有 $p=0$，直接算得 $\frac{S_{n,0}}{2^n}=1-\frac{1}{2^n}\to 1=\frac{1}{k}$。综上，对一切 $k\ge 1$ 及 $0\le p\le k-1$ 皆有 $\lim_{n\to\infty}\frac{S_{n,p}}{2^{kn}}=\frac{1}{k}$。$\square$

> [!note]- Remark
> 题面在 $p=0$ 时少算了一项 $\binom{kn}{kn}=1$，恰好凸显了“先补全代数结构、再扣除端点微扰”的处理顺序：若不先补回这一项，内层求和无法直接合拢成 $(1+\zeta^r)^{kn}$。

## 证明的直观思路

若死守实数域里的组合恒等式，只有 $k=2$ 能靠 $(1-1)^{2n}=0$ 轻松对消，遇到 $k\ge 3$ 便难以为继。破局的一步是**先补齐端点，再借单位根跳进频域**：用正交指示和 $\frac{1}{k}\sum_{r=0}^{k-1}\zeta^{r(m-p)}$ 滤出目标余数类后交换求和次序，棘手的隔项组合求和瞬间化为有限个复数幂之和。零频率贡献均匀占比 $\frac{1}{k}$，而所有非零频率因中点模长严格小于 $1$ 按 $\left(\cos\frac{\pi}{k}\right)^{kn}$ 指数清零。

## 复盘

- **补齐再扣除**：遇到缺首项或末项的二项式求和，先补齐以激活二项式定理，最后把单项误差作为 $O(2^{-kn})$ 的微扰扣回。
- **离散正交筛**：$\frac{1}{k}\sum_{r=0}^{k-1}\zeta^{r(m-p)}$ 是循环群 $\mathbb{Z}/k\mathbb{Z}$ 上的特征标正交性，可原样迁移到任意多项式或幂级数的隔 $k$ 项系数求和。
- **指数收敛速度**：非零频率的衰减由最靠近 $1$ 的次主导模 $\cos\frac{\pi}{k}$ 决定，这一精确速率随 $k$ 增大而变慢。

## 补充

单位根筛中整周期求和能完全消去非零频率，[[Weyl 等分布判别法与无理旋转|无理旋转的取样平均]]则由几何和有界得到渐近抵消。

### 任意次幂 $N$ 的实数闭合式与小 $k$ 对照

上述推导并不要求总次数 $N$ 为 $k$ 的倍数。对任意 $N\ge 1$，记 $T_{N,p}=\sum_{m\equiv p\pmod k}\binom{N}{m}$。利用 $\zeta^{-rp}(1+\zeta^r)^N=2^N\cos^N\!\frac{\pi r}{k}\cdot e^{i\pi r(N-2p)/k}$ 并取实部，便得纯实闭合公式：

$$
T_{N,p}=\frac{2^N}{k}\left[1+\sum_{r=1}^{k-1}\cos^N\!\frac{\pi r}{k}\cos\frac{\pi r(N-2p)}{k}\right].
$$

由此可直接读出几个小模数的精确表达式与衰减率：

| 模数 $k$ | 闭合表达式 $T_{N,p}$ | 归一化误差主阶 |
| --- | --- | --- |
| $k=2$ | $2^{N-1}$（$N\ge 1$，精确相等） | $0$（非零频率 $\cos\frac{\pi}{2}=0$） |
| $k=3$ | $\dfrac{2^N+2\cos\frac{\pi(N-2p)}{3}}{3}$ | $2^{-N}$ |
| $k=4$ | $\dfrac{2^N+2^{1+N/2}\cos\frac{\pi(N-2p)}{4}}{4}$ | $2^{-N/2}$ |

当 $k$ 较大时，$\cos\frac{\pi}{k}=1-\frac{\pi^2}{2k^2}+O(k^{-4})$，因此只有当 $N\gg k^2$ 时，各余数类的占比才真正接近均匀。

### 概率视角：循环群上的随机游走混合

令 $X_1,\ldots,X_N$ 独立同分布于 $\mathrm{Bernoulli}\bigl(\frac12\bigr)$，则 $\frac{T_{N,p}}{2^N}=\mathbb{P}\bigl(\sum_{i=1}^N X_i\equiv p\pmod k\bigr)$ 正是循环群 $\mathbb{Z}/k\mathbb{Z}$ 上随机游走 $N$ 步后停在位置 $p$ 的概率。单步特征函数 $\varphi(r)=\mathbb{E}[\zeta^{rX_1}]=\frac{1+\zeta^r}{2}$ 恰为 Step 2 的衰减底数，本命题实质上是该随机游走以指数速率混合至均匀分布的离散傅里叶证明。

## 可提炼出的技术和思想

- [[欧拉公式与三角恒等式推导]]：半角因子提取 $\frac{1+e^{i\theta}}{2}=e^{i\theta/2}\cos\frac{\theta}{2}$ 是把复指数和化回实余弦的核心步骤。
- [[快速周期调制的平均：非零频率被平均掉]]：连续积分中高频振荡同样被平均抹去，仅保留零频率常项。
- [[颠倒二项式系数：边界项主导]]：同为二项式系数和的渐近，此处质量均匀铺开，那里倒数权使端点垄断总和。

## 应用和例子

**练习**

为二项式系数引入实等比权 $q^m$（$q\in\mathbb{R}\setminus\{-1\}$），考虑归一化占比

$$
\frac{1}{(1+q)^N}\sum_{\substack{0\le m\le N\\ m\equiv p\pmod k}}\binom{N}{m}q^m\qquad(k\ge 3,\ N\to\infty).
$$

当 $q>0$ 时该比值是否仍趋于 $\frac{1}{k}$？若 $q<0$（例如 $q=-\frac{1}{2}$，$k=3$），结论是否依然成立？

> [!question]- 提示
> 沿用单位根筛，将每个非零频率的归一化模长与 $1$ 比较：展开 $|1+q\zeta^r|^2-(1+q)^2$，观察它的符号由什么决定。

> [!tip]- 答案
> **当 $q>0$ 时结论成立，当 $q<0$ 时失败。**
>
> 由单位根筛得
>
> $$
> \frac{1}{(1+q)^N}\sum_{m\equiv p\pmod k}\binom{N}{m}q^m
> =\frac{1}{k}+\frac{1}{k}\sum_{r=1}^{k-1}\zeta^{-rp}\left(\frac{1+q\zeta^r}{1+q}\right)^N.
> $$
>
> 对每个 $1\le r\le k-1$，因 $\cos\frac{2\pi r}{k}<1$，模平方之差为
>
> $$
> |1+q\zeta^r|^2-(1+q)^2
> =\left(1+2q\cos\frac{2\pi r}{k}+q^2\right)-(1+2q+q^2)
> =-2q\left(1-\cos\frac{2\pi r}{k}\right).
> $$
>
> - 若 $q>0$，右端严格为负，故所有非零频率均满足 $\left|\frac{1+q\zeta^r}{1+q}\right|<1$，指数衰减后比值仍趋于 $\frac{1}{k}$。
> - 若 $q<0$，右端严格为正，非零频率的底数模长反而严格大于 $1$。例如 $q=-\frac{1}{2},\ k=3$ 时，$|1+q|=\frac{1}{2}$，而 $|1+q\zeta|=\frac{\sqrt{7}}{2}$，非零频率按 $(\sqrt{7})^N$ 指数暴涨并振荡，比值发散，绝不趋于 $\frac{1}{3}$。

> [[00 渐近分析与求和总览|09 · 渐近分析与求和]]　›　[[00 渐近分析与求和总览#10 · 组合和、生成函数与近整数现象|组合和、生成函数与近整数现象]]　·　专题内顺序 **01 / 06**

---
[[数学分析导读|数学分析导读]]　·　[[颠倒二项式系数：边界项主导|下一页]]
