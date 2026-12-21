---
tags:
- math
- 实分析
- 类型/例题
- 细讲
顺序: 169
出处: 实分析.docx
原稿段: 872–876
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## 命题

5\. $\int_{0}^{\infty} x^{a-1}(e^{x}-1)^{-1}dx=\Gamma(a)\zeta(a)$ for $a>1$ , $\zeta(x):=\sum_{1}^{\infty} n^{-x}$

## proof

**Step 1**

$\frac{1}{e^{x}-1}=\frac{e^{-x}}{1-e^{-x}}=\sum_{k=1}^{\infty} e^{-kx}$ for $x>0$

**Step 2**

$$
\begin{aligned}&\int_{0}^{\infty} x^{a-1}(e^{x}-1)^{-1}dx=\int_{0}^{\infty}\sum_{k=1}^{\infty} e^{-kx}x^{a-1}dx\\&\quad =\int_{0}^{\infty}\int_{\mathbb{N}\setminus\{0\}} e^{-kx}x^{a-1}d\mu\mathop{=}\limits^{\mathrm{Tonelli}}\int_{\mathbb{N}\setminus\{0\}}\int_{0}^{\infty} e^{-kx}x^{a-1}d\mu\end{aligned}
$$

> [!note]- Remark
> 这里 $\mu$ 是正整数集上的计数测度。由于每一项 $x^{a-1}e^{-kx}$ 均非负，可直接应用[[08 Tonelli 定理|Tonelli 定理]]交换积分与求和，无需预先验证积分是否有限。

**Step 3**

$$
=\sum_{k=1}^{\infty}\int_{0}^{\infty} e^{-kx}x^{a-1}dx=\sum_{k=1}^{\infty}\frac{\Gamma(a)}{k^{a}}=\Gamma(a)\zeta(a)
$$

> [!note]- Remark
> 令 $u=kx$，$x^{a-1}dx=k^{-a}u^{a-1}du$，故每一项等于 $k^{-a}\Gamma(a)$。

## 证明的直观思路

右端的 $\zeta(a)$ 是一列 $k^{-a}$ 之和。在 Gamma 积分中将 $e^{-x}$ 换为 $e^{-kx}$ 并作换元 $u=kx$，恰好会提出因子 $k^{-a}$；因此自然将 $(e^x-1)^{-1}$ 展开为等比级数 $\sum_{k=1}^\infty e^{-kx}$。

## 复盘

### 两端为何有相同的收敛门槛

条件 $a>1$ 的必要性在等式两端完全对应：左端被积函数在 $x\to0^+$ 时等价于 $x^{a-2}$，右端级数 $\sum k^{-a}$ 也恰以 $a>1$ 为收敛门槛。例如取 $a=2$，立得 $\int_0^\infty x(e^x-1)^{-1}\,dx=\zeta(2)=\pi^2/6$。

---
[[29 高斯函数的余弦变换|上一页]]　·　[[实分析导读|实分析目录]]　·　[[31 带指数衰减的正弦积分|下一页]]
