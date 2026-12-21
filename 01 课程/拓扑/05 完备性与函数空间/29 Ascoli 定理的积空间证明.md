---
tags:
- math
- 拓扑
- 类型/定理
- 细讲
顺序: 190
出处: 拓扑.docx
原稿段: 489–495
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## 命题

Ascoli定理 设X是一个空间(Y,d)是一个度量空间.赋予 $\mathcal{C}(X,Y)$ 紧致收敛拓扑.设

$\mathcal{F}$ 是 $\mathcal{C}(X,Y)$ 的一个子集

若 $\mathcal{F}$ 关于d是等度连续的,并且 $\mathcal{F}_{a}=\{f(a)\mid f\in\mathcal{F}\}$ 对于每一个 $a\in X$ 有紧致闭包,则 $\mathcal{F}$ 包含于 $\mathcal{C}(X,Y)$ 的一个紧致子空间中

若X是一个局部紧致的Hausdorff空间,则逆命题成立

## 直观理解

每一点处的函数值集合闭包紧致，将所有坐标的紧闭包作乘积，便立刻在点态拓扑下得到一个紧空间；但点态闭包中的极限函数既可能失去连续性，也未必在紧集上被一致逼近。等度连续性恰好同时弥补了这两处缺口。

## proof

**Step 1**　（在积拓扑下取紧闭包 $H$）　若 $\mathcal F=\varnothing$ 结论平凡；否则由 [[32 Tychonoff 乘积定理|Tychonoff 乘积定理]] 在乘积空间 $P$ 中取点态闭包：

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

反向包含由[[22 一致、紧致与点态拓扑的包含关系|一致、紧致与点态拓扑的包含关系]]保证，故两拓扑在 $H$ 上一致，从而 $H$ 在紧致收敛拓扑下紧致。

![[拓扑05-29 Ascoli 定理中的有限采样.svg]]

**Step 4**　（必要性）　设 $\mathcal F\subseteq H\subseteq\mathcal C(X,Y)$ 且 $H$ 在紧致收敛拓扑下紧致。固定 $a\in X$，因取值映射 $h\mapsto h(a)$ 连续，$K_a\subseteq\{h(a):h\in H\}$ 作为紧集的闭子集紧致。若进一步 $X$ 局部紧 Hausdorff，取 $a$ 的紧邻域 $C$，沿限制映射 $r_C:h\mapsto h|_C$ 传递紧性与全有界性：

$$
\begin{aligned}
r_C : (H,\mathcal T_{\text{紧致收敛}}) \to (\mathcal C(C,Y),\mathcal T_{\text{一致}})\text{ 连续} &\implies H|_C\text{ 一致紧致} \implies H|_C\text{ 一致全有界} \\
&\implies H|_C\text{ 在 }a\text{ 处等度连续} \xrightarrow{a\in\operatorname{int}C} \mathcal F\text{ 在 }a\text{ 处等度连续},
\end{aligned}
$$

其中全有界推等度连续依据[[12 全有界函数族的等度连续性|全有界函数族的等度连续性]]。

## 证明的直观思路

先退一步到较粗的积拓扑，在由 Tychonoff 定理保证紧致的积空间中对 $\mathcal F$ 取闭包 $H$；再证明 $H$ 保持等度连续，从而全部落在 $\mathcal C(X,Y)$ 中；最后借等度连续性说明，在任意紧集上比较 $H$ 中两个函数只需比较有限个采样点处的取值，于是紧致收敛拓扑与积拓扑在 $H$ 上重合，紧性随之传回原拓扑。

## 复盘

第二步刻意没有把闭包点写成序列极限：当 $X$ 不可数时积空间未必第一可数，直接用包含 $\mathcal F$ 的闭集刻画可完全避开序列限制。第三步才真正用到紧集 $C$，把无穷多点处的一致逼近条件归约到有限个采样点；而局部紧性则仅在最后的必要性证明中用于为单点配备紧邻域。

## 可提炼出的技术和思想

### 与数分和实分析的联系

[[52 紧定义域上 Ascoli 定理的有限 ε-网证法|紧定义域 Ascoli 定理的有限 ε-网证法]]直接在一致度量下构造有限网；此处则借助积空间与 Tychonoff 定理直接获得紧性，再由等度连续性证明点态拓扑与紧致收敛拓扑在闭包上重合。若已知函数列逐点收敛，单独摘出第三步即可推出其在紧集上一致收敛。此外，[[单调连续函数列的等度连续性]]讨论了 [[Dini 定理|Dini 定理]] 如何提供此处所需的等度连续性。

## 应用和例子

**练习**

若仅知道每个值集闭包 $K_x$ 紧致，点态闭包中的函数是否仍然连续？

> [!question]- 提示
> 考察 $[0,1]$ 上的幂函数列 $x^n$。

> [!tip]- 答案
> 未必连续。各点处的取值闭包都包含在紧区间 $[0,1]$ 中，但点态极限却是间断函数 $\mathbf1_{\{1\}}$；失败的原因正是第二步缺乏一个对所有 $n$ 统一有效的 $1$ 的邻域。

---
[[28 取值映射与指数律|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[30 空内部、稠密与无处稠密|下一页]]
