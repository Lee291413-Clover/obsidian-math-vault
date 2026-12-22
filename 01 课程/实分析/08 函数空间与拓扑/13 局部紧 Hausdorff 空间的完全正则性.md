---
tags:
- math
- 实分析
- 类型/推论
- 细讲
顺序: 306
出处: 实分析.docx
原稿段: 1373–1376
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Corollary:** LCH is T3.5

完全正则要求能以连续实函数分离点与不含它的闭集。若 $X$ 局部紧 Hausdorff，$F$ 闭且 $x\notin F$，则有连续 $g:X\to[0,1]$ 使 $g(x)=1,\ g|_F=0$。连同 $T_1$，常记作 $T_{3\frac12}$。

## proof

**Step 1**

(1)given $x$ and closed set $F\not\ni x$ ,let $U=X-F$ , $\{x\}=K$ then use Urysohn Lemma

> [!note]- Remark
> 在[[12 局部紧空间的截断函数|局部紧空间的截断函数]]中取 $K=\{x\}$，$U=X\setminus F$。由 $\operatorname{supp}g\subset U$ 得 $g|_F=0$。

**Step 2**

(2)one-point compactify $X\to X^{*}$ , $X^{*}$ is T4 $\Rightarrow X^{*}$ is T3.5 $\Rightarrow X$ is T3.5

> [!note]- Remark
> 当 $X$ 非紧时作[[76 单点紧化|单点紧化]]。注意 $F$ 虽在 $X$ 中闭，在 $X^*$ 中却未必闭（例如 $\mathbb R$ 中的 $[0,\infty)$ 逼近无穷远点 $\infty$），因此应改取 $F\cup\{\infty\}$，其补集 $X\setminus F$ 在 $X^*$ 中开，故 $F\cup\{\infty\}$ 在 $X^*$ 中闭；在正规空间 $X^*$ 中分离 $\{x\}$ 与 $F\cup\{\infty\}$ 后限制回 $X$ 即可。若 $X$ 本身已紧，则直接应用[[06 紧 Hausdorff 空间的正规性|紧 Hausdorff 空间的正规性]]。

> [!note]- Remark
> 这是利用紧支集截断函数的做法，它还要求支集紧。
>
> $$
> x\in X\setminus F,\qquad 0\le g\le1,\quad g(x)=1,\quad\operatorname{supp}g\subseteq X\setminus F\quad\Longrightarrow\quad g|_F=0.
> $$

## 证明的直观思路

两条路径都将问题化归为分离两个闭集：第一条先缩小到紧邻域内分离，第二条则扩大到单点紧化空间中分离；区别在于，第一条构造出的分离函数在远处恒为零。

## 复盘

### 两个证明得到的函数有何不同

第二条路径若只要求 $g(\infty)=0$，得到的函数只是在无穷远处消失（例如 $\mathbb R$ 上的 $1/(1+x^2)$ 满足这一性质，却处处非零）；若希望函数具有紧支集，则须使其在 $\infty$ 的某个完整邻域上恒为零，参见[[16 紧支撑与无穷远消失|紧支撑与无穷远消失]]。

---
[[12 局部紧空间的截断函数|上一页]]　·　[[实分析导读|实分析目录]]　·　[[14 紧集连续函数的紧支集延拓|下一页]]
