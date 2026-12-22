---
tags:
- math
- 实分析
- 类型/定义
- 细讲
顺序: 267
出处: 实分析.docx
原稿段: 1229–1232
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## definition

(因为F=ReF+ImF, 且ReF有Joran decomposition,所以在形式上F的分解元像一个Borel测度的分布函数,只要加上右连续)

define 

$$
\mathrm{NBV}=\{F\in BV:F\text{右连续}\mathrm{and}\,F(-\infty)=0\}
$$

let $G(x)=F(x+)-F(-\infty)$ ,then $G\in \mathrm{NBV}$ and ${F'}={G'}$ a.e. if $F\in BV$

> [!note]- Remark
> 原稿首句漏写了虚数单位 $i$，复值函数的分解应写作 $F=\Re F+i\Im F$，再对实部与虚部分别应用[[30 有界变差函数的 Jordan 分解|有界变差函数的 Jordan 分解]]。

## 直观理解

### 为什么需要两个归一化条件

例如把 $\mathbf1_{(0,\infty)}$ 改为 $\mathbf1_{[0,\infty)}$ 后，跳跃点处的取值与右极限一致，恰好成为单位点质量 $\delta_0$ 的分布函数；而给函数加上任意常数并不会改变各区间的增量，要求 $F(-\infty)=0$ 正是为了固定这一常数。这两个条件共同保证了[[34 NBV 与 Stieltjes 测度|NBV 与 Stieltjes 测度]]之间的一一对应。

## proof

**Step 1**　证明 $G\in BV$ 且总变差不增。对任意有限分割 $x_0<x_1<\dots<x_m$，利用 $G(x_j)-G(x_{j-1})=F(x_j+)-F(x_{j-1}+)$ 与平移分割 $\{x_j+h\}_{j=0}^m$（$h>0$）的变差和上界，令 $h\downarrow 0$ 得

$$
\begin{aligned}
\sum_{j=1}^m |G(x_j)-G(x_{j-1})|
&= \sum_{j=1}^m |F(x_j+)-F(x_{j-1}+)|\\
&= \lim_{h\downarrow 0}\sum_{j=1}^m |F(x_j+h)-F(x_{j-1}+h)|
\le T_F(\infty).
\end{aligned}
$$

对所有有限分割取上确界，即得 $T_G(\infty)\le T_F(\infty)<\infty$，故 $G\in BV$。

**Step 2**　验证 $G$ 右连续、满足左端归一化条件 $G(-\infty)=0$，且几乎处处与 $F$ 同导数。由[[30 有界变差函数的 Jordan 分解|有界变差函数的 Jordan 分解]]，把 $F$ 拆为四个有界不减函数的线性组合 $F=(P_1-N_1)+i(P_2-N_2)$。对任一有界不减函数 $f$，其右极限函数 $f_+(x):=f(x+)=\inf_{y>x}f(y)$ 满足：

$$
\begin{aligned}
\lim_{y\downarrow x} f_+(y) &= \inf_{y>x}\inf_{z>y}f(z) = \inf_{z>x}f(z) = f_+(x)\qquad(\text{右连续}),\\
\lim_{x\to-\infty} f_+(x) &= \inf_{x\in\mathbb R} f(x) = f(-\infty),
\end{aligned}
$$

将两式按实虚部线性组合，便知 $G(x)=F(x+)-F(-\infty)$ 右连续且

$$
G(-\infty)=\lim_{x\to-\infty}F(x+)-F(-\infty)=F(-\infty)-F(-\infty)=0,
$$

故 $G\in\mathrm{NBV}$。最后对四个单调分量逐一应用[[21 测度微分与单调函数可导性|测度微分与单调函数可导性]]（$f'_+=f'$ a.e.），线性组合并消去常数项 $F(-\infty)$ 即得

$$
G'(x)=\frac{d}{dx}\big(F(x+)-F(-\infty)\big)=F'(x)\qquad (\text{a.e.}).
$$

## 证明的直观思路

把每个分点处的函数值换成右极限，相当于将整份分割整体向右平移 $h>0$ 后再令 $h\downarrow 0$，因此总变差不会增大；至于减去常数 $F(-\infty)$，只是整体平移函数值，既不改变变差也不影响右连续性。

## 复盘

取右极限决定跳跃点归属哪一侧，减去 $F(-\infty)$ 则消除了常数的不确定性。这两步分别对应半开区间 $(a,b]$ 的约定与分布函数的归一化要求。

---
[[31 正负变差与增量的正负部|上一页]]　·　[[实分析导读|实分析目录]]　·　[[33 总变差函数的左端极限与右连续性|下一页]]
