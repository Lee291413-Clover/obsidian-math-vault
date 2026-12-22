---
tags:
- math
- 拓扑
- 类型/引理
- 细讲
顺序: 179
出处: 拓扑.docx
原稿段: 306–313
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## lemma

Urysohn引理:X是正规空间,AB是无交闭集, $\exists$ 连续 $f:X\to[a,b]$ , $f(A)=\{a\}$ , $f(B)=\{b\}$

## 直观理解

在 $\mathbb R$ 中分离 $(-\infty,0]$ 与 $[1,\infty)$ 时，可直接写出 $g(x)=\max(0,\min(x,1))$；但一般正规空间没有现成的距离公式可用，因此只能仅凭开集与闭包作分层构造。

## proof

**Step 1**

按照这样构造: $p<q\Rightarrow\overline{U_{P}}\subset U_{q}$ ,由正规性 $\exists r$ 使得 $p<r<q\Rightarrow\overline{U_{P}}\subset U_{r}\subset\overline{U_{r}}\subset U_{q}$

$A\subset U_{0},U_{1}=X-B$ , $U$ 是开集,指标集 $P=\{1,0,\frac{1}{2},\frac{1}{3},\frac{2}{3}...\}=\mathbb{Q}\cap[0,1]$ ,将定义扩充到 $\mathbb{Q}$

> [!note]- Remark
> 正规性指任意两个不交闭集都有不交的开邻域。若 $F$ 闭、$G$ 开且 $F\subseteq G$，对 $F$ 与 $X\setminus G$ 取这样的开邻域 $U,V$，则
> $$
> F\subseteq U\subseteq\overline U\subseteq X\setminus V\subseteq G.
> $$
> 这就是插入每个新开集时所需的缩小性质。若 $A$ 或 $B$ 为空，相应的条件应理解为函数在该集合上恒取指定值，空集的像仍为空集。
>
> 先由正规性取开集 $U_0$ 满足 $A\subseteq U_0\subseteq\overline U_0\subseteq U_1=X\setminus B$。此后按 $P$ 的枚举顺序依次取出新下标 $r$，在**此前已构造的有限个指标**中找紧邻它的最大下界 $p$ 与最小上界 $q$（$p<r<q$），再对闭集 $\overline U_p$ 与开集 $U_q$ 应用正规性插入中间开集 $U_r$。注意这里并非要在全体有理数中找相邻两数。

**Step 2**

$U_{p}=\varnothing$ p<0; $U_{p}=X$ p>1然后定义 $g(x)=\inf\{p|x\in U_{p}\}$ , $g(x)$ 是连续的,因为

> [!note]- Remark
> 为所有 $p>1$ 规定 $U_p=X$，可保证集合 $\{p:x\in U_p\}$ 非空，从而下确界良定义。对 $x\in A$，因 $x\in U_0$ 且 $p<0$ 时 $U_p=\varnothing$，故 $g(x)=0$；对 $x\in B$，因 $x\notin U_1$（从而不在任何 $p\le 1$ 的 $U_p$ 中）但属于一切 $p>1$ 的 $U_p$，故 $g(x)=1$。

**Step 3**

$(p\in P)$ , $g^{-1}((c,d))=\bigcup\limits_{p\le d} U_{p}-\overline{\bigcup\limits_{p\le c} U_{p}}$ , $g^{-1}([0,c))=\bigcup\limits_{p\le c} U_{p}$ , $g^{-1}((d,1])=X-\overline{\bigcup\limits_{p\le d} U_{p}}$

> [!note]- Remark　勘误 · 开射线的原像
> 检验严格不等式时，指标同样要取严格不等，才能留出有理数间隙。正确的两式为
>
> $$
> \begin{aligned}&\{g<t\}=\bigcup_{p<t}U_p,\qquad \{g>t\}\\&\quad =\bigcup_{p>t}(X\setminus\overline U_p)\quad(p\in\mathbb Q).\end{aligned}
> $$
>
> 第一式直接由下确界定义得出。对于第二式：若 $g(x)>t$，任取有理数 $t<p<q<g(x)$，则 $x\notin U_q$，由 $\overline U_p\subseteq U_q$ 知 $x\notin\overline U_p$；反之，若存在 $p>t$ 使 $x\notin\overline U_p$，则 $x$ 不属于任何指标小于或等于 $p$ 的 $U_s$，从而 $g(x)\ge p>t$。两类开射线的原像均为开集，连续性得证。

![[拓扑04-15 两个有理数怎样给出一个开邻域.svg]]

**Step 4**

$g^{-1}(r)=\bigcap\limits_{p>r} U_{p}-\bigcup\limits_{q<r} U_{q}$ , $p,q\in P$ . 令 $f(x)=g(x)(b-a)+a$ ,则 $f:X\to[a,b]$

> [!note]- Remark
> 这里 $\bigcap_{p>r} U_p$ 表示 $g\le r$，减去 $\bigcup_{q<r}U_q$ 表示去掉 $g<r$。端点 $r=1$ 处若只用 $P$，空交按 $X$ 理解。

## 证明的直观思路

**怎样从闭集分离想到构造连续函数？** 逆向来看，若连续函数 $g$ 已经存在，下水平集 $\{g<p\}$ 随参数 $p$ 递增，且对任意 $p<q$ 有 $\overline{\{g<p\}}\subseteq\{g\le p\}\subseteq\{g<q\}$。原稿正是倒过来，先按这种严格嵌套关系逐层造出一族以有理数为指标的开集，再由这族开集反推出函数值。

![[Urysohn 引理中的嵌套开集.svg]]

图中虚线表示新插入的中间层 $U_{2/5}$，夹在 $U_{1/3}$ 与 $U_{1/2}$ 之间：它既要包含内层的闭包，又要让自身的闭包仍留在外层之内。示意图仅反映包含关系，并不假定这些开集具有光滑边界。

## 复盘

对单调递增的开集族取「首次进入时刻」的下确界，天然容易证明 $\{g<t\}$ 为开集；真正的难点在于证明 $\{g>t\}$ 也开。仅知 $x\notin U_p$ 只是一个闭条件，未必能为 $x$ 找到避开 $U_p$ 的开邻域；在 $t$ 与 $g(x)$ 之间特意插入两个有理数 $p<q$，借助 $\overline U_p\subseteq U_q$ 由 $x\notin U_q$ 推出 $x\in X\setminus\overline U_p$，才真正获得了开邻域。这正是嵌套条件要求 $\overline U_p\subseteq U_q$ 而非仅仅 $U_p\subseteq U_q$ 的关键所在。

## 应用和例子

**练习**

若 $t\in\mathbb Q\cap(0,1)$，为什么不能把 $\bigcup_{p<t}U_p$ 写成 $\bigcup_{p\le t}U_p$？

> [!question]- 提示
> 在离散三点空间中构造一族嵌套开集，令第三点恰好从指标 $t$ 起才进入。

> [!tip]- 答案
> 取离散空间 $X=\{a,b,z\}$，令 $0\le p<t$ 时 $U_p=\{a\}$，$t\le p\le1$ 时 $U_p=\{a,z\}$。所有闭包包含关系均满足，但此时 $g(z)=t$ 而 $z\in U_t$，若将并集范围放宽为 $p\le t$，就会把满足 $g(z)=t$ 的点 $z$ 误收进 $\{g<t\}$。

---
[[02 完全正则空间|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[04 正规空间与缩小闭集的邻域|下一页]]
