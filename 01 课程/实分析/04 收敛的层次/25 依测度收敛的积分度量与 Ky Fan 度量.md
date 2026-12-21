---
tags:
- math
- 实分析
- 类型/命题
- 细讲
顺序: 132
出处: 实分析.docx
原稿段: 744–754
同一原稿另引: 727–729
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## 命题

**Theorem:**  

$$
d_{KF}(f,g):=\inf\{\varepsilon>0|\mu(|f-g|\ge\varepsilon)\le\varepsilon\}\text{,}
$$

$\rho(f,g)\,:=\int\frac{|f-g|}{1+|f-g|}d\mu$

$d_{\rho}(f_{n},f)\to0\iff f_{n}\mathop{\to}\limits^{\mu}f$ iff $\mu(X)=\infty$

> [!note]- Remark　勘误
> 最后一行的 $\mu(X)=\infty$ 应改为 $\mu(X)<\infty$。前两个步骤也见[[23 Ky Fan 距离与依测度收敛的等价性|Ky Fan 距离与依测度收敛的等价性]]，下文继续讨论积分度量。

设 $\phi(t)=t/(1+t)$，定义 $\rho(f,g)=\int\phi(|f-g|)\,d\mu$。在有限测度空间中，它是几乎处处等价类上的度量，且 $\rho(f_n,f)\to0$ 等价于依测度收敛。

## 直观理解

用 $\phi(t)=t/(1+t)$ 压缩误差后，$t$ 很小时 $\phi(t)\approx t$，$t$ 很大时则被截断在 $1$ 以下。因此，函数值失控的区域只要测度趋于零就无碍；但对于误差处处很小却遍布全空间的区域，其积分贡献仍受整个空间测度的影响，这正是需要 $\mu(X)<\infty$ 的根源。

## proof

**Step 1**　先比较 Ky Fan 距离。若 $d_{KF}(f_n,f)\to0$，固定 $\eta>0$，对任意 $0<\delta<\eta$，充分大的 $n$ 满足 $d_{KF}(f_n,f)<\delta$。由下确界定义，可取 $0<t<\delta$，使
$$
\mu\{|f_n-f|\ge\eta\}\le\mu\{|f_n-f|\ge t\}\le t<\delta.
$$
由 $\delta$ 的任意性知 $f_n$ 依测度收敛到 $f$。

**Step 2**　反之，若 $f_n$ 依测度收敛到 $f$，则对任意 $\eta>0$，充分大的 $n$ 均满足
$$
\mu\{|f_n-f|\ge\eta\}\le\eta\quad\Longrightarrow\quad d_{KF}(f_n,f)\le\eta .
$$
这两个方向都不要求 $\mu(X)<\infty$。下面再比较积分度量 $\rho$。

**Step 3**

$$
f_{n}\mathop{\to}\limits^{\mu}f\Rightarrow\rho(f_{n},f)\to0
$$

def $\phi(t)=\frac{t}{1+t}$ , $0\le\phi\le1$ , $\phi\uparrow$

$$
\begin{aligned}&\rho(f_{n},f)=\int\phi(|f_{n}-f|)\\&\quad =\int_{|f_{n}-f|\ge\varepsilon}\phi(|f_{n}-f|)+\int_{|f_{n}-f|<\varepsilon}\phi(|f_{n}-f|)\\&\quad \le\mu(|f_{n}-f|\ge\varepsilon)+\frac{\varepsilon}{1+\varepsilon}\mu(X)\end{aligned}
$$

let $\varepsilon\to0$ ,then $\frac{\varepsilon}{1+\varepsilon}\mu(X)\to0$ ,fix $\varepsilon$ ,let $n\to\infty$ ,then $\mu(|f_{n}-f|\ge\varepsilon)\to0$ since $f_{n}\mathop{\to}\limits^{\mu}f$

thus $\rho(f_{n},f)\to0$ as $\varepsilon\to0$ , $n(\varepsilon)\to\infty$

> [!note]- Remark
> 这一步利用上述估计的右端：先固定 $\eta>0$ 令 $n\to\infty$，得到
>
> $$
> \limsup_{n\to\infty}\rho(f_n,f)\le\phi(\eta)\mu(X)\quad(\forall\eta>0),
> $$
>
> 再令 $\eta\downarrow0$，此处正用到了 $\mu(X)<\infty$。

**Step 4**

$$
\rho(f_{n},f)\to0\Rightarrow f_{n}\mathop{\to}\limits^{\mu}f
$$

$\forall\varepsilon>0$ , $\phi(|f_{n}-f|)\ge\phi(\varepsilon)$ on $\{|f_{n}-f|\ge\varepsilon\}$

$$
\rho(f_{n},f)\ge\phi(\varepsilon)\cdot\mu(|f_{n}-f|\ge\varepsilon)
$$

$$
\rho(f_{n},f)\to0\Rightarrow\mu(|f_{n}-f|\ge\varepsilon)\to0
$$

> [!note]- Remark
> 这里是[[05 Markov 不等式|Markov 不等式]]的同一个估计，完全用不到 $\mu(X)<\infty$。

## 证明的直观思路

记 $D_n=|f_n-f|$。在 $\{D_n\ge\eta\}$ 上，有 $\phi(\eta)\le\phi(D_n)\le 1$；在补集 $\{D_n<\eta\}$ 上，则有 $0\le\phi(D_n)\le\phi(\eta)$。分段积分立刻得到双边估计：

$$
\begin{aligned}&\phi(\eta)\mu(D_n\ge\eta)\le\rho(f_n,f)\\&\quad \le\mu(D_n\ge\eta)+\phi(\eta)\mu(X).\end{aligned}
$$

## 复盘

### 为什么 $\rho$ 确实是度量

正定性来自[[28 非负函数积分为零的判别|非负函数积分为零的判别]]。由于 $\phi$ 递增且次可加，

$$
\begin{aligned}&\phi(a+b)=a/(1+a+b)+b/(1+a+b)\\&\quad \le\phi(a)+\phi(b)\text{，}\end{aligned}
$$

逐点套用绝对值三角不等式后再积分，即得 $\rho$ 的三角不等式。

当 $\mu(X)=\infty$ 时，常数列 $1/n$ 一致趋于零，但积分距离 $\rho(1/n,0)$ 恒为无穷；原稿反例更进一步，让每一项到零的距离都有限，却仍发散到无穷。与[[23 Ky Fan 距离与依测度收敛的等价性|Ky Fan 距离与依测度收敛的等价性]]对照，关键差别就在于积分度量会把微小的高度误差在无限测度的空间上不断累加。

## 应用和例子

### 反例

反例: $(\mathbb{R},\mathcal{M},m)$ , $f_{n}:=\frac{1}{n}\chi_{[0,n^{2}]}$ , $f:=0$

$\forall\varepsilon>0\exists N$ such that $\{|f_{n}|\ge\varepsilon\}=\varnothing$ as $n>N$ ,thus $f_{n}\mathop{\to}\limits^{\mu}0$

but 

$$
\rho(f_{n},0)=\int_{0}^{n^{2}}\frac{1}{1+n}dx=\frac{n^{2}}{n+1}\to\infty
$$

---
[[24 Ky Fan 度量与完备性|上一页]]　·　[[实分析导读|实分析目录]]　·　[[26 四个区分收敛方式的例子|下一页]]
