---
tags:
- math
- 概率论
- 类型/定义
- 细讲
顺序: 42
出处: 概率论.docx
原稿段: 150–153
原稿链接: "[概率论.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%A6%82%E7%8E%87%E8%AE%BA.docx)"
---

## 命题

**Definition:**  given $(X,\mathcal{A},P)$ ,let $\Omega=X^{I}$ , $Q=P^{I}$ ,so that $x_{i}$ is i.i.d.(独立同分布)

shift transformation(移位变换) $T$ , $T(\{x_{i}\}_{i\in I})=\{x_{i+1}\}_{i\in I}$ , $\Rightarrow T$ is measure-preserving

$I=\mathbb{N}$ :unilateral(单侧) shift $I=\mathbb{Z}$ :bilateral(双向) shift

## 直观理解

单侧左移把序列 $(x_0,x_1,x_2,\ldots)$ 映为 $(x_1,x_2,\ldots)$，直接丢弃了首项 $x_0$；双侧左移同样将整条双无穷序列向左挪动一格，但原来的 $x_0$ 仍保留在新序列的 $-1$ 号位置上。因此双侧移位是可逆的双射，而单侧移位一般不可逆。

## proof

**Step 1**　对圆柱集计算移位原像，验证 $T$ 的可测性。任取互异下标 $i_1,\ldots,i_m\in I$ 与可测集 $A_1,\ldots,A_m\in\mathcal{A}$，对圆柱集 $C:=\bigcap_{j=1}^m\{x_{i_j}\in A_j\}$，按移位定义 $T(\{x_i\})=\{x_{i+1}\}$ 有：

$$
T^{-1}(C) = \left\{\{x_i\}\in X^I : \forall j,\ x_{i_j+1}\in A_j\right\} = \bigcap_{j=1}^m \{x_{i_j+1}\in A_j\}.
$$

右端仍为圆柱集（从而属于乘积 $\sigma$ 代数 $\mathcal{A}^{\otimes I}$）；由于全体圆柱集生成 $\mathcal{A}^{\otimes I}$，故 $T$ 可测。

**Step 2**　在圆柱集上验证测度不变性，并唯一扩张到整个乘积 $\sigma$ 代数。由乘积测度 $Q=P^I$ 的定义与各坐标同分布，有：

$$
(Q\circ T^{-1})(C) = Q\bigl(T^{-1}(C)\bigr) = \prod_{j=1}^m P(A_j) = Q(C).
$$

记全体圆柱集族为 $\mathcal{C}$，它对有限交封闭且生成 $\mathcal{A}^{\otimes I}$；两个概率测度 $Q\circ T^{-1}$ 与 $Q$ 在 $\mathcal{C}$ 上完全一致，由测度扩张的唯一性（$\pi$-$\lambda$ 定理）即得：

$$
\forall B\in\mathcal{A}^{\otimes I}, \qquad Q\bigl(T^{-1}(B)\bigr) = Q(B),
$$

即 $T$ 是保测变换。

反之，若各坐标虽然独立却不同分布（如第 $i$ 坐标服从 $P_i$ 且 $P_0\neq P_1$），只需取单坐标圆柱集 $C=\{x_0\in A\}$ 使 $P_1(A)\neq P_0(A)$，便有 $Q(T^{-1}(C))=P_1(A)\neq P_0(A)=Q(C)$，移位不再保测。

## 证明的直观思路

检验可测性与保测性时，只需先考察仅约束有限多个坐标的圆柱集：对圆柱集取移位原像只是将所涉下标统一加 $1$，而各坐标同分布保证乘积概率在下标平移下保持不变。

## 复盘

有限维联合分布决定整个乘积概率。移位后只要每个有限坐标块仍有相同分布，就已经保测。独立同分布是保证这一点的充分条件，单有相同的一维边缘分布还不够。

---
[[06 尾事件与 Kolmogorov 零一律|上一页]]　·　[[概率论导读|概率论目录]]　·　[[08 Bernoulli 移位的遍历性|下一页]]
