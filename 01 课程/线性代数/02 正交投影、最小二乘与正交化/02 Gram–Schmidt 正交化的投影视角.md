---
tags:
  - math
  - 线性代数
  - 类型/方法
  - 细讲
aliases:
  - Gram–Schmidt 正交化
  - 施密特正交化
顺序: 8
出处: 线性代数.docx
原稿段: 53–57
原稿链接: "[线性代数.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0.docx)"
---

## 命题

**Gram–Schmidt 正交化（施密特正交化）：** 设 $\{\mathbf{a}_1,\dots,\mathbf{a}_n\}$ 为欧氏空间 $\mathbb{R}^m$ 中的线性无关向量组，将其逐步化为标准正交组：

$$
\{\mathbf{a}_{1},\dots,\mathbf{a}_{n}\}\longrightarrow\left\{\frac{\mathbf{b}_{1}}{\|\mathbf{b}_{1}\|},\dots,\frac{\mathbf{b}_{n}}{\|\mathbf{b}_{n}\|}\right\},
$$

递推步骤如下：

1. $\mathbf{b}_{1}=\mathbf{a}_{1}$；
2. $\mathbf{b}_{2}=\mathbf{a}_{2}-\dfrac{\mathbf{b}_{1}\cdot\mathbf{a}_{2}}{\mathbf{b}_{1}^{2}}\mathbf{b}_{1}$；
3. $\mathbf{b}_{3}=\mathbf{a}_{3}-\dfrac{\mathbf{b}_{1}\cdot\mathbf{a}_{3}}{\mathbf{b}_{1}^{2}}\mathbf{b}_{1}-\dfrac{\mathbf{b}_{2}\cdot\mathbf{a}_{3}}{\mathbf{b}_{2}^{2}}\mathbf{b}_{2}$；
4. 一般地，第 $k$ 步（$2\le k\le n$）写作投影误差形式：

$$
\mathbf{b}_{k}=(I-P_{k-1})\mathbf{a}_{k}, \qquad P_{k-1}=B_{k-1}(B_{k-1}^{T}B_{k-1})^{-1}B_{k-1}^{T},\qquad B_{k-1}=(\mathbf{b}_{1},\dots,\mathbf{b}_{k-1}).
$$

> [!note]- Remark
> 1. **记号说明：** 原稿第 $k$ 步将 $P_{k-1},B_{k-1}$ 简记为 $P,B$，并用 $B'$ 表示转置 $B^T$。
> 2. **线性无关的必要性：** 若 $\mathbf{a}_1,\dots,\mathbf{a}_n$ 线性无关，则每一步都有 $\mathbf{b}_k\ne 0$，从而可以安全单位化；若存在线性相关向量 $\mathbf{a}_k\in\operatorname{span}\{\mathbf{a}_1,\dots,\mathbf{a}_{k-1}\}$，则 $\mathbf{b}_k=(I-P_{k-1})\mathbf{a}_k=0$（该情形将在第 4 章的[[05 矩阵的 QR 分解|QR 分解]]中通过补全正交补来处理）。
> 3. **复内积空间推广：** 在酉空间中，需把点积 $\mathbf{b}_j\cdot\mathbf{a}_k$ 换为复内积 $(\mathbf{a}_k,\mathbf{b}_j)$（按第一变元线性约定），转置换为共轭转置 $B^H$，所有投影性质保持不变。

## 直观理解

Gram–Schmidt 正交化的几何动作极为朴素：已经拿到 $k-1$ 个互相垂直的方向 $\mathbf{b}_1,\dots,\mathbf{b}_{k-1}$，它们张成子空间 $W_{k-1}$；现在来了新向量 $\mathbf{a}_k$，它在 $W_{k-1}$ 里的影子是 $P_{k-1}\mathbf{a}_k$，把这个影子从 $\mathbf{a}_k$ 中整块剥离，剩下的纯垂直分量 $\mathbf{b}_k=\mathbf{a}_k-P_{k-1}\mathbf{a}_k$ 就是新方向。

由于每一步只减去前面向量的线性组合，因此前 $k$ 个向量张成的子空间序列被严格保留：

$$
\operatorname{span}\{\mathbf{b}_1,\dots,\mathbf{b}_k\}=\operatorname{span}\{\mathbf{a}_1,\dots,\mathbf{a}_k\}\qquad (k=1,\dots,n).
$$

把递推式反写为 $\mathbf{a}_k=\mathbf{b}_k+\sum_{j=1}^{k-1}c_{jk}\mathbf{b}_j$，用单位向量 $\mathbf{q}_j=\mathbf{b}_j/\|\mathbf{b}_j\|$ 改写即得 $\mathbf{a}_k=\sum_{j=1}^k r_{jk}\mathbf{q}_j$，矩阵形式恰好是

$$
A = QR,
$$

其中 $Q=(\mathbf{q}_1,\dots,\mathbf{q}_n)$ 列标准正交，$R$ 是对角元 $r_{kk}=\|\mathbf{b}_k\|>0$ 的上三角矩阵。因此 Gram–Schmidt 正交化与满秩矩阵的[[05 矩阵的 QR 分解|QR 分解]]是同一过程的一体两面。

## proof

**Step 1**　（归纳奠基）

当 $k=1$ 时，$\mathbf{b}_1=\mathbf{a}_1$。因 $\{\mathbf{a}_1,\dots,\mathbf{a}_n\}$ 线性无关，故 $\mathbf{b}_1\ne 0$，且 $\operatorname{span}\{\mathbf{b}_1\}=\operatorname{span}\{\mathbf{a}_1\}$，归纳命题对 $k=1$ 成立。

**Step 2**　（投影算子展开与逐项公式的等价性）

假设对 $k-1$ 成立：$\mathbf{b}_1,\dots,\mathbf{b}_{k-1}$ 非零且两两正交，且

$$
W_{k-1}:=\operatorname{span}\{\mathbf{b}_1,\dots,\mathbf{b}_{k-1}\}=\operatorname{span}\{\mathbf{a}_1,\dots,\mathbf{a}_{k-1}\}.
$$

令 $B_{k-1}=(\mathbf{b}_1,\dots,\mathbf{b}_{k-1})$。由正交性，$B_{k-1}^T B_{k-1}=\operatorname{diag}(\mathbf{b}_1^2,\dots,\mathbf{b}_{k-1}^2)$ 可逆，于是投影矩阵

$$
P_{k-1}=B_{k-1}(B_{k-1}^T B_{k-1})^{-1}B_{k-1}^T
=\sum_{j=1}^{k-1}\frac{\mathbf{b}_j\mathbf{b}_j^T}{\mathbf{b}_j^2}.
$$

因此第 $k$ 步的投影定义与递推展开完全等价：

$$
\mathbf{b}_k = (I-P_{k-1})\mathbf{a}_k = \mathbf{a}_k - \sum_{j=1}^{k-1}\frac{\mathbf{b}_j\cdot\mathbf{a}_k}{\mathbf{b}_j^2}\mathbf{b}_j.
$$

**Step 3**　（非零性、正交性与张成空间不变性）

1. **正交性：** 因 $I-P_{k-1}$ 将向量投影到 $W_{k-1}^\perp$，直接计算对任意 $1\le i\le k-1$ 有

$$
\mathbf{b}_i\cdot\mathbf{b}_k = \mathbf{b}_i^T(I-P_{k-1})\mathbf{a}_k = \big((I-P_{k-1})\mathbf{b}_i\big)^T\mathbf{a}_k = 0,
$$

故 $\mathbf{b}_k\perp\mathbf{b}_i$（$i=1,\dots,k-1$）。

2. **非零性：** 若 $\mathbf{b}_k=0$，则 $\mathbf{a}_k=P_{k-1}\mathbf{a}_k\in W_{k-1}=\operatorname{span}\{\mathbf{a}_1,\dots,\mathbf{a}_{k-1}\}$，与 $\{\mathbf{a}_1,\dots,\mathbf{a}_n\}$ 线性无关矛盾。故 $\mathbf{b}_k\ne 0$。

3. **张成空间不变性：** 一方面 $\mathbf{b}_k=\mathbf{a}_k-P_{k-1}\mathbf{a}_k\in\operatorname{span}\{\mathbf{a}_k,W_{k-1}\}=\operatorname{span}\{\mathbf{a}_1,\dots,\mathbf{a}_k\}$；另一方面 $\mathbf{a}_k=\mathbf{b}_k+P_{k-1}\mathbf{a}_k\in\operatorname{span}\{\mathbf{b}_k,W_{k-1}\}=\operatorname{span}\{\mathbf{b}_1,\dots,\mathbf{b}_k\}$。故

$$
\operatorname{span}\{\mathbf{b}_1,\dots,\mathbf{b}_k\}=\operatorname{span}\{\mathbf{a}_1,\dots,\mathbf{a}_k\}.
$$

完成归纳。最后令 $\mathbf{q}_k=\mathbf{b}_k/\|\mathbf{b}_k\|$，即得满足 $\mathbf{q}_i\cdot\mathbf{q}_j=\delta_{ij}$ 的标准正交基。

## 证明的直观思路

对步骤编号 $k$ 施用数学归纳法：假设前 $k-1$ 个向量 $\mathbf{b}_1,\dots,\mathbf{b}_{k-1}$ 非零且两两正交，并与 $\mathbf{a}_1,\dots,\mathbf{a}_{k-1}$ 张成同一子空间 $W_{k-1}$；借助[[01 子空间正交投影矩阵与误差分解|正交投影矩阵]]证明 $(I-P_{k-1})\mathbf{a}_k$ 与展开式完全一致、非零、与前面全部向量正交，且保持前 $k$ 项的张成空间不变。

## 复盘

将递推式写成 $\mathbf{b}_k=(I-P_{k-1})\mathbf{a}_k$ 有两个显著好处：在理论上，它一口气说明了「正交化只依赖已张成的子空间 $W_{k-1}$，而不依赖此前如何分解它」；在数值计算中，它还揭示了经典 Gram–Schmidt（一次减去总投影）与修正 Gram–Schmidt（依次作用 $I-P_{\mathbf{b}_1},\dots,I-P_{\mathbf{b}_{k-1}}$）在精确算术下完全等价，但在浮点舍入误差下后者正交性更稳健。

## 应用和例子

**练习**

若在浮点计算中把第 3 步改写成两步串行投影：先算 $\tilde{\mathbf{a}}_3=(I-P_{\mathbf{b}_1})\mathbf{a}_3$，再算 $\mathbf{b}_3=(I-P_{\mathbf{b}_2})\tilde{\mathbf{a}}_3$（即修正 Gram–Schmidt），它在精确算术下为何与原公式 $\mathbf{b}_3=(I-P_{\mathbf{b}_1}-P_{\mathbf{b}_2})\mathbf{a}_3$ 完全相等？

> [!question]- 提示
> 展开 $(I-P_{\mathbf{b}_2})(I-P_{\mathbf{b}_1})$ 并利用 $\mathbf{b}_1\perp\mathbf{b}_2$。

> [!tip]- 答案
> 因 $\mathbf{b}_1\perp\mathbf{b}_2$，一维投影矩阵满足 $P_{\mathbf{b}_2}P_{\mathbf{b}_1}=\frac{\mathbf{b}_2(\mathbf{b}_2^T\mathbf{b}_1)\mathbf{b}_1^T}{\|\mathbf{b}_2\|^2\|\mathbf{b}_1\|^2}=0$。因此
> $$
> (I-P_{\mathbf{b}_2})(I-P_{\mathbf{b}_1})=I-P_{\mathbf{b}_1}-P_{\mathbf{b}_2}+P_{\mathbf{b}_2}P_{\mathbf{b}_1}=I-(P_{\mathbf{b}_1}+P_{\mathbf{b}_2})=I-P_2.
> $$

---
[[01 子空间正交投影矩阵与误差分解|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[01 基变换与相似矩阵的几何意义|下一页]]
