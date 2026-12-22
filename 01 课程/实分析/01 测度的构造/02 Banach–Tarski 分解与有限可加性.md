---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 2
出处: 实分析.docx
原稿段: 16–19
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

如果将条件1的可数无穷改成有限也无法消除矛盾,事实上Banach和Tarski证明了:

$n\ge3$ , $\mathbb{R}^{n}$ 中的任意有界开集 $U$ , $V$ ,for $J=\{1...k\}$

$\exists$ 两列集合 $\mathop{\sqcup}\limits_{j\in J} A_{j}=U$ , $\mathop{\sqcup}\limits_{j\in J} B_{j}=V$ , $A_{j}\cong B_{j}$

> [!note]- Remark
> 这里 $U,V$ 都要非空。$A_j\cong B_j$ 表示某个刚体等距变换能将 $A_j$ 搬到 $B_j$，不预设这些小块可测。

## 直观理解

### 这个结论为什么和测度有关

把 $U$ 取成一个球，$V$ 取成它的两个互不相交的平移副本之并。定理表明，原球可以分成有限块，每块只经刚体运动就能拼出两个与原球同样大的球。若每一块都可测，总体积在整个过程中理应保持不变，由此产生的矛盾说明这些分块不可能全是 Lebesgue 可测集。

## proof

原稿直接引用了等分解定理，下面将其证明拆成群论构造与几何实现两步，所需的两个具体旋转及其无关系验证见[[03 三维旋转中的两个自由生成元|三维旋转中的两个自由生成元]]。

**Step 1**　**用四种首字母容纳两份。** 设 $G=\langle a,b\rangle$ 为两旋转 $a,b$ 生成的自由群，其元素可唯一写成字母 $a,a^{-1},b,b^{-1}$ 的约化词（相邻逆元已消去，空词记为 $e$）。记 $W(c)$ 为首字母为 $c$ 的约化词集，则 $G$ 按首字母分解，并满足两套并列拆分：

$$
\begin{aligned}
G &= \{e\}\sqcup W(a)\sqcup W(a^{-1})\sqcup W(b)\sqcup W(b^{-1}), \\
G &= W(a)\sqcup aW(a^{-1}) = W(b)\sqcup bW(b^{-1}).
\end{aligned}
$$

例如 $aW(a^{-1})$ 恰好由全部不以 $a$ 开头的约化词组成：左乘 $a$ 消去开头的 $a^{-1}$ 后不会再以 $a$ 开头，反之在任意不以 $a$ 开头的词前补 $a^{-1}$ 即落入 $W(a^{-1})$。于是令第一份与第二份 $G$ 分别按以下分块左乘映射进入 $G$ 的两个不交部分：

$$
\begin{aligned}
\Phi_1(g)&=\begin{cases} g, & g\in W(a), \\ a^{-1}g, & g\in aW(a^{-1}), \end{cases}
\qquad \Phi_1(G)=W(a)\sqcup W(a^{-1}), \\[4pt]
\Phi_2(g)&=\begin{cases} g, & g\in W(b), \\ b^{-1}g, & g\in bW(b^{-1}), \end{cases}
\qquad \Phi_2(G)=W(b)\sqcup W(b^{-1}).
\end{aligned}
$$

两像集满足 $\Phi_1(G)\cap\Phi_2(G)=\varnothing$，因此仅用恒等变换、$a^{-1}$、$b^{-1}$ 三种左乘，就把两份 $G$ 分块单射进了同一份 $G$。

**Step 2**　**把词变成球面上的点。** 每个非恒等三维旋转在单位球面 $S^2$ 上恰有两个不动点，而 $G$ 可数，记所有非恒等元的不动点之并为 $D$：

$$
D=\bigcup_{g\in G\setminus\{e\}}\{x\in S^2: gx=x\},\qquad |D|\le\aleph_0.
$$

由共轭关系验证 $D$ 在 $G$ 作用下不变，从而 $G$ 限制在 $S^2\setminus D$ 上是自由作用：

$$
gx=x\implies (hgh^{-1})(hx)=hx\quad(\forall\,h\in G),\qquad g\cdot D=D.
$$

利用选择公理，从 $S^2\setminus D$ 的每条 $G$-轨道中各取一个代表元组成集合 $M$，则每个点可唯一表为 $gx$（$g\in G,\,x\in M$）：

$$
S^2\setminus D=\bigsqcup_{g\in G} gM.
$$

在每条轨道 $Gx$ 上同步执行 Step 1 的分块映射（即对 $W(c)M$ 施加对应旋转），虽然轨道不可数，但所用刚体变换仍只有 $e,a^{-1},b^{-1}$ 三种，于是两份 $S^2\setminus D$ 可分块等距单射入一份 $S^2\setminus D$。

**Step 3**　**把遗漏的点放回去。** 选一条不穿过 $D$ 的过球心轴，绕该轴旋转角 $\rho$ 使 $D$ 的各次像两两不交。记被排除的角度集合为 $\Theta_{\text{bad}}$：

$$
\Theta_{\text{bad}}=\bigcup_{x,y\in D}\bigcup_{m\ge1}\{\rho\in[0,2\pi):\rho^m x=y\}.
$$

对固定的 $x,y\in D$ 与 $m\ge1$，满足 $\rho^m x=y$ 的角度至多有限个，故 $\Theta_{\text{bad}}$ 至多可数，必存在 $\rho\notin\Theta_{\text{bad}}$ 使得 $\{\rho^m D\}_{m\ge0}$ 两两不交。令 $L=\bigcup_{m\ge0}\rho^m D$，定义分块等距双射 $\psi:S^2\to S^2\setminus D$：

$$
\psi(x)=\begin{cases}
\rho x, & x\in L, \\
x, & x\in S^2\setminus L,
\end{cases}
\qquad \psi(L)=\bigcup_{m\ge1}\rho^m D=L\setminus D.
$$

**Step 4**　**从球面到开球。** 对去心开球 $B^\circ=B(0,r)\setminus\{0\}$，在所有半径 $t\in(0,r)$ 上同步施加同一种分块旋转，即可将两份 $B^\circ$ 分块等距单射入一份 $B^\circ$。为补回球心 $0$，在 $B(0,r)$ 内取一条经过 $0$ 的圆周 $\Gamma$，绕 $\Gamma$ 的圆心作旋转 $\tau$，转角与 $2\pi$ 之比为无理数，令

$$
O=\{\tau^m(0):m\ge0\},\qquad \varphi(x)=\begin{cases}
\tau(x), & x\in O, \\
x, & x\in B(0,r)\setminus O.
\end{cases}
$$

因转角无理，轨道 $O$ 中各点互不重合，故 $\varphi:B(0,r)\to B^\circ$ 是仅用两块的分块等距双射。合并以上步骤，两份 $B(0,r)$ 可分块等距单射入一份 $B(0,r)$。

**Step 5**　**推广到任意有界开集。** 当 $n\ge3$ 时，在 $V$ 内取三维开球与其余 $n-3$ 个坐标小开区间的乘积块 $P=B_3(x_0,r)\times I_4\times\cdots\times I_n\subseteq V$，在前三个坐标上用 Step 4、其余坐标取恒等映射，即得 $2$ 份 $P$ 分块等距单射入 $1$ 份 $P$；有限次迭代即得任意 $N$ 份 $P$ 可分块等距单射入 $1$ 份 $P$。因 $U$ 有界且 $\overline U$ 紧，存在有限个平移副本覆盖 $U$：

$$
U\subseteq \bigcup_{k=1}^{N}(P+v_k),\qquad U_1=U\cap(P+v_1),\quad U_k=(U\cap(P+v_k))\setminus\bigcup_{i<k}U_i.
$$

将每个 $U_k$ 先平移 $-v_k$ 落入第 $k$ 份 $P$，再经上述 $N\to 1$ 的分块等距单射映入 $P\subseteq V$，便得全局分块等距单射 $f:U\to V$。互换 $U,V$ 的角色，同理得另一方向的分块等距单射 $g:V\to U$。

**Step 6**　**由两边的单射拼出双射。** 仿照 Cantor–Bernstein 定理，由 $f:U\to V$ 与 $g:V\to U$ 构造轨道集：

$$
C_0=U\setminus g(V),\qquad C=\bigcup_{m=0}^{\infty}(g\circ f)^m(C_0).
$$

易验 $C$ 与 $U\setminus C$ 满足不动分解，从而可逐块拼接出双射 $h:U\to V$：

$$
\begin{aligned}
C &= C_0\sqcup g(f(C)), & U\setminus C &= g(V)\setminus g(f(C))=g\bigl(V\setminus f(C)\bigr), \\[4pt]
h(x) &= \begin{cases}
f(x), & x\in C, \\
g^{-1}(x), & x\in U\setminus C,
\end{cases}
& h(U) &= f(C)\sqcup\bigl(V\setminus f(C)\bigr)=V.
\end{aligned}
$$

由于 $f$ 与 $g$ 各自只在有限个子块上分别等于某个刚体等距变换，将它们的定义域分别限制到 $C$ 与 $U\setminus C$ 后，分块总数仍有限。由此即得 $U=\bigsqcup_{j\in J}A_j$、$V=\bigsqcup_{j\in J}B_j$ 且 $A_j\cong B_j$，定理得证。

## 证明的直观思路

[[01 Vitali 集与长度的边界|Vitali 集与长度的边界]]依赖可数次平移，而这里需要用有限种变换把两份副本装进同一个集合。关键在于找到两个旋转，使不同的约化旋转序列永远对应不同的变换；这样就能按首字母对所有序列分类，仅凭有限种首字母便足以完成分割。

## 复盘

可数次操作其实并未真正消失：第三步把可数个点集并成 $L$，第六步也用到了可数并。关键在于对 $L$ 中所有点只施加**同一个**旋转，最终需要相加的分块总数仍然有限。这里的“有限”约束的是刚体变换的种类，而没有限制每一块内部的集合结构可以有多复杂。

## 补充

### 推论

假设存在非负、有限可加且全等不变的体积 $\mu$，满足单位半开立方体体积为 $1$。取一个有界开球 $U$ 包住该单位立方体，由单调性与有限个单位立方体的覆盖可推得 $1\le\mu(U)<\infty$。再取 $V$ 为两个不交的 $U$ 的平移副本之并：一方面有限可加性与平移不变性推出 $\mu(V)=2\mu(U)$，另一方面等分解又表明 $\mu(V)=\sum_j\mu(B_j)=\sum_j\mu(A_j)=\mu(U)$，与 $1\le\mu(U)<\infty$ 矛盾。

---
[[01 Vitali 集与长度的边界|上一页]]　·　[[实分析导读|实分析目录]]　·　[[03 三维旋转中的两个自由生成元|下一页]]
