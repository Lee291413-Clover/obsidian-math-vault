---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 277
出处: 实分析.docx
原稿段: 1277–1279
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

**Theorem:**  $|\mu_{F}|=\mu_{T_{F}}$

## 直观理解

对 $F\in\mathrm{NBV}$，全变差测度 $|\mu_F|$ 允许将集合任意分割为可测子集来累加 $|\mu_F(E_j)|$，而总变差函数 $T_F$ 生成的测度 $\mu_{T_F}$ 在区间上只按实线上的顺序做区间分割。问题在于：为何只用区间分割就已经能取到与任意可测分割同样大的上确界？

## proof

**Step 1**

$$
\begin{aligned}&|\mu_{F}|((-\infty,x])\\&\quad =\sup\{\sum\limits_{1}^{n}|\mu_{F}(I_{j})|:(-\infty,b]=\sqcup_{j=1}^{n}I_{j}\}\}\\&\quad =\sup\{\sum\limits_{1}^{n}|F(b_{j})-F(a_{j})|\}=T_{F}(x)=\mu_{T_{F}}((-\infty,x])\end{aligned}
$$

> [!note]- Remark
> 原稿公式中下射线的右端应统一写为 $x$（中间误作 $b$），且最左端无界区间取 $a_1=-\infty$ 并用到 $F(-\infty)=0$。此外，第一个等号直接把任意可测分割限缩成了区间分割，这一步的严格依据需由下面的反向估计补足。

### 为什么只看区间不会漏掉变差

**Step 1**　先在半开区间 $(a,b]$ 上证 $\mu_{T_F}\le|\mu_F|$。对任意有限分割 $a=x_0<x_1<\dots<x_n=b$，区间族 $\{(x_{j-1},x_j]\}_{j=1}^n$ 是 $(a,b]$ 的一个有限可测分割，故由全变差的分割上确界性质有

$$
\sum_{j=1}^n |F(x_j)-F(x_{j-1})|
=\sum_{j=1}^n \big|\mu_F((x_{j-1},x_j])\big|
\le |\mu_F|((a,b]).
$$

对一切分割取上确界，结合[[25 总变差函数|总变差函数]]的区间增量性质即得

$$
\mu_{T_F}((a,b])=T_F(b)-T_F(a)=V_a^b(F)\le |\mu_F|((a,b]).
$$

**Step 2**　反向，先把逐集控制 $|\mu_F(E)|\le\mu_{T_F}(E)$ 从半开区间推广到全体 Borel 集。对任意有界半开区间 $I=(a,b]$，有

$$
|\mu_F((a,b])|=|F(b)-F(a)|\le T_F(b)-T_F(a)=\mu_{T_F}((a,b]);
$$

对无界半开区间 $(-\infty,b]$、$(a,+\infty)$ 及 $\mathbb R$，令端点趋于 $\pm\infty$ 取极限同样成立。令 $\mathcal A$ 为所有半开区间的有限不交并构成的代数：对 $A=\bigsqcup_{k=1}^m I_k\in\mathcal A$，由三角不等式与 $\mu_{T_F}$ 的有限可加性得

$$
|\mu_F(A)|=\left|\sum_{k=1}^m \mu_F(I_k)\right|\le \sum_{k=1}^m |\mu_F(I_k)|\le \sum_{k=1}^m \mu_{T_F}(I_k)=\mu_{T_F}(A).
$$

再记 $\mathcal M:=\{E\in\mathcal B_{\mathbb R}:|\mu_F(E)|\le\mu_{T_F}(E)\}\supset\mathcal A$。因 $\mu_F$ 与 $\mu_{T_F}$ 都是有限测度，对任意单调集列 $E_k\uparrow E$ 或 $E_k\downarrow E$（$E_k\in\mathcal M$），由测度的上下连续性取极限即得

$$
|\mu_F(E)|=\lim_{k\to\infty}|\mu_F(E_k)|\le \lim_{k\to\infty}\mu_{T_F}(E_k)=\mu_{T_F}(E)
\implies E\in\mathcal M.
$$

故 $\mathcal M$ 是包含代数 $\mathcal A$ 的单调类，由[[06 单调类引理|单调类引理]]知 $\mathcal M\supseteq\sigma(\mathcal A)=\mathcal B_{\mathbb R}$，即 $|\mu_F(E)|\le\mu_{T_F}(E)$ 对一切 Borel 集 $E$ 成立。

**Step 3**　由 Step 2 推出 $|\mu_F|\le\mu_{T_F}$，再合拢唯一性。对任意 Borel 集 $E$ 的任一有限可测分割 $E=\bigsqcup_{j=1}^n E_j$，逐项应用 Step 2 并求和：

$$
\sum_{j=1}^n |\mu_F(E_j)|\le \sum_{j=1}^n \mu_{T_F}(E_j)=\mu_{T_F}(E).
$$

对所有有限分割取上确界并由[[40 全变差的三种等价表示|全变差的三种等价表示]]得 $|\mu_F|(E)\le\mu_{T_F}(E)$。特别地，结合 Step 1 在半开区间上有

$$
\mu_{T_F}((a,b])\le |\mu_F|((a,b])\le \mu_{T_F}((a,b])
\implies |\mu_F|((a,b])=\mu_{T_F}((a,b]).
$$

因为两个有限正 Borel 测度在生成 $\mathcal B_{\mathbb R}$ 的半开区间 $\pi$-系上完全一致，故在全体 Borel 集上均有 $|\mu_F|=\mu_{T_F}$。

## 证明的直观思路

区间分割本身就是一种特殊的可测分割，因此 $\mu_{T_F}\le|\mu_F|$ 较为直接。反向估计则不必直接用区间去逼近任意可测分割：先利用单调类论证将区间上显然成立的不等式 $|\mu_F(I)|\le\mu_{T_F}(I)$ 推广到所有 Borel 集，再对任意可测分割逐项应用该不等式并求和即可。

## 复盘

$E\mapsto|\mu_F(E)|$ 只是次可加集合函数而非测度，不能直接套用测度唯一性定理与 $\mu_{T_F}$ 比较；但有限测度下的不等式 $|\mu_F(E)|\le\mu_{T_F}(E)$ 可以沿单调极限传递。因此证明的关键是先通过单调类把该不等式推广到全体 Borel 集，由此推出正测度之间的不等式 $|\mu_F|\le\mu_{T_F}$，最后再结合反向估计在半开区间上得到相等并由唯一性定论。

## 应用和例子

这说明了为什么可以将一般可测分割收窄为区间分割而不损失上确界。例如取 $F=\mathbf1_{[0,1)}$，其 Stieltjes 测度为 $\mu_F=\delta_0-\delta_1$，全变差测度为 $|\mu_F|=\delta_0+\delta_1$，而总变差函数 $T_F$ 恰好在 $0$ 与 $1$ 两处各跃升 $1$。

---
[[41 有限符号测度与复测度空间的完备性|上一页]]　·　[[实分析导读|实分析目录]]　·　[[43 NBV 函数的导数与测度的绝对连续部分|下一页]]
