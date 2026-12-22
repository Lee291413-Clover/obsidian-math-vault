---
tags:
- math
- 实分析
- 类型/推论
顺序: 16
出处: 实分析.docx
原稿段: 60–61
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Corollary:**  $\mathcal{B}_{\mathbb{R}^{n}}=\otimes_{1}^{n}\mathcal{B}_{\mathbb{R}}$

更具体地，可只用有理端点的开长方体生成。

## proof

**Step 1**　**由可分度量空间的乘积定理得 $\mathcal B_{\mathbb R^n}=\bigotimes_{j=1}^n\mathcal B_{\mathbb R}$。** 因为 $\mathbb Q$ 在 $\mathbb R$ 中可数稠密，$\mathbb R$ 是可分度量空间，直接应用[[15 乘积 σ 代数与 Borel 结构|乘积 σ 代数与 Borel 结构]]即得

$$
\mathcal B_{\mathbb R^n}=\bigotimes_{j=1}^{n}\mathcal B_{\mathbb R}.
$$

**Step 2**　**证明全体有理端点开长方体生成 $\mathcal B_{\mathbb R^n}$。** 记有理端点开长方体族为

$$
\mathcal R_{\mathbb Q}=\left\{\prod_{j=1}^{n}(a_j,b_j): a_j,b_j\in\mathbb Q,\ a_j<b_j\right\}.
$$

首先，每个 $R\in\mathcal R_{\mathbb Q}$ 都是 $\mathbb R^n$ 的开集，故 $\mathcal R_{\mathbb Q}\subseteq\tau_{\mathbb R^n}\subseteq\mathcal B_{\mathbb R^n}$，由此立得 $\sigma(\mathcal R_{\mathbb Q})\subseteq\mathcal B_{\mathbb R^n}$。

反过来，任取开集 $U\subseteq\mathbb R^n$ 及点 $x=(x_1,\dots,x_n)\in U$，存在 $r>0$ 使得开球 $B(x,r)\subseteq U$。由 $\mathbb Q$ 的稠密性，对每个坐标 $j=1,\dots,n$ 选取有理数 $a_j,b_j\in\mathbb Q$ 满足

$$
x_j-\frac{r}{\sqrt n}<a_j<x_j<b_j<x_j+\frac{r}{\sqrt n}.
$$

记 $R_x=\prod_{j=1}^n(a_j,b_j)\in\mathcal R_{\mathbb Q}$，则 $x\in R_x$，且对任意 $y=(y_1,\dots,y_n)\in R_x$ 有

$$
\|y-x\|_2=\left(\sum_{j=1}^{n}|y_j-x_j|^2\right)^{1/2}<\left(\sum_{j=1}^{n}\frac{r^2}{n}\right)^{1/2}=r \implies R_x\subseteq B(x,r)\subseteq U.
$$

于是任意开集 $U$ 都可写成包含于其中的有理端点开长方体之并：

$$
U=\bigcup_{\substack{R\in\mathcal R_{\mathbb Q}\\ R\subseteq U}} R.
$$

因为 $\mathcal R_{\mathbb Q}$ 至多可数，上式是可数并，故 $U\in\sigma(\mathcal R_{\mathbb Q})$。从而 $\tau_{\mathbb R^n}\subseteq\sigma(\mathcal R_{\mathbb Q})$，取生成 $\sigma$-代数即得 $\mathcal B_{\mathbb R^n}=\sigma(\mathcal R_{\mathbb Q})$。

## 证明的直观思路

开球或圆盘通常无法用有限个矩形精确拼出；但只要把包含在其中的全体有理端点开矩形取并，就同时兼顾了精确覆盖与可数性。

## 复盘

有理端点同时起两个作用。稠密性保证每个点都能被某个完全含于开集的矩形覆盖，可数性保证这些矩形的并仍是 $\sigma$ 代数允许的运算。仅有稠密性还不够。

## 补充

### 在概率论里怎么用

例如，若 $X,Y$ 是实随机变量，则事件 $\{X^2+Y^2<1\}$ 可测：只需将单位开圆盘写成可数个开矩形之并，再取映射 $(X,Y)$ 的原像即可，详见[[06 可测映射与坐标判别|可测映射与坐标判别]]。

> [!note]- Remark　一个容易混淆的地方
> 这里的等式仅针对 Borel $\sigma$ 代数成立。若换成 Lebesgue 完备化后的 $\sigma$ 代数，乘积完备化会严格大于完备化之积，此时某些可测集的截面可能只在几乎处处意义下可测，见[[12 完备乘积与欧氏空间的截面|完备乘积与欧氏空间的截面]]。

## 可提炼出的技术和思想

要判断能否把开集上的结论推广至 Borel 集，可以分两次缩小检验范围。先用有理矩形的可数基描述开集，再在这些矩形上用[[生成族扩张法]]。若结论涉及两个测度的相等，还要另外验证有限性条件，不能直接对重叠的基开集逐项相加。

---
[[15 乘积 σ 代数与 Borel 结构|上一页]]　·　[[实分析导读|实分析目录]]　·　[[17 测度、有限性与半有限性|下一页]]
