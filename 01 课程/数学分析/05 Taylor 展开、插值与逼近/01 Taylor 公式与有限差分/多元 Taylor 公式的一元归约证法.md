---
tags:
- math
- 数学分析
- 类型/公式
- 细讲
出处: 数分.docx
原稿段: 404–407
理论块: 多项式理论
理论代码: P
aliases:
- "05 多元 Taylor 公式的一元归约证法"
- "02 多元 Taylor 公式的一元归约证法"
块内顺序: 2
块内总数: 5
知识大类: "Taylor 展开、插值与逼近"
大类序号: 5
专题: "Taylor 公式与有限差分"
专题序号: 1
专题内顺序: 3
专题内总数: 6
---

Taylor公式: $f(\vec{x}+\vec{h})=\sum\limits_{k=0}^{n}\frac{1}{k!}(\vec{h}\cdot\nabla)^{k}f(\vec{x})+R_{n}$

$$
\begin{aligned}&R_{n}=\frac{1}{(n+1)!}(\vec{h}\cdot\nabla)^{n+1}f(\vec{x}+\theta\vec{h})\\&\quad =\int_{0}^{1}\frac{(1-t)^{n}}{n!}(\vec{h}\cdot\nabla)^{n+1}f(\vec{x}+t\vec{h})dt=o(||\vec{h}||)^{n+1}\text{,}\end{aligned}
$$

$\theta\in(0,1)$

$n=2$ : 

$$
f(\vec{x}+\vec{h})=f(\vec{x})+(\vec{h}\cdot\nabla)f(\vec{x})+\frac{1}{2}\vec{h}^{T}H(x)\vec{h}+R_{2}
$$

$$
H(x)=\left(\begin{matrix}f_{11}&\cdots&f_{1n}\\\vdots&&\vdots\\f_{n1}&\cdots&f_{nn}\end{matrix}\right)\text{,}
$$

$f_{ij}=\frac{\partial^{2}f}{\partial x^{i}\partial x^{j}}$

> [!note]- Remark
> 原稿余项末尾的 $o(\|\vec{h}\|)^{n+1}$ 写法偏强：当 $f\in C^{n+1}$ 时，一般只能断言 $R_n=O(\|h\|^{n+1})$（从而 $R_n=o(\|h\|^n)$）。例如取 $f(t)=t^{n+1}$ 在 $0$ 点展开，恰有 $R_n/h^{n+1}=1$。

## 证明思路

将位移 $h$ 视为沿直线走完的一步，令 $g(t)=f(x+th)$，那么待求的 $f(x+h)$ 就是 $g(1)$。这样只需对一元函数 $g$ 在 $[0,1]$ 上作 Taylor 展开，多元高阶偏导数会在反复套用链式法则时自然生成。

## 补证与余项

**Step 1**　设实值函数 $f$ 在包含线段 $[x,x+h]$ 的邻域内属于 $C^{n+1}$。定义一元函数 $g(t):=f(x+th)$ 与方向导数算子 $D_h:=\sum_i h_i\partial_i$（$h_i$ 为常数），反复施用链式法则得各阶导数：

$$
g'(t) = \sum_i h_i \partial_i f(x+th) = D_h f(x+th) \implies g^{(k)}(t) = D_h^k f(x+th) \quad (0\le k\le n+1).
$$

**Step 2**　对一元函数 $g\in C^{n+1}([0,1])$ 在 $t=0$ 处作 $n$ 阶 Taylor 展开并取 $t=1$，得积分余项形式：

$$
f(x+h) = g(1) = \sum_{k=0}^n \frac{D_h^k f(x)}{k!} + R_n, \qquad R_n = \int_0^1 \frac{(1-t)^n}{n!} D_h^{n+1}f(x+th)\,dt.
$$

由于积分核 $(1-t)^n/n!\ge 0$ 且 $\int_0^1 \frac{(1-t)^n}{n!}\,dt = \frac{1}{(n+1)!}$，由积分第一中值定理立得 Lagrange 余项：

$$
\exists\theta\in(0,1):\qquad R_n = \frac{1}{(n+1)!} D_h^{n+1}f(x+\theta h).
$$

**Step 3**　当 $n=2$ 时，记 Hessian 矩阵 $H_f(x)=(\partial_i\partial_j f(x))_{ij}$，二阶展开项自然化为二次型：

$$
\frac{1}{2!} D_h^2 f(x) = \frac{1}{2}\sum_{i,j} h_i h_j \partial_i\partial_j f(x) = \frac{1}{2} h^T H_f(x) h.
$$

例如 $f(x,y)=xy$ 在原点的 Hessian 矩阵为 $\left(\begin{smallmatrix}0&1\\1&0\end{smallmatrix}\right)$，对应二阶项为 $h_1h_2$——混合偏导数在矩阵乘法中对称出现两次，恰好抵消系数 $1/2$。

## 回看证明

算子 $D_h^k$ 每次求导都会乘出一个分量 $h_i$，因而 $D_h^k f(x)$ 是关于位移 $h$ 的 $k$ 次齐次多项式：将 $h$ 缩放为一半时，一阶项缩为 $1/2$，二阶项缩为 $1/4$。正因如此，在驻点（$\nabla f(x)=0$）处，一阶项消失后便由二阶项（Hessian 二次型）率先决定函数沿各方向的增减趋势。

---

> **知识大类**　[[00 Taylor 展开、插值与逼近总览|05 · Taylor 展开、插值与逼近]]
> **所属专题**　[[00 Taylor 展开、插值与逼近总览#01 · Taylor 公式与有限差分|Taylor 公式与有限差分]]　·　专题内顺序 **03 / 06**
> **专题路线**　上一篇：[[Taylor余项的Cauchy形式：p次幂与待定常数|02 · Taylor余项的Cauchy形式：p次幂与待定常数]]　｜　下一篇：[[二项式展开消去根式：有限差分极限|04 · 二项式展开消去根式：有限差分极限]]　｜　[[数学分析导读|返回专题地图]]
> **原稿**　[数分.docx](file:///C:/Users/djh/Desktop/%E6%95%B0%E5%88%86.docx)
