---
tags:
- math
- 实分析
- 类型/引理
- 细讲
顺序: 87
出处: 实分析.docx
原稿段: 547–550
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
原稿定位: ["原稿第 547 段"]
---

## 命题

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
> 随着 $k$ 增大，取下确界的集合不断缩小，故非负可测函数列 $u_k=\inf_{n\ge k}f_n$ 逐点单调递增至 $\liminf_n f_n$，正好满足[[26 单调收敛定理|单调收敛定理]]的条件。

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

（另证：令 $v_k=\sup_{n\ge k}f_n$，则 $v_k\downarrow\limsup_n f_n$ 且首项满足 $\int v_1\le\int g<\infty$，直接应用[[32 非负函数列的递减收敛定理|非负函数列的递减收敛定理]]亦可得到同一结论。）

## 证明的直观思路

我们已经会处理递增列的极限与积分交换。原序列 $\{f_n\}$ 可能来回振荡，为此对每个 $k$ 取从第 $k$ 项起的逐点下确界 $u_k=\inf_{n\ge k}f_n$：它既是尾部每一项的共同下界，又随 $k$ 单调递增，其极限恰好就是 $\liminf_n f_n$。

## 复盘

整个引理的不等号其实诞生在第一步：$\int\inf_{n\ge k}f_n$ 允许在不同点各自选取最低值再积分，而 $\inf_{n\ge k}\int f_n$ 则必须先对单个完整函数积分、再在总积分中选最小值，前者自然不会大于后者。例如取 $f_1=\mathbf1_{[0,1/2]}$、$f_2=\mathbf1_{(1/2,1]}$，两者各自积分都是 $1/2$，但逐点最小值恒为零，积分也是 $0$。

## 推广

### 向两边推广

取 $f_n=\mathbf1_{E_n}$ 即得到[[22 集合极限的测度不等式|集合极限的测度不等式]]。若函数列允许取负值，只要存在共同可积下界 $-g$，也可先向上平移 $g$ 恢复非负性再套用本引理，见[[43 有可积下界的 Fatou 引理|有可积下界的 Fatou 引理]]。

---
[[29 密度产生的新测度|上一页]]　·　[[实分析导读|实分析目录]]　·　[[31 逐点极限下积分损失的典型反例|下一页]]
