---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 378
---

## theorem

设 $X$ 是局部紧 Hausdorff 空间，$C_c(X)$ 为 $X$ 上所有具有紧支集的复值连续函数组成的空间。称复线性泛函 $\Lambda:C_c(X)\to\mathbb C$ 为**正线性泛函**，若

$$
f\ge 0\quad\Longrightarrow\quad \Lambda(f)\in[0,\infty).
$$

这里 $f\ge0$ 意味着 $f$ 的值全是非负实数。例如固定 $x_0\in X$，点值泛函 $\Lambda(f)=f(x_0)$ 是正的，它恰好是关于单点测度 $\delta_{x_0}$ 的积分。

**Riesz 表示定理**　每个这样的 $\Lambda$ 都能唯一表示为

$$
\Lambda(f)=\int_X f\,d\mu,\qquad f\in C_c(X),
$$

其中 $\mu$ 是满足下列条件的正 Borel 测度。

1. 每个紧集 $K$ 都满足 $\mu(K)<\infty$。
2. 每个 Borel 集 $E$ 都可从外部用开集逼近，即
   $$
   \mu(E)=\inf\{\mu(V):E\subseteq V,\ V\text{ 开}\}.
   $$
3. 若 $E$ 是开集，或 $E$ 是有限测度的 Borel 集，则可从内部用紧集逼近，即
   $$
   \mu(E)=\sup\{\mu(K):K\subseteq E,\ K\text{ 紧}\}.
   $$

证明中还会构造一个包含全部 Borel 集的 $\sigma$ 代数，其上的测度完备，后两条分别适用于全部可测集及其中指定的两类集合。

## 直观理解

如果知道所有连续函数的积分，怎样求一个开区间 $(a,b)$ 的长度？最想代入的函数是 $\mathbf1_{(a,b)}$，可它偏偏在两个端点不连续。可以改用底边完全位于 $(a,b)$ 内、高为 $1$ 的梯形函数。只要两侧的斜边足够陡，平台足够宽，面积就能任意接近 $b-a$。

在一般空间里没有梯形可画，却仍能要求一个函数在指定紧集上恒等于 $1$，又在开集之外提前降为 $0$。正性保证这样的试验函数越大，泛函值就越大。因此，开集的测度应当是所有这类泛函值的上确界。

## 证明

**Step 1**　对开集 $V$ 令

$$
\begin{aligned}
\mathcal T(V)&=\{h\in C_c(X):0\le h\le1,\ \operatorname{supp}h\subseteq V\},\\
p(V)&=\sup_{h\in\mathcal T(V)}\Lambda(h).
\end{aligned}
$$

则 $p(\varnothing)=0$ 且 $p$ 单调。若 $V=\bigcup_{j\ge1}V_j$ 为开集的并，对 $h\in\mathcal T(V)$，由紧性和[[50 紧集上的有限单位分拆|有限单位分拆]]取 $\varphi_j\in\mathcal T(V_j)$ 使

$$
\begin{aligned}
\sum_{j=1}^N\varphi_j\bigg|_{\operatorname{supp}h}&=1,\qquad
h=\sum_{j=1}^Nh\varphi_j,\\
\Lambda(h)&=\sum_{j=1}^N\Lambda(h\varphi_j)\le\sum_{j\ge1}p(V_j).
\end{aligned}
$$

取上确界得 $p(V)\le\sum_j p(V_j)$。若 $U,W$ 为不交开集，$g\in\mathcal T(U),h\in\mathcal T(W)$，则

$$
g+h\in\mathcal T(U\cup W)
\ \Longrightarrow\ p(U\cup W)\ge\sup_{g,h}(\Lambda(g)+\Lambda(h))=p(U)+p(W).
$$

故不交时取等号。

> [!note]- Remark
> $\Lambda$ 的线性只涉及有限和。这里先固定 $h$，再用支集的紧性选有限子覆盖。不同的 $h$ 可以有不同的 $N$，最后的上界却与它们都无关。

**Step 2**　定义 $\mu^*(A)=\inf_{V\supseteq A,\ V\text{ 开}}p(V)$。则 $\mu^*(\varnothing)=0$，$\mu^*$ 单调，且在开集上等于 $p$。若 $\sum_j\mu^*(A_j)<\infty$，取开集 $V_j\supseteq A_j$ 使 $p(V_j)<\mu^*(A_j)+2^{-j}\varepsilon$，则

$$
\mu^*\left(\bigcup_j A_j\right)
\le p\left(\bigcup_jV_j\right)
\le\sum_jp(V_j)\le\sum_j\mu^*(A_j)+\varepsilon.
$$

令 $\varepsilon\downarrow0$ 得外测度。固定开集 $U$，任取 $A\subseteq X$ 及开集 $V\supseteq A$。对 $h\in\mathcal T(V\cap U)$ 令 $K=\operatorname{supp}h$。$K$ 紧且闭，$A\setminus U\subseteq V\setminus K$。于是

$$
\begin{aligned}
g\in\mathcal T(V\setminus K)&\ \Longrightarrow\ h+g\in\mathcal T(V),\\
p(V)&\ge\Lambda(h)+p(V\setminus K)\\
&\ge\Lambda(h)+\mu^*(A\setminus U).
\end{aligned}
$$

先对 $h$ 取上确界，再对 $V$ 取下确界，

$$
\begin{aligned}
p(V)&\ge p(V\cap U)+\mu^*(A\setminus U),\\
\mu^*(A)&\ge\mu^*(A\cap U)+\mu^*(A\setminus U)\ge\mu^*(A).
\end{aligned}
$$

由[[32 Carathéodory 可测性|Carathéodory 判据]]及[[35 Carathéodory 定理]]，可测集族 $\mathcal M\supseteq\mathcal B(X)$，$\mu=\mu^*|_{\mathcal M}$ 完备，且依定义外正则。

> [!note]- Remark
> $V\setminus K$ 随 $h$ 改变。先以固定的 $\mu^*(A\setminus U)$ 代替 $p(V\setminus K)$，才能对第一项单独取上确界。若一开始就把 $V$ 分成 $V\cap U$ 与 $V\setminus U$，后一块未必是开集。

**Step 3**　设 $K\subseteq V$，$K$ 紧，$V$ 开。由[[12 局部紧空间的截断函数|连续截断]]取 $h\in\mathcal T(V)$，$h|_K=1$。对 $0<t<1$ 令 $V_t=\{h>t\}$。由正性，

$$
\begin{aligned}
g\in\mathcal T(V_t)&\ \Longrightarrow\ tg\le h,\\
t\mu(K)&\le t\,p(V_t)\le\Lambda(h),\\
t\uparrow1&\ \Longrightarrow\ \mu(K)\le\Lambda(h)<\infty.
\end{aligned}
$$

由外正则性，$\mu(K)=\inf\{\Lambda(h):h\in\mathcal T(X),\ h|_K=1\}$。反之，对 $g\in\mathcal T(V)$，$H=\operatorname{supp}g$，

$$
\begin{aligned}
\Lambda(g)&\le\inf_{W\supseteq H,\ W\text{ 开}}p(W)=\mu(H),\\
\mu(V)&=\sup_{g\in\mathcal T(V)}\Lambda(g)
\le\sup_{\substack{H\subseteq V\\H\text{ 紧}}}\mu(H)\le\mu(V).
\end{aligned}
$$

**Step 4**　设 $E\in\mathcal M$，$\mu(E)<\infty$。由外正则性和第三步，依次取开集 $V$、紧集 $H$、开集 $W$ 满足

$$
\begin{aligned}
E\subseteq V,\quad&\mu(V)<\mu(E)+\varepsilon,\\
H\subseteq V,\quad&\mu(V\setminus H)<\varepsilon,\\
V\setminus E\subseteq W,\quad&\mu(W)<\mu(V\setminus E)+\varepsilon.
\end{aligned}
$$

则 $K=H\setminus W\subseteq E$ 紧，且

$$
\begin{aligned}
\mu(W\cap E)&\le\mu(W)-\mu(V\setminus E)<\varepsilon,\\
\mu(E\setminus K)&\le\mu(V\setminus H)+\mu(W\cap E)<2\varepsilon.
\end{aligned}
$$

**Step 5**　设 $0\le f\in C_c(X)$，$K_0=\operatorname{supp}f$。取 $\delta>0$，$N\delta\ge\|f\|_\infty$。对 $1\le j\le N$ 令

$$
\begin{aligned}
K_j&=\{f\ge j\delta\},\qquad
h_j=\delta^{-1}\bigl[(f-(j-1)\delta)^+-(f-j\delta)^+\bigr],\\
f&=\delta\sum_{j=1}^Nh_j,\quad
0\le h_j\le1,\quad h_j|_{K_j}=1,\quad
\operatorname{supp}h_j\subseteq K_{j-1}.
\end{aligned}
$$

由第三步及积分单调性，

$$
\begin{aligned}
\Lambda(h_j),\ \int h_j\,d\mu&\in[\mu(K_j),\mu(K_{j-1})],\\
\left|\Lambda(f)-\int f\,d\mu\right|
&\le\delta\sum_{j=1}^N\bigl(\mu(K_{j-1})-\mu(K_j)\bigr)\\
&=\delta\bigl(\mu(K_0)-\mu(K_N)\bigr)\xrightarrow[\delta\downarrow0]{}0.
\end{aligned}
$$

复值情形将实、虚部分别拆为正负部，四项均属 $C_c(X)$，由线性即得。

> [!note]- Remark
> 若只把每一层的误差估为 $\delta\mu(K_0)$，相加就会多出随 $\delta$ 减小而增大的 $N$。相邻两层共用同一个端点 $\mu(K_j)$，差值相加才会逐项抵消。

**Step 6**　若 $\nu$ 亦满足所列条件并表示 $\Lambda$，对紧集 $K\subseteq V$ 和第三步的截断函数，

$$
\nu(K)\le\int h\,d\nu=\Lambda(h)\le p(V)
=\sup_{g\in\mathcal T(V)}\int g\,d\nu\le\nu(V).
$$

由开集内正则性，$\nu(V)=p(V)=\mu(V)$。再由外正则性，对一切 Borel 集 $E$，

$$
\nu(E)=\inf_{V\supseteq E,\ V\text{ 开}}\nu(V)
=\inf_{V\supseteq E,\ V\text{ 开}}\mu(V)=\mu(E).
\qquad\square
$$

## 证明的直观思路

能否把任意集合 $E$ 的测度都定义为 $\Lambda(h)$ 的上确界，其中 $0\le h\le\mathbf1_E$？若 $E$ 没有内点，连续性就迫使 $h$ 恒为零。[[17 两种广义 Cantor 集的测度|胖 Cantor 集]]明明有正长度，这种定义却会把它的长度算成零。因此应先在开集内部选连续函数，再从外面逼近任意集合。

另一个困难出现在可测性。按开集 $U$ 切分时，$V\setminus U$ 一般不开，无法直接在两侧分别试验。好在每一次试验实际只占用 $U$ 内的一个紧集 $K$。去掉 $K$ 后，剩下的仍是开集，而且完整包含了要估计的另一侧 $A\setminus U$。先估计这一侧再对试验函数取上确界，就不用假设两侧同时是开集。

## 复盘

紧支集在证明中有两个不同的作用。构造测度时，它让一次试验只需有限个开集，恰好与泛函的有限线性相配。恢复积分时，它又把所有高度层的误差之和限制在 $\delta\mu(K)$ 以内。层数随 $\delta$ 减小而增加，误差却只取决于最外层的测度。

唯一性则说明，连续函数所能直接确定的是开集的测度。能否由此确定全部 Borel 集，还取决于从外部逼近的性质。关于一般 Borel 测度何时自动满足这些条件，见[[26 局部紧空间上 Borel 测度的内外正则性|局部紧空间上 Borel 测度的内外正则性]]。

## 补充

### 连续截层与相邻水平集

![[07 数学插图/实分析/连续函数的水平截层.png]]

图中每条横线相隔 $\delta$。固定横坐标 $x$，高度 $f(x)$ 以下的整层贡献 $\delta$，最上面的一层只取剩余高度。第 $j$ 层在该点的厚度是
$$
\delta h_j(x)=\min\{\delta,(f(x)-(j-1)\delta)^+\}.
$$
用阶梯函数直接近似 $f$，每一级的指示函数通常不连续，$\Lambda$ 未必能作用在它上面。用截层厚度则每一层都连续，且 $\sum_j\delta h_j=f$ 恰好成立。误差只来自用上下两条水平集估计同一层的积分。

即使 $A$ 未必紧，若 $0\le h\le\chi_A$ 且 $h\in C_c(X)$，仍有 $\Lambda(h)\le\mu^*(A)$。对每个开集 $U\supseteq A$，$h_t=(h-t)^+$ 满足 $\operatorname{supp}h_t\subseteq\{h\ge t\}\subseteq U$。取 $\psi\in C_c$ 非负且在 $\operatorname{supp}h$ 上等于一，则
$$
0\le\Lambda(h)-\Lambda(h_t)\le t\Lambda(\psi),\qquad
\Lambda(h_t)\le p(U).
$$
先令 $t\downarrow0$，再对 $U$ 取下确界。这样也解释了为什么要求支集在开集内或只要求函数在开集外为零，计算出的上确界相同。

## 高阶/现代视角

### 用积分极限构造概率测度

设 $\mu_n$ 是 $[0,1]$ 上的一列概率测度，假如对每个连续函数 $f$，数列 $\int f\,d\mu_n$ 都收敛，怎样知道这些极限对应同一个概率测度？

直接定义 $\mu(E)=\lim_n\mu_n(E)$ 可能连极限都不存在。例如 $\mu_n=\delta_{1/n}$ 时，集合 $\{1/(2k):k\ge1\}$ 的质量在 $0$ 和 $1$ 之间交替，但任意连续函数的积分都趋于 $f(0)$。

在 $C[0,1]$ 上定义
$$
\Lambda(f)=\lim_{n\to\infty}\int f\,d\mu_n.
$$
线性性和非负性都可直接取极限，而且 $\Lambda(1)=1$。由本页定理，存在唯一的正则 Borel 概率测度 $\mu$，使 $\Lambda(f)=\int f\,d\mu$。这正是[[01 实线上 Borel 测度与分布函数的对应|概率测度的弱收敛]]。在紧空间上把测度视为 $C[0,1]^*$ 的元素时，这也是弱星收敛。

甚至可以从任意这样的概率测度列中选出弱收敛子列。先列出有理系数实多项式 $p_1,p_2,\ldots$。每个 $\int p_j\,d\mu_n$ 都以 $\|p_j\|_\infty$ 为绝对值上界，由[[对角线抽取]]选出一条子列，使所有这些积分同时收敛。由[[58 Stone–Weierstrass 定理|多项式的一致稠密性]]，对每个实连续函数 $f$ 都有任意接近的 $p_j$，而且
$$
\left|\int f\,d\mu_{n_k}-\int f\,d\mu_{n_l}\right|
\le 2\|f-p_j\|_\infty+
\left|\int p_j\,d\mu_{n_k}-\int p_j\,d\mu_{n_l}\right|.
$$
先选 $j$，再令 $k,l$ 充分大，便知左边能任意小。复值函数分实虚部处理。至此才可应用上面的表示论证。若换成整条实线，[[17 Cc(X) 在 C0(X) 中的一致稠密性|向无穷远移动的点质量]]说明，为何还要防止质量逸出。

## 可提炼出的技术和思想

用[[积分检验与对偶刻画]]恢复一个集合的测度时，先检查允许的检验函数是否足够多。对开集 $U$，任意紧集 $K\subseteq U$ 都可用[[连续截断法]]选到 $\chi_K\le\varphi\le\chi_U$ 且支集包含于 $U$ 的函数。于是
$$
\mu(K)\le\Lambda(\varphi)\le\mu(U).
$$
对所有这样的检验函数取上确界，利用内正则性得到开集测度，再靠外正则性恢复任意 Borel 集。两个方向的正则性在这里各用了一次。

## 应用和例子

若 $X$ 紧，则 $C_c(X)=C(X)$。此时常数函数 $\mathbf1$ 一开始就可用。由正性，任意 $0\le h\le1$ 都满足 $\Lambda(h)\le\Lambda(\mathbf1)$，取 $h=\mathbf1$ 即知 $p(X)=\Lambda(\mathbf1)<\infty$。于是构造出的测度处处有限，对任意可测集 $E$ 从外部用开集逼近 $E^c$，再取补就能用紧集从内部逼近 $E$。正性还保证 $\Lambda$ 对一致范数连续，并且

$$
\|\Lambda\|=\mu(X)=\Lambda(\mathbf1).
$$

事实上，$\lvert\Lambda(f)\rvert\le\int|f|\,d\mu\le\|f\|_\infty\mu(X)$，取 $f=\mathbf1$ 就能达到上界。若 $X=\mathbb R$，则 $f\mapsto\int_{\mathbb R} f(x)\,dx$ 在 $C_c(\mathbb R)$ 上仍是正线性泛函，却对一致范数无界。取高度不超过 $1$、在 $[-n,n]$ 上恒为 $1$ 的连续截断函数，积分至少为 $2n$。

### 分离的任意子集与紧集分解

若 $E_i\subseteq V_i$，其中 $V_1,V_2$ 是不交开集，则即使 $E_i$ 不可测，也有
$$
\mu^*(E_1\cup E_2)=\mu^*(E_1)+\mu^*(E_2).
$$
只须用可测的 $V_1$ 切分 $E_1\cup E_2$。可测性要求切分用的集合满足条件，接受切分的集合可以任意选取。

若 $E$ 可测且 $\mu(E)<\infty$，在 $E\setminus\bigcup_{j<n}K_j$ 内依次取紧集 $K_n$，使剩余测度小于 $2^{-n}$。于是
$$
E=N\sqcup\bigsqcup_{n\ge1}K_n,\qquad
\mu(N)\le 2^{-n}\quad(n\ge1).
$$
故 $N$ 为零测集。每次在余下的集合内取紧集，才能保证各块真正不交。

---
[[23 L∞ 的对偶与有限原子分解|上一页]]　·　[[实分析导读|实分析目录]]　·　[[25 紧 Hausdorff 空间的 Baire 集与表示测度|下一页]]
