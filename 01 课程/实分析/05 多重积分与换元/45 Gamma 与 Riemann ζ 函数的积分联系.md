---
tags:
- math
- 实分析
- 类型/例题
- 细讲
顺序: 210
出处: 实分析.docx
原稿段: 872–876
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

5\. $\int_{0}^{\infty} x^{a-1}(e^{x}-1)^{-1}dx=\Gamma(a)\zeta(a)$ for $a>1$ , $\zeta(x):=\sum_{1}^{\infty} n^{-x}$

## proof

**Step 1**

$\frac{1}{e^{x}-1}=\frac{e^{-x}}{1-e^{-x}}=\sum_{k=1}^{\infty} e^{-kx}$ for $x>0$

**Step 2**

$$
\begin{aligned}&\int_{0}^{\infty} x^{a-1}(e^{x}-1)^{-1}dx=\int_{0}^{\infty}\sum_{k=1}^{\infty} e^{-kx}x^{a-1}dx\\&\quad =\int_{0}^{\infty}\int_{\mathbb{N}\setminus\{0\}} e^{-kx}x^{a-1}d\mu\mathop{=}\limits^{\mathrm{Tonelli}}\int_{\mathbb{N}\setminus\{0\}}\int_{0}^{\infty} e^{-kx}x^{a-1}d\mu\end{aligned}
$$

> [!note]- Remark
> 这里 $\mu$ 是正整数集上的计数测度。由于每一项 $x^{a-1}e^{-kx}$ 均非负，可直接应用[[09 Tonelli 定理|Tonelli 定理]]交换积分与求和，无需预先验证积分是否有限。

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

## 可提炼出的技术和思想

把正整数上的计数测度作为第二个因子，展开后的级数就可用[[截面法与积分换序]]处理。对实参数先用非负性换序，允许两边暂时无穷。若再把参数换成复数 $s$，利用 $|x^{s-1}|=x^{\Re s-1}$，原来的实参数计算恰好验证 $\Re s>1$ 时的绝对可积性。

## 应用和例子

### 两种指数核
求出指数和 $\sum_{n\ge1}e^{-nx}=1/(e^x-1)$ 后，对右端整体在 $x=0$ 附近作 Laurent 展开，就能用[[12 Bernoulli 数与 ζ 函数的整数值|Bernoulli 数求延拓值]]。若改用 $\sum_{n\ge1}e^{-\pi n^2x}$，参数由 $s$ 换为 $s/2$，则

$$
\int_0^\infty \sum_{n\ge1} e^{-\pi n^2x}x^{s/2-1}dx
=\pi^{-s/2}\Gamma(s/2)\zeta(s)\quad(\Re s>1).
$$

高斯核的反演把 $x$ 与 $1/x$ 联系起来，从而产生[[11 Riemann ζ 函数的亚纯延拓与函数方程|函数方程]]的对称性。

---
[[44 高斯核逼近与 Fourier 反演定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[46 带指数衰减的正弦积分|下一页]]
