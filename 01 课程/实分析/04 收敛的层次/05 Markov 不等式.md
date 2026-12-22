---
tags:
- math
- 实分析
- 类型/不等式
- 细讲
顺序: 128
出处: 实分析.docx
原稿段: 678–680
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

马尔可夫不等式: $f\ge0$ , $\lambda>0$ , $p>0$ $\Rightarrow$ $\mu(f\ge\lambda)\le\frac{1}{\lambda^{p}}\int f^{p}$

## 直观理解

函数在集合 $E$ 上至少有 $\lambda$ 那么高，$f^p$ 在这部分的积分就至少是 $\lambda^p\mu(E)$。总量给定，过高的值便不可能占据太大一片。

## proof

**Step 1**

$E=\{x:f\ge\lambda\}$ , $f^{p}|_{E}\ge\lambda^{p}$ , $\int f^{p}\ge\int_{E} f^{p}\ge\lambda^{p}\mu(E)$

> [!note]- Remark
> $$
> \lambda^p\mathbf1_{\{f\ge \lambda\}}\le f^p\quad\Longrightarrow\quad \lambda^p\mu\{f\ge\lambda\}\le\int f^p\,d\mu.
> $$

## 证明的直观思路

用只取两个值的下界函数 $\lambda^p\mathbf1_{\{f\ge\lambda\}}$ 从下方估计 $f^p$，再两边积分即可直接得到所求集合的测度上界。

## 复盘

Markov 估计把超过阈值的集合视为每点至少贡献 $\lambda^p$ 的区域。要估计偏离常数的概率，就将 $f$ 换成 $|X-c|$。取 $p=2$、$c=EX$ 时即得到 Chebyshev 不等式。

## 补充

### 估计能否更好

取 $f=\lambda\mathbf1_A$，$0<\mu(A)<\infty$，则两端同为 $\mu(A)$。只用这个矩条件，系数 $1$ 已经不能再减小。

例如 $X$ 为随机变量且 $\mathbb E|X|^2=4$，便有 $\mathbb P(|X|\ge10)\le0.04$；若将 $X$ 换成 $X-\mathbb EX$，即得 Chebyshev 不等式。若取 $f=|f_n-f_0|$，则 $L^p$ 误差积分趋于零会迫使每个固定阈值上的超标集合测度趋于零，见[[00 依测度收敛与几乎一致收敛|依测度收敛与几乎一致收敛]]。

对于严格递增非负的 $\Phi$，只要 $\Phi(\lambda)>0$，同样有 $\mu(f\ge\lambda)\le\int\Phi(f)/\Phi(\lambda)$。取 $\Phi(t)=e^{st}$，$s>0$，就能从指数矩估计尾概率。

---
[[04 完备测度下有界函数可测性的简单函数夹逼|上一页]]　·　[[实分析导读|实分析目录]]　·　[[06 柯西列的强柯西子列抽取|下一页]]
