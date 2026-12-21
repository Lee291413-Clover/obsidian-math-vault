---
tags:
- math
- 复分析
- 类型/定义
顺序: 97
出处: 复分析.docx
原稿段: 454–457
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

**Definition:** the topology of $\tau_{\overline{\mathbb{C}}}$ , $D\in\tau_{\overline{\mathbb{C}}}$ iff the following conditions are satisfied

(a) $D\cap\mathbb{C}\in\,\tau_{\mathbb{C}}$

(b)if $\infty\in D$ ,then $\exists R>0$ with $D\supset\{z\in\mathbb{C}:|z|>R\}$

## 无穷远的邻域长什么样

向复平面添入一个无穷远点 $\infty$ 得到 $\widehat{\mathbb C}$。子集 $U\subset\widehat{\mathbb C}$ 称为开集，当且仅当 $U\cap\mathbb C$ 在复平面中开，且当 $\infty\in U$ 时存在 $R>0$ 使

$$
\{\infty\}\cup\{z:|z|>R\}\subset U.
$$

换言之，点列趋于 $\infty$ 只需模长趋于 $+\infty$，而不必固定发散的方向；例如 $n$、$-n$ 与 $ne^{in}$ 在球面上都收敛于同一个点 $\infty$。

这正是复平面的[[49 单点紧化|单点紧化]]。对 $\widehat{\mathbb C}$ 的任意开覆盖，任取其中一个含 $\infty$ 的开集，它便已覆盖某个闭圆盘的外部；剩余的闭圆盘由紧性只需有限个开集覆盖，故整个球面紧致。借助球极投影，可将 $\infty$ 几何地视为球面的北极。

---
[[16 平面开集上的亚纯函数|上一页]]　·　[[复分析导读|复分析目录]]　·　[[18 倒数反演与无穷远点|下一页]]
