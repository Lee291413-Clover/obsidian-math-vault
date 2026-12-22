---
tags:
- math
- 复分析
- 类型/定理
- 细讲
aliases:
- 柯西–黎曼方程
- C-R 方程
顺序: 12
出处: 复分析.docx
原稿段: 15–21
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## theorem

C-R equations: $z=x+iy$ , $f(z)=u(x,y)+iv(x,y)$ . $f$ 可微iff $\frac{\partial u}{\partial x}=\frac{\partial v}{\partial y},\frac{\partial u}{\partial y}=-\frac{\partial v}{\partial x}$

$$
\begin{aligned}&\alpha+i\beta=l:={f'}=u_{x}+iv_{x}\\&\quad =v_{y}-iu_{y},\det(J(f;a))=|{f'}(a)|^{2}\end{aligned}
$$

**Theorem:** 复线性(:= $A(l_{1}z_{1}+l_{2}z_{2})=l_{1}A(z_{1})+l_{2}A(z_{2})$ ) $\iff$ C-R方程 $\iff$ $A(i)=iA(1)$

> [!note]- Remark
> 这里 $f$ 在所论点实全可微，$A=Df(a)$ 为实线性。这个前提见原稿紧接着的线性代数解释。

## 直观理解

把平面里的向量 $1$ 转过 $90^\circ$，得到 $i$。若一个线性映射把 $1$ 映到 $2+i$，它能把 $i$ 映到哪里？按实线性，两个基向量的像可以各自独立指定；按复线性，$i$ 的像则被完全锁定为 $i(2+i)=-1+2i$。

![[复线性映射下两个基向量的像.svg]]

设 $A:\mathbb C\to\mathbb C$ 实线性，即对实数 $s,t$ 有 $A(sz+tw)=sA(z)+tA(w)$。若等式对复数系数也成立，就称 $A$ 复线性。由于每个复数都写得成 $x+iy$，只要检查乘以 $i$ 这一步。

### 线性代数视角

**Remark:** 线性代数视角:看作 $f=u+iv:\mathbb{R}^{2}\to\mathbb{R}^{2}$ , $J_{f}\in M_{2}(\mathbb{R})$

复可微定义中 

$$
lz\iff A(z):=A\left(\begin{matrix}x\\y\end{matrix}\right)\text{,}
$$

$A\in M_{2}(\mathbb{R})$ 是复线性变换

全可微定义中 $J_{f}\in M_{2}(\mathbb{R})$ 是实线性变换,加上复线性的条件后 $J_{f}(z)\iff A(z)$

## proof

**Step 1**　由复线性立得 $A(i\cdot 1)=iA(1)$。

**Step 2**　反过来，若 $A(i)=iA(1)$，则只用实线性就得到

$$
A(x+iy)=xA(1)+yA(i)=(x+iy)A(1).
$$

这就是乘以固定复数 $c=A(1)$，自然满足复线性。若记 $Jz=iz$ 为逆时针旋转 $90^\circ$，该条件也可写成 $AJ=JA$，即先旋转与后旋转结果相同。

设 $f(x+iy)=u(x,y)+iv(x,y)$ 在 $a$ 处实可微，其实微分 $A=Df(a)$ 的两列分别记录沿实轴与虚轴的变化：

$$
\begin{aligned}&A(1)=\binom{u_x}{v_x},\qquad A(i)\\&\quad =\binom{u_y}{v_y},\qquad iA(1)=\binom{-v_x}{u_x}.\end{aligned}
$$

令后两列相等，即得 Cauchy–Riemann 方程 $u_x=v_y,\ u_y=-v_x$。由[[11 复可微与实全微分|复可微与实全微分]]，在实可微的前提下，这两式与复可微等价，且

$$
\begin{aligned}&f'(a)=u_x+iv_x=v_y-iu_y,\qquad\det Df(a)\\&\quad =u_x^2+v_x^2=|f'(a)|^2.\end{aligned}
$$

## 证明的直观思路

平面上的实线性映射完全由 $1$ 与 $i$ 的像决定；要求 $A(i)=iA(1)$ 便由矩阵的第一列唯一确定了第二列，将这一向量等式写成坐标形式，恰好就是两条 Cauchy–Riemann 方程。

## 复盘

在实线性已经成立的前提下，只需在一组基上检验 $A(iz)=iA(z)$。由于第二个基向量恰为 $i$ 倍的第一个，最终只剩 $A(i)=iA(1)$ 这一条复数等式，实部与虚部分别对应两条 C–R 方程。

## 补充

### 如果只有偏导数

> [!note]- Remark　所需条件
> 只在一点存在四个偏导数并满足 C–R 方程并不足以推出复可微。取 $f(0)=0$，在 $z\ne 0$ 处令 $f(x+iy)=xy/(x^2+y^2)$。沿两条坐标轴 $f$ 恒为零，故原点的四个偏导数均为零；但沿直线 $y=x\ne 0$ 它恒等于 $1/2$，在原点甚至不连续。若四个偏导数在邻域内连续，则能保证实全可微性。

**怎样复用这个判断？** 想证明积分定义的复函数全纯，先用实分析求出两列，再检验它们的关系。[[32 复参数积分求导的 Leibniz 引理|复参数积分求导的 Leibniz 引理]]正是这样做的。

**把两条实方程写成一个复方程。** 用 $z,\bar z$ 分解实微分，Cauchy–Riemann 方程便合并为 $\partial_{\bar z}f=0$；此时复导数就是 $\partial_z f$。这一写法的来源与适用范围见[[25 Wirtinger 导数与全纯判别|Wirtinger 导数与全纯判别]]。

## 其它视角

### 极坐标形式

在 $r>0$ 处，单位径向量为 $e^{i\theta}$，把它乘 $i$ 得到单位切向量 $ie^{i\theta}$。改变辐角 $d\theta$ 所走的弧长是 $r\,d\theta$，因此对实可微的 $f=u+iv$，复线性的条件为

$$
\frac1r f_\theta=i f_r
\iff u_r=\frac1r v_\theta,\quad v_r=-\frac1r u_\theta.
$$

取 $u=\log r,v=\theta$，在连续选定辐角的邻域里两式都成立，由 $f_r=e^{i\theta} f'(z)$ 得 $f'=1/z$。这说明[[16 割平面上的全纯对数|割平面上的全纯对数]]所需的割线是为了单值性。

### 模与辐角的微分

设 $f$ 在所考察的邻域内全纯且不为零，局部写成 $f=Re^{i\Psi}$，其中 $\Psi$ 是光滑的辐角分支。将 $f_y=if_x$ 两边除以 $e^{i\Psi}$，比较实虚部，得

$$
R_x=R\Psi_y,\qquad R_y=-R\Psi_x.
$$

等价地，$\log R,\Psi$ 满足 Cauchy–Riemann 方程。零点处不能直接除以 $R$。

![[07 数学插图/复分析专题/小正方形的两条边与柯西黎曼方程.png|600]]

![[07 数学插图/复分析专题/极坐标中径向和切向的等长条件.png|600]]

在直角坐标中，纵边向量是横边向量的 $i$ 倍。在极坐标中，同样的正方形要取 $dr=r\,d\theta$。若像也取极坐标 $f=Re^{i\Psi}\ne0$，比较两边的实虚部就有

$$
R_\theta=-rR\Psi_r,\qquad R\Psi_\theta=rR_r,\qquad
f'=e^{-i\theta}f_r=\frac{f_\theta}{iz}.
$$

当一族圆弧的像已知是平行直线时，这两个方程甚至能[[17 同心圆族与对数映射的刚性|确定直线间距]]。

逐点成立的方程加上实全微分，先确定 $f$ 在每一点都复可微。要进一步推出 $f'$ 连续，可用[[14 全纯函数的局部光滑性与矩形积分|矩形细分与圆周平均]]。这一步不把偏导连续当作先决条件。

## 应用和例子

例如 $z\mapsto z^2$ 在 $1+i$ 处 Jacobi 矩阵的两列为 $(2,2)^T,(-2,2)^T$，第二列正是第一列逆时针转 $90^\circ$。

### 方格的两条边

![[07 数学插图/复分析专题/扇形网格下的平方映射.png|600]]

![[07 数学插图/复分析专题/直角双曲线网格与平方映射.png|600]]

平方映射下，$x^2-y^2$ 与 $2xy$ 的等值线是两族双曲线。梯度为 $(2x,-2y),(2y,2x)$，既正交又等长，原点除外。因此两条等长且正交的微小线段，其像在一阶近似下仍等长且正交。

![[07 数学插图/复分析专题/交角与两条短弦.png|600]]

![[07 数学插图/复分析专题/实微分作用在切向量上.png|600]]

![[07 数学插图/复分析专题/平方映射的局部旋转角.png|600]]

取 $z=re^{i\theta}\ne0$。点的位置从辐角 $\theta$ 变到 $2\theta$，由它发出的每个小向量却只转 $\theta$，

$$
D(z^2)=\begin{pmatrix}2x&-2y\\2y&2x\end{pmatrix}
=2r\begin{pmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{pmatrix}.
$$

若改取 $u=x^2+y^2,v=y/x$，两族等值线仍是正交的圆和直线。可在 $(1,0)$ 处微分为 $\operatorname{diag}(2,1)$，方向 $(1,1)$ 与横轴的交角由 $\pi/4$ 变为 $\arctan(1/2)$。此时 $u_x=2\ne v_y=1$。其实怎样选 $v$ 都无济于事，因为 $\Delta u=4$，它不可能是全纯函数的实部。

---
[[11 复可微与实全微分|上一页]]　·　[[复分析导读|复分析目录]]　·　[[13 局部常值函数与连通性|下一页]]
