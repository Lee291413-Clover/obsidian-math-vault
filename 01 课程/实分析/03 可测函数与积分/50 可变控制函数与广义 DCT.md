---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 114
出处: 实分析.docx
原稿段: 623–628
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
原稿定位: ["原稿第 626 段"]
---

## theorem

**Theorem(generalized DCT):**  $f_{n},g_{n},f,g\in L^{1}$ , $f_{n}\mathop{\to}\limits^{a.e.}f$ , $g_{n}\mathop{\to}\limits^{a.e.}g$

$|f_{n}|\le g_{n}$ , $\int g_{n}\to\int g$ ,then $\int f_{n}\to\int f$

## 直观理解

### 它比通常的控制收敛定理多允许了什么

例如在 $(0,1)$ 上令 $f_n=g_n=n\mathbf1_{(1/(n+1),1/n)}$，两者均逐点趋于零，且 $\int g_n=1/(n+1)\to 0$。由于各峰落在互不相交的区间上，任何固定的控制函数若要同时包住所有 $f_n$，其积分至少为发散级数 $\sum_n 1/(n+1)$，因此标准 DCT 无法套用，而本定理依然有效（参见[[53 L1 收敛无共同控制函数的反例|L1 收敛无共同控制函数的反例]]）。

## proof

**Step 1**

$$
\begin{aligned}&\int(g+f)\le\underline{\lim}\int(g_{n}+f_{n})\\&\quad =\int g+\underline{\lim}\int f_{n}\Rightarrow\int f\le\underline{\lim}\int f_{n}\end{aligned}
$$

> [!note]- Remark
> 先考虑实值情形。因 $g_n+f_n\ge 0$，可应用[[33 Fatou 引理|Fatou 引理]]；又因 $\int g_n$ 收敛到有限极限 $\int g$，可以直接从下极限中拆出。

**Step 2**

$$
\int(g-f)\le\int g-\underline{\lim}\int f_{n}\Rightarrow\int f\ge\underline{\lim}\int f_{n}
$$

> [!note]- Remark
> 反方向对 $g_n-f_n\ge 0$ 应用同一引理，负号会将下极限翻转为上极限：
>
> $$
> \begin{aligned}&\int(g-f)\le\liminf_n\int(g_n-f_n)\\&\quad =\int g-\limsup_n\int f_n.\end{aligned}
> $$

**Step 3**

hence $\int f=\underline{\lim}\int f_{n}$

> [!note]- Remark
> 由于 $\int g<\infty$，将两步不等式中的 $\int g$ 消去即得
>
> $$
> \limsup_n\int f_n\le\int f\le\liminf_n\int f_n,
> $$
>
> 从而 $\int f_n\to\int f$。对于复值函数，其实部与虚部的绝对值均不超过 $g_n$，分别套用实值结论即可。

## 证明的直观思路

回看[[49 控制收敛定理|控制收敛定理]]的证明：固定的控制函数 $g$ 的作用，不过是在 Fatou 不等式两端留下相同的有限项 $\int g$ 以便消去。将其换成随 $n$ 变化的 $g_n$ 后，只要满足 $\int g_n\to\int g<\infty$，这一消去步骤依然成立，因此仍可对 $g_n+f_n$ 与 $g_n-f_n$ 分别应用 Fatou 引理。

## 复盘

第二式右端应为上极限而非下极限，因为 $\inf_{j\ge k}(-a_j)=-\sup_{j\ge k}a_j$；若两边都写成下极限，便只确定了 $\liminf\int f_n=\int f$，尚不足以推出整列收敛。

此外，条件 $\int g_n\to\int g$ 不能放宽为 $\sup_n\int g_n<\infty$：取 $f_n=g_n=n\mathbf1_{(0,1/n)}$，函数逐点趋于零而积分恒为 $1$，可见仅限制总积分有界仍无法阻止积分在极限中丢失。

## 推广

### 更强的结论

> [!tip]- 更直接的加强 · 复值也有 L1 收敛
> 令 $h_n=g_n+g-|f_n-f|$；由 $|f_n|\le g_n$ 与 $|f|\le g$ 知 $h_n\ge 0$ 且几乎处处收敛于 $2g$。应用 Fatou 引理得 $2\int g\le 2\int g-\limsup_n\|f_n-f\|_1$，故 $\|f_n-f\|_1\to 0$。这一做法不仅把正负两个方向合并成一次估计，还直接适用于复值情形。

从另一个角度看，先对非负列 $g_n,g$ 应用[[37 非负列总积分收敛推局部积分收敛|Scheffé 引理]]即可得 $\|g_n-g\|_1\to 0$。这说明可变控制函数虽然允许峰的位置和形状随 $n$ 移动，但在积分意义下它们仍必须收拢到同一个 $g$。

## 可提炼出的技术和思想

把固定控制函数换成变化的上界时，[[非负化与双侧估计]]仍可用于范数。取 $e_n=|f_n-f|$，利用 $g_n+g-e_n\ge0$ 得
$$
2\int g\le\liminf_n\int(g_n+g-e_n)=2\int g-\limsup_n\int e_n.
$$
因此其实还有 $L^1$ 收敛。能写最后这个等号，靠的是 $\int g_n$ 有已知的有限极限。

---
[[49 控制收敛定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[51 依测度收敛版的控制收敛定理|下一页]]
