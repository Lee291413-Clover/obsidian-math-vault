---
tags:
- math
- 复分析
- 类型/命题
顺序: 113
出处: 复分析.docx
原稿段: 376–378
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Proposition:** fix $a\in E$ ,def $\varphi_{a}:E\to E$ with $\varphi_{a}(z)=\frac{z-a}{\bar{a}z-1}$

then $\varphi_{a}(z)$ is bijective, $\varphi_{a}(a)=0$ , $\varphi_{a}(0)=a$ , $\varphi_{a}^{-1}=\varphi_{a}$

## 直观理解

### 为什么不直接平移

例如当 $a=1/2$ 时，直接平移 $z\mapsto z-1/2$ 会把 $-3/4$ 移出单位圆盘，而 $\varphi_{1/2}(-3/4)=10/11$ 仍留在盘内。参见[[自同构归约至原点]]。

## proof

**Step 1**　验证良定性、两点取值以及像点留在单位圆盘 $E$ 内。因为 $a,z\in E$，有 $|\bar a z|=|a||z|<1$，分母 $\bar a z-1$ 处处非零，且直接代入得：

$$
\varphi_a(0)=\frac{-a}{-1}=a,\qquad \varphi_a(a)=\frac{a-a}{|a|^2-1}=0.
$$

记 $\phi_a=\varphi_a$，计算 $1-|\phi_a(z)|^2$，分子展开后交叉项 $2\Re(\bar a z)$ 恰好抵消：

$$
\begin{aligned}
1-|\phi_a(z)|^2 &= \frac{|1-\bar a z|^2-|a-z|^2}{|1-\bar a z|^2} \\
&= \frac{\bigl(1-2\Re(\bar a z)+|a|^2|z|^2\bigr)-\bigl(|a|^2-2\Re(\bar a z)+|z|^2\bigr)}{|1-\bar a z|^2} \\
&= \frac{(1-|a|^2)(1-|z|^2)}{|1-\bar a z|^2} > 0.
\end{aligned}
$$

由此推出 $|\phi_a(z)|<1$，故 $\varphi_a(E)\subset E$。

**Step 2**　反解方程 $w=\phi_a(z)$ 以同时验证双射性与自逆性。对任意 $w\in E$，移项整理：

$$
\begin{aligned}
w=\frac{z-a}{\bar a z-1} &\iff w(\bar a z-1)=z-a \\
&\iff z(\bar a w-1)=w-a \\
&\iff z=\frac{w-a}{\bar a w-1}=\phi_a(w).
\end{aligned}
$$

由于每个 $w\in E$ 对应唯一原像 $z=\phi_a(w)\in E$，这就同时证明了 $\varphi_a$ 是 $E\to E$ 的双射，且 $\varphi_a^{-1}=\varphi_a$。

## 证明的直观思路

计算 $1-|\varphi_a(z)|^2$ 以检验像点是否仍在单位圆盘内：分子展开后交叉项恰好抵消，化为两个正因子的乘积。再由方程 $w=\varphi_a(z)$ 反解出 $z$，即可同时验证双射性与自逆性。

## 复盘

圆盘能否映入自身和是否映满圆盘是两个问题。恒等式中的 $1-|z|^2$ 决定点位于圆内还是圆外，对合关系 $\varphi_a\circ\varphi_a=\mathrm{id}$ 则同时证明单射和满射。

## 其它视角

### 内部的半转与边界的弦

盘对合 $\varphi_a$ 是[[13 圆盘对合的反射构造与半平面自同构|两次正交反射的合成]]，因而是半转。它交换 $0$ 与 $a$。要找转动中心，解 $\varphi_a(p)=p$，取盘内的根，

$$
\bar a p^2-2p+a=0,\qquad
p=\frac{a}{1+\sqrt{1-|a|^2}} .
$$

当 $a=0$ 时同样有 $p=0$。对 $a\ne0$，双曲中点 $p$ 与欧氏中点 $a/2$ 不同。

若 $|\zeta|=1$，则 $1-\bar a\zeta=\zeta\overline{\zeta-a}$，所以

$$
\frac{\varphi_a(\zeta)-a}{\zeta-a}
=-\frac{1-|a|^2}{|\zeta-a|^2}<0 .
$$

两端点在经过 $a$ 的同一条弦上，且 $a$ 在它们之间。这里的弦经过 $a$，半转的中心却是 $p$。

## 应用和例子

### 偏心点处的圆周平均

同一个正数 $(1-|a|^2)/|\zeta-a|^2$ 也是 $|\varphi_a'(\zeta)|$。若 $u$ 在盘内调和且在闭盘上连续，对 $u\circ\varphi_a$ 用圆心平均公式，再以 $\varphi_a^{-1}=\varphi_a$ 换元，

$$
u(a)=\frac{1}{2\pi}\int_0^{2\pi}u(\varphi_a(e^{it}))\,dt
=\frac{1}{2\pi}\int_0^{2\pi}u(e^{is})\frac{1-|a|^2}{|e^{is}-a|^2}\,ds .
$$

[[02 圆盘的 Poisson 积分与 Schwarz 公式|Poisson 核]]就是这次换元在边界上的弧长伸缩率。

---
[[18 固定原点的单位圆盘自同构|上一页]]　·　[[复分析导读|复分析目录]]　·　[[20 单位圆盘自同构的分类|下一页]]
