---
tags:
- math
- 实分析
- 类型/定理
- 细讲
aliases:
- 勒贝格–拉东–尼科迪姆定理
- Radon–Nikodym 定理
顺序: 227
出处: 实分析.docx
原稿段: 1082–1098
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

The Lebesgue-Radon-Nikodym Theorem:for signed $\sigma$ -finite $\nu$ ,positive $\sigma$ -finite $\mu$ there

$\exists$ unique signed $\sigma$ -finite $\lambda$ , $fd\mu$ such that $d\nu=d\lambda+fd\mu$ , $\lambda\perp\mu$

and $\exists$ ( $\mu$ -a.e.unique) extended $\mu$ -integrable $f:X\to\mathbb{R}$

## 直观理解

$$
\nu(E)=\lambda(E)+\int_E f\,d\mu,\qquad \lambda\perp\mu.
$$

其中 $\lambda$ 是 $\sigma$-有限符号测度，$f$ 几乎处处有限且广义可积，在忽略 $\mu$-零集后唯一；特别地，若 $\nu\ll\mu$，则奇异部分 $\lambda=0$。例如在 $[0,1]$ 上取 $\mu$ 为 Lebesgue 测度、$\nu(E)=\int_E 2x\,dx+\mathbf{1}_E(0)$，则密度为 $2x$，而无法化为密度的单点质量只能由奇异部分 $\lambda$ 承载。

### 这个分解在分什么

这一分解的本质，是把 $\nu$ 中能够写成关于 $\mu$ 的密度积分的部分尽可能全部提取出来；余下无法写进积分的部分则完全集中在 $\mu$ 所忽略的零集上。例如单点质量无论怎样选取密度函数，都无法写成关于长度的积分；而[[18 Cantor–Lebesgue 函数|Cantor–Lebesgue 函数]]所生成的测度进一步表明，奇异部分也未必包含任何单点原子。

## proof

**Step 1**

Case1:suppose $\nu$ $\mu$ are finite and positive

def $\mathcal{F}=\{f\ge0:fd\mu\le\nu\}$ , $0\in\mathcal{F}$ , $f,g\in\mathcal{F}\Rightarrow h=\max(f,g)\in\mathcal{F}$

for $A=\{x:f>g\}$ , 

$$
\begin{aligned}&\int_{E} hd\mu=\int_{E\cap A} fd\mu+\int_{E-A} gd\mu\\&\quad \le\nu(E\cap A)+\nu(E-A)=\nu(E)\end{aligned}
$$

> [!note]- Remark
> 记号 $f\,d\mu\le\nu$ 表示对每个可测集 $D$ 都有 $\int_D f\,d\mu\le\nu(D)$。验证 $h=\max(f,g)\in\mathcal{F}$ 时，正是对 $D\cap A$ 和 $D\setminus A$ 分别运用这一逐集不等式。若只要求整体积分 $\int_X f,\int_X g\le\nu(X)$ 是不够的——例如两个不交半区间的指示函数各自积分都是 $1/2$，但它们的最大值积分却为 $1$。

**Step 2**

let $a=\sup\{\int fd\mu:f\in\mathcal{F}\}$ ,choose $\{f_{n}\}$ so that $\int f_{n}d\mu\to a$ ,let $g_{n}=\max(f_{1}...f_{n})$

$f=\mathop{\sup}\limits_{n}f_{n}$ ,then $g_{n}\in\mathcal{F}$ , $g_{n}\mathop{\nearrow}\limits^{\mathrm{point}}f$ , $\int fd\mu\mathop{=}\limits^{\mathrm{MCT}}\lim\int g_{n}d\mu=\lim\int f_{n}d\mu=a$ , $f\in\mathcal{F}$

> [!note]- Remark
> 取前 $n$ 项的逐点最大值 $g_n$，目的是把任意逼近列改造成单调递增列。由于 $\int f_n\,d\mu\le\int g_n\,d\mu\le a$，立即有 $\int g_n\,d\mu\to a$。同时还需核验极限函数 $f$ 仍在候选族内：对任意可测集 $D$ 应用[[27 单调收敛定理|单调收敛定理]]，
>
> $$
> \int_D f\,d\mu=\lim_n\int_Dg_n\,d\mu\le\nu(D).
> $$
>
> 可见达到上确界的函数确实属于 $\mathcal{F}$。

**Step 3**

Claim that $\mu\perp d\lambda=d\nu-fd\mu$ ,if not,then $\exists E_{\varepsilon}$ is positive for $\lambda-\varepsilon\mu$ ,then

$$
\begin{aligned}&\varepsilon\chi_{E_{\varepsilon}}d\mu\le d\lambda=d\nu-fd\mu\\&\quad \Rightarrow(\varepsilon\chi_{E_{\varepsilon}}+f)d\mu\le d\nu\Rightarrow\varepsilon\chi_{E_{\varepsilon}}+f\in\mathcal{F}\end{aligned}
$$

but 

$$
\int(\varepsilon\chi_{E_{\varepsilon}}+f)d\mu=a+\varepsilon\mu(E_{\varepsilon})>a=\sup\{...\}\text{,}
$$

矛盾

> [!note]- Remark
> 由于 $f\in\mathcal{F}$，剩余测度 $\lambda=\nu-f\mu$ 是非负有限测度。由[[14 非奇异测度的正集比较引理|非奇异测度的正集比较引理]]，若 $\lambda$ 不与 $\mu$ 奇异，就存在 $\varepsilon>0$ 和可测集 $E_\varepsilon$ 满足 $\mu(E_\varepsilon)>0$，且对任意可测集 $D$ 都有 $\varepsilon\mu(D\cap E_\varepsilon)\le\lambda(D)$。前一条保证了总积分严格增加，后一条保证了叠加 $\varepsilon\chi_{E_\varepsilon}$ 后仍留在 $\mathcal{F}$ 中，从而导出矛盾。

**Step 4**

Case2:suppose $\nu$ $\mu$ are $\sigma$ -finite, $X=\sqcup_{1}^{\infty}A_{j}$ ,def $\mu_{j}(E)=\mu(E\cap A_{j})$

then $d\nu_{j}=d\lambda_{j}+f_{j}d\mu_{j}$ , $\lambda_{j}\perp\mu_{j}$ ,since $\nu_{j}(A_{j}^{C})=\lambda_{j}(A_{j}^{C})+\int_{A_{j}^{C}} f_{j}d\mu_{j}=0+0$ ,then we can

assume $f_{j}|_{A_{j}^{C}}=0$ ,let $\lambda=\sum\limits_{1}^{\infty}\lambda_{j}$ , $f=\sum\limits_{1}^{\infty} f_{j}$ ,then $d\nu=d\lambda+fd\mu$ , $\lambda\perp\mu$

> [!note]- Remark
> 当 $\nu,\mu$ 均为 $\sigma$-有限正测度时，将各自的有限测度可数覆盖两两相交再不交化，即得共同的可数分割 $X=\bigsqcup_j A_j$，使得每块上 $\mu(A_j),\nu(A_j)<\infty$。逐块应用有限情形，并将各块所得的 $f_j,\lambda_j$ 在 $A_j^c$ 上延拓为零后求和即可。由于各奇异部分所集中的 $\mu$-零集的可数并仍是 $\mu$-零集，故 $\sum_j\lambda_j\perp\mu$。

**Step 5**

Case3: $\nu=\nu^{+}-\nu^{-}$ ,apply the theorem on $\nu^{+}$ and $\nu^{-}$ ...

> [!note]- Remark
> 对一般 $\sigma$-有限符号测度 $\nu$，先作[[07 Jordan 分解定理|Jordan 分解]] $\nu=\nu^+-\nu^-$，对 $\nu^+,\nu^-$ 分别应用 $\sigma$-有限正测度情形后再相减。因为 $\nu^+,\nu^-$ 集中在不交的正负集上，可将各自密度在另一块上置零；又因符号测度至多取一种无穷值，$\nu^+$ 与 $\nu^-$ 至少有一方总测度有限，故相减不会出现 $\infty-\infty$。

### 唯一性

**Step 1**　先证奇异部分唯一。设存在两种分解 $\nu=\lambda_1+f_1\mu=\lambda_2+f_2\mu$（其中 $\lambda_1,\lambda_2\perp\mu$）。分别取承载 $\lambda_1,\lambda_2$ 的 $\mu$-零集 $N_1,N_2$，令 $N=N_1\cup N_2$，则

$$
\mu(N)=0,\qquad |\lambda_1|(N^c)=|\lambda_2|(N^c)=0.
$$

对任意可测集 $D$，因 $\mu(D\cap N)=0$，密度积分 $\int_{D\cap N}f_i\,d\mu=0$（$i=1,2$），而 $\lambda_i$ 在 $N^c$ 上为零，故

$$
\lambda_1(D)=\lambda_1(D\cap N)=\nu(D\cap N)=\lambda_2(D\cap N)=\lambda_2(D),
$$

即 $\lambda_1=\lambda_2$。

**Step 2**　再证密度函数 $\mu$-a.e. 唯一。在 $N^c$ 上 $\lambda_1=\lambda_2=0$，故对一切可测集 $D\subseteq N^c$ 均有

$$
\int_D f_1\,d\mu=\nu(D)=\int_D f_2\,d\mu.
$$

因 $\nu$ 是 $\sigma$-有限符号测度，可将 $N^c$ 剖分为可数个 $|\nu|$-有限的可测块 $N^c=\bigsqcup_{k=1}^\infty B_k$（$|\nu|(B_k)<\infty$）。在每块 $B_k$ 上，由 $\int_{B_k}|f_i|\,d\mu=|\nu|(B_k)<\infty$ 知 $f_1,f_2\in L^1(B_k,\mu)$，且对任意可测子集 $D\subseteq B_k$ 满足 $\int_D(f_1-f_2)\,d\mu=0$；逐块应用[[45 由子集积分唯一确定 L1 函数|由子集积分唯一确定 L1 函数]]得 $f_1=f_2$ 在 $B_k$ 上 $\mu$-a.e. 成立。合并可数块并结合 $\mu(N)=0$ 即得

$$
\mu\big(\{x\in X:f_1(x)\ne f_2(x)\}\big)\le \mu(N)+\sum_{k=1}^\infty\mu\big(\{x\in B_k:f_1(x)\ne f_2(x)\}\big)=0,
$$

从而 $f_1=f_2$（$\mu$-a.e.）。

## 证明的直观思路

在尚未证明密度存在时，不能把它当作已知函数逐点估计。可先问哪些非负函数在每个可测集上都只取走不超过给定测度的质量，再看剩下的质量是否还能由密度表示。

先处理有限正测度的情形。考虑所有在**每个可测集**上积分都不超过 $\nu$ 的非负候选密度：任意两个候选函数逐点取大后依然合格，因此可以构造一列递增候选函数使其总积分达到上确界。若剩余测度还不与 $\mu$ 奇异，上一条引理便允许我们在某个正测度集上继续叠加一小块常数密度，从而与上确界矛盾。完成有限正测度情形后，再将空间剖分为有限测度块处理 $\sigma$-有限情形，最后用 Jordan 分解推广到符号测度。

## 复盘

### 为什么只最大化一个数就够了

若 $u\in\mathcal{F}$ 是任意其他候选密度，则 $\max(f,u)\in\mathcal{F}$，故其总积分不能超过上确界 $a$，于是

$$
0\le\int (u-f)^+\,d\mu=\int\max(f,u)\,d\mu-\int f\,d\mu\le0.
$$

这推出 $(u-f)^+=0$，即 $u\le f$ 几乎处处成立。可见候选族对逐点最大值封闭的性质，把“总积分最大”直接转化成了“逐点意义下的最大”——这与[[05 Hahn 分解定理|Hahn 分解定理]]中将一列正集取并来达到上确界，本质上是同一种思想。

## 其它视角

这里用到的[[14 Hilbert 空间的 Riesz 表示定理|Hilbert 空间的表示定理]]可以从投影直接推出。若 $T(f)=\int f\,d\nu$ 非零，取 $T(u)=1$，从 $u$ 中减去它在 $\ker T$ 上的投影得 $w$，则实空间中的密度为 $h=w/\|w\|_2^2$。它由 $T$ 唯一确定至 $\rho$ 零集。

## 高阶/现代视角

### 在 Hilbert 空间里同时找出密度和奇异部分

先看 $\mu,\nu$ 都是有限正测度的情形。要把 $\nu$ 写成对 $\mu$ 的积分，直接在 $L^2(\mu)$ 上考虑 $g\mapsto\int g\,d\nu$ 会遇到麻烦。若 $\mu(E)=0$ 而 $\nu(E)>0$，$\chi_E$ 在这个空间里已经等于零，积分却不为零。即使 $\nu\ll\mu$，所求密度也未必平方可积。

**Step 1**　改用同时支配两者的 $\rho=\mu+\nu$。在实 Hilbert 空间 $L^2(\rho)$ 上，令 $L(g)=\int g\,d\nu$。因为 $\nu\le\rho$，这个定义与代表元无关，而且
$$
|L(g)|\le\nu(X)^{1/2}\left(\int |g|^2\,d\nu\right)^{1/2}
\le\nu(X)^{1/2}\|g\|_{L^2(\rho)}.
$$
由 Hilbert 空间的 Riesz 表示定理，存在 $h\in L^2(\rho)$ 使 $L(g)=\int gh\,d\rho$。

> [!note]- Remark
> 这里用到的是有界线性泛函的内积表示。若 $L\ne0$，从满足 $L(v)=1$ 的向量 $v$ 中减去它在闭子空间 $\ker L$ 上的正交投影，记余项为 $w$。则 $L(w)=1$ 且 $w\perp\ker L$。因为 $g-L(g)w\in\ker L$，所以 $\langle g,w\rangle=L(g)\|w\|^2$，取 $h=w/\|w\|^2$ 即可。若 $L=0$，取 $h=0$。这和[[24 正线性泛函的 Riesz 表示定理|用测度表示连续函数上的正泛函]]是两个不同的表示定理。

**Step 2**　逐个取 $g=\chi_E$。由 $\rho$ 的定义，
$$
\nu(E)=\int_Eh\,d\rho,\qquad
\mu(E)=\int_E(1-h)\,d\rho.
$$
两边都是正测度，因此用 $\{h<0\}$ 和 $\{h>1\}$ 检验便知 $0\le h\le1$ 几乎处处。修改零集上的值，使它处处成立。

**Step 3**　现在要把基准测度从 $\rho$ 换回 $\mu$。唯一不能直接相除的地方是 $S=\{h=1\}$。恰好 $\mu(S)=0$。令 $f=h/(1-h)$ 于 $S^c$，在 $S$ 上令 $f=0$，则
$$
\int_Ef\,d\mu
=\int_{E\setminus S}\frac{h}{1-h}(1-h)\,d\rho
=\nu(E\setminus S).
$$
所以 $\nu=f\mu+\nu|_S$，且 $\nu|_S\perp\mu$。若原先已知 $\nu\ll\mu$，则 $\nu(S)=0$，只剩下密度项。至此有限正测度的存在性已证，推广到 $\sigma$ 有限情形和符号测度仍可按正文的分块与正负分解进行。

例如在 $[0,1]$ 上取 $\mu=m$，$\nu=2m+\delta_0$。在 $(0,1]$ 上 $h=2/3$，换回 $m$ 后密度为 $2$。在原点 $h=1$，不能相除的那一点恰好承载全部奇异质量。

## 可提炼出的技术和思想

[[极值列的单调化]]在这里依靠一个容易忽略的量词。候选密度 $u$ 必须对**每个**可测集 $E$ 都满足 $\int_Eu\,d\mu\le\nu(E)$。因此 $u,v$ 中哪一个较大，就能在哪一块上分别使用这条界。若只限制总积分，则两者可能在不同的区域分别用尽全部额度，取最大值后总积分就会超出限制。

极值取到后，再问剩余测度能否支配某个 $c\chi_A\,d\mu$，其中 $c>0,\ \mu(A)>0$。一旦可以，便能局部加大密度。这个问题把“已经最大”转成了剩余测度的奇异性。

## 应用和例子

**练习**

若 $\nu\ll\mu$，上面构造的 $\lambda$ 为什么只能为零？

> [!question]- 提示
> 在承载 $\lambda$ 的 $\mu$-零集上，分别考察 $\nu$ 与密度积分。

> [!tip]- 答案
> $\nu$ 与 $f\mu$ 均关于 $\mu$ 绝对连续，因此差测度 $\lambda=\nu-f\mu$ 也满足 $\lambda\ll\mu$；另一方面构造保证了 $\lambda\perp\mu$，由[[11 既绝对连续又奇异测度的平凡性|既绝对连续又奇异测度的平凡性]]即得 $\lambda=0$。

---
[[15 任意基准测度下的 Lebesgue 分解|上一页]]　·　[[实分析导读|实分析目录]]　·　[[17 广义 Radon–Nikodym 导数与无穷密度|下一页]]
