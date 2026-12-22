---
tags:
  - math
  - 拓扑
  - 类型/引理
  - 细讲
顺序: 8
---

## lemma

以下四个原理等价。

1. [[03 选择公理、非空积与满射的右逆|选择公理]]成立。
2. 每个集合都能良序化。
3. 每个偏序集都有极大链，即按包含关系不能再扩大的全序子集。
4. **Zorn 引理**。非空偏序集 $P$ 中若每条链都有上界，则存在极大元 $m$，即 $m\le x\Rightarrow x=m$。

## 证明

**Step 1**

设选择公理成立，取 $X$ 上非空子集的选择函数 $c$。令 $\mathcal T$ 为所有满足下式的良序子集（连同其序关系），包括空集。
$$
t=c(X\setminus T_{<t})\qquad(t\in T).
$$
由[[07 良序集的比较与首个不可数序数|良序集比较定理]]，任意两者中有一个与另一个的某个初段序同构，记同构为 $\phi:T\to S'\subseteq S$。若 $t$ 为首个分歧点，则
$$
S_{<\phi(t)}=\phi(T_{<t})=T_{<t}
\ \Longrightarrow\ \phi(t)=c(X\setminus T_{<t})=t,
$$
矛盾。故任意两者按初段延伸可比。

**Step 2**

将各良序及其序关系分别取并，记为 $U$。每个 $T\in\mathcal T$ 都是 $U$ 的初段，故
$$
\begin{aligned}
B\subseteq U,\quad B\cap T\ne\varnothing
&\ \Longrightarrow\ \min B=\min(B\cap T),\\
t\in T&\ \Longrightarrow\ U_{<t}=T_{<t},\quad t=c(X\setminus U_{<t}).
\end{aligned}
$$
故 $U\in\mathcal T$。若 $U\ne X$，在末端添上 $c(X\setminus U)$ 仍属于 $\mathcal T$，与 $U$ 为全族之并矛盾。故 $X$ 可良序化。

**Step 3**

在偏序集 $(P,\le)$ 上另取良序 $\triangleleft$，用[[06 良序集上的超限归纳与递归|超限递归]]选链 $L$。记 $L_{<p}=\{q\in L:q\triangleleft p\}$，规定
$$
p\in L\quad\Longleftrightarrow\quad
\forall q\in L_{<p},\quad p\le q\ \text{或}\ q\le p .
$$
故 $L$ 两两可比，而任意 $p\notin L$ 都与某个 $q\in L_{<p}$ 不可比，$L$ 极大。若每条链有上界，取 $L$ 的上界 $m$。若有 $p>m$，
$$
\forall q\in L,\ q\le m<p
\quad\Longrightarrow\quad L\subsetneq L\cup\{p\}\ \text{且后者为链},
$$
矛盾。所以 $m$ 是极大元。

> [!note]- Remark
> $\triangleleft$ 决定先考察哪个点，$\le$ 决定两个点能否同属一条链。若用新选的良序来判断可比性，所有点都会被选进来。

**Step 4**

反用 Zorn 引理。对非空集合组成的族 $\mathcal A$，将部分选择函数按图像包含排序，空函数也在其中。对任一链 $\mathcal C$，
$$
u=\bigcup_{s\in\mathcal C}s,\qquad
\operatorname{dom}u=\bigcup_{s\in\mathcal C}\operatorname{dom}s,\qquad
u|_{\operatorname{dom}s}=s\quad(s\in\mathcal C).
$$
链中任意两个函数在公共定义域上一致，故 $u$ 是部分选择函数，且为上界。取极大元 $s_*$。若 $A\in\mathcal A\setminus\operatorname{dom}s_*$，任取 $a\in A$，则
$$
s_*\subsetneq s_*\cup\{(A,a)\},
$$
与极大性矛盾。故 $\operatorname{dom}s_*=\mathcal A$。

## 证明的直观思路

每次只添一个对象，做完可数多次以后仍可能有遗漏。良序法允许在任意初段后继续选择。Zorn 引理则把这个过程浓缩成一个检查条件，即沿任意一条链积累起来的选择能否同时保留。

## 复盘

极大元可以有许多个，未必有一个比所有元素都大。例如按包含排序的线性无关集，极大元就是一组基。

## 补充

**基数的可比性。** 将 $A,B$ 分别良序化，比较序型便得到至少一个方向的单射。若两个方向均有单射，则由 [[05 Schröder–Bernstein 定理与连续统的基数|Schröder–Bernstein 定理]] 知 $|A|=|B|$。若只有一个方向可行，就得到严格不等式。真初段本身未必有更小的基数，例如在正整数列之后添一个末元，原初段和整个集合仍然都是可数无限集。

**无限集合的有限次幂。** 设 $\kappa$ 是无限基数，用具有这个势的最小序数表示它。若存在 $|\kappa\times\kappa|>\kappa$，取最小的反例。将有序对按
$$
(\alpha,\beta)\longmapsto(\max(\alpha,\beta),\alpha,\beta)
$$
的字典序良序化。设 $\gamma=\max(\alpha,\beta)$。因为 $\kappa$ 是无限初始序数，$\gamma+1$ 的势小于 $\kappa$。这里无限序数添一点不增大势，只须把前面的自然数顺移一位。每个真初段都包含在某个 $(\gamma+1)^2$ 内，按最小反例的选取，其势小于 $\kappa$。若上述良序的序型大于 $\kappa$，就会有序型为 $\kappa$ 的真初段，矛盾。故 $|\kappa^2|=\kappa$，继而每个正整数次幂以及可数多个这样的集合之并仍有势 $\kappa$。

## 可提炼出的技术和思想

**有限特征。** 若 $\varnothing\in\mathcal F\subseteq\mathcal P(S)$，且 $B\in\mathcal F$ 当且仅当 $B$ 的每个有限子集都属于 $\mathcal F$，则对任意非空链 $\mathcal L\subseteq\mathcal F$，
$$
D\subseteq\bigcup\mathcal L,\quad D\text{ 有限}
\implies \exists L\in\mathcal L,\ D\subseteq L
\implies D\in\mathcal F.
$$
所以 $\bigcup\mathcal L\in\mathcal F$，可用 Zorn 引理。线性无关性、两两可比性和[[48 Tychonoff 乘积定理|有限交性质]]都有这个特点。极大线性无关集必张成全空间，否则加进张成空间外的一个向量仍线性无关。

[[有限特征与极大扩张|有限特征与极大扩张]]还有一个用法。若某个新对象不能加入，只须找有限多个旧对象就能证明这一点。把这份有限的理由具体写出来，在超滤子里得到补集，在向量空间里得到线性表示。

## 应用和例子

### 平面偏序中极大链的区间与端点

在 $\mathbb R^2$ 上规定严格偏序
$$
(x,y)\prec(u,v)\iff x<u\quad\text{且}\quad y\le v .
$$
极大链恰为非空区间 $D$ 上非减函数 $f$ 的图像。若左端点有限，须有 $\inf_D f=-\infty$。若右端点有限，须有 $\sup_D f=+\infty$。

**Step 1**

链在每个横坐标至多有一点，故可写成非减函数的图像。对 $t\notin D$，添入 $(t,s)$ 后仍为链当且仅当
$$
\sup_{x\in D,\ x<t}f(x)\le s\le\inf_{x\in D,\ x>t}f(x).
$$
空集的上、下确界分别约定为 $-\infty,+\infty$。若 $a<t<b$ 且 $a,b\in D$，则
$$
f(a)\le\sup_{x<t}f(x)\le\inf_{x>t}f(x)\le f(b).
$$
此时总能添点，故极大链的定义域为区间。

**Step 2**

区间外的 $t$ 只可能在一侧。由上式，
$$
\begin{aligned}
t<x\ (\forall x\in D)&\quad\Longrightarrow\quad s\le\inf_D f,\\
t>x\ (\forall x\in D)&\quad\Longrightarrow\quad s\ge\sup_D f .
\end{aligned}
$$
有限左端点处恰在 $f$ 下无界时无法再向左添点，有限右端点处同理。由单调性，对应的单侧极限分别为 $-\infty,+\infty$，端点自身也不在 $D$ 内。这样区间内外均无可添之点，反向也成立。

> [!note]- Remark
> $y=x^3$ 与 $y=2$ 在整条实轴上都是极大链，$y=x^2$ 在负半轴递减，因而整幅图像不是链。$y=-1/x$ 在 $(-\infty,0)$ 上递增，趋近 $0$ 时无上界，所以极大链也可以只投影到半条实轴上。

---
[[07 良序集的比较与首个不可数序数|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[09 拓扑的三条公理|下一页]]
