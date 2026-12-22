---
tags:
- math
- 拓扑
- 类型/定理
- 细讲
顺序: 284
出处: 拓扑.docx
原稿段: 489–495
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## theorem

Ascoli定理 设X是一个空间(Y,d)是一个度量空间.赋予 $\mathcal{C}(X,Y)$ 紧致收敛拓扑.设

$\mathcal{F}$ 是 $\mathcal{C}(X,Y)$ 的一个子集

若 $\mathcal{F}$ 关于d是等度连续的,并且 $\mathcal{F}_{a}=\{f(a)\mid f\in\mathcal{F}\}$ 对于每一个 $a\in X$ 有紧致闭包,则 $\mathcal{F}$ 包含于 $\mathcal{C}(X,Y)$ 的一个紧致子空间中

若X是一个局部紧致的Hausdorff空间,则逆命题成立

## 直观理解

每一点处的函数值集合闭包紧致，将所有坐标的紧闭包作乘积，便立刻在点态拓扑下得到一个紧空间；但点态闭包中的极限函数既可能失去连续性，也未必在紧集上被一致逼近。等度连续性恰好同时弥补了这两处缺口。

## proof

**Step 1**　（在积拓扑下取紧闭包 $H$）　若 $\mathcal F=\varnothing$ 结论平凡；否则由 [[48 Tychonoff 乘积定理|Tychonoff 乘积定理]] 在乘积空间 $P$ 中取点态闭包：

$$
K_x := \overline{\{f(x) : f\in\mathcal F\}}, \qquad P := \prod_{x\in X} K_x\text{（紧致）}, \qquad H := \overline{\mathcal F}^{\,P}\text{（闭子集，故紧致）}.
$$

**Step 2**　（证明 $H$ 保持等度连续，从而 $H\subseteq\mathcal C(X,Y)$）　任取 $a\in X$ 与 $\varepsilon>0$，由 $\mathcal F$ 的等度连续性取开邻域 $U\ni a$，使所有 $f\in\mathcal F$ 在 $x\in U$ 处满足 $d(f(x),f(a))<\varepsilon/2$。对固定 $x\in U$，闭条件只依赖两个连续坐标投影：

$$
\begin{aligned}
E_x &:= \bigl\{h\in P : d\bigl(h(x),h(a)\bigr)\le\tfrac{\varepsilon}{2}\bigr\}\text{ 在 }P\text{ 中闭}, \\
\mathcal F\subseteq E_x &\implies H = \overline{\mathcal F}^{\,P}\subseteq E_x \implies \forall\,h\in H,\ \forall\,x\in U:\ d\bigl(h(x),h(a)\bigr)\le\tfrac{\varepsilon}{2}<\varepsilon.
\end{aligned}
$$

故 $H$ 同样等度连续，特别地每个 $h\in H$ 连续，即 $H\subseteq\mathcal C(X,Y)$。

![[拓扑05-29a 点态闭包为何保住等度连续.svg]]

**Step 3**　（证明紧致收敛拓扑与积拓扑在 $H$ 上重合）　固定紧集 $C\subseteq X$、$h\in H$ 及 $\varepsilon>0$。由 $H$ 的等度连续性对每个 $a\in C$ 取开邻域 $U_a$，使所有 $u\in H$ 在 $U_a$ 上满足 $d(u(x),u(a))<\varepsilon/4$，再由 $C$ 紧致抽出有限子覆盖 $C\subseteq\bigcup_{i=1}^m U_{a_i}$。考虑积拓扑开邻域

$$
W := \bigl\{g\in H : d\bigl(g(a_i),h(a_i)\bigr)<\tfrac{\varepsilon}{4}\ (1\le i\le m)\bigr\}.
$$

对任意 $g\in W$ 与 $x\in C$，取含 $x$ 的 $U_{a_i}$，由三角不等式得一致界：

$$
\begin{aligned}
d\bigl(g(x),h(x)\bigr) &\le d\bigl(g(x),g(a_i)\bigr) + d\bigl(g(a_i),h(a_i)\bigr) + d\bigl(h(a_i),h(x)\bigr) < \frac{3\varepsilon}{4}, \\
&\implies \sup_{x\in C} d\bigl(g(x),h(x)\bigr) \le \frac{3\varepsilon}{4} < \varepsilon \implies W\subseteq B_C(h,\varepsilon)\cap H.
\end{aligned}
$$

反向包含由[[31 一致、紧致与点态拓扑的包含关系|一致、紧致与点态拓扑的包含关系]]保证，故两拓扑在 $H$ 上一致，从而 $H$ 在紧致收敛拓扑下紧致。

![[拓扑05-29 Ascoli 定理中的有限采样.svg]]

**Step 4**　（必要性）　设 $\mathcal F\subseteq H\subseteq\mathcal C(X,Y)$ 且 $H$ 在紧致收敛拓扑下紧致。固定 $a\in X$，因取值映射 $h\mapsto h(a)$ 连续，$K_a\subseteq\{h(a):h\in H\}$ 作为紧集的闭子集紧致。若进一步 $X$ 局部紧 Hausdorff，取 $a$ 的紧邻域 $C$，沿限制映射 $r_C:h\mapsto h|_C$ 传递紧性与全有界性：

$$
\begin{aligned}
r_C : (H,\mathcal T_{\text{紧致收敛}}) \to (\mathcal C(C,Y),\mathcal T_{\text{一致}})\text{ 连续} &\implies H|_C\text{ 一致紧致} \implies H|_C\text{ 一致全有界} \\
&\implies H|_C\text{ 在 }a\text{ 处等度连续} \xrightarrow{a\in\operatorname{int}C} \mathcal F\text{ 在 }a\text{ 处等度连续},
\end{aligned}
$$

其中全有界推等度连续依据[[21 全有界函数族的等度连续性|全有界函数族的等度连续性]]。

## 证明的直观思路

先退一步到较粗的积拓扑，在由 Tychonoff 定理保证紧致的积空间中对 $\mathcal F$ 取闭包 $H$；再证明 $H$ 保持等度连续，从而全部落在 $\mathcal C(X,Y)$ 中；最后借等度连续性说明，在任意紧集上比较 $H$ 中两个函数只需比较有限个采样点处的取值，于是紧致收敛拓扑与积拓扑在 $H$ 上重合，紧性随之传回原拓扑。

## 复盘

第二步刻意没有把闭包点写成序列极限：当 $X$ 不可数时积空间未必第一可数，直接用包含 $\mathcal F$ 的闭集刻画可完全避开序列限制。第三步才真正用到紧集 $C$，把无穷多点处的一致逼近条件归约到有限个采样点；而局部紧性则仅在最后的必要性证明中用于为单点配备紧邻域。

## 补充

### 等度连续列的逐点极限与紧致收敛

设 $X$ 为拓扑空间，$Y$ 为度量空间。若等度连续的 $f_n:X\to Y$ 逐点趋于 $f$，则 $f$ 连续，且 $f_n$ 在每个紧集上一致收敛到 $f$。

**Step 1**

给定 $\varepsilon>0$，对每个 $a\in X$ 取共同开邻域 $U_a$，使对 $x\in U_a$ 有
$$
\begin{aligned}
d(f_n(x),f_n(a))&<\varepsilon/4\qquad(n\ge1),\\
d(f(x),f(a))&=\lim_n d(f_n(x),f_n(a))\le\varepsilon/4 .
\end{aligned}
$$
故 $f$ 在 $a$ 连续。

**Step 2**

对非空紧集 $K$，取 $K\subseteq\bigcup_{i=1}^mU_{a_i}$。由有限个中心处的逐点收敛，存在 $N$ 使 $n\ge N$ 时
$$
M_n=\max_{1\le i\le m}d(f_n(a_i),f(a_i))<\varepsilon/4.
$$
对 $x\in K$ 选 $i$ 使 $x\in U_{a_i}$，由三角不等式，
$$
\sup_{x\in K}d(f_n(x),f(x))
\le\varepsilon/4+M_n+\varepsilon/4<\varepsilon .
$$

> [!note]- Remark
> 取极限时，严格不等号可能变成非严格不等号。预留 $\varepsilon/4$ 的余量就足够了。逐点极限已假设存在，不需要 $Y$ 完备。

## 推广

### 度量值函数族的紧性判据

设 $X$ 紧，$Y$ 是闭有界集都紧的度量空间，例如有限维赋范空间。此时
$$
\mathcal F\subseteq C(X,Y)\text{ 在一致拓扑下相对紧}
\iff
\mathcal F\text{ 等度连续且逐点有界}.
$$

**Step 1**

设 $\mathcal F$ 等度连续且逐点有界。对 $x\in X$，由值域条件，
$$
\mathcal F(x)=\{f(x):f\in\mathcal F\}\ \text{有界}
\ \Longrightarrow\ \overline{\mathcal F(x)}\ \text{紧}.
$$
由本页定理，$\mathcal F$ 包含于紧子空间。因 $X$ 紧，紧致收敛即一致收敛，且一致拓扑可度量，故该紧子空间闭，$\overline{\mathcal F}$ 紧。

**Step 2**

反之，若 $\overline{\mathcal F}$ 一致紧，对固定 $x$，取值映射 $e_x$ 连续，故
$$
\mathcal F(x)\subseteq e_x(\overline{\mathcal F})\ \text{且后者紧}.
$$
于是 $\mathcal F$ 逐点有界。又紧性蕴含全有界性，由[[21 全有界函数族的等度连续性|全有界函数族的等度连续性]]知 $\mathcal F$ 等度连续。这里无须 $X$ 为 Hausdorff 空间。

**Step 3**

若判据对所有紧定义域都成立，取 $X=\{a\}$。用未截断的一致距离时，
$$
C(\{a\},Y)\longrightarrow Y,\qquad
f\longmapsto f(a),\qquad
d_\infty(f,g)=d(f(a),g(a)).
$$
此映射为等距双射。任意闭有界集 $B\subseteq Y$ 对应于等度连续、逐点有界的闭函数族，故 $B$ 必紧。

> [!note]- Remark
> 若 $Y$ 是无限离散集，异点间距恒为 $1$，则所有常值函数在一点空间上都等度连续且逐点有界。任意两个不同函数的一致距离却是 $1$，故半径 $1/3$ 的有限多个球无法覆盖这族函数。

### 可数紧覆盖上的等度连续列与对角子列

设 $X=\bigcup_{m\ge1}K_m$，各 $K_m$ 紧，$Y$ 为度量空间。若连续函数列 $(f_n)$ 等度连续且各点的值集在 $Y$ 中有紧闭包，则有一条子列在每个紧集上一致收敛到同一个连续函数。

**Step 1**

把 $K_m$ 换成 $\bigcup_{i\le m}K_i$，可设 $K_m$ 递增。由本页定理，
$$
\overline{\{f_n|_{K_m}:n\ge1\}}\subseteq C(K_m,Y)
\quad\text{紧}.
$$
因 $K_m$ 紧，此处为一致拓扑，所以上述闭包是紧度量空间。第 $m$ 行从前一行抽取在 $K_m$ 上一致收敛的子列，记其原下标为 $n(m,1)<n(m,2)<\cdots$。于是
$$
n(j+1,j+1)\ge n(j,j+1)>n(j,j).
$$
对角列 $g_j=f_{n(j,j)}$ 从第 $m$ 项起是第 $m$ 行的子列，故在每个 $K_m$ 上一致收敛。由覆盖性，$g(x)=\lim_j g_j(x)$ 在全空间有定义。

**Step 2**

固定 $\varepsilon>0$ 及 $a\in X$，由等度连续性取共同开邻域 $U_a$。对 $x\in U_a$，
$$
d(g_j(x),g_j(a))<\varepsilon/4\quad(\forall j)
\ \Longrightarrow\ d(g(x),g(a))\le\varepsilon/4.
$$
故 $g$ 连续。任取非空紧集 $K$，以有限个 $U_{a_i}$ 覆盖它。由三角不等式，当 $j$ 充分大时，
$$
\sup_{x\in K}d(g_j(x),g(x))
\le \varepsilon/2+\max_i d(g_j(a_i),g(a_i))<\varepsilon .
$$
这里只用到 $K$ 有有限子覆盖，无须 $K$ 包含于某个 $K_m$。

> [!note]- Remark　为什么不能直接对整个函数空间使用可数邻域基
> [[34 紧致收敛拓扑的可数基与完备度量|紧致收敛拓扑的度量构造]]要求紧集的内部覆盖全空间。只要求紧集本身覆盖时，$X=\mathbb Q$ 已能说明差别。假设 $C(\mathbb Q,\mathbb R)$ 的紧致收敛拓扑在零函数处有可数邻域基 $(U_n)$。合并有限个紧集并取最小半径，可选非空紧集 $H_n$ 和 $\delta_n>0$ 使
> $$
> B_n=\{f:\sup_{H_n}|f|<\delta_n\}\subseteq U_n .
> $$
> 每个 $H_n$ 在实线上紧而闭，若含有一段内的全部有理数，就也含有该段里的无理数。取 $x_n\in\mathbb Q\setminus H_n$ 使 $|x_n|<1/n$，令
> $$
> h_n(x)=\frac{d(x,H_n)}{d(x,H_n)+|x-x_n|}.
> $$
> 分母处处为正，故 $h_n$ 连续，且 $h_n|_{H_n}=0,\ h_n(x_n)=1$。集合 $H=\{0\}\cup\{x_n:n\ge1\}$ 是收敛列连同其极限，因而紧。零邻域 $\{f:\sup_H|f|<1/2\}$ 对每个 $n$ 都漏掉了 $U_n$ 中的 $h_n$，与邻域基的定义矛盾。

## 其它视角

**需要多少个函数才能近似全族？** 设 $\mathcal F$ 由 $[0,1]$ 上所有满足 $f(0)=0$ 且 Lipschitz 常数不超过 $1$ 的实函数组成。给定 $0<\varepsilon<1$，令 $m=\lceil4/\varepsilon\rceil$，把每个 $f$ 编成一列整数
$$
k_j=\lfloor m f(j/m)\rfloor,\qquad 0\le j\le m .
$$
$k_0=0$ 且 $|k_{j+1}-k_j|\le1$，故至多有 $3^m$ 种编码。若 $f,g$ 编码相同，对任意 $x$ 取距离不超过 $1/m$ 的网格点 $t$，则
$$
|f(x)-g(x)|\le |f(x)-f(t)|+|f(t)-g(t)|+|g(t)-g(x)|\le3/m<\varepsilon .
$$
每种实际出现的编码选一位代表，便得到至多含 $3^m$ 个函数的一致 $\varepsilon$ 网。等度连续性在这里既限制了网格间距，也把相邻两次采样的选择数限制为三种。

## 可提炼出的技术和思想

### 与数分和实分析的联系

[[52 紧定义域上 Ascoli 定理的有限 ε-网证法|紧定义域 Ascoli 定理的有限 ε-网证法]]直接在一致度量下构造有限网；此处则借助积空间与 Tychonoff 定理直接获得紧性，再由等度连续性证明点态拓扑与紧致收敛拓扑在闭包上重合。若已知函数列逐点收敛，单独摘出第三步即可推出其在紧集上一致收敛。此外，[[单调连续函数列的等度连续性]]讨论了 [[Dini 定理|Dini 定理]] 如何提供此处所需的等度连续性。

在前面可数紧覆盖的论证中，[[对角线抽取]]只负责让同一条子列在每个指定的 $K_m$ 上收敛。若覆盖没有保证每个紧集都包含在某个 $K_m$ 内，就还需要等度连续性，才能从这些限制上的收敛推到任意紧集。

## 应用和例子

**练习**

若仅知道每个值集闭包 $K_x$ 紧致，点态闭包中的函数是否仍然连续？

> [!question]- 提示
> 考察 $[0,1]$ 上的幂函数列 $x^n$。

> [!tip]- 答案
> 未必连续。各点处的取值闭包都包含在紧区间 $[0,1]$ 中，但点态极限却是间断函数 $\mathbf1_{\{1\}}$；失败的原因正是第二步缺乏一个对所有 $n$ 统一有效的 $1$ 的邻域。

把一族曲线改用弧长参数后有共同的 Lipschitz 界，进而可证明[[10 长度的下半连续性与紧度量空间中的最短路|长度的下半连续性与紧度量空间中的最短路]]。

---
[[40 紧开拓扑下的分离性、复合与取值映射|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[42 无穷远处消失的函数族与一致相对紧性|下一页]]
