---
tags:
- math
- 实分析
- 类型/定义
- 细讲
顺序: 178
出处: 实分析.docx
原稿段: 1055–1060
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## 命题

R-N derivative

**Definition:**  total variation of $\nu$ , $|\nu|=\nu^{+}+\nu^{-}$

$\nu\perp\mu\iff\nu^{+}\perp\mu\perp\nu^{-}$ , $E$ is $\nu$ -null $\iff|\nu|(E)=0$

$L(\nu)=L(\nu^{+})\cap L(\nu^{-})$ , $\int fd\nu=\int fd\nu^{+}-\int fd\nu^{-}$

$\nu$ is ( $\sigma$ )finite:= $|\nu|$ is ( $\sigma$ )finite

## 直观理解

由[[07 Jordan 分解定理|Jordan 分解定理]]，定义符号测度 $\nu$ 的**全变差**为 $|\nu|=\nu^++\nu^-$。$\nu(E)$ 反映的是正负抵消后的净值，而 $|\nu|(E)$ 则把正负两部分的质量都计入总和。例如对 $\nu=\delta_1-\delta_2$，有 $\nu(\{1,2\})=0$，但 $|\nu|(\{1,2\})=2$。

### 用分割计算全变差

$$
|\nu|(E)=\sup_{E=\bigsqcup E_j}\sum_j|\nu(E_j)|.
$$

## proof

**Step 1**　对任意可测分割 $E=\bigsqcup_j E_j$，

$$
\sum_j|\nu(E_j)|\le\sum_j\bigl(\nu^+(E_j)+\nu^-(E_j)\bigr)=|\nu|(E).
$$

**Step 2**　取 $E\cap P,E\cap N$ 两块，则 

$$
|\nu(E\cap P)|+|\nu(E\cap N)|=\nu^+(E)+\nu^-(E)\text{，}
$$

达到上界。

由此立得：$E$ 为 $\nu$-零集当且仅当 $|\nu|(E)=0$。对正测度 $\mu$ 而言，$\nu\perp\mu$ 当且仅当 $\nu^+$ 与 $\nu^-$ 都与 $\mu$ 奇异——因为只需把各自对应的 $\mu$-零集取并，便能同时承载两部分。

定义 $\nu$ 为有限或 $\sigma$-有限，是指要求其全变差 $|\nu|$ 具有相应性质。$f\in L^1(\nu)$ 表示 $f$ 对 $\nu^+$ 与 $\nu^-$ 均绝对可积，这等价于 $\int|f|\,d|\nu|<\infty$，此时定义 $\int f\,d\nu=\int f\,d\nu^+-\int f\,d\nu^-$。由于复数没有自然的正负划分，后面在[[26 复测度与极分解|复测度与极分解]]中将直接沿用这里的分割上确界来定义全变差。

## 证明的直观思路

若直接把正负部分合在一起再取绝对值，内部会发生正负抵消；反之，若先按 Hahn 分解将正负区域分开，抵消便完全消失，因此这种分割理应取到所有可测分割中的最大值。

## 复盘

全变差把同一集合内可能发生的正负抵消分开计算。用 Hahn 分解把 $E$ 分成正负两块时，已经达到所有分割的最大总绝对值。因此 $|\nu(E)|$ 与 $|\nu|(E)$ 所记录的信息不同。

---
[[07 Jordan 分解定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[09 测度的绝对连续性|下一页]]
