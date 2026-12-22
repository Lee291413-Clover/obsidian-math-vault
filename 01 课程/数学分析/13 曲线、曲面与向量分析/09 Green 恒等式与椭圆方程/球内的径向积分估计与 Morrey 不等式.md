---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 细讲
知识大类: "曲线、曲面与向量分析"
大类序号: 13
专题: "Green 恒等式与椭圆方程"
专题序号: 9
专题内顺序: 3
专题内总数: 7
顺序: 600
---

## theorem

设 $n\ge2$，$u\in C^1(B_r(x))$。则
$$
\int_{B_r(x)}|u(y)-u(x)|\,dy
\le\frac{r^n}{n}\int_{B_r(x)}
\frac{\|\nabla u(y)\|}{\|y-x\|^{n-1}}\,dy .
$$
若 $u$ 可积且球内均值为零，就有
$$
|u(x)|\le\frac1{|\mathbb S^{n-1}|}
\int_{B_r(x)}\frac{\|\nabla u(y)\|}{\|y-x\|^{n-1}}\,dy.
$$
更进一步，若 $p>n$，$u$ 在全空间连续可微且 $\nabla u\in L^p$，则
$$
|u(x)-u(z)|\le C_{n,p}\|\nabla u\|_p\|x-z\|^{1-n/p}.
$$

## 证明

**Step 1**　沿每条从 $x$ 出发的射线，按[[沿最省路径积分：用梯度上界估计函数值|线积分的梯度估计]]，有
$$
|u(x+s\omega)-u(x)|\le\int_0^s\|\nabla u(x+t\omega)\|\,dt,\qquad 0<s<r.
$$
乘 $s^{n-1}$ 后对 $s,\omega$ 积分。非负性允许[[截面法与积分换序|交换截面次序]]，固定 $t$ 时 $s$ 从 $t$ 到 $r$，所以
$$
\begin{aligned}
\int_{B_r(x)}|u(y)-u(x)|\,dy
&\le\int_{\mathbb S^{n-1}}\int_0^r
\frac{r^n-t^n}{n}\|\nabla u(x+t\omega)\|\,dt\,dS_\omega\\
&\le\frac{r^n}{n}\int_{B_r(x)}
\frac{\|\nabla u(y)\|}{\|y-x\|^{n-1}}\,dy .
\end{aligned}
$$
最后一步用[[33 极坐标与球面测度|球坐标体积元]]。若均值为零，左端至少为 $|B_r|\,|u(x)|$，再用 $|B_r|=|\mathbb S^{n-1}|r^n/n$ 即得。

**Step 2**　设 $n<p<\infty$，$q=p/(p-1)$。由 Hölder 不等式，右侧的核需要的范数为
$$
\left(\sigma\int_0^r t^{n-1-(n-1)q}\,dt\right)^{1/q}
=\left(\frac{\sigma}{n-(n-1)q}\right)^{1/q}r^{1-n/p},
\qquad \sigma=|\mathbb S^{n-1}|.
$$
分母为正恰等价于 $p>n$。因此球内 $|u(y)-u(x)|$ 的均值至多为 $C_{n,p}\|\nabla u\|_p r^{1-n/p}$。

**Step 3**　令 $r=\|x-z\|>0$，$E=B_{r/2}((x+z)/2)$。则
$$
E\subset B_r(x)\cap B_r(z),\qquad |E|=2^{-n}|B_r|.
$$
在三角不等式中对同一个 $y\in E$ 取平均，由第二步，
$$
\begin{aligned}
|u(x)-u(z)|
&\le\sum_{a\in\{x,z\}}\frac1{|E|}\int_E|u(a)-u(y)|\,dy\\
&\le 2^n\sum_{a\in\{x,z\}}\frac1{|B_r|}
\int_{B_r(a)}|u(a)-u(y)|\,dy\\
&\le 2^{n+1}C_{n,p}\|\nabla u\|_p\,r^{1-n/p}.
\end{aligned}
$$
$p=\infty$ 时沿 $[x,z]$ 积分，得 $|u(x)-u(z)|\le r\|\nabla u\|_\infty$。

## 证明的直观思路

只知道梯度的体积分，无法直接控制指定线段上的积分。改从一点向所有方向走，再对终点平均，一条射线经过的每个点都能按体积计数。最后一步必须让两个端点共用一批中间点，否则两个不同球的平均值之差仍待估计。

## 复盘

当 $p=n$，第二步的核积分出现 $\int_0^r dt/t$。例如 $0<\rho<e^{-1}$ 上的 $u(\rho)=\ln\ln(1/\rho)$ 无界，但其径向导数的 $n$ 次幂乘体积元后只有 $1/[\rho\ln^n(1/\rho)]$，可积。若需要光滑反例族，取
$$
u_\varepsilon(x)=\chi(x)\ln\ln\frac{1}{\sqrt{\|x\|^2+\varepsilon^2}},
$$
其中[[欧氏开集上的光滑单位分解|光滑截断]] $\chi$ 在原点附近等于一，支于半径 $1/4$ 的球内，公式在该球外按零延拓，$0<\varepsilon<1/4$。对 $\rho\le\varepsilon$，径向导数模至多为 $C/(\varepsilon\ln(1/\varepsilon))$。对 $\varepsilon\le\rho\le1/4$，它至多为 $C/(\rho\ln(1/\rho))$。截断的导数只出现在远离零处。因此梯度的 $L^n$ 范数一致有界，而 $u_\varepsilon(0)\to\infty$。

## 补充

在二维只知梯度绝对可积时，[[平面紧支函数的一阶 Sobolev 不等式|横纵两次切片]]能控制紧支函数的平方积分。

指数降到维数时，把线段的两个端点都在立方体内平均，仍可得到[[有界平均振荡与对数函数的临界例子|平均振荡的一致上界]]。

### 临界指数下，小尺度上的平均振荡仍趋于零

设 $u\in C^1(\mathbb R^n)$ 且 $\nabla u\in L^n$。保留[[有界平均振荡与对数函数的临界例子|立方体平均估计]]中积分所在的小立方体 $Q$，不急于放大到全空间，就有
$$
\frac1{|Q|}\int_Q|u-u_Q|
\le C_n\left(\int_Q\|\nabla u\|^n\right)^{1/n}.
$$
由积分的绝对连续性，右端随 $|Q|\to0$ 一致趋零，与 $Q$ 的位置无关。这个结论强于平均振荡有界。例如 $\log\|x\|$ 在以零为中心的立方体上作伸缩，只多出一个常数，平均振荡始终等于同一个正数。

这里的一致性针对固定的 $u$。若允许 $u$ 在梯度范数有界的一族中变化，取非恒定的光滑紧支函数 $\phi$，置 $u_j(x)=\phi(jx)$。梯度的 $L^n$ 范数不变。选一个使 $\phi$ 不为常数的立方体 $Q$。换元后，$u_j$ 在 $Q/j$ 上的平均振荡恰好等于 $\phi$ 在 $Q$ 上的平均振荡，始终是同一个正数。

## 可提炼出的技术和思想

先做[[伸缩检验与量纲平衡|伸缩检验]]。把 $u$ 换成 $u(\lambda\,\cdot)$，把两点换成 $x/\lambda,z/\lambda$，左边不变，右边多出 $\lambda^{1-n/p-\alpha}$。这迫使 $\alpha=1-n/p$。到 $p=n$ 时所得的指数为零，能否控制振幅还要回到径向核的积分。

> [[00 曲线、曲面与向量分析总览|13 · 曲线、曲面与向量分析]]　›　[[00 曲线、曲面与向量分析总览#09 · Green 恒等式与椭圆方程|Green 恒等式与椭圆方程]]　·　专题内顺序 **03 / 07**

---
[[负 Laplace 算子的基本解与 Green 表示公式|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[平面紧支函数的一阶 Sobolev 不等式|下一页]]
