---
tags:
- math
- 实分析
- 类型/反例
- 细讲
顺序: 27
出处: 实分析.docx
原稿段: 86–99
---

**Proposition:**  Lebesgue Outer Measure 

$$
m^{*}(A)=\inf\{\sum\limits_{1}^{\infty}(b_{i}-a_{i}):A\subset\bigcup_{1}^{\infty}(a_{i},b_{i})\}
$$

不满足 $m^{*}(A\sqcup B)=m^{*}(A)+m^{*}(B)$

## 直观理解

原稿把 Vitali 集的不同平移副本比作混在一起的“沙子和盐”：点与点之间确实互不重合，但任何一套开区间覆盖都难免同时罩住多种副本。要把这个直觉落实为严格反例，就得证明分开覆盖的总长度确实严格大于合并覆盖。

## 证明思路

构造可数多个互不相交且外测度相同的平移副本，使它们的并既盖住单位区间 $[0,1]$，又完全包含在长度为 $3$ 的区间 $[-1,2]$ 内。前者借助可数次可加性迫使每份外测度为正，后者则在有限可加的反设下迫使每份外测度为零，从而导出矛盾。

## Proof:

**Step 1**

def Vitali set $V:=\{[x]:x\in[0,1]/\sim,\sim:x-y\in\mathbb{Q}\}$

let $r_{k}\in[-1,1]\cap\mathbb{Q}$ , $V_{k}:=V+r_{k}$

so $V_{i}\cap V_{j}=\varnothing$ for $i\ne j$ , $[0,1]\subset\bigcup_{1}^{\infty} V_{k}\subset[-1,2]$

> [!note]- Remark
> 这里的 $V$ 是从每个等价类中各选一个实数构成的代表集，详见[[01 Vitali 集与长度的边界|Vitali 集与长度的边界]]。若 $v+r_i=w+r_j$，则 $v-w=r_j-r_i\in\mathbb Q$，从而 $v$ 与 $w$ 同类，必有 $v=w$，进而 $i=j$。

**Step 2**

由 $m^{*}$ 的平移不变性, $m^{*}(V_{k})=m^{*}(V)$

$$
m^{*}([0,1])\subset m^{*}(\bigcup_{1}^{\infty} V_{k})\subset m^{*}([-1,2])
$$

$$
1\le\sum\limits_{1}^{\infty} m^{*}(V_{k})\le3
$$

> [!note]- Remark
> 第 92 段两侧数值间应为 $\le$ 而非 $\subset$。此外，上界 $3$ 约束的是并集的外测度，并不能直接约束各项外测度之和；正确的两条估计应写为
>
> $$
> \begin{aligned}&1\le m^*\left(\bigcup_kV_k\right)\le3,\qquad\\&\quad m^*\left(\bigcup_kV_k\right)\le\sum_km^*(V_k).\end{aligned}
> $$

**Step 3**

$$
Nm^{*}(V)=m^{*}(\bigcup_{1}^{N} V_{k})\le m^{*}(\bigcup_{1}^{\infty} V_{k})\le3
$$

$m^{*}(V)\le\frac{3}{N}\to0$ ,so $m^{*}(V)=0$ , $\Rightarrow1\le0=\sum\limits_{1}^{\infty} m^{*}(V_{k})\le3$ ,矛盾

> [!note]- Remark
> 这里反设 $m^*$ 满足有限可加性：对每个有限的 $N$ 均可取等号，由此推得 $m^*(V)=0$；再结合可数次可加不等式便得 $1\le0$，矛盾已经出现。

**Remark:**  $m^{*}$ 的定义是用开区间覆盖取inf,但Vitali集调用选择公理构造出了像沙子和盐一样

交错粘在一起的 $V_{k}$ ,无法被开集分离,导致每个覆盖都会产生交集,从而没有最优覆盖使

$V_{i}\cup V_{j}$ 的最优覆盖能拆分成 $V_{i}$ 的最优覆盖和 $V_{j}$ 的最优覆盖

## 怎样判断原稿的直觉够不够

两个集合即便没有公共点，覆盖它们时也未必能把长度分开计算。不过需要注意，无法用不交开集分离并不足以推出外测度不可加：例如 $[0,1]$ 内的有理数集与无理数集彼此稠密、无法用不交开集隔开，但它们的外测度分别为 $0$ 和 $1$，相加仍然等于 $1$。真正决定能否相加的判据，是任意测试集被切开时外测度是否保持可加，见[[28 Carathéodory 可测性|Carathéodory 可测性]]。

更准确地说，问题出在分开覆盖所能达到的**下确界之和**严格大于合并覆盖的下确界；即便所谓“最优覆盖”根本不存在，这两个下确界依然可以直接比较。

---
[[26 外测度与覆盖代价|上一页]]　·　[[实分析导读|实分析目录]]　·　[[28 Carathéodory 可测性|下一页]]　·　[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)
