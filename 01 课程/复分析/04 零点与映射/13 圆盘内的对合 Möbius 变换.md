---
tags:
- math
- 复分析
- 类型/命题
顺序: 78
出处: 复分析.docx
原稿段: 376–378
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## 命题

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

---
[[12 固定原点的单位圆盘自同构|上一页]]　·　[[复分析导读|复分析目录]]　·　[[14 单位圆盘自同构的分类|下一页]]
