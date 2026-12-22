---
tags:
- math
- 实分析
- 类型/引理
- 细讲
顺序: 112
出处: 实分析.docx
原稿段: 612–615
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## lemma

**Proposition:** Fatou’s Lemma(向下version): $g\in L^{+}\cap L^{1}$ ,measurable $f_{n}\ge-g$

then $\int\underline{\lim}f_{n}\le\underline{\lim}\int f_{n}$

## 直观理解

一旦允许函数取负值，负部就可能集中在越来越小的集合上并在逐点极限中消失，从而破坏原本的 Fatou 不等式。共同的可积下界 $-g$ 限制了负部积分的规模；而正部仍不受统一控制，因此得到的依然是单向不等式。

## proof

**Step 1**

def $h_{n}=f_{n}+g\ge0$ , 

$$
\begin{aligned}&\int\underline{\lim}h_{n}\le\underline{\lim}\int h_{n}\\&\quad \Rightarrow\int\underline{\lim}f_{n}+\int g\le\underline{\lim}\int f_{n}+\int g\end{aligned}
$$

> [!note]- Remark
> 令 $h_n=f_n+g\ge 0$，并忽略使 $g=\infty$ 或 $f_n<-g$ 的公共零测集。由于 $g$ 几乎处处有限，故有 $\liminf_n h_n=\liminf_n f_n+g$；又因 $f_n^-\le g$ 且 $(\liminf_n f_n)^-\le g$，各函数的负部积分皆有限，从而所有积分都有定义。
>
> 对非负列 $\{h_n\}$ 应用标准 Fatou 引理，再从不等式两边消去有限数 $\int g$ 即得结论。

## 证明的直观思路

把每个函数都向上平移同一个 $g$，构造出非负函数列以套用标准 Fatou 引理；由于 $\int g<\infty$，最后可将两边公共的平移积分消去。

## 复盘

可积下界的价值在于平移以后所有项同时非负，且平移量的积分是一个可消去的有限常数。若下界依赖 $n$，还须另行比较这些下界的积分与极限。

## 补充

### 把方向反过来

相应地，若 $f_n\le g$ 且 $g\in L^+\cap L^1$，对 $g-f_n$ 重复上述论证（或直接对 $-f_n$ 应用刚证得的结论并利用 $\liminf(-f_n)=-\limsup f_n$），便得反向不等式 $\limsup_n\int f_n\le\int\limsup_n f_n$。若缺少共同可积下界，取 $f_n=-n\mathbf1_{(0,1/n)}$ 就会推出 $0\le -1$ 的矛盾。

将上下两侧的控制合在一起，便直接得到[[49 控制收敛定理|控制收敛定理]]的证明。

---
[[47 L1 收敛的含义|上一页]]　·　[[实分析导读|实分析目录]]　·　[[49 控制收敛定理|下一页]]
