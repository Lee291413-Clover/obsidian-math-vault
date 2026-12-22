---
tags:
- math
- 拓扑
- 类型/反例
- 细讲
顺序: 165
来源: 补充推论与讲解
---

## proposition

记 $S$ 为实线上的下限拓扑空间，基为半开区间 $[a,b)$。它可分且 Lindelöf，却不第二可数。两个这样的空间相乘得到的 Sorgenfrey 平面 $S^2$ 甚至不 Lindelöf。

## proof

**Step 1**　（$S$ 可分但不第二可数）　有理数集 $\mathbb Q$ 与每个非空基本开集 $[a,b)$ 相交，故 $S$ 可分。反之，设 $\mathcal B$ 是 $S$ 的任一组基；对每个 $x\in\mathbb R$ 嵌入一个基成员到 $[x,x+1)$ 中，其最小元唯一锁定 $x$：

$$
\forall\,x\in\mathbb R,\ \exists\,B_x\in\mathcal B:\quad x\in B_x\subseteq [x,x+1) \implies \min B_x = x.
$$

从而 $x\neq y \implies B_x\neq B_y$，即映射 $x\mapsto B_x$ 为单射，故 $|\mathcal B|\ge|\mathbb R|>\aleph_0$，$S$ 不是第二可数空间。

**Step 2**　（$S$ 是 Lindelöf 空间）　任给 $S$ 的开覆盖 $\mathcal U$，对每个 $x\in\mathbb R$ 选取 $[x,b_x)$（$b_x>x$）含于某个 $U_x\in\mathcal U$。先去掉左端点得到通常实线的开集 $O$，利用通常实线的第二可数性选出可数子集 $C$：

$$
O := \bigcup_{x\in\mathbb R}(x,b_x) = \bigcup_{x\in C}(x,b_x), \qquad C\subseteq\mathbb R,\quad |C|\le\aleph_0.
$$

再考察未被 $O$ 覆盖的左端点集合 $E:=\mathbb R\setminus O$。任取 $x,y\in E$ 且 $x<y$，若 $y<b_x$ 则 $y\in(x,b_x)\subseteq O$，矛盾；故各开区间两两不相交：

$$
\forall\,x,y\in E,\ x<y \implies b_x\le y \implies (x,b_x)\cap(y,b_y)=\varnothing.
$$

在每个非空开区间 $(x,b_x)$（$x\in E$）中各取一个有理数即得单射 $E\hookrightarrow\mathbb Q$，故 $|E|\le\aleph_0$。于是 $C\cup E$ 至多可数，且

$$
\mathbb R = O\cup E \subseteq \bigcup_{x\in C}(x,b_x)\cup\bigcup_{x\in E}[x,b_x) \subseteq \bigcup_{x\in C\cup E} U_x,
$$

即 $\{U_x:x\in C\cup E\}$ 是 $\mathcal U$ 的可数子覆盖。

**Step 3**　（$S^2$ 不是 Lindelöf 空间）　在 $S^2$ 中取反对角线 $D=\{(x,-x):x\in\mathbb R\}$。$D$ 在通常平面 $\mathbb R^2$ 中闭，而 $S^2$ 的拓扑更细，故 $D$ 在 $S^2$ 中仍为闭集。进一步，每个基本开矩形 $[x,x+1)\times[-x,-x+1)$ 在 $D$ 上只截出单点：

$$
\bigl([x,x+1)\times[-x,-x+1)\bigr)\cap D = \{(x,-x)\} \qquad (\forall\,x\in\mathbb R).
$$

![[拓扑03-19 半开矩形与反对角线.svg]]

因此 $D$ 是不可数的离散闭子空间，不满足 Lindelöf 性；由[[21 Lindelöf 空间的闭子空间|Lindelöf 空间的闭子空间]]可知 $S^2$ 也不是 Lindelöf 空间。

## 证明的直观思路

半开区间的左端点无法再向左延伸，因此任何基都必须包含不可数个集合。但在验证 Lindelöf 性时，只需先去掉每个半开区间的左端点，便可借助通常实线的第二可数性选出可数子覆盖，关键在于证明未被覆盖的左端点至多有可数个。到了平面 $S^2$ 中，两个坐标都只能向右上方延伸，反对角线上的点恰好可以彼此孤立。

## 复盘

具体验证 Step 3 中的交集：若 $(t,-t)\in[x,x+1)\times[-x,-x+1)$，则同时有 $t\ge x$ 与 $-t\ge -x$（即 $t\le x$），故必有 $t=x$。取全体这类开矩形，再并上开集 $S^2\setminus D$，就显式构造出了 $S^2$ 的一个没有可数子覆盖的开覆盖。

这同一个反对角线还能用来证明[[08 Sorgenfrey 平面的非正规性|Sorgenfrey 平面的非正规性]]。两次都利用了子空间里每个点可以单独分离出来。

## 补充

### 下限直线的分支与连续映射

下限直线 $S$ 中，$[x,x+1/n)$ 构成 $x$ 的可数邻域基。每条 $(-\infty,c)$ 都开闭，故 $S$ 的连通分支与道路分支均为单点。于是从通常实线到 $S$ 的连续映射只能是常值。

**Step 1**

对 $f:S\to\mathbb R$，原像检验恰是通常的右连续性。对 $f:S\to S$，相应条件为
$$
\forall x,\ \forall\varepsilon>0,\ \exists\delta>0,\qquad
x\le t<x+\delta\ \Longrightarrow\ 0\le f(t)-f(x)<\varepsilon .
$$
取 $\varepsilon=1$ 即得右侧的局部下界 $f(t)\ge f(x)$。反之，将这个下界的有效半径与右连续性的半径取小者即可。

**Step 2**

在 $S\times\mathbb R$ 上，直线 $\gamma(t)=(t,mt+b)$ 的开矩形原像为
$$
\gamma^{-1}([x,x+\varepsilon)\times J)
=[x,x+\varepsilon)\cap\{t:mt+b\in J\},
$$
其中 $J$ 通常开。第二个集合通常开，取 $J=\mathbb R$ 又能得到所有基本半开区间，故相对拓扑恰为下限拓扑。竖直线的拓扑为通常拓扑。

**Step 3**

在 $S^2$ 中，过 $\gamma(x)$ 的基本矩形满足
$$
\begin{aligned}
&\gamma^{-1}([x,x+\varepsilon)\times[mx+b,mx+b+\eta))\\
&=\{t:0\le t-x<\varepsilon,\ 0\le m(t-x)<\eta\}\\
&=\begin{cases}
[x,x+\min(\varepsilon,\eta/m)),&m>0,\\
[x,x+\varepsilon),&m=0,\\
\{x\},&m<0 .
\end{cases}
\end{aligned}
$$
竖直线由第二坐标参数化，仍有下限拓扑。故负斜率直线离散，其余直线都有下限拓扑。

> [!note]- Remark
> $S$ 自身可分，因为每个非空基本开集都含有理数。若它可度量，以有理点为球心、有理正数为半径的球就构成可数基，与本页的基数下界矛盾。

## 应用和例子

- 下限直线的平方说明[[24 Lindelöf 性的可数交判据与极大扩张的障碍|Lindelöf 性的可数交判据与极大扩张的障碍]]中的可数交族未必有极大扩张。
- 下限直线虽不可度量，仍可在每个基本开集中选择通常闭区间来证明[[48 下限直线与实直线各类乘积的 Baire 性|下限直线与实直线各类乘积的 Baire 性]]。

---
[[22 Lindelöf 空间与紧空间的乘积|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[24 Lindelöf 性的可数交判据与极大扩张的障碍|下一页]]
