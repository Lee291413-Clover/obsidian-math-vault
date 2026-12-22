---
tags:
- math
- 实分析
- 类型/定义
- 细讲
顺序: 8
出处: 实分析.docx
原稿段: 34–36
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## definition

Borel $\sigma$ -Algebra on $X$ : $\mathcal{B}_{X}$ := $\sigma(\tau)$ on $(X,\tau)$ $\mathcal{B}_{\overline{\mathbb{R}}}=\{E\subset\overline{\mathbb{R}}:E\cap\mathbb{R}\in\mathcal{B}_{\mathbb{R}}\}$ , $\overline{\mathbb{R}}=[-\infty,+\infty]$

$G_{\delta}=\bigcap\limits_{1}^{\infty}\text{开集},F_{\sigma}=\bigcup\limits_{1}^{\infty}\text{闭集},G_{\delta\sigma}=\bigcup\limits_{n=1}^{\infty} G_{\delta}$ , $(G_{\delta})^{c}=F_{\sigma},(G_{\delta\sigma})^{c}=F_{\sigma\delta}$

## 直观理解

### 怎么读下标

- $G_\delta$ 是可数个开集的交，$F_\sigma$ 是可数个闭集的并，二者取补后恰好互换。例如 $\mathbb Q$ 是 $F_\sigma$ 集，无理数集则是 $G_\delta$ 集。
- $G_{\delta\sigma}$ 是可数个 $G_\delta$ 集的并，取补后得到 $F_{\sigma\delta}$ 集。这些记号刻画的是集合如何由开闭集经可数步运算生成，彼此之间可以重叠。

例如 $\mathbb Q=\bigcup_{q\in\mathbb Q}\{q\}$ 是可数个单点闭集之并，对其取补便得到无理数集的表示 $\bigcap_{q\in\mathbb Q}(\mathbb R\setminus\{q\})$。下标 $\delta$ 对应可数交，$\sigma$ 对应可数并。

## proof

记 $\mathcal C:=\bigl\{E\subseteq\overline{\mathbb R}:E\cap\mathbb R\in\mathcal B_{\mathbb R}\bigr\}$，以下双向证明 $\mathcal B_{\overline{\mathbb R}}=\mathcal C$。

**Step 1**　**证明 $\mathcal B_{\overline{\mathbb R}}\subseteq\mathcal C$。** 考察连续包含映射 $i:\mathbb R\hookrightarrow\overline{\mathbb R}$，因原像保持集合运算且将开集映为开集：

$$
\begin{aligned}
\mathcal C &= \bigl\{E\subseteq\overline{\mathbb R}: i^{-1}(E)=E\cap\mathbb R\in\mathcal B_{\mathbb R}\bigr\}\ \text{是}\ \overline{\mathbb R}\ \text{上的}\ \sigma\text{-代数}, \\
U\in\tau_{\overline{\mathbb R}} &\implies i^{-1}(U)=U\cap\mathbb R\in\tau_{\mathbb R}\subseteq\mathcal B_{\mathbb R} \implies \tau_{\overline{\mathbb R}}\subseteq\mathcal C.
\end{aligned}
$$

由生成 $\sigma$-代数的极小性立得：

$$
\mathcal B_{\overline{\mathbb R}}=\sigma(\tau_{\overline{\mathbb R}})\subseteq\mathcal C.
$$

**Step 2**　**证明 $\mathcal B_{\mathbb R}\subseteq\mathcal B_{\overline{\mathbb R}}$。** 在序拓扑下 $\mathbb R=(-\infty,+\infty)\in\tau_{\overline{\mathbb R}}$，故 $\tau_{\mathbb R}\subseteq\tau_{\overline{\mathbb R}}\subseteq\mathcal B_{\overline{\mathbb R}}$；考察迹族 $\mathcal D:=\{A\subseteq\mathbb R:A\in\mathcal B_{\overline{\mathbb R}}\}$ 并验证其为 $\mathbb R$ 上的 $\sigma$-代数：

$$
\begin{aligned}
\mathbb R &= (-\infty,+\infty)\in\mathcal B_{\overline{\mathbb R}} \implies \mathbb R\in\mathcal D, \\
A\in\mathcal D &\implies \mathbb R\setminus A = \mathbb R\cap(\overline{\mathbb R}\setminus A)\in\mathcal B_{\overline{\mathbb R}} \implies \mathbb R\setminus A\in\mathcal D, \\
\{A_n\}_{n=1}^{\infty}\subseteq\mathcal D &\implies \bigcup_{n=1}^{\infty}A_n\in\mathcal B_{\overline{\mathbb R}} \implies \bigcup_{n=1}^{\infty}A_n\in\mathcal D.
\end{aligned}
$$

因 $\tau_{\mathbb R}\subseteq\mathcal D$，由极小性得：

$$
\mathcal B_{\mathbb R}=\sigma(\tau_{\mathbb R})\subseteq\mathcal D\subseteq\mathcal B_{\overline{\mathbb R}}.
$$

**Step 3**　**证明 $\mathcal C\subseteq\mathcal B_{\overline{\mathbb R}}$。** 单点集 $\{+\infty\},\{-\infty\}$ 在 $\overline{\mathbb R}$ 中闭，故属于 $\mathcal B_{\overline{\mathbb R}}$；对任意 $E\in\mathcal C$ 按实部与无穷远点分解：

$$
\begin{aligned}
E\cap\mathbb R\in\mathcal B_{\mathbb R}\subseteq\mathcal B_{\overline{\mathbb R}},\qquad E\cap\{-\infty,+\infty\}\in\mathcal B_{\overline{\mathbb R}} \\
\implies E=(E\cap\mathbb R)\cup\bigl(E\cap\{-\infty,+\infty\}\bigr)\in\mathcal B_{\overline{\mathbb R}}.
\end{aligned}
$$

由此得 $\mathcal C\subseteq\mathcal B_{\overline{\mathbb R}}$，结合 Step 1 即证 $\mathcal B_{\overline{\mathbb R}}=\mathcal C$。

## 证明的直观思路

扩展实线只比实线多了 $\pm\infty$ 两个点，因此可以先限制到实线上检验 Borel 性，再按需把这两个无穷远点补回去。

## 复盘

### 为什么要容许无穷值

实值可测函数列的逐点上确界可能取到 $+\infty$。上述刻画说明引入 $\pm\infty$ 不会改变原有的 Borel 结构，检验可测性时只需额外留意取无穷值的集合即可，详见[[08 扩展实值函数的可测性判别|扩展实值函数的可测性判别]]。

## 补充

### 开闭集与第一层可数运算

在度量空间中，非空闭集 $F$ 可写成

$$
F=\bigcap_{n=1}^\infty\{x:d(x,F)<1/n\}.
$$

因为 $d(x,F)=0$ 恰好表示 $x\in\overline F=F$，而距离函数连续，所以右侧是可数个开集的交。空集本身是开集。由此每个闭集都是 $G_\delta$，取补可知每个开集都是 $F_\sigma$。

![[07 数学插图/实分析/开闭集的交替可数运算.png|420]]

图中 $G$ 表示开集，$F$ 表示闭集，添一个下标 $\delta$ 意味着取可数交，添一个 $\sigma$ 意味着取可数并。横排和交叉的符号都表示包含关系。例如左上方的 $G$ 包含于右下方的 $F_\sigma$，正是上面取补所得的结论。

在实线上，$\mathbb Q$ 虽为 $F_\sigma$，却不可能是 $G_\delta$。否则写成 $\mathbb Q=\bigcap_nU_n$ 时，每个开集 $U_n$ 都含有稠密的 $\mathbb Q$。枚举 $\mathbb Q=\{q_k:k\ge1\}$，由[[45 Baire 范畴定理]]，下列可数多个稠密开集的交应当稠密，实际上却有

$$
\bigcap_nU_n\ \cap\ \bigcap_k(\mathbb R\setminus\{q_k\})
=\mathbb Q\cap(\mathbb R\setminus\mathbb Q)=\varnothing.
$$

同一论证在任一非退化闭区间上也成立。因此

$$
E=(\mathbb Q\cap[0,1])\cup([2,3]\setminus\mathbb Q)
$$

是 Borel 集，却既非 $G_\delta$ 又非 $F_\sigma$。若为前者，限制在 $[0,1]$ 上即有矛盾。若为后者，在 $[2,3]$ 上取相对补便有矛盾。

## 应用和例子

### 凸集未必是 Borel 集

取单位圆周 $S$ 上的非 Borel 子集 $N$。这样的集合存在，因为圆周与实直线等势，而 Borel 集只有连续统多个。也可以把实线上一个非 Borel 集沿同胚复制到去掉一点的圆周上。

令 $D$ 是开单位圆盘。$D\cup N$ 是凸集，因为单位闭圆盘内任意两个不同点之间的开线段都属于 $D$。若 $D\cup N$ 是 Borel 集，它与闭集 $S$ 的交 $N$ 也应是 Borel 集，矛盾。另一方面，圆周是平面零测集，因此 $D\cup N$ 仍是 Lebesgue 可测集。这里凸性决定了内部线段的行为，却允许在严格凸的边界上自由选择点。

---
[[07 生成的 σ 代数|上一页]]　·　[[实分析导读|实分析目录]]　·　[[09 生成 σ-代数的可数生成元刻画|下一页]]
