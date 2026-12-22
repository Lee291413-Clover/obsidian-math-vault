---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 377
---

## proposition

设 $\lambda_n$ 为递增趋于 $+\infty$ 的实数列。若 $\sum a_ne^{-\lambda_n z}$ 在 $z_0$ 收敛，则对任意 $0\le\theta<\pi/2$，它在
$$
\{z_0\}\cup\{z_0+w:w\ne0,\ |\arg w|\le\theta\}
$$
上一致收敛。

## 证明

**Step 1**

令 $c_n=a_ne^{-\lambda_n z_0}$，$b_n=e^{-\lambda_n w}$，取 $\lambda_p\ge0$。对非零 $w$，
$$
\begin{aligned}
\sum_{n=p}^{q-1}|b_n-b_{n+1}|
&\le\int_{\lambda_p}^{\lambda_q}|w|e^{-t\Re w}\,dt\\
&\le\frac{|w|}{\Re w}\le\sec\theta .
\end{aligned}
$$
又 $|b_q|\le1$。若 $w=0$，变差为零。

![[拓扑·张角怎样控制指数螺线的总变差.svg]]

**Step 2**

由[[20 函数级数的加权尾和与一致收敛|加权尾和估计]]，
$$
\sup_{w,\ q\ge p}\left|\sum_{n=p}^qc_nb_n\right|
\le(1+\sec\theta)\sup_{q\ge p}\left|\sum_{n=p}^qc_n\right|\longrightarrow0 .
$$

## 证明的直观思路

在角顶点没有指数衰减可用。沿参数 $t$ 看曲线 $e^{-tw}$，旋转会增加弧长，实部则使半径衰减。两者的比值只依赖于角度。

## 复盘

取 $\lambda_n=\log n$，便得到[[14 Dirichlet 级数的收敛、唯一性与周期系数|普通 Dirichlet 级数]]的边界估计。若放宽到整个闭半平面，$\lambda_n=n,\ a_n=(-1)^n/n$ 在 $0$ 收敛，在 $i\pi$ 发散。

在实轴上可用单调性计算乘子的变差。复数乘子没有这个次序，[[分部求和法（Abel 变换）|分部求和]]仍然适用，因为各段弦长之和不超过曲线 $t\mapsto e^{-tw}$ 的弧长。张角条件恰好限制了这个长度中的比值 $|w|/\Re w$。

---
[[20 函数级数的加权尾和与一致收敛|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[22 正弦级数的局部一致收敛与端点渐近|下一页]]
