---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/定义
顺序: 92
---

## definition

设 $g^s(x,y)=(e^{\alpha s}x,e^{\beta s}y)$，$U$ 对其不变。函数 $f:U\to\mathbb R$ 在权 $(\alpha,\beta)$ 下为 **$r$ 次拟齐次函数**，指

$$
\forall p\in U,\quad\forall s\in\mathbb R,\qquad f(g^s p)=e^{rs}f(p).
$$

对非零多项式 $f=\sum c_{ij}x^iy^j$，这等价于所有非零项的指数点 $(i,j)$ 均在 $\alpha i+\beta j=r$ 上。

![[Arnold-068.svg|523]]

**图 68**　单项式 $x^py^q$ 的权为 $\alpha p+\beta q$。若多项式拟齐次，所有非零项的指数点都在一条直线上。

> [!note]- 原图对照　图 68
> ![[原图-Arnold-068.png|820]]

## 应用和例子

$x^2y+y^4$ 要有权 $1$，需 $2\alpha+\beta=4\beta=1$，即 $\alpha=3/8,\ \beta=1/4$。沿群参数求导得到加权 Euler 关系 $\alpha xf_x+\beta yf_y=rf$，反向可检验 $e^{-rs}f(g^s(x,y))$ 的导数为零。

---
[[91 拟齐次方程的降阶坐标|← 拟齐次方程的降阶坐标]]　·　[[ode导读|课程导读]]　·　[[93 拟齐次方程右端的权|拟齐次方程右端的权 →]]
