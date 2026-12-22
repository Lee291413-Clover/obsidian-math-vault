---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 389
---

## theorem

设 $X,Y$ 为局部紧 Hausdorff 空间，$\mu,\nu$ 为相应的正 Borel 测度，均在紧集上有限，对所有 Borel 集外正则，对开集内正则。则 $X\times Y$ 上有唯一满足相同条件的 Borel 测度 $\rho$，使对每个 $f\in C_c(X\times Y)$，
$$
\int f\,d\rho
=\int_X\int_Y f(x,y)\,d\nu(y)\,d\mu(x)
=\int_Y\int_X f(x,y)\,d\mu(x)\,d\nu(y).
$$
两个内积分都是紧支连续函数。若 $f\ge0$ 下半连续，上式仍成立，两个内积分均下半连续。

## 直观理解

乘积拓扑的开集可能是不可数个矩形的并，因此[[15 乘积 σ 代数与 Borel 结构|乘积 σ 代数]]可能漏掉开集。若先限制在紧支连续函数上，紧性允许用有限个截面逼近整个函数，先证明两种累次积分相同，再确定整个 Borel 测度。

## 证明

**Step 1**　设 $\operatorname{supp}f$ 的两个紧投影为 $K,L$。对固定 $x_0$ 和每个 $y\in L$，由连续性取开邻域 $U_y\ni x_0,V_y\ni y$ 使
$$
|f(x,t)-f(x_0,y)|<\varepsilon/2
\qquad((x,t)\in U_y\times V_y).
$$
取有限子覆盖 $L\subseteq\bigcup_{i=1}^nV_{y_i}$。若 $x\in\bigcap_i U_{y_i}$，依次比较 $f(x,t),f(x_0,y_i),f(x_0,t)$，得
$$
\|f_x-f_{x_0}\|_\infty\le\varepsilon,\qquad
\left|\int f_x\,d\nu-\int f_{x_0}\,d\nu\right|\le\varepsilon\nu(L).
$$
故内积分连续，在 $K$ 外为零。交换变量同理。

**Step 2**　对 $K$ 再用一次有限覆盖，将覆盖依次去掉前面的部分并与 $K$ 相交，得 Borel 分割 $K=\bigsqcup_i A_i$ 及点 $x_i$，使
$$
g(x,y)=\sum_i\chi_{A_i}(x)f(x_i,y),\qquad
|f-g|\le\varepsilon\chi_{K\times L}.
$$
$g$ 的两个累次积分均为 $\sum_i\mu(A_i)\int f_{x_i}\,d\nu$，故 $f$ 的两个累次积分相差至多 $2\varepsilon\mu(K)\nu(L)$。令 $\varepsilon\downarrow0$。共同值是正线性泛函，由[[24 正线性泛函的 Riesz 表示定理|Riesz 表示定理]]得唯一的 $\rho$。

**Step 3**　若 $f\ge0$ 下半连续，令 $\mathcal H=\{h\in C_c:0\le h\le f\}$。此族对取最大值封闭，且逐点上确界是 $f$。两次用[[31 下半连续函数有向族的单调收敛定理|有向族的单调收敛定理]]，
$$
\int f_x\,d\nu=\sup_{h\in\mathcal H}\int h_x\,d\nu,\qquad
\int_X\int_Y f_x\,d\nu\,d\mu
=\sup_{h\in\mathcal H}\int h\,d\rho=\int f\,d\rho.
$$
第一个上确界是连续函数族的上确界，故下半连续。另一顺序同理。

## 证明的直观思路

想直接调用通常的 Fubini 定理，会先遇到可测结构和 $\sigma$ 有限性两个疑问。对一个乘积函数 $a(x)b(y)$，两种次序的结果却都只是两个数相乘。于是只需在有限测度的紧矩形内，把相邻的整条截面统一替换成一条代表截面。

## 复盘

第一次有限覆盖使截面的误差对另一变量一致，第二次才把截面的种数减为有限。一般开集不必可数地分解成矩形，取 $f=\chi_U$ 就能用下半连续性得到
$$
\rho(U)=\int_X\nu(U_x)\,d\mu(x).
$$

## 补充

若两空间都有可数基，则开集都是可数个开矩形的并，且每个空间可由可数个相对紧开集覆盖。所以两测度都 $\sigma$ 有限，通常的[[02 乘积测度|乘积测度]]定义在整个 Borel 族上。它在紧集上有限，因为
$$
(\mu\times\nu)(F)\le\mu(\pi_X F)\nu(\pi_Y F)<\infty\qquad(F\text{ 紧}).
$$
由[[26 局部紧空间上 Borel 测度的内外正则性|可数基下的正则性]]及通常的 Fubini 定理，这时 $\rho=\mu\times\nu$。

## 可提炼出的技术和思想

[[有限覆盖与测度连续性的一致化机制]]在这里将两个变量的联合连续性转化为截面关于一致范数的连续性。只假设各变量分别连续时，这个推理不能成立。

---
[[34 连续函数的上积分与可积函数空间|上一页]]　·　[[实分析导读|实分析目录]]　·　[[36 正则 Borel 乘积上的 Fubini 定理与完备化|下一页]]
