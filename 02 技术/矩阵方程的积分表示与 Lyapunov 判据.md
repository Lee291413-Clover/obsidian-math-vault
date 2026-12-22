---
tags:
  - math
  - tool_idea
  - 类型/技术
---

## 命题

设复方阵 $A,B$ 的特征值实部都严格为正，$C$ 为相应大小的矩阵。则

$$
AX+XB=C\quad\Longleftrightarrow\quad
X=\int_0^\infty e^{-tA}C e^{-tB}\,dt .
$$

特别地，对复方阵 $K$，以下两件事等价。

1. $K$ 的每个特征值都具有严格负的实部。
2. 存在 $W=W^*\succ0$ 使 $KW+WK^*\prec0$。

## 证明

**Step 1**　取 $0<\alpha<\min_{\lambda\in\sigma(A)\cup\sigma(B)}\operatorname{Re}\lambda$。由[[幂零元与 Taylor 多项式截断|Jordan 块上指数的有限展开]]，每个块的指数是 $e^{-t\lambda}$ 乘一个矩阵多项式。因 $t^j e^{-t(\operatorname{Re}\lambda-\alpha)}$ 在 $[0,\infty)$ 上有界，固定换基矩阵的范数可并入常数，故存在 $M$ 使

$$
\|e^{-tA}\|_2+\|e^{-tB}\|_2\le Me^{-\alpha t},\qquad
\|e^{-tA}Ce^{-tB}\|_2\le M^2\|C\|_2e^{-2\alpha t}.
$$

故积分绝对收敛。令 $F(t)=e^{-tA}Ce^{-tB}$，则

$$
F'=-AF-FB,\qquad
AX+XB=-\int_0^\infty F'(t)\,dt=F(0)=C .
$$

**Step 2**　若 $AY+YB=0$，则

$$
\frac{d}{dt}(e^{-tA}Ye^{-tB})
=-e^{-tA}(AY+YB)e^{-tB}=0
\quad\Longrightarrow\quad
Y=\lim_{t\to\infty}e^{-tA}Ye^{-tB}=0 .
$$

两解之差为零，故解唯一。

**Step 3**　若 $K$ 的谱在左半平面，取 $A=-K,\ B=-K^*,\ C=I$。则

$$
W=\int_0^\infty e^{tK}e^{tK^*}\,dt,\qquad
KW+WK^*=-I,\qquad
x^*Wx=\int_0^\infty\|e^{tK^*}x\|^2\,dt>0\quad(x\ne0).
$$

最后一步由被积函数连续且在 $t=0$ 为正得到。反之，取[[左右特征向量的配对|左特征向量]] $q^*K=\lambda q^*$，$q\ne0$，则

$$
0>q^*(KW+WK^*)q=2\operatorname{Re}\lambda\,q^*Wq
\quad\Longrightarrow\quad\operatorname{Re}\lambda<0.
$$

> [!note]- Remark
> 若写成 $K^*P+PK\prec0$，就用右特征向量验证。两种写法由 $P=W^{-1}$ 联系，左右同乘 $P$ 后有 $P(KW+WK^*)P=PK+K^*P$。

## 证明的直观思路

在标量情形，$a,b>0$ 时有 $c/(a+b)=\int_0^\infty e^{-ta}ce^{-tb}\,dt$。矩阵里必须保留 $C$ 的位置，使左边的指数求导产生 $AF$，右边的指数求导产生 $FB$。这也是[[积分因子与矩阵常数变易法|积分因子法]]在两个乘法方向上的一次应用。

## 复盘

代数上的唯一性只要求 $\sigma(A)\cap\sigma(-B)=\varnothing$，见[[10 矩阵的向量化与 Sylvester 方程|Sylvester 方程的向量化]]。例如 $A=B=-1,\ C=1$ 时解为 $-1/2$，上面的积分却发散。使用积分前，必须单独检查无穷远端的边界项。

## 其它视角

若 $x'=Kx$ 且 $P=W^{-1}$，则

$$
\frac d{dt}(x^*Px)=x^*(K^*P+PK)x<0\quad(x\ne0).
$$

欧氏长度可能暂时增大，换成由 $P$ 决定的长度后，平方长度严格下降。[[相合变换与正定二次型的标准化|正定二次型的标准化]]把这个结论化成新坐标下 Hermite 部分负定。

## 应用和例子

**怎样选择度量。** 取 $K=\begin{pmatrix}-1&4\\0&-1\end{pmatrix}$。对 $x=(1,1)^T$，有 $x^*(K^*+K)x=4>0$。另一方面，由 $\int_0^\infty t^j e^{-2t}\,dt=j!/2^{j+1}$（反复分部积分）可得

$$
e^{tK}=e^{-t}\begin{pmatrix}1&4t\\0&1\end{pmatrix},
\qquad W=\begin{pmatrix}9/2&1\\1&1/2\end{pmatrix},
\qquad KW+WK^*=-I .
$$

由 $\det W=5/4$ 与首个对角元为正知 $W\succ0$。这给出一个可以直接验算的递减二次型。

**怎样利用已有输入。** [[21 状态反馈下的可稳定性与可检测性|状态反馈的构造]]用 $C=BB^*$ 代替 $I$。此时 $x^*Wx=\int_0^\infty\|B^*e^{-tA^*}x\|^2dt$。要排除非零核，需要[[20 线性系统的能控性、能观性与秩判据|能控性判据]]，仅靠 $BB^*\succeq0$ 还不够。

- 若要证明一个矩阵函数保序，也可先寻找[[正权积分表示与矩阵函数的保序性|正权积分表示]]。Lyapunov 方程靠每个被积项都是半正定型的相合变换，对数函数则靠平移后两个逆矩阵之差半正定。

---
[[证明工具箱]]
