---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/例子
顺序: 344
---

## definition

设 $l>0$，$q\in C^\infty([0,l],\mathbb R)$。两端固定的弦对应以下 **Sturm–Liouville 边值问题**。

$$
x''+(q(t)+\lambda)x=0,\qquad x(0)=x(l)=0 .
$$

若对某个 $\lambda\in\mathbb R$ 存在 $x\in C^2([0,l],\mathbb R)$，$x\not\equiv0$ 满足方程和两端条件，则称 $\lambda$ 为**特征值**，称这样的 $x$ 为该特征值的**特征函数**。

![[Arnold-203.svg|558]]

**图 203**　每升高一个振型，弦内多一个不动的节点。两端对所有振型都固定。

> [!note]- 原图对照　图 203
> ![[原图-Arnold-203.png|820]]

## 补充

**不同频率的振型为什么正交**

令 $u,v$ 分别对应特征值 $\lambda,\mu$，两者满足相同的零端点条件。将两方程交叉相乘后相减，

$$
(u'v-uv')'=(\mu-\lambda)uv .
$$

两端的边界项都为零，故 $(\mu-\lambda)\int_0^l u(t)v(t)\,dt=0$。当 $\lambda\ne\mu$ 时，两个实特征函数在 $L^2(0,l)$ 内积下正交。这与恒等式在 Sturm 比较定理中的用法恰好呼应，那里利用的是被积函数的符号，这里利用的是两个边界项都消失。

## 应用和例子

当 $q=0$，$\lambda\le0$ 时非零解不能有两个零点。若 $\lambda>0$，左端条件排掉余弦，右端要求 $\sqrt\lambda\,l=k\pi$。故 $\lambda_k=(k\pi/l)^2$，对应 $x_k(t)=\sin(k\pi t/l)$，$k=1,2,\ldots$。

---
[[143 Sturm 比较定理|← Sturm 比较定理]]　·　[[ode导读|课程导读]]　·　[[145 特征值无穷多与高阶渐近式|特征值无穷多与高阶渐近式 →]]
