---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/定理
  - 细讲
顺序: 159
---

## theorem

设 $H:U\subseteq\mathbb R^{2n}\to\mathbb R$ 光滑且不显含时间，$U$ 开。令 $X_H=(\nabla_pH,-\nabla_qH)$。则 $dH_z(X_H(z))=0$ 对一切 $z\in U$ 成立。换言之，正则方程

$$
\dot q_i=\frac{\partial H}{\partial p_i},\qquad \dot p_i=-\frac{\partial H}{\partial q_i}\quad(1\le i\le n)
$$

的每条解 $\gamma:I\to U$ 都满足 $H(\gamma(t))=H(\gamma(s))$，其中 $s,t\in I$ 任意。

## 证明

**Step 1**　沿运动，先将 $dH=\sum_i(H_{q_i}dq_i+H_{p_i}dp_i)$ 作用于相速度。

> [!note]- Remark　把相空间上的等式拉回到时间轴
> 令 $\gamma(t)=(q(t),p(t))$。空间一形式 $dH$ 通常不为零，沿某条解的拉回却满足 $\gamma^*dH=d(H\circ\gamma)=dH_{\gamma(t)}(X_H)\,dt$。守恒要求它在速度方向上取值为零，仍允许横向移动时能量改变。

^r159-1

**Step 2**　代入正则方程，

$$
\begin{gathered}
\dot q_i=H_{p_i},\quad \dot p_i=-H_{q_i} \\[3pt]
\Longrightarrow\quad
\dot H=\sum_i(H_{q_i}H_{p_i}-H_{p_i}H_{q_i})=0 .
\end{gathered}
$$

## 证明的直观思路

两组偏导在运动方程里交换位置并带一个负号。能量的变化率就是两组相同乘积相减。

## 复盘

若 $H$ 显含时间，同一计算只消去相空间部分，沿解还有 $dH/dt=H_t$。

## 补充

**用交替性理解正负号**

取辛形式 $\omega=\sum_i dq_i\wedge dp_i$，并约定 $(\iota_X\omega)(Y)=\omega(X,Y)$。按本页的正则方程，

$$
\iota_{X_H}\omega=\sum_i(\dot q_i\,dp_i-\dot p_i\,dq_i)=dH .
$$

把两侧同时作用于 $X_H$，即得 $dH(X_H)=\omega(X_H,X_H)=0$。带坐标的逐项抵消来自二形式的反对称性。若 $H=H(t,q,p)$，同样计算只消去空间部分，沿解仍有 $dH/dt=\partial_t H$。

---
[[61 轨道极限对连续第一积分的限制|← 轨道极限对连续第一积分的限制]]　·　[[ode导读|课程导读]]　·　[[63 非奇点附近的独立第一积分|非奇点附近的独立第一积分 →]]
