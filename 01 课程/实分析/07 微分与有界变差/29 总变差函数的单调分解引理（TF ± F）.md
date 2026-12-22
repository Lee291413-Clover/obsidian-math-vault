---
tags:
- math
- 实分析
- 类型/引理
- 细讲
顺序: 264
出处: 实分析.docx
原稿段: 1207–1213
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
原稿定位: ["原稿第 1209 段"]
---

## lemma

**Lemma:** if $F\in BV$ is real-valued,then $T_{F}\pm F$ is increasing

## 直观理解

若实值函数 $F\in BV$，则 $T_F+F$ 与 $T_F-F$ 都单调不减。原因很直接：从 $x$ 到 $y$ 的累计变差至少不小于端点差的绝对值 $|F(y)-F(x)|$，足以抵消原函数向上或向下的任何变化。

## proof

**Step 1**

if $x<y$ , $\varepsilon>0$ ,choose $x_{0}...x_{n}=x$ ,such that $\sum\limits_{1}^{n}|F(x_{j})-F(x_{j-1})|\ge T_{F}(x)-\varepsilon$

**Step 2**

then 

$$
\sum\limits_{1}^{n}|F(x_{j})-F(x_{j-1})|+|F(y)-F(x)|\to T_{F}(y)\text{,}
$$

and $F(y)=F(y)-F(x)+F(x)$

so 

$$
\begin{aligned}&T_{F}(y)\pm F(y)\ge\sum\limits_{1}^{n}|F(x_{j})-F(x_{j-1})|\\&\quad +|F(y)-F(x)|\pm[F(y)-F(x)]\pm F(x)\end{aligned}
$$

$$
\ge T_{F}(x)-\varepsilon\pm F(x)\to T_{F}(x)\pm F(x)
$$

> [!note]- Remark
> 这里的箭头 $\to T_F(y)$ 只需理解为下界估计，因为
>
> $$
> \begin{aligned}&T_F(y)\ge S+|F(y)-F(x)|\\&\quad >T_F(x)-\varepsilon+|F(y)-F(x)|.\end{aligned}
> $$
>
> 即使分割在 $x$ 左侧逼近得再充分，只追加端点 $y$ 也可能漏掉 $x$ 与 $y$ 之间的振荡，所以这里是不等号而非极限。最后利用 $|u|\pm u\ge 0$（取 $u=F(y)-F(x)$）并令 $\varepsilon\downarrow 0$，即得 $T_F(y)\pm F(y)\ge T_F(x)\pm F(x)$。

## 证明的直观思路

要同时证明 $T_F+F$ 与 $T_F-F$ 单调不减，等价于对任意 $x<y$ 证明 $T_F(y)-T_F(x)\ge|F(y)-F(x)|$。由于 $T_F(x)$ 是上确界、未必能被某个分割取到，先取一份与 $T_F(x)$ 相差不超过 $\varepsilon$ 的分割，再把终点 $y$ 接在后面即可。

## 复盘

对每一小段而言，$(|\Delta F|+\Delta F)/2$ 只累计上升部分，$(|\Delta F|-\Delta F)/2$ 只累计下降部分。把这一关系推广到整体变差，便直接得到[[30 有界变差函数的 Jordan 分解|有界变差函数的 Jordan 分解]]。

---
[[28 稀疏 Fourier 级数与处处不可导函数|上一页]]　·　[[实分析导读|实分析目录]]　·　[[30 有界变差函数的 Jordan 分解|下一页]]
