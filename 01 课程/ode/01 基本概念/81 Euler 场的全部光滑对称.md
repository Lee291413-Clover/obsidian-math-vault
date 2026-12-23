---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/例子
顺序: 81
---

## proposition

在整个 $\mathbb R^2$ 上令 $v(p)=p$。对任一微分同胚 $g:\mathbb R^2\to\mathbb R^2$，有

$$
g_*v=v\quad\Longleftrightarrow\quad \exists A\in\mathrm{GL}(2,\mathbb R)\ \forall p\in\mathbb R^2,\quad g(p)=Ap.
$$

因而 Euler 场的光滑对称群恰为 $\mathrm{GL}(2,\mathbb R)$。

![[Arnold-061.svg|404]]

**图 61**　Euler 场 $v(p)=p$ 的流是伸缩。普通伸缩、旋转、双曲旋转乃至一切可逆线性映射都与它交换。

> [!note]- 原图对照　图 61
> ![[原图-Arnold-061.png|820]]

## 证明

**Step 1**　对可逆线性映射 $A$，有 $dA_p v(p)=Ap=v(Ap)$，所以它是对称。

**Step 2**　反过来，任一对称要与流 $p\mapsto e^tp$ 交换，故 $g(\lambda p)=\lambda g(p)$ 对 $\lambda>0$ 成立。令 $\lambda\downarrow0$ 得 $g(0)=0$。

**Step 3**　按导数定义，$dg_0p=\lim_{\lambda\downarrow0}g(\lambda p)/\lambda=g(p)$。这个导数可逆，故对称群为 $\mathrm{GL}(2,\mathbb R)$。

> [!note]- Remark　若删去原点会怎样
> 在去心平面用极坐标令 $g(r,\theta)=((2+\cos\theta)r,\theta)$。它可逆且与所有正伸缩交换，沿不同射线的放大倍数却不同，甚至不满足 $g(-p)=-g(p)$。延到原点时恰好失去可微性。

^r81-1

## 证明的直观思路

伸缩能把任意点送到离原点任意近的地方。原点处的一阶近似因此可以反过来确定全空间的变换。

## 复盘

在原点的可微性不可删。在穿孔平面上，依方向作不同倍数的伸缩也可能光滑。

---
[[80 向量场与方向场的对称|← 向量场与方向场的对称]]　·　[[ode导读|课程导读]]　·　[[82 用单参数对称群积分的原理|用单参数对称群积分的原理 →]]
