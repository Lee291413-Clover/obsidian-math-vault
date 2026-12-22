---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 386
---

## theorem

设 $X$ 为局部紧 Hausdorff 空间，$\mu$ 为 Borel 测度，紧集测度有限，开集可由紧集内逼近，所有 Borel 集可由开集外逼近。记
$$
\mu^*(A)=\inf_{U\supseteq A,\ U\text{ 开}}\mu(U),\qquad
\mathcal M=\mathcal M_{\mu^*},\qquad \bar\mu=\mu^*|_{\mathcal M}.
$$
这里 $\mathcal M$ 是外测度的 Carathéodory 可测集族。则
$$
A\in\mathcal M
\iff A\cap K\in\mathcal M\quad(\text{每个紧集 }K).
$$
对实函数 $f$，有
$$
f\text{ 是 }\mathcal M\text{ 可测的}
\iff
\forall K\text{ 紧},\ \forall\varepsilon>0,\ 
\exists L\subseteq K\text{ 紧},\
\mu(K\setminus L)<\varepsilon,\quad f|_L\in C(L).
$$

## 证明

**Step 1**　由[[24 正线性泛函的 Riesz 表示定理|开集外包构造]]，所有 Borel 集均属 $\mathcal M$，且 $\bar\mu$ 完备。若每个 $A\cap K$ 都可测，对任一有限测度开集 $U$，取紧集 $K_n\subseteq U$ 使 $\mu(K_n)\uparrow\mu(U)$。则
$$
A\cap U=\bigcup_n(A\cap K_n)\ \cup\
\left(A\cap\left(U\setminus\bigcup_n K_n\right)\right)\in\mathcal M.
$$
最后一项包含于零集。

**Step 2**　若 $\mu^*(E)<\infty$，选有限测度开集 $U\supseteq E$。以 $A\cap U$ 分割 $E$，得
$$
\mu^*(E)=\mu^*(E\cap A)+\mu^*(E\setminus A).
$$
$\mu^*(E)=\infty$ 时由次可加性等式自动成立。故 $A\in\mathcal M$，逆向由紧集可测即得。

**Step 3**　顺向对 $K$ 用[[15 局部紧空间上 Lusin 定理的连续延拓形式|Lusin 定理]]。反向在 $K$ 中取 $L_n$ 满足 $\mu(K\setminus L_n)<1/n$ 且 $f|_{L_n}$ 连续。对开集 $G\subseteq\mathbb R$，
$$
K\cap f^{-1}(G)=\bigcup_n(f|_{L_n})^{-1}(G)
\ \cup\ \left(f^{-1}(G)\cap\left(K\setminus\bigcup_n L_n\right)\right).
$$
前一项为 Borel 集，后一项为零集的子集。由前两步，$f^{-1}(G)\in\mathcal M$。

## 证明的直观思路

即使每个紧集上都可测，也未必能用可数个紧集覆盖整个空间。回到可测性的分割等式，只需考察外测度有限的测试集。每个测试集都有一个有限测度的开外包，在其中才可以用一列紧集逼近到只差零集。

## 复盘

这里有两种不同的局部化。外测度的定义允许先缩小测试范围，完备性则允许忽略紧逼近遗漏的任意子集。若只谈 Borel 可测性，第二件事就可能失败。

## 补充

若 $\nu$ 定义在包含 Borel 集的 $\sigma$ 代数 $\mathcal A$ 上，满足同样的三条正则条件并在 Borel 集上等于 $\mu$，则
$$
\mathcal A\subseteq\mathcal M,\qquad \nu=\bar\mu|_{\mathcal A}.
$$
事实上，对 $A\in\mathcal A$，外正则性使 $\nu(A)=\mu^*(A)$。对任意开集 $U\supseteq E$，有
$$
\mu(U)=\nu(U\cap A)+\nu(U\setminus A)\ge\mu^*(E\cap A)+\mu^*(E\setminus A).
$$
取下确界即可。由正泛函重建时，开集的测度由其下方的紧支连续函数积分唯一确定，因而适用这个结论。

## 应用和例子

### 有限指数下的 Borel 代表元

若 $1\le p<\infty$，则自然嵌入
$$
L^p(X,\mathcal B(X),\mu)\longrightarrow L^p(X,\mathcal M,\bar\mu)
$$
是等距同构。等距性来自同一 Borel 函数积分相同。由[[15 局部紧空间上 Lusin 定理的连续延拓形式|紧支连续函数的稠密性]]，像稠密，再由[[35 Lp 空间的完备性|完备性]]知像闭。故每个右侧的函数都有几乎处处相等的 Borel 代表元。

### 局部可测集未必属于 Borel 测度的完备化

在[[26 局部紧空间上 Borel 测度的内外正则性|竖线空间]]中，每条竖线都开，紧集只交有限条竖线。取三分 Cantor 集中一个非 Borel 子集 $N$，这样的子集存在，因为 Cantor 集势为连续统，而直线的 Borel 集只有连续统多个。令 $A=\mathbb R\times N$。每个 $A\cap K$ 都包含于有限条竖线上的 Cantor 零集中，故 $A\in\mathcal M$。

若 Borel 集 $E\subseteq A\subseteq F$ 满足 $\mu(F\setminus E)=0$，则 $F\setminus E$ 至多与可数条竖线相交。另取一条竖线便有 $E_x=N$，与连续嵌入 $y\mapsto(x,y)$ 的 Borel 原像性质矛盾。这里 $A$ 也无法写成可数个有限测度集的并。

---
[[31 下半连续函数有向族的单调收敛定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[33 正则外测度的紧集分解与 L1 对偶|下一页]]
