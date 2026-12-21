---
tags:
- math
- 复分析
- 类型/定理
- 细讲
aliases:
- 儒歇定理
- Rouche 定理
顺序: 116
出处: 复分析.docx
原稿段: 562–565
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## 命题

Rouche’s Theorem:analytic $f$ , $g$ ,elementary domain $D$ , $\forall z\in \operatorname{int}(\alpha)$ , $\chi(\alpha;z)=1$ $f$ , $f+g$

have finitely many zeros in $D$ ,assume $|g(\zeta)|\le|f(\zeta)|$ for $\zeta\in \operatorname{Image}\alpha$

then $f$ , $f+g$ have no zeros in $\operatorname{Image}\alpha$ , $N_{f}(0)=N_{f+g}(0)$ in $\operatorname{int}(\alpha)$

> [!note]- Remark　原稿中的非严格不等式需要补条件
> 仅有 $|g|\le|f|$ 并不能推出边界无零点：在单位圆周上取 $f(z)=z$、$g(z)=-1$，两者模长相等，而 $f+g$ 在 $z=1$ 处为零。下面先就严格不等式 $|g|<|f|$ 证明；若额外已知 $f$ 与 $f+g$ 在边界上均无零点，非严格形式同样成立。

## 直观理解

例如在 $|z|=1$ 上，$|z^5+1|\le 2<3=|3z|$，因此 $z^5+3z+1$ 与 $3z$ 在单位圆盘内同有 $1$ 个零点。选取主项取决于指定圆周上的模长大小，最高次项未必占优。

## proof

**Step 1**　构造线性同伦 $F_t(z):=f(z)+t\,g(z)$（$t\in[0,1]$）。在边界 $\operatorname{Image}\alpha$ 上由反三角不等式与严格假设 $|g|<|f|$ 得：

$$
|F_t(\zeta)| = |f(\zeta)+t\,g(\zeta)| \ge |f(\zeta)| - t|g(\zeta)| \ge |f(\zeta)| - |g(\zeta)| > 0 \qquad (\zeta\in\operatorname{Image}\alpha).
$$

因此对一切 $t\in[0,1]$，$F_t$ 在边界 $\operatorname{Image}\alpha$ 上均无零点。

**Step 2**　用积分计数内部零点并应用连通性。由[[08 辐角原理|辐角原理]]，$F_t$ 在 $\operatorname{int}(\alpha)$ 内按重数计的零点总数为：

$$
N(t) = \frac{1}{2\pi i}\oint_\alpha \frac{F_t'(\zeta)}{F_t(\zeta)}\,d\zeta = \frac{1}{2\pi i}\oint_\alpha \frac{f'(\zeta)+t\,g'(\zeta)}{f(\zeta)+t\,g(\zeta)}\,d\zeta \in \mathbb{Z}_{\ge 0}.
$$

由于 $|F_t(\zeta)|$ 在紧集 $[0,1]\times\operatorname{Image}\alpha$ 上连续且恒正，存在统一的正下界，故被积函数关于 $(t,\zeta)$ 联合连续，从而 $N(t)$ 在 $[0,1]$ 上连续；又因 $N(t)$ 仅取整数值，必为常数：

$$
N:[0,1]\to\mathbb{Z}\text{ 连续} \implies N(t)\equiv\text{常数} \implies N_f(0)=N(0)=N(1)=N_{f+g}(0).
$$

参见[[连通性下的离散不变量]]。

## 证明的直观思路

用线性同伦 $F_t=f+tg$（$t\in[0,1]$）将扰动 $g$ 连续地加到 $f$ 上。边界不等式阻止零点在形变过程中穿过边界；内部零点虽可能合并或分裂，按重数计的总数却是一个随 $t$ 连续变化的整数，因而必为常数。

## 复盘

边界估计的职责是保证整个变形过程中零点都不能穿过边界。曲线内部的零点可以移动、合并或分裂，所以守恒的是按重数计算的总数，单个根的位置并不固定。

## 补充

### 回到非严格形式

若仅有 $|g|\le|f|$，但额外已知 $f$ 与 $f+g$ 在边界上均非零，则当 $0\le t<1$ 时有 $|F_t|\ge(1-t)|f|>0$，而 $t=1$ 的情形由额外假设保证。此后仍可在紧集 $[0,1]\times\operatorname{Image}\alpha$ 上沿用同样的连续性论证；前面的反例恰好就在 $t=1$ 处失效。

---
[[10 带权辐角原理与根的幂和|上一页]]　·　[[复分析导读|复分析目录]]　·　[[12 Hurwitz 定理|下一页]]
