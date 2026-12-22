---
tags:
- math
- 复分析
- 类型/引理
- 细讲
顺序: 130
来源: 补充推论与讲解
---

## lemma

设 $F$ 在 $0<|z|<R$ 上全纯，且取值避开 $0,1$。若以球面长度元 $|dw|/(1+|w|^2)$ 度量像曲线的长度，则圆周 $|z|=r$ 的像 $F(\{|z|=r\})$ 绕行一周的长度在 $r\downarrow0$ 时趋于零。这是[[16 大 Picard 定理与本性奇点的值域|大 Picard 定理与本性奇点的值域]]证明中需要的长度估计。

## 直观理解

### 为什么改用球面长度

当 $|w|$ 很大时，通常的欧氏长度元 $|dw|$ 无法反映像点已在 Riemann 球面上靠近同一点 $\infty$。改用球面长度元 $|dw|/(1+|w|^2)$ 后，作换元 $\xi=1/w$ 恰好仍得到 $|d\xi|/(1+|\xi|^2)$，因此它能以同样的方式度量靠近 $0$ 与靠近 $\infty$ 的曲线段。

## proof

**Step 1**　在 $\Omega=\mathbb C\setminus\{0,1\}$ 上构造正的光滑度量系数 $\lambda$，使其同时满足曲率微分不等式与球面度量下界：

$$
\Delta\log\lambda\ge\lambda^2,\qquad \lambda(w)\ge\frac{c}{1+|w|^2}\quad(c>0).
$$

具体构造见下方折叠证明；先看具备这两条性质后如何推出长度估计。

**Step 2**　在参数圆盘上建立拉回度量与 Poincaré 度量的微分不等式。设 $G:B(0,s)\to\Omega$ 全纯，定义 $q:=\lambda(G)|G'|$。在 $q>0$ 处 $\log|G'|$ 调和（$\Delta\log|G'|=0$），由 C–R 方程与链式法则得：

$$
\Delta\log q = (\Delta\log\lambda)(G)\,|G'|^2 \ge \lambda(G)^2|G'|^2 = q^2.
$$

任取 $0<t<s$，在 $|u|<t$ 上定义 Poincaré 度量系数 $p(u):=\dfrac{2t}{t^2-|u|^2}$，直接求导可知它恰好满足等式：

$$
\Delta\log p = p^2 \qquad (|u|<t).
$$

**Step 3**　利用极大值原理比较 $q$ 与 $p$。由于 $q$ 在闭盘 $\overline{B(0,t)}$ 上有界而 $p(u)\to+\infty$（$|u|\to t$），故 $q/p$ 在边界处趋于 $0$。反设 $\max_{|u|<t}(q/p)>1$，则该最大值必在某个内点 $u_0$ 取到，此时 $q(u_0)>p(u_0)>0$，而 $\log(q/p)$ 在 $u_0$ 处取局部极大值，导出矛盾：

$$
0 \ge \Delta\log\frac{q}{p}(u_0) = \Delta\log q(u_0)-\Delta\log p(u_0) \ge q(u_0)^2 - p(u_0)^2 > 0.
$$

因此 $q\le p$ 在 $|u|<t$ 上恒成立。特别地，在原点处令 $t\uparrow s$：

$$
q(0)\le p(0)=\frac{2}{t} \xrightarrow{t\uparrow s} q(0)\le\frac{2}{s}.
$$

**Step 4**　通过指数映射拉回并沿圆周积分。固定 $|z|=r$，令 $G(u):=F(ze^u)$，半径取 $s:=\log(R/r)$。只要 $|u|<s$，便有

$$
0 < |ze^u| = r\,e^{\Re u} < r\,e^s = R,
$$

故 $G:B(0,s)\to\Omega$ 良定且全纯。由 $G'(0)=zF'(z)$、Step 3 及 Step 1 的下界，得：

$$
\frac{c\,r|F'(z)|}{1+|F(z)|^2} \le \lambda\bigl(F(z)\bigr)|zF'(z)| = q(0) \le \frac{2}{\log(R/r)} \implies \frac{r|F'(z)|}{1+|F(z)|^2} \le \frac{2}{c\log(R/r)}.
$$

左端正是沿 $z=re^{i\theta}$ 运动时的球面速率；对 $\theta\in[0,2\pi]$ 积分即得像曲线的球面长度趋于零：

$$
L_{\mathrm{sph}}\bigl(F(\{|z|=r\})\bigr) = \int_0^{2\pi}\frac{r|F'(re^{i\theta})|}{1+|F(re^{i\theta})|^2}\,d\theta \le \frac{4\pi}{c\log(R/r)} \xrightarrow{r\downarrow 0} 0.
$$

> [!note]- Remark　补全第一步 · 一个能直接核算的长度系数
> 令 
>
> $$
> H(w)=\prod_{b=0,1}(1+|w-b|^{1/4})^{1/2}/|w-b|^{3/4}\text{，}
> $$
>
> 这里每个分母均归属于相应的乘积因子。对 $t>0$，径向函数满足 $\Delta u(t)=u''(t)+u'(t)/t$，于是 $\Delta\log t=0$，且 $\Delta\log(1+t^\alpha)=\alpha^2t^{\alpha-2}/(1+t^\alpha)^2$。由此算得
>
> $$
> \Delta\log H=\frac1{32}\sum_{b=0,1}\frac{|w-b|^{-7/4}}{(1+|w-b|^{1/4})^2}>0.
> $$
>
> 在 $0$ 与 $1$ 附近，以 $t$ 记到该点的距离，则 $H^2$ 与 $t^{-3/2}$ 同阶，$\Delta\log H$ 与 $t^{-7/4}$ 同阶；在无穷远处，两者分别与 $|w|^{-5/2}$、$|w|^{-9/4}$ 同阶。因而 $(\Delta\log H)/H^2$ 在三个端点处均趋于 $+\infty$，在其余紧集上连续且恒正，必有正下界 $m$。同理 $(1+|w|^2)H$ 在三处亦均趋于 $+\infty$，也有正下界。取 $\lambda=\sqrt m\,H$，即同时满足第一步的两条不等式。

## 证明的直观思路

欧氏导数即使很大，像点也可能全都靠近无穷远点。改用球面长度后，还要把“漏掉两个值”转化成一个沿圆周都能使用的导数上界。

先在挖去 $0,1$ 的复平面上构造一个随位置变化的度量系数 $\lambda$，使其既能从下方控制球面度量，又满足一个便于应用极大值原理的微分不等式。接着在圆盘上将其与显式的 Poincaré 度量系数比较，得到类似[[21 Schwarz–Pick 不等式|Schwarz–Pick 不等式]]的导数上界；最后借助指数映射把去心圆盘中的小圆周拉回到半径越来越大的参数圆盘中。

## 复盘

### 最后为什么要用指数映射

若在 $|z|=r$ 处直接作含于去心圆盘的小圆盘，半径至多为 $r$，导数估计只能得到 $O(1/r)$，乘以圆周长 $2\pi r$ 后仍无法趋于零。改用指数映射 $u\mapsto ze^u$ 后，无论 $u$ 取何有限值都不会落到奇点 $0$，参数圆盘的半径得以扩大到 $\log(R/r)$，正是多出的这一对数因子迫使像曲线的长度趋于零。

---
[[14 Casorati–Weierstrass 定理|上一页]]　·　[[复分析导读|复分析目录]]　·　[[16 大 Picard 定理与本性奇点的值域|下一页]]
