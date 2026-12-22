---
tags:
  - math
  - 线性代数
  - 类型/方法
  - 细讲
aliases:
  - Gram–Schmidt 正交化
  - 施密特正交化
顺序: 40
出处: 线性代数.docx
原稿段: 53–57
原稿链接: "[线性代数.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0.docx)"
---

## proposition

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
> 2. **线性无关的必要性：** 若 $\mathbf{a}_1,\dots,\mathbf{a}_n$ 线性无关，则每一步都有 $\mathbf{b}_k\ne 0$，从而可以安全单位化；若存在线性相关向量 $\mathbf{a}_k\in\operatorname{span}\{\mathbf{a}_1,\dots,\mathbf{a}_{k-1}\}$，则 $\mathbf{b}_k=(I-P_{k-1})\mathbf{a}_k=0$（该情形将在第 4 章的[[13 矩阵的 QR 分解|QR 分解]]中通过补全正交补来处理）。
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

其中 $Q=(\mathbf{q}_1,\dots,\mathbf{q}_n)$ 列标准正交，$R$ 是对角元 $r_{kk}=\|\mathbf{b}_k\|>0$ 的上三角矩阵。因此 Gram–Schmidt 正交化与满秩矩阵的[[13 矩阵的 QR 分解|QR 分解]]是同一过程的一体两面。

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

对步骤编号 $k$ 施用数学归纳法：假设前 $k-1$ 个向量 $\mathbf{b}_1,\dots,\mathbf{b}_{k-1}$ 非零且两两正交，并与 $\mathbf{a}_1,\dots,\mathbf{a}_{k-1}$ 张成同一子空间 $W_{k-1}$；借助[[03 子空间正交投影矩阵与误差分解|正交投影矩阵]]证明 $(I-P_{k-1})\mathbf{a}_k$ 与展开式完全一致、非零、与前面全部向量正交，且保持前 $k$ 项的张成空间不变。

## 复盘

将递推式写成 $\mathbf{b}_k=(I-P_{k-1})\mathbf{a}_k$ 有两个显著好处：在理论上，它一口气说明了「正交化只依赖已张成的子空间 $W_{k-1}$，而不依赖此前如何分解它」；在数值计算中，它还揭示了经典 Gram–Schmidt（一次减去总投影）与修正 Gram–Schmidt（依次作用 $I-P_{\mathbf{b}_1},\dots,I-P_{\mathbf{b}_{k-1}}$）在精确算术下完全等价，但在浮点舍入误差下后者正交性更稳健。

## 应用和例子

**权函数如何改变正交多项式。** 在 $[-1,1]$ 上对通常的积分内积正交化 $1,x,x^2,x^3$。奇偶性已消去一半投影，只剩
$$
x^2-\frac{\int_{-1}^1 x^2\,dx}{\int_{-1}^1 1\,dx}=x^2-\frac13,
\qquad
x^3-\frac{\int_{-1}^1 x^4\,dx}{\int_{-1}^1 x^2\,dx}x=x^3-\frac35x.
$$
所以这两个多项式构成次数不超过三的多项式空间内 $\operatorname{span}\{1,x\}$ 的正交补的一组基。若改取 $[0,\infty)$ 上的权 $e^{-x}$，分部积分递推得到 $\int_0^\infty x^ke^{-x}\,dx=k!$。此时由 $1,x,x^2$ 得到
$$
1,\qquad x-1,\qquad \frac{x^2-4x+2}{2}.
$$
确实，前两项范数为 $1$，$x^2$ 在前两项上的系数分别为 $2$ 和 $6-2=4$，去掉投影后平方范数为 $24-2^2-4^2=4$。

同样的系数提取适用于三角函数。由积化和差与整周期积分，$\int_0^{2\pi}\sin jt\sin kt\,dt=\pi\delta_{jk}$，$j,k$ 为正整数。故若 $f(t)=\sum_{k=1}^n c_k\sin kt$，则 $c_j=\pi^{-1}\int_0^{2\pi}f(t)\sin jt\,dt$。对零函数取系数也就证明了这一组函数线性无关。

**正交化中保留的子空间。** 记 $V_j=\operatorname{span}\{v_1,\dots,v_j\}$。若输入组线性相关，第一次出现 $v_j\in V_{j-1}$ 时余项为零，此时应跳过这一项。若输入组线性无关，则 $V_j\cap V_{j-1}^\perp$ 恰有一维，因为 $V_j$ 是 $V_{j-1}$ 与新余项所张直线的正交直和。实数域中该直线上只有两个单位向量，因此保持所有 $V_j$ 的标准正交组恰有 $2^m$ 组。复数域下每一步都可独立乘一个模为 $1$ 的数。

若 $T(V_j)\subseteq V_j$ 对每个 $j$ 成立，正交化就不改变矩阵的上三角性。例如按次数从低到高对 $1,x,\ldots,x^m$ 正交化，微分算子仍将每个 $V_j$ 映入 $V_{j-1}$，故矩阵严格上三角。这个事实也解释了[[01 正规算子的基本性质与 Schur 三角化定理|Schur 三角化]]中为什么可以先找一组普通的三角化基，再把它正交化。

**Bessel 不等式与等号。** 对标准正交组 $e_1,\ldots,e_m$，从 $x$ 减去它在各个方向上的投影，余项垂直于每个 $e_j$，所以

$$
\|x\|^2-\sum_{j=1}^m |(x,e_j)|^2
=\left\|x-\sum_{j=1}^m(x,e_j)e_j\right\|^2\ge0.
$$

等号成立当且仅当 $x$ 在这一组向量的张成空间内。对完整的标准正交基，等号对所有向量都成立。

**一组基容许多大扰动。** 设 $e_1,\ldots,e_n$ 是标准正交基。若 $\sum_j\|v_j-e_j\|^2<1$，则 $v_j$ 仍然成基。否则存在不全为零的 $c_j$ 使 $\sum_j c_jv_j=0$，从而

$$
\left(\sum_j|c_j|^2\right)^{1/2}
=\left\|\sum_j c_j(e_j-v_j)\right\|
\le\left(\sum_j|c_j|^2\right)^{1/2}
\left(\sum_j\|e_j-v_j\|^2\right)^{1/2},
$$

矛盾。特别地，每项误差小于 $1/\sqrt n$ 即可。若取 $v_j=e_j-\frac1n\sum_k e_k$，每项误差恰为 $1/\sqrt n$，而 $\sum_jv_j=0$，说明临界处确实可以失去线性无关性。

**练习**

若在浮点计算中把第 3 步改写成两步串行投影：先算 $\tilde{\mathbf{a}}_3=(I-P_{\mathbf{b}_1})\mathbf{a}_3$，再算 $\mathbf{b}_3=(I-P_{\mathbf{b}_2})\tilde{\mathbf{a}}_3$（即修正 Gram–Schmidt），它在精确算术下为何与原公式 $\mathbf{b}_3=(I-P_{\mathbf{b}_1}-P_{\mathbf{b}_2})\mathbf{a}_3$ 完全相等？

> [!question]- 提示
> 展开 $(I-P_{\mathbf{b}_2})(I-P_{\mathbf{b}_1})$ 并利用 $\mathbf{b}_1\perp\mathbf{b}_2$。

> [!tip]- 答案
> 因 $\mathbf{b}_1\perp\mathbf{b}_2$，一维投影矩阵满足 $P_{\mathbf{b}_2}P_{\mathbf{b}_1}=\frac{\mathbf{b}_2(\mathbf{b}_2^T\mathbf{b}_1)\mathbf{b}_1^T}{\|\mathbf{b}_2\|^2\|\mathbf{b}_1\|^2}=0$。因此
> $$
> (I-P_{\mathbf{b}_2})(I-P_{\mathbf{b}_1})=I-P_{\mathbf{b}_1}-P_{\mathbf{b}_2}+P_{\mathbf{b}_2}P_{\mathbf{b}_1}=I-(P_{\mathbf{b}_1}+P_{\mathbf{b}_2})=I-P_2.
> $$

**标准正交基下的微分矩阵。** 在 $[0,1]$ 上用积分内积，令 $s=x-\tfrac12$。由对称性及 $\int_0^1s^2\,dx=1/12$、$\int_0^1s^4\,dx=1/80$，次数至多为二的多项式空间有标准正交基

$$
e_0=1,\qquad e_1=\sqrt{12}\,s,\qquad e_2=\sqrt{180}\left(s^2-\tfrac1{12}\right).
$$

逐项求导得 $De_0=0$、$De_1=\sqrt{12}\,e_0$、$De_2=2\sqrt{15}\,e_1$，所以微分矩阵严格上三角。

在 Bessel 不等式中保留 $\|x-\sum_j(x,e_j)e_j\|^2$，就能同时读出等号条件和逼近误差。[[保留非负余项与取等条件|非负余项]]在这里恰等于距离平方，因而差额趋零就足以推出投影逼近原向量。

正交化每一步剩余的长度都能用[[19 Gram 行列式与到有限维子空间的距离|Gram 行列式与到有限维子空间的距离]]中的相邻行列式之比计算。

### 什么时候正交化只需加入非负倍数

设实内积空间的一组基 $u_1,\ldots,u_n$ 满足 $(u_i,u_j)\le0$（$i\ne j$）。令 $w_1=u_1$，依次取
$$
w_i=u_i-\sum_{j<i}\frac{(u_i,w_j)}{\|w_j\|^2}w_j .
$$
若每个 $w_j$ 都是前 $j$ 个原向量的非负组合，便有 $(u_i,w_j)\le0$。归纳得各 $w_i$ 均为前 $i$ 个原向量的非负组合。

写 $W=UC$，则 $C$ 上三角且逐项非负，$D=C^TGC$ 为正对角阵，$G=((u_i,u_j))$。故 $G^{-1}=CD^{-1}C^T$ 逐项非负。对偶基的向量列为 $UG^{-1}$，因为与原基的配对矩阵为 $GG^{-1}=I$，它的 Gram 矩阵恰为 $G^{-1}$。所以对偶基的两两内积非负。

反向改换符号不能照搬。取 $u_1=e_1,u_2=e_1+e_2,u_3=e_2+e_3$，各内积非负。其对偶基为 $e_1-e_2+e_3,\ e_2-e_3,\ e_3$，第一与第三个向量内积仍为正。

---
[[03 子空间正交投影矩阵与误差分解|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[05 正交投影的收缩判据与不变子空间|下一页]]
