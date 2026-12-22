---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 347
出处: 实分析.docx
原稿段: 1531–1551
同一原稿另引: 1507–1512
aliases: 
  - "51 Ascoli3从逐点紧性到函数族的相对紧性"
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

Arzela-Ascoli Theorem:def点态像集 $\forall a\in X$ , $F_{a}=\{f(a):f\in F\}$

Version3:a: $(X,\tau)$ , $(Y,d)$ ,紧开拓扑+ $F\subset C(X,Y)$ 等度连续+ $\overline{F_{a}}$ 紧 $\Rightarrow$ $\overline{F}$ 紧

## 直观理解

### 这个版本多解决了什么

定义域不要求局部紧，也不要求能写成可数个紧集的并。此时没有现成的紧耗尽可供逐层抽子列，所求结论也直接表述为紧性。

## proof

**Step 1**

let $\mathcal{G}=\overline{F}=\operatorname{cl}_{Y^{X}}(F)$ , $\forall a\in X$ def $C_{a}=\overline{F_{a}}$ is compact, $\Rightarrow\prod\limits_{a\in X} C_{a}$ is compact

$Y^{X}\supset\prod\limits_{a\in X} C_{a}$ := $\{g:\forall a\in X,g(a)\in C_{a}\}$ , $F\subset\prod\limits_{a\in X} F_{a}$ $\Rightarrow$ $\mathcal{G}\subset \operatorname{cl}(\prod\limits_{a\in X} F_{a})\mathop{=}\limits^{\text{积拓扑下}}\prod\limits_{a\in X} \operatorname{cl}(F_{a})$

thus $\mathcal{G}\subset\prod\limits_{a\in X} C_{a}$ is compact in $Y^{X}$

> [!note]- Remark
> 取闭包的环境是 $Y^X$，此时还没有证明新函数连续。每个 $C_a$ 闭，故 $\prod C_a$ 在积拓扑中闭。它包含 $F$，因而包含 $\mathcal G$。而 $\mathcal G$ 是该紧乘积中的闭子集。

> [!note]- Remark
> (remark:函数空间与乘积空间自然等同,积拓扑=点开拓扑)
>
> give $Y^{X}$ the product topology, $Y$ is a metric space $\Rightarrow$ $Y$ is T2 $\Rightarrow$ $Y^{X}$ is T2
>
> $C(X,Y)$ with紧开拓扑is not a subspace of $Y^{X}$
>
> 原稿的 “is not a subspace” 是说 $C(X,Y)$ 上给定的紧开拓扑一般不同于积拓扑在它上面诱导的子空间拓扑。作为集合当然有 $C(X,Y)\subseteq Y^X$。

**Step 2**

let $x_{0}\in X$ ,by equicontinuous, $U_{x_{0}}$ with $d(f(U_{x_{0}}),f(x_{0}))<\frac{1}{3}\varepsilon$ for $f\in F$

for $g\in\mathcal{G}$ and $x\in U_{x_{0}}$ ,def open 

$$
V_{x}=\{h\in Y^{X}:d(h(x),g(x))<\frac{1}{3}\varepsilon,d(h(x_{0}),g(x_{0}))<\frac{1}{3}\varepsilon\}
$$

$$
\begin{aligned}&g\in\mathcal{G}\Rightarrow\forall neighborhoodU_{g}\cap F\ne\varnothing\\&\quad \Rightarrow\exists f\in F\cap V_{x}\end{aligned}
$$

$$
\begin{aligned}&d(g(x),g(x_{0}\,))\le d(g(x),f(x))\\&\quad +d(f(x),f(x_{0}\,))+d(f(x_{0}\,),g(x_{0}\,))<\varepsilon\end{aligned}
$$

$\Rightarrow$ $\mathcal{G}$ 等度连续

> [!note]- Remark
> 为什么只逼近两个点？这一行只需估计 $d(g(x),g(x_0))$。对这两个点同时提要求正是积拓扑允许的有限次取值条件。虽然后选的 $f$ 随 $g,x$ 而变，先选的 $U$ 始终不变。故 $\mathcal G$ 等度连续，特别地 $\mathcal G\subset C(X,Y)$。

**Step 3**

$\forall g\in\mathcal{G}$ ,compact $C\subseteq X$ , 

$$
B_{C}(g,\varepsilon)=\{h\in C(X,Y):\sup_{x\in C}\,d(h(x),g(x))<\varepsilon\}
$$

$\exists$ pointwise basis $B$ such that $B\cap\mathcal{G}\subseteq B_{C}(g,\varepsilon)\cap\mathcal{G}$ ,by equicontinuity of $\mathcal{G}$ , $\forall x\in C$ $\exists U_{x}$

such that $\forall g\in\mathcal{G}$ , $d(h(U_{x}),h(x))<\frac{\varepsilon}{3}$ , $C$ is compact $\Rightarrow\exists\bigcup\limits_{1}^{n} U_{x_{j}}\supset C$ ( $x_{j}\in C$ )and

$d(h(U_{x_{j}}),h(x_{j}))<\frac{\varepsilon}{3}$ for $\forall x_{j}$ .def 

$$
B=\{h\in Y^{X}:d(h(x_{j}),g(x_{j}))<\frac{\varepsilon}{3}，j=1\ldots n\}
$$

choose $h\in B\cap\mathcal{G}$ , $x\in C$ , $\exists j$ such that $x\in U_{j}$ ,then

$$
\begin{aligned}&d(h(x),g(x))\le d(h(x),h(x_{j}\,))\\&\quad +d(h(x_{j}\,),g(x_{j}\,))+d(g(x_{j}\,),g(x))<\varepsilon\text{,}\end{aligned}
$$

hence

$$
\begin{aligned}&h\in B_{C}(g,\varepsilon)\Rightarrow B_{C}(g,\varepsilon)\cap\mathcal{G}\subseteq B\cap\mathcal{G}\\&\quad \Rightarrow B_{C}(g,\varepsilon)\cap\mathcal{G}=B\cap\mathcal{G}\end{aligned}
$$

( $\mathcal{G}$ 上点开拓扑=紧开拓扑)

> [!note]- Remark
> 邻域 $U_x$ 上的估计对每个 $h\in\mathcal G$ 同时成立。由 $h\in B\cap\mathcal G$ 推得 $\rho_C(h,g)<\varepsilon$，这里距离在 $C$ 上能取到最大值。故最后的包含应为
>
> $$
> B\cap\mathcal G\subseteq B_C(g,\varepsilon)\cap\mathcal G.
> $$
>
> 只须每个紧致收敛邻域都包含某个逐点邻域，两个具体的集合无须相等。反向的拓扑包含由单点紧自动成立。

![[实分析08-51 Ascoli 定理中的有限采样.svg]]

**Step 4**

$C(X,Y)\supseteq\mathcal{G}\supseteq F$ , $\mathcal{G}$ is compact in点开拓扑by step1,点开拓扑=紧开拓扑by step3,

thus $\mathcal{G}$ is compact in紧开拓扑

> [!note]- Remark
> $\mathcal G$ 在紧开拓扑下紧，而紧开拓扑是 Hausdorff 的，故 $\mathcal G$ 在紧开拓扑下必为闭集。它包含 $F$ 在紧开拓扑下的闭包，因此该闭包作为紧集的闭子集也紧；结合第三步，实际上这两个闭包相等。

## 证明的直观思路

任意多个紧空间的乘积仍紧，先借[[48 Tychonoff 乘积定理|Tychonoff 乘积定理]]取得逐点拓扑下的紧集。接着要解决两个关键问题：闭包中新增的函数是否依然连续？逐点拓扑下的紧性又如何传递到更细的紧开拓扑？这两步都依赖于等度连续性。

## 复盘

**同一个等度连续条件，为什么用了两次？** Step 2 在固定的 $x_0$ 附近先选定一个对全体函数都有效的邻域 $U$，再用两点取值把这种控制传递给闭包；Step 3 则在已知整个闭包都等度连续的前提下，把任意紧集约化为有限个取样点。第一处保证了闭包中每个函数的连续性，第二处则使函数族的紧性从点开拓扑传递到了紧开拓扑。

**与第一版有什么共同之处？** 在[[52 紧定义域上 Ascoli 定理的有限 ε-网证法|紧定义域 Ascoli 定理的有限 ε-网证法]]中，有限次取值用于把函数族划分为有限组；在这里，同样的取值估计证明了两种拓扑在 $\mathcal G$ 上重合，从而一旦在积拓扑下获得紧性，紧开拓扑下的紧性便随之成立。

---
[[53 紧耗尽与局部一致收敛子列|上一页]]　·　[[实分析导读|实分析目录]]　·　[[55 紧开拓扑下相对紧的必要条件|下一页]]
