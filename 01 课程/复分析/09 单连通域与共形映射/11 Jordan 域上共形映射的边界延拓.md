---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 220
---

## theorem

设 $D$ 是有界域，边界是一条 Jordan 曲线，即存在连续双射 $j:\partial E\to\partial D$。若 $F:E\to D$ 双全纯，则 $F$ 唯一地延拓为同胚

$$
\bar F:\bar E\longrightarrow\bar D .
$$

不假设边界可求长，也不要求 $F'$ 在边界有极限。

## 直观理解

![[07 数学插图/复分析专题/边界小圆弧及其像的长度估计.png|600]]

在圆盘边界一点旁画一条小圆弧，弧的一侧是很小的圆帽。即使像弧很短，仍有两个问题。它的两端沿边界相连会不会绕很远？它隔出的两块中，哪一块才是圆帽的像？第一个问题取决于边界能否按圆周参数连续地反查，第二个要看一个固定内点在哪一侧。

## 证明

**Step 1**　固定 $\zeta\in\partial E$，$0<r<1$，记 $C_r=E\cap\partial B(\zeta,r)$，$U_r=E\cap B(\zeta,r)$，$V_r=E\setminus\overline{U_r}$。由 Cauchy–Schwarz 和[[28 全纯映射的计重面积与 Taylor 系数|单叶面积公式]]，

$$
\begin{aligned}
\ell(r)^2&=\left(\int_{C_r}|F'|\,ds\right)^2
 \le 2\pi r\int_{C_r}|F'|^2\,ds,\\
\int_0^1\ell(r)^2\,\frac{dr}{r}&\le 2\pi\int_E |F'|^2\,dA=2\pi |D|<\infty .
\end{aligned}
$$

因 $\int_0^\epsilon dr/r=\infty$，可取 $r_n\downarrow0$ 使 $\ell(r_n)\to0$ 且各项有限。

**Step 2**　写 $C=C_{r_n},U=U_{r_n},V=V_{r_n}$。$F(C)$ 两端的尾弧长趋零，故各有极限 $a_n,b_n$。若极限在 $D$，由 $F^{-1}$ 连续将使相应端点在 $E$，矛盾。因此

$$
a_n,b_n\in\partial D,\qquad |a_n-b_n|\le\ell(r_n)\to0.
$$

$j^{-1}$ 在紧集上一致连续。取两原像之间的短圆弧 $I_n$，重合时取单点，再用 $j$ 的一致连续性，

$$
\operatorname{diam} I_n\to0,\quad
\operatorname{diam} j(I_n)\to0.
$$

以 $j(I_n)$ 连接像弧两端成闭路 $L_n$，则 $\delta_n=\operatorname{diam}L_n\to0$。

**Step 3**　$F(U),F(V)$ 连通且避开 $L_n$。大 $n$ 时

$$
\delta_n<\operatorname{dist}(F(0),\partial D),\qquad
L_n\subset\overline{B(a_n,\delta_n)},\quad F(0)\in F(V).
$$

故 $\chi(L_n,\cdot)$ 在 $F(V)$ 上为零。在 $F(C)$ 的一个内点，$F$ 局部双全纯，两侧分别属于 $F(U),F(V)$。保留这段孤立正则弧，用折线一致逼近远离该点的其余弧，直线同伦不碰两侧选定的近点。由[[03 射线穿越法与分段光滑 Jordan 曲线的内外|横穿时绕数相差一]]，

$$
|\chi(L_n,w)|=1\ (w\in F(U))
\quad\Longrightarrow\quad
F(U)\subset\overline{B(a_n,\delta_n)} .
$$

> [!note]- Remark
> 闭路未必处处可微。取正则小段后，剩余参数集紧，其像距所选内点有正距离 $d$。在半径 $d/4$ 内选两侧的点，余弧的逼近误差小于 $d/4$ 即可。小圆盘之外的绕数为零，因为闭路可在盘内缩成一点。

**Step 4**　$\overline{F(U_{r_n})}$ 是直径趋零的递减非空紧集，其交为单点 $\bar F(\zeta)\in\partial D$。若 $\xi\in\partial E\cap B(\zeta,r_n)$，从内部趋向 $\xi$，有

$$
\bar F(\xi)\in\overline{F(U_{r_n})},\qquad
\operatorname{diam}\bar F(\bar E\cap B(\zeta,r_n))\le2\delta_n .
$$

故 $\bar F$ 在闭盘连续，且由紧性 $\bar F(\bar E)=\bar D$。

**Step 5**　若 $\bar F(\zeta_1)=\bar F(\zeta_2)=a$ 且 $\zeta_1\ne\zeta_2$，两点间的弦像连同 $a$ 构成闭路 $L$。弦将开盘分成 $D_1,D_2$，如第三步，

$$
\big|\chi(L,F(D_1))-\chi(L,F(D_2))\big|=1
$$

其中记号指各连通集上的常值。两条开圆弧上各有一点 $\xi_j$ 使 $\bar F(\xi_j)\ne a$，否则将圆弧局部化为直线，对 $F-a$ 作[[06 Schwarz 反射原理与全纯函数的拼接|Schwarz 反射]]，恒等定理将使 $F\equiv a$。从 $D_j$ 内逼近相应的 $\xi_j$，得

$$
\chi(L,F(D_j))=\chi(L,\bar F(\xi_j)).
$$

但 $\partial D\setminus\{a\}$ 连通且与 $L$ 不交，右端两值相同，矛盾。故 $\bar F$ 单射，紧集上的连续双射有连续逆，唯一性来自 $E$ 的稠密性。

## 证明的直观思路

直接估计 $|F'|$ 在边界附近的上界往往无望，映到尖角时导数本来就可以发散。可用的整体量是面积。把它分摊到同心圆弧上，会出现发散的权重 $dr/r$，因此必有任意小且像长任意短的圆弧。只需这样一列就能围住所有趋向该边界点的途径。

## 复盘

连续性与一一性使用了 Jordan 条件的两个不同方面。反参数一致连续使相近的端点能沿一小段边界相连，删去一点后边界仍连通则不允许两条弧的像分居闭路两侧。[[12 Schwarz–Christoffel 多边形映射公式|多边形映射]]要把顶点和实轴上的点一一配对，用的是第二层结论。

## 应用和例子

平方映射将上半圆盘单叶映到 $E\setminus[0,1)$，直径上的 $t,-t$ 却都对应 $t^2$。上半圆盘本身是 Jordan 域，先由[[07 Riemann 映射定理与单叶函数的极值法|Riemann 映射定理]]从圆盘映到它，便得到一个在闭盘连续、边界上不单射的例子。沿裂缝去而复返能画出分段光滑的闭路，却不能画出简单闭路。

---
[[10 Koebe 的逐次开方与圆盘逼近|上一页]]　·　[[复分析导读|复分析目录]]　·　[[12 Schwarz–Christoffel 多边形映射公式|下一页]]
