---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/例子
  - 细讲
顺序: 375
---

## proposition

取各自定义域上的欧氏距离。六个映射中，欧氏范数和闭单位圆盘上的复平方满足全局 Lipschitz 条件。实轴上的平方、正半轴上的平方根、双曲型根式以及补零后的 $x\log x$ 均不满足。对一般度量空间上的自映射，还有 $\text{压缩}\Rightarrow\text{Lipschitz 连续}\Rightarrow\text{一致连续}$。

## 证明

**Step 1**　在 $\mathbb R$ 上取 $x=n+1,y=n$，平方映射的差商是 $2n+1$。在 $(0,\infty)$ 取 $x=4h,y=h$，平方根的差商为 $1/(3\sqrt h)$。

**Step 2**　在 $\mathbb R^2$ 上，

$$
\big||x|-|y|\big|\le |x-y|.
$$

换成 $f(x_1,x_2)=\sqrt{x_1^2-x_2^2}$，定义域为 $x_1^2\ge x_2^2$。取 $u=(1+h,1),w=(1,1)$，则

$$
\frac{|f(u)-f(w)|}{|u-w|}=\frac{\sqrt{2h+h^2}}h\to\infty\quad(h\downarrow0).
$$

> [!note]- Remark　范数在原点不可微
> 第三个例子只用了三角不等式。在一点不能求导并不妨碍控制所有割线斜率。

^r375-1

**Step 3**　对 $f(x)=x\log x$、$0<x<1$，补 $f(0)=0$，差商绝对值为 $|\log x|\to\infty$。对 $|z|,|w|\le1$，

$$
|z^2-w^2|=|z-w|\,|z+w|\le2|z-w|.
$$

**Step 4**　压缩条件就是取 $L=\lambda<1$ 的 Lipschitz 条件。给定 $\varepsilon>0$，令 $\delta=\varepsilon/(1+L)$，则 $\rho(x,y)<\delta$ 蕴含 $\rho(Ax,Ay)\le L\rho(x,y)<\varepsilon$。这个 $\delta$ 与选点无关。

## 证明的直观思路

正面证明寻找对所有点对都有效的分解。否定时只需一族差商无界的点对。

## 复盘

先确定定义域。平方在无界实轴和有界复圆盘上的答案就不同。

反向推理不成立。恒等映射满足 $L=1$，在至少有两点的空间上却不压缩。平方根在正半轴上一致连续，因为 $|\sqrt x-\sqrt y|\le\sqrt{|x-y|}$，前面的割线估计则排除了 Lipschitz 条件。

[[13 Lipschitz 条件|Lipschitz 条件]]　差商无界可以否定统一的 Lipschitz 界，单点不可微却不足以否定它。

---
[[13 Lipschitz 条件|← Lipschitz 条件]]　·　[[ode导读|课程导读]]　·　[[15 凸紧集上的导数界与 Lipschitz 条件|凸紧集上的导数界与 Lipschitz 条件 →]]
