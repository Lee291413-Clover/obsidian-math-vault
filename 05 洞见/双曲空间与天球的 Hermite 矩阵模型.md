---
tags:
  - math
  - 复分析
  - 类型/洞见
  - 细讲
---

## 命题

取 $z=x+iy\in\mathbb C$，高度 $h>0$。用

$$
H(z,h)=\frac1h
\begin{pmatrix}
|z|^2+h^2&z\\
\bar z&1
\end{pmatrix}
$$

表示[[16 三维双曲空间的边界作用与三类等距曲面|三维双曲上半空间]]的点。它恰好遍历行列式为 $1$ 的正定 Hermite 矩阵，且双曲度量满足

$$
d\hat s^2=-\det(dH)=\frac{|dz|^2+dh^2}{h^2}.
$$

每个 $A\in\mathrm{SL}(2,\mathbb C)$ 以 $H\mapsto AHA^*$ 等距作用于内部，在理想边界诱导相同矩阵的 Möbius 变换。

## 证明

**Step 1**　$\det H=1,\ H_{22}>0$，由配方知 $H$ 正定。反之若 $K$ 满足这两个条件且为 Hermite 矩阵，

$$
h=1/K_{22},\qquad z=K_{12}/K_{22},\qquad
K_{11}=\frac{1+|K_{12}|^2}{K_{22}},
$$

故 $K=H(z,h)$。

**Step 2**　沿一个切方向微分，

$$
\begin{aligned}
dH_{22}&=-dh/h^2,\qquad dH_{12}=dz/h-z\,dh/h^2,\\
dH_{11}&=(1-|z|^2/h^2)dh+2\Re(\bar z\,dz)/h,\\
-\det(dH)&=|dH_{12}|^2-dH_{11}\,dH_{22}
=(|dz|^2+dh^2)/h^2.
\end{aligned}
$$

由于 $\det(A\,dH\,A^*)=|\det A|^2\det(dH)$，且逆变换由 $A^{-1}$ 实现，距离保持不变。

**Step 3**　只看正实数倍所成的射线。固定 $z$，令 $h\downarrow0$，

$$
hH(z,h)\longrightarrow uu^*,\qquad
u=(z,1)^t,\qquad Auu^*A^*=(Au)(Au)^*.
$$

若 $|z|^2+h^2\to\infty$，则 $H/H_{11}\to\operatorname{diag}(1,0)$，对应 $[1:0]$。因而边界作用为 $[u]\mapsto[Au]$，即[[07 Möbius 变换与齐次坐标|齐次坐标中的分式变换]]。

> [!note]- Remark
> $h$ 趋零时，原矩阵的右下角反而发散。乘 $h$ 是为了比较射线方向。极限的行列式为零，它只代表理想边界，已经不属于行列式为 $1$ 的内部。

## 证明的直观思路

若从边界分式出发猜高度该如何变化，分母中出现的 $h^2$ 很难预料。先写成秩一矩阵 $uu^*$，只把左上角增加 $h^2$，行列式就变成 $h^2$。再除以 $h$，既能恢复内部又便于计算微分。

## 复盘

[[15 光锥、天球与洛伦兹变换|光锥与天球]]中的 $T^2-X^2-Y^2-Z^2=\det H$ 解释了符号。行列式为 $1$ 的正定部分位于未来单位双曲面上，边界方向位于未来光锥上，切向量的负行列式恰是长度平方。

## 应用和例子

若 $A=\operatorname{diag}(e^{s/2},e^{-s/2})$，直接代入有

$$
A H(z,h) A^*=H(e^sz,e^sh).
$$

欧氏坐标同时放大，双曲距离却不变。竖直轴上从高度 $1$ 到 $e^s$ 的距离为 $|s|$，边界同时发生伸缩 $z\mapsto e^s z$。

若改取 $A=\begin{pmatrix}1&b\\0&1\end{pmatrix}$，则 $AH(z,h)A^*=H(z+b,h)$，边界和平行于边界的每一层都平移同一个复数 $b$。取 $A=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$ 则有
$$
z'=-\frac{\bar z}{|z|^2+h^2},\qquad
h'=\frac{h}{|z|^2+h^2}.
$$
令 $h\downarrow0$，在 $z\ne0$ 处恰得 $-1/z$。若只把边界公式逐层照搬，高度方向就会漏掉同一个分母。

---
[[证明工具箱]]　·　[[复分析导读]]
