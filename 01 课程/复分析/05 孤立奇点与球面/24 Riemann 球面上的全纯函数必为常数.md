---
tags:
- math
- 复分析
- 类型/推论
顺序: 139
出处: 复分析.docx
原稿段: 491–494
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## proposition

Variant of Liouville’s Theorem:any analytic $f:\overline{\mathbb{C}}\to\mathbb{C}$ is constant

## proof

**Step 1**

consider $\overline{\mathbb{C}}\cong S^{2}$ is compact, $|f|:\overline{\mathbb{C}}\to\mathbb{R}_{+}$ reaches its maximum on $\overline{\mathbb{C}}$ ,then it is constant

if analytic by the Maximum Principle

> [!note]- Remark
> 若最大值在有限点处取到，直接在复平面上应用[[10 最大模原理|最大模原理]]即得局部恒定；若在 $\infty$ 处取到，则改用局部坐标 $w=1/z$，此时 $\hat f(w)=f(1/w)$ 在 $w=0$ 处取到最大模，同样局部恒定。最后由恒等定理与球面的连通性，推出 $f$ 在整个球面上为常数。

这里要求函数值是有限复数。例如球面到自身的恒等映射当然非常数，但它在无穷远处取值 $\infty$，不属于本命题的范围。

> [!note]- Remark
> 也可以先在有限平面应用 Liouville 定理，最后从连续性确定无穷远点的值。
>
> $$
> M=\max_{z\in\widehat{\mathbb C}}|f(z)|<\infty\quad\Longrightarrow\quad |f(z)|\le M\ (z\in\mathbb C)\quad\Longrightarrow\quad f|_{\mathbb C}\equiv c,\quad f(\infty)=c.
> $$

## 证明的直观思路

球面的紧性保证了 $|f|$ 必能取到最大值；又因球面没有边界，无论最大值点是有限点还是无穷远点，都可以在对应的局部坐标图中视作开集的内点。

## 复盘

紧性排除了模无界的可能，无边界保证最大值一定在某张坐标图内部取得，连通性再把局部常值延及整个球面。若允许函数取值为 $\infty$，恒等映射就是非常值的球面自映射。

---
[[23 连通区域上亚纯函数的域结构|上一页]]　·　[[复分析导读|复分析目录]]　·　[[25 整函数为多项式的无穷远奇点判据|下一页]]
