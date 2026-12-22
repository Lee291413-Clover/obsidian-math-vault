---
tags:
- math
- 实分析
- 类型/引理
- 细讲
顺序: 97
出处: 实分析.docx
原稿段: 547–550
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
原稿定位: ["原稿第 547 段"]
---

## lemma

Fatou´s Lemma:if $\{f_{n}\}\subset L^{+}$ ,then $\int\underline{\lim}f_{n}\le\underline{\lim}\int f_{n}\le\overline{\lim}\int f_{n}\le\int\overline{\lim}f_{n}$

> [!note]- Remark
> 只假设 $f_n\ge0$，可直接推出第一个不等式。中间的不等式来自数列的上下极限。最后一个不等式一般不成立，若再有共同的可积上界 $g$ 就成立，见下文的反例与推导。

## 直观理解

逐点取下极限保留的是“从某一步之后始终能守住的高度”。这种高度天然可以由一列单调递增的下界函数逼近，于是问题又回到了单调收敛定理。

例如一列积分恒为 $1$ 的指示函数不断向右平移，对每个固定点而言最终什么都不剩，极限积分为 $0$ 而积分的下极限为 $1$。Fatou 引理允许质量在取极限时丢失，但排除了取下极限后反而“凭空多出积分”的可能。

## proof

**Step 1**

$j\ge k\ge1\Rightarrow\mathop{\inf}\limits_{n\ge k}f_{n}\le f_{j}$ ,hence $\int\mathop{\inf}\limits_{n\ge k}f_{n}\le\int f_{j}\Rightarrow\int\mathop{\inf}\limits_{n\ge k}f_{n}\le\mathop{\inf}\limits_{j\ge k}\int f_{j}$ ,let $k\to\infty$

> [!note]- Remark
> 先固定 $k$：左端 $\int\inf_{n\ge k}f_n$ 与 $j$ 无关，且对一切 $j\ge k$ 都不超过 $\int f_j$，因此可以对右端关于 $j\ge k$ 取下确界。

**Step 2**

$$
\mathop{\lim}\limits_{k\to\infty}\int\mathop{\inf}\limits_{n\ge k}f_{n}\mathop{=}\limits^{\mathrm{MCT}}\int\mathop{\lim}\limits_{k\to\infty}\mathop{\inf}\limits_{n\ge k}f_{n}\le\mathop{\lim}\limits_{k\to\infty}\mathop{\inf}\limits_{j\ge k}\int f_{j}
$$

> [!note]- Remark
> 随着 $k$ 增大，取下确界的集合不断缩小，故非负可测函数列 $u_k=\inf_{n\ge k}f_n$ 逐点单调递增至 $\liminf_n f_n$，正好满足[[27 单调收敛定理|单调收敛定理]]的条件。

### 上极限为什么要另加条件

**Step 1**　**仅假设 $f_n\ge 0$ 时的反例。** 在 $(\mathbb R,m)$ 上取 $f_n=n\mathbf 1_{(0,1/n)}\in L^+$，对每个 $x\in\mathbb R$ 当 $n>1/x$（或 $x\le 0$）时恒有 $f_n(x)=0$，于是

$$
\limsup_{n\to\infty} f_n(x)\equiv 0 \implies \int\limsup_{n\to\infty} f_n = 0 < 1 = \limsup_{n\to\infty}\int f_n.
$$

因此最右端的不等式 $\limsup\int f_n\le\int\limsup f_n$ 一般不成立。

**Step 2**　**补充可积控制条件 $0\le f_n\le g$（$\int g<\infty$）后的证明。** 因 $\int g<\infty$，集合 $N=\{g=\infty\}$ 满足 $\mu(N)=0$；在 $X\setminus N$ 上非负函数列 $g-f_n\ge 0$ 良定义。对其应用刚证得的 Fatou 引理：

$$
\begin{aligned}
\int g - \int\limsup_{n\to\infty} f_n
&= \int\liminf_{n\to\infty}(g-f_n) \\
&\le \liminf_{n\to\infty}\int(g-f_n)
= \int g - \limsup_{n\to\infty}\int f_n.
\end{aligned}
$$

由于 $\int g<\infty$，两边同时消去有限项 $\int g$ 并移项即得

$$
\limsup_{n\to\infty}\int f_n \le \int\limsup_{n\to\infty} f_n.
$$

（另证：令 $v_k=\sup_{n\ge k}f_n$，则 $v_k\downarrow\limsup_n f_n$ 且首项满足 $\int v_1\le\int g<\infty$，直接应用[[35 非负函数列的递减收敛定理|非负函数列的递减收敛定理]]亦可得到同一结论。）

## 证明的直观思路

我们已经会处理递增列的极限与积分交换。原序列 $\{f_n\}$ 可能来回振荡，为此对每个 $k$ 取从第 $k$ 项起的逐点下确界 $u_k=\inf_{n\ge k}f_n$：它既是尾部每一项的共同下界，又随 $k$ 单调递增，其极限恰好就是 $\liminf_n f_n$。

## 复盘

整个引理的不等号其实诞生在第一步：$\int\inf_{n\ge k}f_n$ 允许在不同点各自选取最低值再积分，而 $\inf_{n\ge k}\int f_n$ 则必须先对单个完整函数积分、再在总积分中选最小值，前者自然不会大于后者。例如取 $f_1=\mathbf1_{[0,1/2]}$、$f_2=\mathbf1_{(1/2,1]}$，两者各自积分都是 $1/2$，但逐点最小值恒为零，积分也是 $0$。

## 推广

### 向两边推广

取 $f_n=\mathbf1_{E_n}$ 即得到[[24 集合极限的测度不等式|集合极限的测度不等式]]。若函数列允许取负值，只要存在共同可积下界 $-g$，也可先向上平移 $g$ 恢复非负性再套用本引理，见[[48 有可积下界的 Fatou 引理|有可积下界的 Fatou 引理]]。

## 其它视角

### 由有界收敛推出 Fatou 不等式

令 $h=\liminf f_n$，其中 $f_n\ge0$。若已用 Egorov 定理独立证明有限测度集上的有界收敛，可以先取满足 $0\le s\le h$ 的可积简单函数。其非零集测度有限，并且
$$
0\le f_n\wedge s\le s,\qquad
\liminf_n(f_n\wedge s)=s.
$$
由于上极限也不超过 $s$，这里实际有逐点收敛。因此
$$
\int s=\lim_n\int(f_n\wedge s)\le\liminf_n\int f_n.
$$
在 $\sigma$ 有限空间中，取有限测度集 $X_k\uparrow X$，先对 $h\chi_{X_k}$ 的所有简单下界取上确界，再令 $k\to\infty$ 即可。最后一步也可直接对每个简单下界逐层用测度的下连续性。若不假设 $\sigma$ 有限，原来的尾部下确界证法仍然适用。

## 高阶/现代视角

### 积分泛函的下半连续性

把非负可测函数看成变量，令 $I(f)=\int f\,d\mu$。若 $f_n\to f$ 几乎处处，Fatou 引理正是
$$
I(f)\le\liminf_n I(f_n).
$$
为什么这个方向对求最小值有用？假设在一族允许的函数中，$a=\inf I$ 有限，选 $I(f_n)\to a$。若能另行证明某个子列几乎处处收敛于仍然合格的 $f$，便有
$$
a\le I(f)\le\liminf_k I(f_{n_k})=a.
$$
所以最小值在 $f$ 处达到。这里有两个独立的问题，怎样找到收敛子列，以及取极限后目标值会不会变大。下半连续性解决了后者。

在[[24 Ky Fan 距离与依测度收敛|Ky Fan 度量]]描述的依测度收敛下，这个不等式同样成立。若右端有限，先选积分趋于下极限的子列，再由[[17 Riesz 子列定理|Riesz 子列定理]]抽取几乎处处收敛的子列。次序不能颠倒，任抽一列的积分未必趋于原来的下极限。比如在 $(0,1)$ 上 $f_n=n\chi_{(0,1/n)}$ 依测度趋零而积分恒为 $1$，可见这里确实只有下半连续性。

## 可提炼出的技术和思想

[[上下包络与单侧逼近]]能由目标中的不等号反推出应选哪一个尾部。想找一个对所有 $n\ge k$ 都有效、积分又尽可能大的下界，就取 $g_k=\inf_{n\ge k}f_n$。若要的是上极限的上界，应先找可积的共同上界 $v$，再对 $v-f_n$ 做同一件事，见[[非负化与双侧估计]]。

## 应用和例子

### 有共同可积上界时仍可能严格不等

在 $[0,1]$ 上令 $f_{2n-1}=\chi_{[0,1/2]}$，$f_{2n}=\chi_{(1/2,1]}$。这里 $0\le f_n\le1$，每个点上却都有一列函数值为零的子列。因此
$$
\int_0^1\liminf_n f_n\,dm=0
<\frac12=\liminf_n\int_0^1 f_n\,dm.
$$
即使没有尖峰集中，也没有质量向无穷远移动，逐点振荡仍足以产生严格不等式。

在[[18 平方可积全纯函数的内点估计与完备性|平方可积全纯函数空间的完备性]]中，先由内点估计得到逐点极限 $f$。固定 $n$，对 $|f_m-f_n|^2$ 用 Fatou 引理，将 Cauchy 列的均方误差界传到 $f$ 与 $f_n$ 之间，全程无需一个支配整列的可积函数。

---
[[32 测度核与迭代积分|上一页]]　·　[[实分析导读|实分析目录]]　·　[[34 逐点极限下积分损失的典型反例|下一页]]
