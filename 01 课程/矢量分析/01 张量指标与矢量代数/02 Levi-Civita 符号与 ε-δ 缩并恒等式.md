---
tags:
  - math
  - 矢量分析
  - 类型/定理
  - 细讲
顺序: 2
出处: 矢量分析.docx
原稿段: 5–11
原稿链接: "[矢量分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%9F%A2%E9%87%8F%E5%88%86%E6%9E%90.docx)"
原稿定位: ["原稿段 10", "原稿段 11"]
---

## 命题

**Levi-Civita 符号**（原稿拼作 Levi-Cevita）：

$$
\varepsilon_{ijk}=\begin{cases} +1, & ijk=123,231,312,\\ -1, & ijk=321,132,213,\\ 0, & ijk\text{ 至少两个指标相同}. \end{cases}
$$

基本性质与 $\varepsilon$-$\delta$ 缩并恒等式：

1. $\varepsilon_{ijk}=-\varepsilon_{jik}$。
2. 混合积与行列式表示：
   $$
   \varepsilon_{ijk}=\vec{e_{i}}\cdot(\vec{e_{j}}\times\vec{e_{k}})=\begin{vmatrix}\delta_{1i}&\delta_{2i}&\delta_{3i}\\\delta_{1j}&\delta_{2j}&\delta_{3j}\\\delta_{1k}&\delta_{2k}&\delta_{3k}\end{vmatrix}.
   $$
3. 两个 Levi-Civita 符号的乘积及其逐次缩并：
   $$
   \varepsilon_{ijk}\varepsilon_{lmn}=\begin{vmatrix}\delta_{il}&\delta_{im}&\delta_{in}\\\delta_{jl}&\delta_{jm}&\delta_{jn}\\\delta_{kl}&\delta_{km}&\delta_{kn}\end{vmatrix},
   $$
   $$
   \varepsilon_{ijk}\varepsilon_{lmk}=\sum_{k=1}^{3}\varepsilon_{ijk}\varepsilon_{lmk}=\delta_{il}\delta_{jm}-\delta_{im}\delta_{jl},
   $$
   $$
   \varepsilon_{ijk}\varepsilon_{ljk}=\sum_{j,k=1}^{3}\varepsilon_{ijk}\varepsilon_{ljk}=\sum_{j=1}^{3}(\delta_{il}\delta_{jj}-\delta_{ij}\delta_{jl})=2\delta_{il},
   $$
   $$
   \varepsilon_{ijk}\varepsilon_{ijk}=\sum_{i,j,k=1}^{3}\varepsilon_{ijk}\varepsilon_{ijk}=\sum_{i=1}^{3}2\delta_{ii}=6.
   $$

## 直观理解

$\varepsilon_{ijk}$ 是三维定向体积（置换奇偶性）的代数编码：
- 对 $(1,2,3)$ 做偶置换（循环移位 $123\to 231\to 312$）保持右手定向，取值为 $+1$；
- 对换任意相邻或非相邻两个指标，定向反转，取值变号（$-1$）；
- 只要有两个基矢重合，所张平行六面体退化，定向体积为 $0$。

因此 $\varepsilon_{ijk}$ 关于任意一对指标完全反对称，且关于指标循环轮换保持不变：

$$
\varepsilon_{ijk} = \varepsilon_{jki} = \varepsilon_{kij} = -\varepsilon_{jik} = -\varepsilon_{ikj} = -\varepsilon_{kji}.
$$

核心恒等式 $\varepsilon_{ijk}\varepsilon_{lmk}=\delta_{il}\delta_{jm}-\delta_{im}\delta_{jl}$ 把「两次反对称定向运算的复合」彻底转化为「纯粹的内积组合」。在几何上，叉积依赖右手定则（定向），而连续做两次叉积（例如 $\vec{a}\times(\vec{b}\times\vec{c})$ 或 $\nabla\times(\nabla\times\vec{A})$）后，定向翻转两次相互抵消，结果只取决于矢量之间的点积与共面线性组合——这一几何现象在代数上的精确载体正是 $\varepsilon$-$\delta$ 恒等式。

## proof

### 从行列式表示到三级缩并恒等式

**Step 1**　（行列式表示的验证）　记矩阵 $E(i,j,k)$ 的三行依次为标准基矢 $\vec{e_i},\vec{e_j},\vec{e_k}$ 的坐标，即第 $(1,p)$、$(2,p)$、$(3,p)$ 元分别为 $\delta_{pi},\delta_{pj},\delta_{pk}$。当 $(i,j,k)=(1,2,3)$ 时该矩阵为单位阵 $I_3$，行列式为 $1$；交换指标相当于交换对应两行，行列式变号；两指标相同时两行相等，行列式为 $0$。对照 $\varepsilon_{ijk}$ 的定义与右手正交基的混合积即得

$$
\varepsilon_{ijk} = \vec{e_i}\cdot(\vec{e_j}\times\vec{e_k}) = \det\begin{pmatrix}\delta_{1i}&\delta_{2i}&\delta_{3i}\\\delta_{1j}&\delta_{2j}&\delta_{3j}\\\delta_{1k}&\delta_{2k}&\delta_{3k}\end{pmatrix}.
$$

**Step 2**　（无缩并乘积 $\varepsilon_{ijk}\varepsilon_{lmn}$）　记 $A=E(i,j,k)$，$B=E(l,m,n)$。由行列式乘法公式 $\det(A)\det(B)=\det(AB^T)$，而 $AB^T$ 的第 $(1,1)$ 元为 $\sum_{p=1}^3 \delta_{pi}\delta_{pl}=\delta_{il}$，其余各元同理，故

$$
\varepsilon_{ijk}\varepsilon_{lmn} = \det(A)\det(B) = \det(AB^T) = \begin{vmatrix}\delta_{il}&\delta_{im}&\delta_{in}\\\delta_{jl}&\delta_{jm}&\delta_{jn}\\\delta_{kl}&\delta_{km}&\delta_{kn}\end{vmatrix}.
$$

**Step 3**　（一次缩并 $\varepsilon_{ijk}\varepsilon_{lmk}$）　在 Step 2 中令 $n=k$ 并对 $k$ 求和，按第三行展开行列式：

$$
\begin{aligned}
\varepsilon_{ijk}\varepsilon_{lmk}
&= \begin{vmatrix}\delta_{il}&\delta_{im}&\delta_{ik}\\\delta_{jl}&\delta_{jm}&\delta_{jk}\\\delta_{kl}&\delta_{km}&\delta_{kk}\end{vmatrix} \\
&= \delta_{kl}(\delta_{im}\delta_{jk}-\delta_{ik}\delta_{jm}) - \delta_{km}(\delta_{il}\delta_{jk}-\delta_{ik}\delta_{jl}) + \delta_{kk}(\delta_{il}\delta_{jm}-\delta_{im}\delta_{jl}).
\end{aligned}
$$

利用 $\delta_{kk}=3$ 以及 Kronecker 符号的替换律（如 $\delta_{kl}\delta_{jk}=\delta_{jl}$、$\delta_{kl}\delta_{ik}=\delta_{il}$），逐项合并同类项：

$$
\begin{aligned}
\varepsilon_{ijk}\varepsilon_{lmk}
&= (\delta_{im}\delta_{jl} - \delta_{il}\delta_{jm}) - (\delta_{il}\delta_{jm} - \delta_{im}\delta_{jl}) + 3(\delta_{il}\delta_{jm} - \delta_{im}\delta_{jl}) \\
&= (-1 - 1 + 3)\delta_{il}\delta_{jm} + (1 + 1 - 3)\delta_{im}\delta_{jl} \\
&= \delta_{il}\delta_{jm} - \delta_{im}\delta_{jl}.
\end{aligned}
$$

**Step 4**　（两次缩并与三次缩并）　在一次缩并式中令 $m=j$ 对 $j$ 求和：

$$
\varepsilon_{ijk}\varepsilon_{ljk} = \delta_{il}\delta_{jj} - \delta_{ij}\delta_{jl} = 3\delta_{il} - \delta_{il} = 2\delta_{il}.
$$

再令 $l=i$ 对 $i$ 求和：

$$
\varepsilon_{ijk}\varepsilon_{ijk} = 2\delta_{ii} = 2\times 3 = 6.
$$

> [!note]- Remark　（关于全缩并的组合解释）
> $\varepsilon_{ijk}\varepsilon_{ijk}=6$ 也可直接由组合计数看出：$(i,j,k)$ 为 $(1,2,3)$ 的全排列共有 $3!=6$ 种，每种满足 $\varepsilon_{ijk}^2=(\pm 1)^2=1$，其余 $27-6=21$ 种含重复指标的项全为 $0$，总和恰为 $6$。同理，固定 $i=l$ 时其余两指标的合法排列有 $2!=2$ 种，故 $\varepsilon_{ijk}\varepsilon_{ljk}=2\delta_{il}$。

## 证明的直观思路

先由基矢分量 $\vec{e_i}=(\delta_{1i},\delta_{2i},\delta_{3i})$ 将 $\varepsilon_{ijk}$ 写成矩阵行列式，再利用行列式乘法定理 $\det(A)\det(B)=\det(AB^T)$ 直接把 $\varepsilon_{ijk}\varepsilon_{lmn}$ 化为 $3\times 3$ 的 $\delta$ 行列式；随后依次令 $n=k$、$m=j$、$l=i$ 做缩并，配合 [[01 Einstein 求和约定与 Kronecker 符号|Kronecker 符号]]的替换律与迹 $\delta_{kk}=3$，逐级展开即可得到全部缩并恒等式。

## 复盘

这里的构造策略非常紧凑：借助行列式的反对称多线性性与乘法公式，一举绕开了对 $3^6$ 种指标组合的逐一枚举；一次缩并公式 $\varepsilon_{ijk}\varepsilon_{lmk}=\delta_{il}\delta_{jm}-\delta_{im}\delta_{jl}$ 随后成为整套[[张量指标缩并法（Einstein 与 ε-δ）]]的核心引擎。记忆该公式时，先对齐求和指标在各自 $\varepsilon$ 中的相同位置（若不在末位，先利用循环轮换移到末位），再按「首配首减首配次」写出 $\delta$ 乘积即可。

## 应用和例子

**练习**

利用循环轮换与一次缩并公式，计算 $\varepsilon_{ijk}\varepsilon_{kmn}$。

> [!question]- 提示
> 先把第二个符号中的哑指标 $k$ 轮换到第三位，再套用一次缩并恒等式。

> [!tip]- 答案
> 由循环不变性 $\varepsilon_{kmn}=\varepsilon_{mnk}$，故
> $$
> \varepsilon_{ijk}\varepsilon_{kmn} = \varepsilon_{ijk}\varepsilon_{mnk} = \delta_{im}\delta_{jn} - \delta_{in}\delta_{jm}.
> $$

---
[[01 Einstein 求和约定与 Kronecker 符号|上一页]]　·　[[矢量分析导读|矢量分析目录]]　·　[[03 指标法下的矢量积、三重积与正交分解|下一页]]
