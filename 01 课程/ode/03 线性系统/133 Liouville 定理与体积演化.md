---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/定理
顺序: 333
---

## theorem

设 $I$ 为开区间，$A\in C(I,M_n(\mathbb R))$，$x_1,\ldots,x_n$ 是 $\dot x=A(t)x$ 的任意 $n$ 个解，允许线性相关。令 $W(t)=\det(x_1(t),\ldots,x_n(t)),\ a(t)=\operatorname{tr}A(t)$。则对所有 $s,t\in I$，

$$
W'=a(t)W,\qquad
W(t)=W(s)\exp\!\left(\int_s^t\operatorname{tr}A(\tau)\,d\tau\right).
$$

## 补充

**标量方程中的 Abel 公式**

对 $x^{(n)}+a_1(t)x^{(n-1)}+\cdots+a_n(t)x=0$，将 $x,\ldots,x^{(n-1)}$ 排成状态。伴随矩阵前 $n-1$ 行的对角元全为零，最后一个对角元为 $-a_1(t)$。故

$$
W(t)=W(s)\exp\!\left(-\int_s^t a_1(r)\,dr\right).
$$

例如在 $t,s>0$ 上，Bessel 方程有 $a_1(t)=1/t$，于是 $W(t)=sW(s)/t$。Mathieu 方程没有一阶项，$W$ 就是常数。无需先解出任何一支特殊函数。

## 应用和例子

例如 $\dot x_1=2x_1-x_2-x_3,\ \dot x_2=x_1+x_2+x_3,\ \dot x_3=x_1-x_2-x_3$ 的迹为 $2$，单位立方体经过单位时间的体积就是 $e^2$。

[[134 Liouville 定理的证明|Liouville 定理的证明]]　后续证明 · 短时间演化的行列式只需要算到一阶。

---
[[132 指数函数组与 Vandermonde 行列式|← 指数函数组与 Vandermonde 行列式]]　·　[[ode导读|课程导读]]　·　[[134 Liouville 定理的证明|Liouville 定理的证明 →]]
