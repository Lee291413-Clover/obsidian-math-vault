---
tags:
- math
- 实分析
- 类型/命题
- 细讲
顺序: 230
出处: 实分析.docx
原稿段: 1102–1106
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Proposition:**  $\sigma$ -finite signed $\nu$ , $\sigma$ -finite $\mu$ $\lambda$ ,and $\nu\ll\mu\ll\lambda$

1.if $g\in L^{1}(\nu)$ then $g\frac{d\nu}{d\mu}\in L^{1}(\mu)$ , $\int gd\nu=\int g\frac{d\nu}{d\mu}d\mu$

2\. $\nu\ll\lambda$ , $\frac{d\nu}{d\lambda}=\frac{d\nu}{d\mu}\frac{d\mu}{d\lambda}$

## 直观理解

例如在 $[0,1]$ 上取 $d\mu=2x\,dx$、$d\nu=3x\,d\mu$，则以 $dx$ 为基准时 $\nu$ 的密度为 $6x^2$。链式法则的实质，正是连续两次更换积分测度时局部权重的相乘。

## proof

**Step 1**

$g=\chi_{E}\to$ simple functions $\mathop{\to}\limits^{\mathrm{MCT}}$ $f$

> [!note]- Remark
> 先假设 $\nu$ 为非负测度。当 $g=\mathbf{1}_E$ 时，第一式即[[18 Radon–Nikodym 导数|Radon–Nikodym 导数]]的定义；由线性性推广到非负简单函数，再由单调收敛定理推广到一般非负可测函数，最后拆分为正负部与实虚部即得一般情形。对符号测度则用 Jordan 分解：若 $p=d\nu/d\mu$，则 $d|\nu|=|p|\,d\mu$，从而 $\int|gp|\,d\mu=\int|g|\,d|\nu|<\infty$。

### 链式法则

**Step 1**

记 $p=d\nu/d\mu$、$q=d\mu/d\lambda$。对非负测度，任取可测集 $E$ 并连续两次应用第 1 条，有

$$
\nu(E)=\int_E p\,d\mu=\int_E pq\,d\lambda.
$$

由[[18 Radon–Nikodym 导数|密度唯一性]]即得 $d\nu/d\lambda=pq$（$\lambda$-a.e.）。符号测度只需按正负部分分别应用后再相减。

## 证明的直观思路

先将密度定义中的集合积分等式，按标准逼近步骤推广到一般可积函数；连续做两次换测度后，两个权重自然乘在一起；最后对一切指示函数核对积分等式，便确定了复合后的新密度。

## 复盘

### 这个乘积为何不依赖代表

若 $p$ 的两个代表元仅在一个 $\mu$-零集 $N$ 上不同，则 $0=\mu(N)=\int_N q\,d\lambda$，由此可知 $q=0$ 在 $N$ 上 $\lambda$-几乎处处成立。因此即便 $\lambda(N)>0$，乘积 $pq$ 在 $\lambda$-几乎处处意义下依然不变。

## 高阶/现代视角

### 改变观测范围时的密度

在概率空间 $(X,\mathcal M,P)$ 上另取概率测度 $Q\ll P$，令 $Z=dQ/dP$。如果只能观察较小的 $\sigma$ 代数 $\mathcal G\subseteq\mathcal M$，能否仍用 $Z$ 描述两个概率的比值？

困难在于 $Z$ 未必 $\mathcal G$ 可测。将两个概率限制到 $\mathcal G$，再取 Radon–Nikodym 导数
$$
Z_{\mathcal G}=\frac{d(Q|_{\mathcal G})}{d(P|_{\mathcal G})}.
$$
它是 $\mathcal G$ 可测的，并且对每个 $A\in\mathcal G$，
$$
\int_A Z_{\mathcal G}\,dP=Q(A)=\int_A Z\,dP.
$$
这两个条件恰好定义了条件期望 $\mathbb E_P[Z\mid\mathcal G]$。若 $\mathcal G$ 由有限分割 $\{A_j\}$ 生成，每个 $P(A_j)>0$ 的块上就有 $Z_{\mathcal G}=Q(A_j)/P(A_j)$，即原密度在该块上的平均值。

若再只保留 $\mathcal H\subseteq\mathcal G$ 中的事件，对每个 $A\in\mathcal H$ 上面的积分等式仍成立。由密度的唯一性，
$$
\mathbb E_P[\mathbb E_P[Z\mid\mathcal G]\mid\mathcal H]
=\mathbb E_P[Z\mid\mathcal H]\quad P\text{-几乎处处}.
$$
正文的链式法则改变的是基准测度，这里改变的是可观察的集合族。两种运算都能由逐个集合检验积分来确定。

## 可提炼出的技术和思想

两次换测度可以分开检查。先用[[单调逼近与序连续性]]把指示函数的等式扩展到非负权函数，再用[[模零等价与代表元的选择]]判断乘积是否依赖版本。具体说，若 $d\mu=q\,d\lambda$，一个 $\mu$ 零集可以有正的 $\lambda$ 测度，但 $q$ 在该集上 $\lambda$ 几乎处处为零，足以消去另一个因子在此处的差异。

## 应用和例子

### 乘积测度的密度

设 $\mu_i,\nu_i$ 均为 $\sigma$ 有限正测度，$\nu_i\ll\mu_i$，$g_i=d\nu_i/d\mu_i$ 选取非负有限版本。对任意可测矩形，
$$
\int_{A\times B}g_1(x)g_2(y)\,d(\mu_1\times\mu_2)
=\nu_1(A)\nu_2(B).
$$
矩形构成 $\pi$ 系，且有可数个 $\nu_1\times\nu_2$ 有限的矩形覆盖全空间。由[[22 Dynkin 的 π–λ 定理与测度唯一性|测度唯一性]]，
$$
\nu_1\times\nu_2\ll\mu_1\times\mu_2,\qquad
\frac{d(\nu_1\times\nu_2)}{d(\mu_1\times\mu_2)}(x,y)=g_1(x)g_2(y)\quad\text{几乎处处}.
$$
一个变量内连续更换测度时密度相乘，两个独立坐标各自更换测度时也相乘，后者依赖矩形上的分离。

---
[[18 Radon–Nikodym 导数|上一页]]　·　[[实分析导读|实分析目录]]　·　[[20 等价测度的密度互为倒数|下一页]]
