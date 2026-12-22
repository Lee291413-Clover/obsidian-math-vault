---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 383
---

## theorem

设 $X$ 为局部紧 Hausdorff 空间。每个 $L\in C_0(X)^*$ 都有唯一的有限正则实符号 Borel 测度或有限正则复 Borel 测度 $\nu$ 表示，且
$$
L(f)=\int f\,d\nu,\qquad \|L\|=|\nu|(X).
$$
实、复两种空间分别配实、复测度。这里复测度的正则性按[[28 有限符号测度与复测度的正则性|全变差的正则性]]理解。

## 直观理解

对正泛函，可从非负连续函数的积分恢复开集的测度。一般泛函可能有符号抵消，先要分出正负部分。反过来，只用连续函数检验测度时，还要说明它们能逼近每一块最合适的相位。

## 证明

**Step 1**　先考虑实空间。对 $f\ge0$ 令
$$
P(f)=\sup_{0\le g\le f}L(g),\qquad 0\le P(f)\le\|L\|\|f\|_\infty,
$$
其中 $g\in C_0(X)$。显然 $P(tf)=tP(f)$ 对 $t\ge0$ 成立。若 $0\le g\le f_1+f_2$，则
$$
g_1=\min(g,f_1),\quad g_2=g-g_1,\qquad 0\le g_i\le f_i.
$$
反向任取 $0\le g_i\le f_i$，$g_1+g_2$ 也合格。分别取上确界得 $P(f_1+f_2)=P(f_1)+P(f_2)$。

**Step 2**　定义 $L^+(u-v)=P(u)-P(v)$，$u,v\ge0$。若 $u-v=u'-v'$，则 $u+v'=u'+v$，故定义与分解无关。由可加性和正齐次性知 $L^+$ 线性，且
$$
|L^+(f)|\le P(|f|)\le\|L\|\|f\|_\infty,\qquad L^-=L^+-L\ge0.
$$
最后一个不等式指对非负函数成立，因为 $g=f$ 是可行选择。

**Step 3**　将每个正泛函 $T=L^\pm$ 限制到 $C_c(X)$，由[[24 正线性泛函的 Riesz 表示定理|正线性泛函表示定理]]得正则正测度 $\mu$，且
$$
\mu(X)=\sup_{f\in C_c,\ 0\le f\le1}T(f)\le\|T\|.
$$
由[[17 Cc(X) 在 C0(X) 中的一致稠密性|一致稠密性]]，积分表示延伸到 $C_0$。相减得到实情形。复情形在实函数上分别表示 $\operatorname{Re}L,\operatorname{Im}L$，再由复线性得到 $\nu=\nu_1+i\nu_2$。

**Step 4**　显然 $\|L\|\le|\nu|(X)$。取 Borel 分割 $A_1,\ldots,A_N$ 和不交紧集 $K_j\subseteq A_j$ 使
$$
\sum_j|\nu(A_j)|>|\nu|(X)-\varepsilon,\qquad
\sum_j|\nu|(A_j\setminus K_j)<\varepsilon.
$$
由[[14 紧集连续函数的紧支集延拓|不交紧集上的等范数插值]]取 $h\in C_c(X)$，$\|h\|_\infty\le1$ 且 $h|_{K_j}=\overline{\operatorname{sgn}\nu(A_j)}$。令 $s=\sum_j\overline{\operatorname{sgn}\nu(A_j)}\chi_{A_j}$，则
$$
\left|\int(h-s)\,d\nu\right|\le2\varepsilon,\qquad
\|L\|\ge|L(h)|\ge\sum_j|\nu(A_j)|-2\varepsilon>|\nu|(X)-3\varepsilon.
$$
令 $\varepsilon\downarrow0$ 即得等距性，对两个表示测度之差应用此式即得唯一性。

> [!note]- Remark
> 不必把分割本身做成连续函数的水平集。只须在每块内部选一个损失很小的紧集，再使函数在这些紧集上取指定的相位。全变差保证剩余区域没有能力抵消主要贡献。

## 证明的直观思路

若直接写 $L^+(f)=\max(L(f),0)$，加法一般立即失效。应该在所有 $0\le g\le f$ 中寻找可提取的最大正贡献。可行集合本身随 $f$ 可加，关键正是任何 $g\le f_1+f_2$ 都能逐点拆成不超过两条上界的连续函数。

## 复盘

正负分解只处理满射性。等距性还依赖两件事，正则性使分割能缩为紧集，局部紧性使每块相位能由连续函数实现。

## 补充

这份正负分解具有最小性。若 $L=L_1-L_2$ 且二者正，则
$$
0\le g\le f\quad\Longrightarrow\quad L(g)\le L_1(g)\le L_1(f).
$$
故 $L^+\le L_1$，相减得 $L^-\le L_2$。

### 正性自动保证连续性

若 $C_0(X)$ 上的正实线性泛函 $T$ 无界，取 $\|f_n\|_\infty\le2^{-n}$ 且 $|T(f_n)|>1$。由完备性 $g=\sum_n|f_n|\in C_0(X)$，正性使
$$
T(g)\ge\sum_{n\le N}T(|f_n|)\ge\sum_{n\le N}|T(f_n)|>N,
$$
矛盾。复情形限制在实函数上，再用复线性即可。

若正测度 $\mu$ 满足表示定理中的正则条件且 $\mu(X)=\infty$，由开集内正则性取紧集 $K_n$ 使 $\mu(K_n)>2^n$，再选 $0\le h_n\le1$ 紧支连续，在 $K_n$ 上等于一。则 $g=\sum_n2^{-n}h_n\in C_0(X)$ 而
$$
\int g\,d\mu=\sum_n2^{-n}\int h_n\,d\mu=\infty.
$$
所以这种正测度虽能积分每个紧支集连续函数，却不能在整个 $C_0$ 上定义有限值积分泛函。

## 推广

当 $X$ 紧时，所有有限符号或复 Baire 测度也与 $C(X)^*$ 等距对应。把正则 Borel 表示限制到[[25 紧 Hausdorff 空间的 Baire 集与表示测度|Baire 集]]即得满射。任意有限 Baire 测度的全变差都能在 Baire 集内用紧 Baire 集逼近，故第四步的分割和插值仍成立。

## 可提炼出的技术和思想

[[积分检验与对偶刻画]]在这里先用逐块可调相位的简单函数求最优值，再用[[连续截断法]]将检验范围缩到 $C_c(X)$，而上确界不变。

[[格运算与正部截断]]用 $h\wedge f$ 和 $(h-f)^+$ 把 $0\le h\le f+g$ 分成两项，各自由 $f,g$ 支配。这正是正泛函分解中可加性的依据。

## 注意

若实线性泛函 $T$ 只定义在 $C_c(X,\mathbb R)$，并且仅有
$$
\operatorname{supp} f\subseteq K\text{ 紧}
\Longrightarrow |T(f)|\le C_K\|f\|_\infty,
$$
前两步对每个 $f\ge0$ 仍然成立，因为 $0\le g\le f$ 蕴含 $\operatorname{supp}g\subseteq\operatorname{supp} f$。将两个正泛函分别表示，得到紧集上有限的正则 Borel 测度 $\mu_1,\mu_2$ 和
$$
T(f)=\int f\,d\mu_1-\int f\,d\mu_2,\qquad f\in C_c(X,\mathbb R).
$$
正泛函自身也满足局部估计，取 $h\in C_c$ 且 $h\ge\chi_K$ 即可令 $C_K=T(h)$。

两项可能无法合成全空间上的一个符号测度。例如
$$
T(f)=\int_{0}^{\infty}f(x)\,dx-\int_{-\infty}^{0}f(x)\,dx.
$$
若有符号测度表示且每个 $f\in C_c$ 都可积，在任意紧集上用连续截断函数可知其全变差有限。分别在两个半轴上取 $0\le f_n\le1$，在长度为 $n$ 的闭区间上恒为一且支集仍在同一开半轴内。于是正变差和负变差的总量都至少为 $n$，与符号测度不能同时有两边无穷矛盾。

---
[[28 有限符号测度与复测度的正则性|上一页]]　·　[[实分析导读|实分析目录]]　·　[[30 正则测度的绝对连续性与紧集检验|下一页]]
