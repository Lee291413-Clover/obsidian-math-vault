---
tags:
- math
- 类型/技术
- tool_idea
- 细讲
aliases:
- Einstein 求和与 ε-δ 缩并
- 指标缩并法
---

## 命题

在三维右手标准正交基 $\{\hat{e}_1,\hat{e}_2,\hat{e}_3\}$ 下，采用[[01 Einstein 求和约定与 Kronecker 符号|Einstein 求和约定]]：同一单项中成对出现的指标（哑指标）自动从 $1$ 到 $3$ 求和，仅出现一次的指标（自由指标）在等式两端必须完全一致。矢量运算对应的分量写法为：

$$
(\vec{a}\cdot\vec{b}) = a_i b_i, \qquad (\vec{a}\times\vec{b})_i = \varepsilon_{ijk} a_j b_k, \qquad (\nabla\times\vec{A})_i = \varepsilon_{ijk}\partial_j A_k.
$$

整个缩并技术的核心引擎是[[02 Levi-Civita 符号与 ε-δ 缩并恒等式|ε-δ 缩并恒等式]]：

$$
\varepsilon_{ijk}\varepsilon_{imn} = \delta_{jm}\delta_{kn} - \delta_{jn}\delta_{km}, \qquad \varepsilon_{ijk}\varepsilon_{ijm} = 2\delta_{km}, \qquad \varepsilon_{ijk}\varepsilon_{ijk} = 6.
$$

此外，还有一条极其好用的**对称-反对称抵消律**：若 $S_{jk} = S_{kj}$ 对称而 $A_{jk} = -A_{kj}$ 反对称，则更换哑指标名 $(j,k)\leftrightarrow(k,j)$ 立即得到

$$
S_{jk} A_{jk} = S_{kj} A_{kj} = -S_{jk} A_{jk} \implies S_{jk} A_{jk} = 0.
$$

对 $C^2$ 标量场 $\varphi$ 与矢量场 $\vec{A}$，混合偏导数可交换使 $\partial_j\partial_k$ 关于 $(j,k)$ 对称，而 $\varepsilon_{ijk}$ 关于任意两指标反对称，于是两条二阶恒等式瞬间成立：

$$
\bigl(\nabla\times(\nabla\varphi)\bigr)_i = \varepsilon_{ijk}\partial_j\partial_k\varphi = 0, \qquad \nabla\cdot(\nabla\times\vec{A}) = \varepsilon_{ijk}\partial_i\partial_j A_k = 0.
$$

## 直观理解

三维矢量代数与矢量分析中的许多恒等式，直接按几何画图或展开三个分量计算往往冗长易错；若改用直角坐标系下的指标记号，把点积、叉积与微分算子统一写成 $\delta_{ij}$ 与 $\varepsilon_{ijk}$ 的乘积，复杂的矢量恒等式便化归为机械化的代数缩并。

## proof

**Step 1**　指标化：只写出所求矢量表达式的第 $i$ 个分量（标量式则不含自由指标），把每个叉积与旋度改写为 $\varepsilon$ 符号，确保不同的哑指标使用互异字母。

**Step 2**　轮换对齐与缩并：利用 $\varepsilon_{ijk} = \varepsilon_{jki} = \varepsilon_{kij}$ 将成对出现的哑指标轮换到两个 $\varepsilon$ 的同一位置（如首位），再套用 $\varepsilon$-$\delta$ 恒等式消去两个 $\varepsilon$。

**Step 3**　求导展开与替换指标：若式中有偏导算子 $\partial_j$ 作用于乘积，先按 Leibniz 乘积法则展开，再用 $\delta_{ab}$ 替换哑指标。

**Step 4**　还原矢量形式：把最终仅含 $a_i, b_j, \partial_k$ 的项按点积、梯度、散度等定义还原为无坐标的矢量表达式。

**Step 5**　以两个交错符号的缩并为例。若 $i=j$ 或 $\ell=m$，等式两端均为零。若两对指标均不同，只有它们缺少同一个第三指标时乘积才可能非零。此时同序为 $1$，逆序为 $-1$，故

$$
\sum_{k=1}^3\varepsilon_{ijk}\varepsilon_{\ell mk}=\delta_{i\ell}\delta_{jm}-\delta_{im}\delta_{j\ell}.
$$

## 证明的直观思路

逐项展开三个分量很容易混淆正负号。保留一个自由指标表示输出分量，把求和指标移到两个交错符号的相同位置，便能用同一条缩并恒等式处理三个分量。

## 复盘

先检查每项的自由指标是否完全相同，再看交换指标时排列的奇偶性。若缩并的一方对两个指标对称而另一方反对称，成对的项会直接抵消。

## 注意

### 适用边界与跨课程联系

1. **与[[算符分化法（∇ 算符双性运算）|算符分化法]]互补**：算符分化法借助无坐标代数规则迅速得到结构，指标缩并法则把偏导数与坐标分量完全摊平为普通实数乘法，几乎不可能因算符作用次序出错；实际推演中常以算符分化法速算、以指标缩并法复核。
2. **与高维及微分形式的关系**：$\varepsilon_{ijk}$ 的全反对称性本质上刻画了三维定向欧氏空间的体积形式；在任意维数 $n$ 下，类似的反对称缩并结构统一在[[矢量微积分与微分形式外微分的统一|外微分与楔积]]的框架中，而 $\nabla\cdot\vec{A}$ 与 $\nabla\times\vec{A}$ 的几何定义可对照[[散度与通量体密度|散度]]和[[旋度与环量面密度|旋度]]。
3. **曲线坐标的限制**：上述公式默认在直角坐标系下基矢为常矢量（$\partial_j\hat{e}_k = 0$）。在柱坐标或球坐标下，基矢随位置变化，必须使用[[04 柱坐标系与球坐标系下的 ∇ 与 Laplace 算子|曲线坐标算子公式]]或引入 Christoffel 符号，不能直接把 $\partial_j$ 移过基矢。

## 应用和例子

- [[Piola 恒等式与散度的变量变换|余子式的散度里有许多二阶项，怎样为每一项找到相消的一项？]]

### 例 1：双重矢积与 Binet–Cauchy 恒等式

以[[03 指标法下的矢量积、三重积与正交分解|双重矢积公式]] $\vec{a}\times(\vec{b}\times\vec{c})$ 为例，先写第 $i$ 分量并轮换第二个 $\varepsilon$ 使哑指标 $k$ 对齐首位：

$$
\begin{aligned}
\bigl(\vec{a}\times(\vec{b}\times\vec{c})\bigr)_i &= \varepsilon_{ijk} a_j (\vec{b}\times\vec{c})_k = \varepsilon_{ijk}\varepsilon_{klm} a_j b_l c_m \\
&= \varepsilon_{kij}\varepsilon_{klm} a_j b_l c_m = (\delta_{il}\delta_{jm} - \delta_{im}\delta_{jl}) a_j b_l c_m \\
&= (a_m c_m) b_i - (a_l b_l) c_i = \bigl((\vec{a}\cdot\vec{c})\vec{b} - (\vec{a}\cdot\vec{b})\vec{c}\bigr)_i.
\end{aligned}
$$

同理，对四矢量的点积 $(\vec{a}\times\vec{b})\cdot(\vec{c}\times\vec{d})$ 直接缩并首位指标 $i$：

$$
\begin{aligned}
(\vec{a}\times\vec{b})\cdot(\vec{c}\times\vec{d}) &= \varepsilon_{ijk} a_j b_k \varepsilon_{imn} c_m d_n = (\delta_{jm}\delta_{kn} - \delta_{jn}\delta_{km}) a_j b_k c_m d_n \\
&= (a_j c_j)(b_k d_k) - (a_j d_j)(b_k c_k) = (\vec{a}\cdot\vec{c})(\vec{b}\cdot\vec{d}) - (\vec{a}\cdot\vec{d})(\vec{b}\cdot\vec{c}).
\end{aligned}
$$

把 $\vec{a},\vec{b}$ 视为 $3\times 2$ 矩阵 $U$ 的列，把 $\vec{c},\vec{d}$ 视为 $3\times 2$ 矩阵 $V$ 的列，上式右端正是 $\det(U^T V)$，而左端按分量展开则是 $U^T$ 与 $V$ 对应 $2\times 2$ 子式乘积之和——这正是[[22 Cauchy–Binet 公式与子式乘积|Cauchy–Binet 公式]]在 $2\times 3$ 与 $3\times 2$ 情形下的特例。

### 例 2：旋度的旋度与矢积的旋度

对 $C^2$ 矢量场 $\vec{A}$，将 $\nabla\times(\nabla\times\vec{A})$ 的第 $i$ 分量展开并利用偏导算子作用于分量时的线性性：

$$
\begin{aligned}
\bigl(\nabla\times(\nabla\times\vec{A})\bigr)_i &= \varepsilon_{ijk}\partial_j(\varepsilon_{klm}\partial_l A_m) = \varepsilon_{kij}\varepsilon_{klm}\partial_j\partial_l A_m \\
&= (\delta_{il}\delta_{jm} - \delta_{im}\delta_{jl})\partial_j\partial_l A_m = \partial_i(\partial_j A_j) - (\partial_j\partial_j)A_i \\
&= \bigl(\nabla(\nabla\cdot\vec{A}) - \nabla^2\vec{A}\bigr)_i.
\end{aligned}
$$

再看一阶导数作用于乘积的情形：展开[[02 矢量积的梯度与旋度展开及二阶恒等式|矢积的旋度]] $\nabla\times(\vec{A}\times\vec{B})$ 时，务必在缩并 $\varepsilon$ 之后对乘积 $A_l B_m$ 完整应用 Leibniz 法则：

$$
\begin{aligned}
\bigl(\nabla\times(\vec{A}\times\vec{B})\bigr)_i &= \varepsilon_{ijk}\partial_j(\varepsilon_{klm} A_l B_m) = (\delta_{il}\delta_{jm} - \delta_{im}\delta_{jl})\partial_j(A_l B_m) \\
&= \partial_j(A_i B_j) - \partial_j(A_j B_i) \\
&= (\partial_j A_i)B_j + A_i(\partial_j B_j) - (\partial_j A_j)B_i - A_j(\partial_j B_i) \\
&= \bigl((\vec{B}\cdot\nabla)\vec{A} + \vec{A}(\nabla\cdot\vec{B}) - \vec{B}(\nabla\cdot\vec{A}) - (\vec{A}\cdot\nabla)\vec{B}\bigr)_i.
\end{aligned}
$$

**练习**

用指标缩并法推导 $\nabla\cdot(\vec{A}\times\vec{B})$，并说明为何推导中无需使用 $\varepsilon$-$\delta$ 恒等式。

> [!question]- 提示
> 将 $\nabla\cdot(\vec{A}\times\vec{B})$ 写成 $\partial_i(\varepsilon_{ijk}A_j B_k)$，按乘积法则展开为两项，再轮换 $\varepsilon$ 的指标，把偏导数与其作用的矢量配对。

> [!tip]- 答案
> 因为表达式中只含一个 $\varepsilon$ 符号，只需轮换指标而不必做双 $\varepsilon$ 缩并：
>
> $$
> \begin{aligned}
> \nabla\cdot(\vec{A}\times\vec{B}) &= \varepsilon_{ijk}\partial_i(A_j B_k) = \varepsilon_{ijk}(\partial_i A_j)B_k + \varepsilon_{ijk}A_j(\partial_i B_k) \\
> &= B_k(\varepsilon_{kij}\partial_i A_j) - A_j(\varepsilon_{jik}\partial_i B_k) = \vec{B}\cdot(\nabla\times\vec{A}) - \vec{A}\cdot(\nabla\times\vec{B}).
> \end{aligned}
> $$
