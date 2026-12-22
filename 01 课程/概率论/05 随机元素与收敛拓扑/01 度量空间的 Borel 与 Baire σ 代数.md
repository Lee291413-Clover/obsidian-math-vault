---
tags:
- math
- 概率论
- 类型/命题
- 细讲
顺序: 46
出处: 概率论.docx
原稿段: 168–171
原稿链接: "[概率论.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%A6%82%E7%8E%87%E8%AE%BA.docx)"
---

## 命题

1.metric space: Borel $\sigma$ -AL=Baire $\sigma$ -AL(使 $C(S,\mathbb{R})$ 为可测空间的最小 $\sigma$ -AL)

$\mathcal{B}(S)$ := $\sigma(\tau_{S})$ , $\mathcal{B}a(S)$ := $\sigma(f^{-1}(\tau_{\mathbb{R}}))=\sigma(f^{-1}((0,+\infty)))$ , $\mathcal{B}(S)\mathop{=}\limits^{\mathrm{metric}}\mathcal{B}a(S)$ ,because

这里 Baire $\sigma$ 代数的定义应对所有连续实函数 $f:S\to\mathbb R$ 取生成族，即使所有这些函数都可测的最小 $\sigma$ 代数。只取正值集也够用，因为 $f-a$、$a-f$ 仍连续。

## proof

**Step 1**

$\forall U\in\tau_{S}$ , $F:=S\setminus U$ , $\exists f_{u}(x)=d(x,F)$ 

$$
\Rightarrow f_{u}(x)=\left\{\begin{aligned}&0,x\in F\\&(0,+\infty),x\in U\end{aligned}\right.
$$

> [!note]- Remark
> 当 $F\ne\varnothing$ 时，由三角不等式有 $|d(x,F)-d(y,F)|\le d(x,y)$，故 $f_U$ 甚至 $1$-Lipschitz 连续；若 $x\in U$，则存在 $r>0$ 使开球 $B(x,r)\subseteq U$，从而 $d(x,F)\ge r>0$。至于 $U=S$（即 $F=\varnothing$）的平凡情形，直接取常函数 $f_S\equiv 1$ 即可。

**Step 2**

$$
U=f_{u}{}^{-1}((0,+\infty))\in\mathcal{B}a(S)\Rightarrow\mathcal{B}(S)\subseteq\mathcal{B}a(S)\text{,}
$$

and $\mathcal{B}a(S)\subseteq\mathcal{B}(S)$ is trivial

> [!note]- Remark
> 每个连续实函数天然都是 Borel 可测的，因此反向包含 $\mathcal B a(S)\subseteq\mathcal B(S)$ 始终成立。整段证明不依赖可分性，仅用到[[50 距离函数与度量拓扑|距离函数与度量拓扑]]的基本性质。

## 证明的直观思路

要让任意开集 $U$ 都能被某个连续实函数识别出来，只需构造到其补闭集 $F=S\setminus U$ 的距离函数 $d(\cdot,F)$：闭集上的点距离恰为 $0$，而开集内的点因存在正半径开球，距离严格为正。

## 复盘

距离函数把闭集写成一个连续实函数的零点集。这样每个开集只需一个函数来描述，避免了将任意多个开球的并误当作可数并。遇到空的补集时，全空间本来就可测。

## 注意

### 与 Baire 空间的区别

本页讨论的 Baire $\sigma$ 代数是与连续函数相伴的一族可测集，而[[44 Baire 空间的两种等价定义|Baire 空间的两种等价定义]]刻画的是稠密开集的可数交是否依然稠密，两者并无蕴含关系。例如赋予通常距离的有理数空间 $\mathbb Q$ 依然满足 $\mathcal B(\mathbb Q)=\mathcal B a(\mathbb Q)$，但它并不是 Baire 空间。

---
[[10 Hewitt–Savage 零一律|上一页]]　·　[[概率论导读|概率论目录]]　·　[[02 随机元素与距离的可测性|下一页]]
