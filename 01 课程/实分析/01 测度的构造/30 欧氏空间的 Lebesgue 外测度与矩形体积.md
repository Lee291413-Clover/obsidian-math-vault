---
tags:
  - math
  - 实分析
  - 类型/定义
  - 细讲
顺序: 30
---

## definition

对 $E\subseteq\mathbb R^d$，定义 **Lebesgue 外测度**

$$
m^*(E)=\inf\left\{
\sum_j\operatorname{vol}(R_j):
E\subseteq\bigcup_jR_j,\quad
R_j=\prod_{i=1}^d(a_{ij},b_{ij})
\right\},
\qquad
\operatorname{vol}(R_j)=\prod_{i=1}^d(b_{ij}-a_{ij}).
$$

这里允许有限或可数个有界开矩形，空集可用空族覆盖。则 $m^*$ 是外测度，且任意轴平行矩形 $Q=I_1\times\cdots\times I_d$ 都满足

$$
m^*(Q)=\prod_{i=1}^d\ell(I_i),
$$

其中 $\ell(I_i)$ 表示区间长度。端点是否包含在内不影响结果。约定空集的体积为 $0$，某个因子长度为零时，即使另一个因子无界，乘积也按零计算。

![[07 数学插图/实分析/各维空间中的矩形.png|540]]

一维的区间、二维的矩形和三维的长方体都由各坐标独立取值而成。换一个维数，体积公式只需多乘一个区间长度。

## 直观理解

例如 $[0,1]^2$ 显然可以由面积任意接近 $1$ 的开正方形覆盖。但若允许使用无穷多个大小不一的开矩形，能否用总面积小于 $1$ 的矩形覆盖它？

此时还不能引用“并集面积不超过面积之和”，因为我们正在证明用覆盖定义的外测度确实等于熟悉的面积。要从头证明这个下界，能用的只是区间长度与乘法的分配律。

## 证明

**Step 1**　由覆盖的定义，$m^*(\varnothing)=0$，$E\subseteq F\Rightarrow m^*(E)\le m^*(F)$。设 $\sum_n m^*(E_n)<\infty$，否则次可加性显然。对 $\varepsilon>0$ 取

$$
E_n\subseteq\bigcup_jR_{n,j},\qquad
\sum_j\operatorname{vol}(R_{n,j})<m^*(E_n)+2^{-n}\varepsilon.
$$

于是

$$
m^*\left(\bigcup_{n\ge1}E_n\right)
\le\sum_{n,j}\operatorname{vol}(R_{n,j})
\le\sum_{n\ge1}m^*(E_n)+\varepsilon.
$$

令 $\varepsilon\downarrow0$，得可数次可加性。

**Step 2**　设 $Q=\prod_i[\alpha_i,\beta_i]$ 非空有界。由外扩，

$$
m^*(Q)\le\prod_i(\beta_i-\alpha_i+2\delta)
\xrightarrow[\delta\downarrow0]{}\operatorname{vol}(Q).
$$

有退化边时即得等式。以下设各边长均为正。

**Step 3**　任取开矩形覆盖 $\mathcal R$，由紧性取有限子覆盖 $R_1,\ldots,R_N$。各轴以 $Q,R_1,\ldots,R_N$ 的全部端点分割，相邻端点间的开区间作直积，记为 $C$。由分配律，

$$
\operatorname{vol}(S)=\sum_{C\subseteq S}\operatorname{vol}(C)
\qquad(S=Q,R_1,\ldots,R_N).
$$

各 $R_j$ 的边界不穿过 $C$，故 $C\cap R_j\ne\varnothing\Rightarrow C\subseteq R_j$。于是

$$
\begin{aligned}
\operatorname{vol}(Q)
&\le\sum_{j=1}^N\sum_{C\subseteq R_j}\operatorname{vol}(C)
=\sum_{j=1}^N\operatorname{vol}(R_j)\\
&\le\sum_{R\in\mathcal R}\operatorname{vol}(R).
\end{aligned}
$$

对覆盖取下确界，得 $\operatorname{vol}(Q)\le m^*(Q)$。

> [!note]- Remark
> 开网格块遗漏了分割面。上式算的是边长乘积，例如 $(a+b)(c+d)=ac+ad+bc+bd$，无须预先证明分割面为零测集。重叠的覆盖可能重复计数同一小块，所以比较时只取不等号。

**Step 4**　对任意非空有界矩形 $Q$，取闭矩形 $K_n\subseteq Q$，各边长趋于原边长。则

$$
\operatorname{vol}(K_n)\le m^*(Q)
\le m^*(\overline Q)=\operatorname{vol}(Q).
$$

令 $n\to\infty$ 即得等式。若 $Q$ 无界，令 $Q_n=Q\cap[-n,n]^d$，则

$$
\begin{aligned}
\forall i,\ \ell(I_i)>0
&\ \Longrightarrow\ m^*(Q)\ge \sup_n\operatorname{vol}(Q_n)=\infty,\\
\exists i,\ \ell(I_i)=0
&\ \Longrightarrow\ m^*(Q)\le\sum_n\operatorname{vol}(Q_n)=0.
\end{aligned}
$$

空集情形由第一步成立。$\square$

## 证明的直观思路

若沿着原覆盖的边界直接切，可能有无穷多个分点，甚至任意两个分点之间还有别的分点，因而无从谈起“相邻”两个分点。先对闭有界矩形使用紧性，就能把任意覆盖缩减为有限覆盖。现在所有矩形可以同时切分，每个小块只需检查一个内部点，便知道它是否完全包含在某个覆盖矩形中。

## 复盘

证明下界时，目标取闭矩形是为了使用紧性，覆盖取开矩形则使有限子覆盖确实存在。网格计算只依赖有限次加法与乘法。这也解释了为什么要等到有界闭矩形的结论成立之后，再处理端点、退化边和无界性。

## 补充

### 坐标半空间的切分

设 $H=\{x:x_i\le t\}$。每个有界开矩形 $R$ 被 $H$ 分成两个矩形，沿第 $i$ 个方向的两段长度之和恰为原长，故

$$
m^*(R\cap H)+m^*(R\setminus H)=\operatorname{vol}(R).
$$

以任意一列 $R_j$ 覆盖 $E$，分别对两侧使用次可加性，再取覆盖下确界，便有

$$
m^*(E\cap H)+m^*(E\setminus H)\le m^*(E).
$$

反向不等式总成立，所以 $H$ 满足[[32 Carathéodory 可测性|可测性的切分条件]]。由[[35 Carathéodory 定理]]，满足此条件的集合构成 $\sigma$ 代数，而坐标半空间生成[[16 欧氏空间 Borel σ-代数的矩形生成|欧氏空间的 Borel 族]]，故每个 Borel 集都 Lebesgue 可测。

## 可提炼出的技术和思想

要用有限网格证明可数覆盖的下界，可先付出任意小的总代价把覆盖改成开覆盖，再对紧的被覆盖集选有限子覆盖。最后用[[共同加细法]]切出相同的小块。每个目标小块至少被计算一次，重叠只会使覆盖总价增大，所以无需预先消除重叠。

---
[[29 Lebesgue 外测度的非有限可加性|上一页]]　·　[[实分析导读|实分析目录]]　·　[[31 正距离分离集的外测度可加性|下一页]]
