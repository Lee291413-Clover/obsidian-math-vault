---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 239
出处: 实分析.docx
原稿段: 1132–1137
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

The Maximal Theorem: $\exists C>0$ ,such that for $\forall f\in L^{1}$ , $\forall\alpha>0$

$$
m(\{x:Hf(x)>\alpha\})=m(Hf^{-1}(\alpha,\infty))\le\frac{C}{\alpha}\int|f|
$$

## 直观理解

在固定半径上估计球平均并不困难，但极大函数允许每个点各自选取最有利的半径，这使得覆盖超标区域的球族会产生大量重叠。

若球 $B$ 上的绝对值平均超过 $\alpha$，则该球内的积分至少满足 $\int_B |f| > \alpha m(B)$。如果把所有这样的球直接相加，重叠区域上的积分会被重复计算；但只要能从中选出一族两两不交的球，同时使它们的总测度仍占整个超标集合的固定比例，就可以把互不重叠的积分加起来，从而用 $\|f\|_1$ 控制整个超标集合的测度。

## proof

**Step 1**

let $E_{\alpha}=\{x:Hf(x)>\alpha\}$ , $\forall x\in E_{\alpha}$ , $\exists r_{x}>0$ such that $A_{r_{x}}|f|(x)>\alpha$

> [!note]- Remark
> 由于上确界严格大于 $\alpha$，必然存在某个半径 $r_x>0$ 使该处的平均也严格超过 $\alpha$；这里并不要求上确界被某个球取到。

**Step 2**

use $B(r_{x},x)$ cover $E_{\alpha}$ ,if $m(E_{\alpha})>c$ ,then $\exists x_{1}...x_{k}\in E_{\alpha}$ such that $B_{j}\mathop{=}\limits^{\mathrm{note}}B(r_{x_{j}},x_{j})$ are disjoint

and $\sum\limits_{1}^{k} m(B_{j})>3^{-n}c$ ,then 

$$
c<3^{n}\sum\limits_{1}^{k} m(B_{j})\mathop{\le}\limits^{\mathrm{definition}}\frac{3^{n}}{\alpha}\int_{B_{j}}|f|\le\frac{3^{n}}{\alpha}\int|f|\text{,}
$$

let $c\to m(E_{\alpha})$

> [!note]- Remark
> 原稿中对 $B_j$ 的积分前漏写了求和号。因为各 $B_j$ 两两不交，完整的估计链应为
>
> $$
> c<3^n\sum_jm(B_j)\le\frac{3^n}\alpha\sum_j\int_{B_j}|f|\le\frac{3^n}\alpha\|f\|_1.
> $$

**Step 3**

so $m(E_{\alpha})\le\frac{3^{n}}{\alpha}\int|f|$

> [!note]- Remark
> 不等式右端与 $c$ 无关，因此令 $c\uparrow m(E_\alpha)$（当 $m(E_\alpha)=\infty$ 时对任意有限 $c$ 亦成立，从而排除了无穷的可能）即得 $m(E_\alpha)$ 也不超过该上界；当 $m(E_\alpha)=0$ 时结论显然成立。

## 证明的直观思路

对每个满足 $Hf(x)>\alpha$ 的点，先取一个使平均超过 $\alpha$ 的球来覆盖它；再利用[[22 三倍球覆盖引理|三倍球覆盖引理]]从这族球中挑出有限个两两不交的球，使其总测度至少占目标下界 $c$ 的 $3^{-n}$ 倍。随后用各自球内的积分控制每个球的测度，并利用两两不交性将积分相加，即可由 $\|f\|_1$ 得到上界。

## 复盘

### 弱型估计能控制什么

这类对分布函数 $m(\{Hf>\alpha\})$ 的估计称为弱型 $(1,1)$ 估计，它只能控制每个水平以上的集合测度，并不能推出 $Hf\in L^1$。例如在一维情形取 $f=\mathbf1_{(0,1)}$，对任意 $x>1$ 选取半径 $r=x$ 时，球 $B(x,x)=(0,2x)$ 恰好包含整个 $(0,1)$，于是 $Hf(x)\ge 1/(2x)$，其在无穷远处的积分发散。

从层饼表示来看，弱型 $(1,1)$ 估计只保证 $\sup_{\alpha>0}\alpha\,m(\{Hf>\alpha\})\le 3^n\|f\|_1$，而 $1/\alpha$ 在 $(0,\infty)$ 上既在 $0$ 附近又在 $\infty$ 附近不可积，因此无法直接积分还原出 $L^1$ 范数的有限界。

## 高阶/现代视角

### 从弱型不等式到强型不等式

已知 $m\{Hf>\alpha\}\le C\|f\|_1/\alpha$，直接对 $\alpha$ 积分会发散。若 $f\in L^p(\mathbb R^n)$，$1<p<\infty$，可以先问一个更具体的问题，函数值很小的部分能使平均值超过 $\alpha$ 吗？

**Step 1**　对每个 $\alpha>0$ 分别写成
$$
|f|=u_\alpha+v_\alpha,\qquad
u_\alpha=|f|\chi_{\{|f|>\alpha/2\}},\qquad
0\le v_\alpha\le\alpha/2.
$$
因为 $u_\alpha\le(2/\alpha)^{p-1}|f|^p$，故 $u_\alpha$ 可积。又 $Hv_\alpha\le\alpha/2$，所以
$$
m\{Hf>\alpha\}\le m\{Hu_\alpha>\alpha/2\}
\le\frac{2C}{\alpha}\int_{\{|f|>\alpha/2\}}|f(x)|\,dx.
$$

**Step 2**　这次高值部分随 $\alpha$ 改变。用[[14 纵标集的可测性与分层积分公式|分层积分公式]]再交换两个非负积分，可得
$$
\begin{aligned}
\|Hf\|_p^p
&=p\int_0^\infty\alpha^{p-1}m\{Hf>\alpha\}\,d\alpha\\
&\le 2Cp\int_{\mathbb R^n}|f(x)|
\left(\int_0^{2|f(x)|}\alpha^{p-2}\,d\alpha\right)dx\\
&=\frac{2^pCp}{p-1}\|f\|_p^p.
\end{aligned}
$$
因此 $H$ 在 $L^p$ 上有界，称为强型 $(p,p)$ 估计。当 $p=1$ 时，内层积分恰好在零点发散。正文中 $\chi_{(0,1)}$ 的例子说明，这个端点确实不能补入。

## 可提炼出的技术和思想

极大函数中的上确界未必能取到，但 $Hf(x)>\alpha$ 已足以选出一个平均值大于 $\alpha$ 的球。由[[不交子族与放大覆盖]]，只要将所选不交球上的不等式相加，就有
$$
\alpha\sum_jm(B_j)\le\sum_j\int_{B_j}|f|\le\|f\|_1.
$$
放大后的球只负责覆盖。若在放大后的球上求和，最后一个不等式便失去了依据。

[[按水平截断与分布函数积分]]中，高度 $\alpha$ 决定了哪些函数值值得继续估计。只有 $|f|>\alpha/2$ 的部分需要用弱型不等式，所以换序后每个点只涉及 $0<\alpha<2|f(x)|$。

---
[[03 Hardy–Littlewood 极大函数|上一页]]　·　[[实分析导读|实分析目录]]　·　[[05 非中心 Hardy–Littlewood 极大函数与弱型估计|下一页]]
