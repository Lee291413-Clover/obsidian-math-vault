---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/定理
顺序: 275
---

## theorem

设 $A\in M_n(\mathbb R)$，$\operatorname{Re}\lambda>0$ 对所有 $\lambda\in\sigma_{\mathbb C}(A)$ 成立。则存在实对称正定矩阵 $P$，使

$$
\begin{gathered}
V(x)=x^{\mathsf T}Px, \\[3pt]
dV_x(Ax)=x^{\mathsf T}(A^{\mathsf T}P+PA)x>0\quad (x\ne0).
\end{gathered}
$$

等价地，在内积 $\langle x,y\rangle_P=x^{\mathsf T}Py$ 下，每个非零 $x$ 都满足 $\langle x,Ax\rangle_P>0$，因而 $x$ 与 $Ax$ 的夹角小于 $\pi/2$。

## 直观理解

要把螺线变成射线，最自然的是让每条轨道穿过单位球时保持原点位不变，以后按相同时间沿射线走。但特征值实部全正也不能保证普通欧氏长度每一刻都在变大。例如 $A=\begin{pmatrix}1&6\\0&1\end{pmatrix}$，在 $x=(1,-1)$ 处 $2x^\mathsf T Ax=-8$。一条轨道可能反复穿过普通球面，拿交点标记轨道便会产生歧义。

内积给出 $dV_x(Ax)=2\langle x,Ax\rangle$。水平椭球 $V=1$ 的切空间为 $\ker dV_x$，因此正号表示向量场严格向外穿过椭球。二次齐次性把椭球上的正号传给每个非零点。

![[Arnold-155.svg|533]]

**图 155**　水平椭球的每一点都被速度箭头向外穿过。

> [!note]- 原图对照　图 155–156
> ![[原图-Arnold-155-156.png|820]]

![[Arnold-156.svg|597]]

**图 156**　先在复空间的实化上构造正定二次型，再把它限制到原实子空间。

所需的定量形式为

$$
\alpha V(x)\le dV_x(Ax)\le\beta V(x).
$$

其中 $0<\alpha\le\beta$ 与 $x$ 无关。

## 补充

**为什么要另选内积**

取 $A=\left(\begin{smallmatrix}1&4\\0&1\end{smallmatrix}\right)$。两根实部都为正，但对 $x=(1,-1)$ 有 $\langle x,Ax\rangle=-2$，欧氏长度开始时反而缩短。

改取 $V=x_1^2+5x_2^2$，则

$$
\begin{gathered}
\dot V=2x_1^2+8x_1x_2+10x_2^2 \\[3pt]
=2(x_1+2x_2)^2+2x_2^2>0
\end{gathered}
$$

对所有 $x\ne0$ 成立。于是每条轨道都从小椭圆向大椭圆运动，适合作为随后构造时间坐标的截面。

[[79 Lyapunov 函数的构造与导数估计|Lyapunov 函数的构造与导数估计]]　后续证明 · 上三角化和正定性的开放性给出所需的二次型。

---
[[74 引理三　全膨胀系统的标准形|← 引理三　全膨胀系统的标准形]]　·　[[ode导读|课程导读]]　·　[[76 在复特征基中构造单调的长度平方|在复特征基中构造单调的长度平方 →]]
