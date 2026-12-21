---
tags:
- math
- 复分析
- 类型/推论
顺序: 103
出处: 复分析.docx
原稿段: 491–494
---

Variant of Liouville’s Theorem:any analytic $f:\overline{\mathbb{C}}\to\mathbb{C}$ is constant

## 证明思路

球面的紧性保证了 $|f|$ 必能取到最大值；又因球面没有边界，无论最大值点是有限点还是无穷远点，都可以在对应的局部坐标图中视作开集的内点。

## Proof:

**Step 1**

consider $\overline{\mathbb{C}}\cong S^{2}$ is compact, $|f|:\overline{\mathbb{C}}\to\mathbb{R}_{+}$ reaches its maximum on $\overline{\mathbb{C}}$ ,then it is constant

if analytic by the Maximum Principle

> [!note]- Remark
> 若最大值在有限点处取到，直接在复平面上应用[[08 最大模原理|最大模原理]]即得局部恒定；若在 $\infty$ 处取到，则改用局部坐标 $w=1/z$，此时 $\hat f(w)=f(1/w)$ 在 $w=0$ 处取到最大模，同样局部恒定。最后由恒等定理与球面的连通性，推出 $f$ 在整个球面上为常数。

这里要求函数值是有限复数。例如球面到自身的恒等映射当然非常数，但它在无穷远处取值 $\infty$，不属于本命题的范围。

---
[[22 连通区域上亚纯函数的域结构|上一页]]　·　[[复分析导读|复分析目录]]　·　[[24 整函数为多项式的无穷远奇点判据|下一页]]　·　[复分析.docx](file:///C:/Users/djh/Desktop/%E5%A4%8D%E5%88%86%E6%9E%90.docx)
