---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 62
---

## proposition

对 $n\ge0$，令

$$
P_n(z)=\frac1{2^n n!}\frac{d^n}{dz^n}(z^2-1)^n.
$$

若 $s^2=z^2-1$，则

$$
P_n(z)=\frac1\pi\int_0^\pi(z+s\cos t)^n\,dt.
$$

## 直观理解

要算 $n$ 次导数，照乘积法则展开会出现很多项。若能让 $(Z^2-1)/(Z-z)$ 在一条圆周上变成常数加一项余弦，积分就只剩随角度变化的一个实参数了。

## 证明

**Step 1**　先设 $s\ne0$。对 $F(Z)=(Z^2-1)^n$ 用[[33 Cauchy 高阶导数公式|Cauchy 高阶导数公式]]，

$$
P_n(z)=\frac1{2\pi i}\oint_{|Z-z|=|s|}
\left(\frac{Z^2-1}{2(Z-z)}\right)^n\frac{dZ}{Z-z}.
$$

**Step 2**　取 $Z=z+se^{it}$，则

$$
\frac{Z^2-1}{2(Z-z)}
=z+\tfrac12\left(se^{it}+\frac{z^2-1}{s}e^{-it}\right)
=z+s\cos t,\qquad \frac{dZ}{Z-z}=i\,dt.
$$

由 $\cos(2\pi-t)=\cos t$ 得结论。

> [!note]- Remark
> $s$ 可以是复数。圆的半径是 $|s|$，辐角决定起点。换成 $-s$ 只需在最后积分中作 $t\mapsto\pi-t$。

**Step 3**　$z\to\pm1$ 时 $|s|\to0$，被积函数一致趋于 $(\pm1)^n$。故等式连续延伸到两端点。

## 证明的直观思路

圆的半径本来可以任取。把商拆成常数、一次项与倒数项，会看到后两项的角频率正好相反。让它们的系数也相同，便能合成余弦，这才决定了半径和起始相位。

## 复盘

首项为 $2^{-n}\binom{2n}n z^n$，所以次数恰为 $n$。利用 $\cos t$ 的平均为零、$\cos^2t$ 的平均为 $1/2$，得 $P_1=z,\ P_2=(3z^2-1)/2$。若 $-1\le x\le1$，取 $s=i\sqrt{1-x^2}$，则

$$
|x+s\cos t|^2=x^2+(1-x^2)\cos^2t\le1\quad\Longrightarrow\quad |P_n(x)|\le1.
$$

## 应用和例子

同一个 Rodrigues 公式在实区间上可直接分部积分，得到[[28 Legendre 多项式的正交性、递推与微分方程|Legendre 多项式的正交性、递推与微分方程]]。

---
[[34 Cauchy 估计|上一页]]　·　[[复分析导读|复分析目录]]　·　[[36 Morera 定理|下一页]]
