---
tags:
  - math
  - 类型/技术
  - tool_idea
  - 细讲
---

## 命题

设 $\Omega\subset\mathbb R^n$ 为非空开集，$Q$ 是实 $m\times n$ 矩阵空间上的二次型。记 $Du=(\partial_j u_i)$，$|H|^2=\sum_{i,j}H_{ij}^2$。若存在 $\theta>0,\ C\ge0$，使每个 $u\in C_c^\infty(\Omega;\mathbb R^m)$ 都满足
$$
\int_\Omega Q(Du)\,dx\ge\theta\int_\Omega |Du|^2\,dx-C\int_\Omega |u|^2\,dx ,
$$
则对所有 $a\in\mathbb R^m,\ \xi\in\mathbb R^n$，
$$
Q(a\xi^{\mathsf T})\ge\theta |a|^2|\xi|^2.
$$
这称为 Legendre–Hadamard 条件。

## 直观理解

若允许任取矩阵场，把它集中在一点附近就能逐方向检验。梯度却有相容条件。先看只沿 $\xi$ 方向变化的函数 $u(x)=a\,f(\xi\cdot x)$，它的各行梯度都平行于 $\xi$。这解释了为什么检验中自然出现[[矩阵单位与秩一算子|秩一矩阵]]。

## 证明

**Step 1**　记 $R(H)=Q(H)-\theta|H|^2$。取非零的实函数 $\eta\in C_c^\infty(\Omega)$，令 $s=k\xi\cdot x$，
$$
u=a\eta\cos s,\qquad v=a\eta\sin s,\qquad
H=a(\nabla\eta)^{\mathsf T},\qquad K=k\eta\,a\xi^{\mathsf T}.
$$
则
$$
\begin{aligned}
Du&=H\cos s-K\sin s,\\
Dv&=H\sin s+K\cos s,\\
R(Du)+R(Dv)&=R(H)+k^2\eta^2 R(a\xi^{\mathsf T}).
\end{aligned}
$$

> [!note]- Remark　为什么相加恰好消去振荡
> 用[[极化恒等式与交叉项的提取|极化]]写出 $R$ 的对称双线性型 $B$。两式的混合项分别是 $\mp 2B(H,K)\sin s\cos s$，平方项的系数相加则为一。因此这是逐点恒等式，对每个有限的 $k$ 都成立。

**Step 2**　将假设分别用于 $u,v$ 再相加，
$$
k^2 R(a\xi^{\mathsf T})\int_\Omega\eta^2
\ge -C|a|^2\int_\Omega\eta^2-\int_\Omega R(H).
$$
右端与 $k$ 无关。除以 $k^2\int_\Omega\eta^2$，令 $k\to\infty$ 即得结论。

## 证明的直观思路

把线性函数 $a(\xi\cdot x)$ 乘上截断函数，内部的梯度确实如愿，代价是边缘也产生一个梯度。缩小支撑时，两个梯度可能始终同阶。改为固定截断，让函数在内部快速振荡，每次导数落到相位上都会带出一个 $k$。若只有一个余弦，主项还带着 $\sin^2 s$。再用一次正弦，连这个系数也能消去。

## 复盘

- [[伸缩检验与量纲平衡|伸缩检验]]同时改变支撑和导数。这里固定支撑，单独改变频率，可以压低零阶误差的相对大小。
- 若 $m=1$，每个行向量都是这种形式，就能检查全部方向。若 $m,n\ge2$，仅从一次振荡得到的矩阵只有秩一或零。将几束波叠在一起时，还要处理不同相位之间的交叉项。
- [[快速周期调制的平均：非零频率被平均掉|快速周期调制的平均]]处理单个振荡因子的极限。二次型允许把两个相差四分之一周期的试验相加，直接在积分前消去振荡。

## 高阶/现代视角

**只检查秩一方向，能否反推原来的积分估计？** 若 $Q$ 与位置无关，答案是肯定的，而且可以取 $C=0$。仍记 $R(H)=Q(H)-\theta|H|^2$。将 $u$ 在 $\Omega$ 外补零，采用积分核为 $(2\pi)^{-n/2}e^{-ix\cdot\xi}$ 的 Fourier 变换。写 $i\widehat u(\xi)=a(\xi)+i b(\xi)$，其中 $a,b$ 为实向量，则
$$
\widehat{Du}(\xi)=(a(\xi)+ib(\xi))\xi^{\mathsf T}.
$$
对 $R$ 中每一对实分量的乘积用[[平方可积函数的 Fourier 变换与正算子的可逆性|Plancherel 恒等式]]并取实部，得
$$
\begin{aligned}
\int_\Omega R(Du)\,dx
&=\int_{\mathbb R^n}\!\bigl[
 R(a(\xi)\xi^{\mathsf T})+R(b(\xi)\xi^{\mathsf T})\bigr]\,d\xi\\
&\ge0.
\end{aligned}
$$
一次试验只能指定一个方向。反过来分解任意梯度时，每个频率上的实部和虚部都恰好是这样的方向。

> [!note]- Remark　系数随位置变化时
> 在平面上取 $Q_x(H)=|H|^2-\rho(x)\det H$，其中 $\rho\ge0$ 光滑紧支且不恒为零。它在每个秩一方向都等于模长平方。取光滑紧支的 $\eta$ 在 $\rho$ 的支撑附近恒为一，令 $u(x)=\eta(x)x$。该处 $Du=I_2$，所以
> $$
> \int_{\mathbb R^2}\bigl(Q_x(Du)-|Du|^2\bigr)\,dx
> =-\int_{\mathbb R^2}\rho(x)\,dx<0.
> $$
> 这排除的是以同一个 $\theta=1$ 并取 $C=0$ 的逆推。若允许低阶误差项，需要另作估计。

## 应用和例子

**为什么不能要求每个矩阵方向都满足同一估计。** 在二维取
$$
Q(H)=|H|^2-3\det H.
$$
若 $u=(u_1,u_2)$ 光滑紧支，则
$$
\det Du
=\partial_1(u_1\partial_2 u_2)-\partial_2(u_1\partial_1u_2),
\qquad\int_\Omega\det Du=0.
$$
故原积分估计在 $\theta=1,C=0$ 时甚至取等。每个秩一矩阵的行列式也为零，而 $Q(I_2)=2-3=-1$。积分看不到的这一项，足以改变满秩方向上的符号。

- [[从积分不等式恢复系数矩阵的椭圆性|从积分估计恢复椭圆性]]允许系数随位置变化。先用两个相位选定方向，再在 Lebesgue 点附近缩小振幅函数的支撑。
