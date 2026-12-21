---
tags:
- math
- 实分析
- 类型/定理
- 细讲
aliases:
- 勒贝格–拉东–尼科迪姆定理
- Radon–Nikodym 定理
顺序: 184
出处: 实分析.docx
原稿段: 1082–1098
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## 命题

The Lebesgue-Radon-Nikodym Theorem:for signed $\sigma$ -finite $\nu$ ,positive $\sigma$ -finite $\mu$ there

$\exists$ unique signed $\sigma$ -finite $\lambda$ , $fd\mu$ such that $d\nu=d\lambda+fd\mu$ , $\lambda\perp\mu$

and $\exists$ ( $\mu$ -a.e.unique) extended $\mu$ -integrable $f:X\to\mathbb{R}$

## 直观理解

$$
\nu(E)=\lambda(E)+\int_E f\,d\mu,\qquad \lambda\perp\mu.
$$

其中 $\lambda$ 是 $\sigma$-有限符号测度，$f$ 几乎处处有限且广义可积，在忽略 $\mu$-零集后唯一；特别地，若 $\nu\ll\mu$，则奇异部分 $\lambda=0$。例如在 $[0,1]$ 上取 $\mu$ 为 Lebesgue 测度、$\nu(E)=\int_E 2x\,dx+\mathbf{1}_E(0)$，则密度为 $2x$，而无法化为密度的单点质量只能由奇异部分 $\lambda$ 承载。

### 这个分解在分什么

这一分解的本质，是把 $\nu$ 中能够写成关于 $\mu$ 的密度积分的部分尽可能全部提取出来；余下无法写进积分的部分则完全集中在 $\mu$ 所忽略的零集上。例如单点质量无论怎样选取密度函数，都无法写成关于长度的积分；而[[16 Cantor–Lebesgue 函数|Cantor–Lebesgue 函数]]所生成的测度进一步表明，奇异部分也未必包含任何单点原子。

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
> 取前 $n$ 项的逐点最大值 $g_n$，目的是把任意逼近列改造成单调递增列。由于 $\int f_n\,d\mu\le\int g_n\,d\mu\le a$，立即有 $\int g_n\,d\mu\to a$。同时还需核验极限函数 $f$ 仍在候选族内：对任意可测集 $D$ 应用[[26 单调收敛定理|单调收敛定理]]，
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
> 由于 $f\in\mathcal{F}$，剩余测度 $\lambda=\nu-f\mu$ 是非负有限测度。由[[13 非奇异测度的正集比较引理|非奇异测度的正集比较引理]]，若 $\lambda$ 不与 $\mu$ 奇异，就存在 $\varepsilon>0$ 和可测集 $E_\varepsilon$ 满足 $\mu(E_\varepsilon)>0$，且对任意可测集 $D$ 都有 $\varepsilon\mu(D\cap E_\varepsilon)\le\lambda(D)$。前一条保证了总积分严格增加，后一条保证了叠加 $\varepsilon\chi_{E_\varepsilon}$ 后仍留在 $\mathcal{F}$ 中，从而导出矛盾。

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

因 $\nu$ 是 $\sigma$-有限符号测度，可将 $N^c$ 剖分为可数个 $|\nu|$-有限的可测块 $N^c=\bigsqcup_{k=1}^\infty B_k$（$|\nu|(B_k)<\infty$）。在每块 $B_k$ 上，由 $\int_{B_k}|f_i|\,d\mu=|\nu|(B_k)<\infty$ 知 $f_1,f_2\in L^1(B_k,\mu)$，且对任意可测子集 $D\subseteq B_k$ 满足 $\int_D(f_1-f_2)\,d\mu=0$；逐块应用[[41 由子集积分唯一确定 L1 函数|由子集积分唯一确定 L1 函数]]得 $f_1=f_2$ 在 $B_k$ 上 $\mu$-a.e. 成立。合并可数块并结合 $\mu(N)=0$ 即得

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

## 应用和例子

**练习**

若 $\nu\ll\mu$，上面构造的 $\lambda$ 为什么只能为零？

> [!question]- 提示
> 在承载 $\lambda$ 的 $\mu$-零集上，分别考察 $\nu$ 与密度积分。

> [!tip]- 答案
> $\nu$ 与 $f\mu$ 均关于 $\mu$ 绝对连续，因此差测度 $\lambda=\nu-f\mu$ 也满足 $\lambda\ll\mu$；另一方面构造保证了 $\lambda\perp\mu$，由[[10 既绝对连续又奇异测度的平凡性|既绝对连续又奇异测度的平凡性]]即得 $\lambda=0$。

---
[[13 非奇异测度的正集比较引理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[15 Radon–Nikodym 导数|下一页]]
