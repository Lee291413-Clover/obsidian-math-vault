---
tags:
  - math
  - 矢量分析
  - 类型/定义
  - 细讲
顺序: 1
出处: 矢量分析.docx
原稿段: 0–4
原稿链接: "[矢量分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%9F%A2%E9%87%8F%E5%88%86%E6%9E%90.docx)"
---

## 命题

**Einstein 求和约定**：

$$
a_{i}\vec{e_{i}}=\sum_{i=1}^{3} a_{i}\vec{e_{i}}, \qquad a_{i}b_{i}c_{j}d_{j}=\left(\sum_{i=1}^{3} a_{i}b_{i}\right)\left(\sum_{j=1}^{3} c_{j}d_{j}\right)
$$

**Kronecker 符号**：

$$
\delta_{ij}=\begin{cases} 0, & i\ne j,\\ 1, & i=j. \end{cases}
$$

基本性质：

1. $\delta_{ij}=\delta_{ji}$，$\delta_{ii}=\sum\limits_{i=1}^{3}\delta_{ii}=3$。
2. $\delta_{im}\delta_{mj}=\sum\limits_{m=1}^{3}\delta_{im}\delta_{mj}=\delta_{ij}$，$\varepsilon_{ijl}\delta_{lk}=\sum\limits_{l=1}^{3}\varepsilon_{ijl}\delta_{lk}=\varepsilon_{ijl}$（消耗一个求和）。
3. $\delta_{ij}=\vec{e_{i}}\cdot\vec{e_{j}}$，$\vec{e_{i}}=(\delta_{i1},\delta_{i2},\delta_{i3})$。

> [!note]- Remark　（原稿笔误与约定说明）
> - 性质 2 第二式右端原稿写为 $\varepsilon_{ijl}$，属下标笔误：对哑指标 $l$ 求和时仅 $l=k$ 一项非零，正确结果应为
>   $$
>   \varepsilon_{ijl}\delta_{lk}=\sum_{l=1}^{3}\varepsilon_{ijl}\delta_{lk}=\varepsilon_{ijk}.
>   $$
> - 在三维直角坐标系中，基矢 $\{\vec{e_1},\vec{e_2},\vec{e_3}\}$ 构成右手单位正交基，指标取值范围为 $\{1,2,3\}$，暂不区分上下标；一般曲线坐标下的上下标区分见[[03 逆变矢量、协变矢量与坐标无关性]]。
> - 使用 Einstein 求和约定时，同一单项式中**成对出现两次**的指标为**哑指标**（默认求和，可任意更名），**仅出现一次**的指标为**自由指标**（等式两端必须一致）；同一指标在同一项中不得出现三次或以上。

## 直观理解

在矩阵与线性代数语言中，$\delta_{ij}$ 正是 $3\times 3$ 单位矩阵 $I_3$ 的第 $(i,j)$ 个元素：

- $\delta_{ij}=\delta_{ji}$ 对应单位阵的对称性 $I_3^T=I_3$；
- $\delta_{ii}=3$ 对应单位阵的迹 $\operatorname{tr}(I_3)=3$（若在 $n$ 维空间中，则 $\delta_{ii}=n$）；
- $\delta_{im}\delta_{mj}=\delta_{ij}$ 对应矩阵乘法 $I_3^2=I_3$；
- $\delta_{lk}$ 与任意张量分量缩并时，作用恰如「指标替换器」：把哑指标 $l$ 替换为自由指标 $k$，同时消去对应的求和号。

Kronecker 符号把几何上的**正交归一性** $\vec{e_i}\cdot\vec{e_j}=\delta_{ij}$ 编码成了纯代数规则。一旦写成指标形式，任意两个矢量的内积便不再需要展开分量，而是直接经由一次替换缩并完成：

$$
\vec{a}\cdot\vec{b} = (a_i\vec{e_i})\cdot(b_j\vec{e_j}) = a_i b_j (\vec{e_i}\cdot\vec{e_j}) = a_i b_j \delta_{ij} = a_i b_i.
$$

这一机制也是整个[[张量指标缩并法（Einstein 与 ε-δ）]]的出发点。

## proof

### 指标替换律的逐项验证

**Step 1**　（对任意带指标量 $T_{\dots l}$ 的替换）　设 $T_{\dots l}$ 对指标 $l\in\{1,2,3\}$ 有定义，固定 $k\in\{1,2,3\}$。按定义拆开求和，唯有 $l=k$ 项存活：

$$
T_{\dots l}\delta_{lk} = \sum_{l=1}^{3} T_{\dots l}\delta_{lk} = T_{\dots k}\cdot 1 + \sum_{l\ne k} T_{\dots l}\cdot 0 = T_{\dots k}.
$$

**Step 2**　（导出性质 1、2 与基矢分量）　分别令 $T_{im}=\delta_{im}$ 与 $T_{ijl}=\varepsilon_{ijl}$ 代入 Step 1，立即得到

$$
\delta_{im}\delta_{mj} = \delta_{ij}, \qquad \varepsilon_{ijl}\delta_{lk} = \varepsilon_{ijk}.
$$

再对对称性与迹直接检验：当 $i=j$ 时 $\delta_{ij}=1=\delta_{ji}$，当 $i\ne j$ 时 $\delta_{ij}=0=\delta_{ji}$；迹为

$$
\delta_{ii} = \delta_{11} + \delta_{22} + \delta_{33} = 1 + 1 + 1 = 3.
$$

最后，在标准直角坐标基下，$\vec{e_1}=(1,0,0)$、$\vec{e_2}=(0,1,0)$、$\vec{e_3}=(0,0,1)$，其第 $j$ 分量恰为 $\delta_{ij}$，故 $\vec{e_i}=(\delta_{i1},\delta_{i2},\delta_{i3})$ 且 $\vec{e_i}\cdot\vec{e_j}=\delta_{ik}\delta_{jk}=\delta_{ij}$。

## 证明的直观思路

验证 Kronecker 符号的三条基本性质只需紧扣分段定义：在求和式 $\sum_{m=1}^3 \delta_{im} X_m$ 中，仅有 $m=i$ 一项系数为 $1$，其余两项系数为 $0$，因此求和立刻坍缩为单项 $X_i$。

## 复盘

指标替换律看似平凡，却是压缩多层求和的关键杠杆：在复杂推导中，只要出现 $\delta_{ij}$，便应优先执行替换以减少哑指标数量。进一步结合反对称符号 $\varepsilon_{ijk}$ 的系统用法见[[02 Levi-Civita 符号与 ε-δ 缩并恒等式]]与[[张量指标缩并法（Einstein 与 ε-δ）]]。

## 应用和例子

**练习**

在三维空间中，化简表达 $\delta_{ij}\delta_{jk}\delta_{ki}$ 与 $a_i b_j \delta_{ij}\delta_{kk}$，并说明其中哪些是哑指标。

> [!question]- 提示
> 两式中所有指标均成对出现，先逐一消耗 $\delta$ 的替换作用，最后注意 $\delta_{ii}=3$。

> [!tip]- 答案
> - $\delta_{ij}\delta_{jk}\delta_{ki} = \delta_{ik}\delta_{ki} = \delta_{ii} = 3$（$i,j,k$ 均为哑指标）。
> - $a_i b_j \delta_{ij}\delta_{kk} = (a_i b_i)\cdot 3 = 3(\vec{a}\cdot\vec{b})$（$i,j,k$ 均为哑指标）。

---
[[矢量分析导读|矢量分析目录]]　·　[[02 Levi-Civita 符号与 ε-δ 缩并恒等式|下一页]]
