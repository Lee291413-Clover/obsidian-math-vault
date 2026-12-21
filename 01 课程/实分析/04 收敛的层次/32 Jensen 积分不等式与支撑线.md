---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 155
---

## 命题

设 $\mu(X)=1$，$f\in L^1(\mu)$ 为实值函数，$\varphi:\mathbb R\to\mathbb R$ 凸。则 $\varphi(f)$ 的负部可积，且
$$
\varphi\left(\int f\,d\mu\right)\le\int\varphi(f)\,d\mu.
$$
右端可以是 $+\infty$。若 $\varphi$ 严格凸，等号成立当且仅当 $f$ 几乎处处为常数。

## 证明

**Step 1**　记 $a=\int f\,d\mu$。由割线斜率单调，
$$
\sup_{x<a}\frac{\varphi(a)-\varphi(x)}{a-x}
\le\inf_{y>a}\frac{\varphi(y)-\varphi(a)}{y-a}.
$$
两端分别受固定的右、左割线控制。取其间的 $c$，有 $\ell(t)=\varphi(a)+c(t-a)\le\varphi(t)$。

**Step 2**　有限凸函数在实线上连续，故 $\varphi(f)$ 可测。又
$$
\varphi(f)^-\le|\ell(f)|\in L^1,\qquad
\int\varphi(f)\,d\mu-\varphi(a)=\int[\varphi(f)-\ell(f)]\,d\mu\ge0.
$$
严格凸时，若另有接触点，二者之间的函数图像将与直线重合，矛盾。故取等恰当 $f=a$ 几乎处处。

> [!note]- Remark
> 在任意紧区间两侧各取一个外点。区间内所有割线的斜率均介于两端相邻外侧割线的斜率之间，所以 $\varphi$ 在该区间 Lipschitz 连续。这里无需假设可导。

## 证明的直观思路

把凸函数直接移出积分号，困难在于它一般不保持加法。仿射函数却与总质量为一的平均相容。若要使平均后的下界正好等于 $\varphi(a)$，这条直线就应当在 $a$ 处接触原图像。

## 复盘

$\mu(X)=1$ 确保常数项的积分等于它本身。若 $0<\mu(X)<\infty$，将测度除以总量即可。一般凸函数取等的准确条件是 $f$ 几乎处处取值于这条支撑线的接触集。

## 可提炼出的技术和思想

[[凸性与支撑线：从割线单调到正则性|支撑线]]把非线性的误差写成能逐点比较的非负差。例如 $\varphi(t)=t^2$ 时，该差恰为 $(t-a)^2$，所以 Jensen 不等式的余项就是方差。

## 应用和例子

在概率空间上，对 $|f|^r$ 取凸函数 $t\mapsto|t|^{p/r}$，$1\le r<p<\infty$，可得 $\|f\|_r\le\|f\|_p$。换成加权概率测度后，同样的估计适用于每个局部平均。

---
[[31 Young 不等式与测度空间上的 Hölder 不等式|上一页]]　·　[[实分析导读|实分析目录]]　·　[[33 Lp 空间的 Minkowski 不等式|下一页]]
