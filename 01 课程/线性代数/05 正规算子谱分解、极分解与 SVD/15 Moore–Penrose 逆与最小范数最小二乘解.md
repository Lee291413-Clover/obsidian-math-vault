---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
aliases:
  - 加号逆
  - Moore–Penrose 广义逆
  - 伪逆
顺序: 119
---

## theorem

设 $A\in\mathbb R^{m\times n}$，向量的长度均取欧氏范数。存在唯一的 $G\in\mathbb R^{n\times m}$ 满足

$$
AGA=A,\qquad GAG=G,\qquad (AG)'=AG,\qquad (GA)'=GA.
$$

## definition

称 $G$ 为 $A$ 的 **Moore–Penrose 逆**，记作 $A^+$。

## theorem · 最小范数最小二乘解

对任意 $b\in\mathbb R^m$，有

$$
\begin{aligned}
AA^+&=P_{\operatorname{im}A},&
A^+A&=P_{(\ker A)^\perp},\\
\underset{x}{\operatorname{argmin}}\,\|Ax-b\|
&=A^+b+\ker A.
\end{aligned}
$$

这里 $P_W$ 表示到子空间 $W$ 的正交投影。在所有使残差最小的向量中，唯一长度最小的是 $x_*=A^+b$。

## 直观理解

考虑方程 $x_1+x_2=2$。点 $(2,0)$ 和 $(1,1)$ 都是解，残差同为零，可它们到原点的距离不同。再加上一个方程 $0=1$，方程组便无解了，但那条直线上的每一点都使残差最小。

这里有两次选择。先在**值域**里找离 $b$ 最近的点，再在这个点的**全部原像**里找离原点最近的点。前一次决定了拟合结果 $Ax$，后一次才决定用哪个 $x$ 实现它。

## 证明

**Step 1**　记 $N=\ker A$，$R=\operatorname{im}A$。对 $x=u+v$，$u\in N^\perp$，$v\in N$，有 $Ax=Au$。因此

$$
B=A|_{N^\perp}:N^\perp\to R,\qquad
\operatorname{im}B=R,\qquad\ker B=N\cap N^\perp=\{0\}.
$$

令 $G=B^{-1}P_R$，则

$$
AGb=P_Rb,\qquad GAx=B^{-1}Au=u=P_{N^\perp}x .
$$

两者为正交投影，故对称。又

$$
AGA=P_RA=A,\qquad GAG=P_{N^\perp}G=G.
$$

**Step 2**　证明四个条件唯一确定了 $G$

若 $H$ 也满足这四个条件，则 $AH$ 与 $HA$ 对称，且

$$
(AH)^2=(AHA)H=AH,\qquad (HA)^2=H(AHA)=HA.
$$

若 $E=E'=E^2$，则

$$
x=Ex+(I-E)x,\quad E(I-E)=0,\quad
(Ex,z)=(x,Ez)=0\quad(z\in\ker E).
$$

故 $E=P_{\operatorname{im}E}=P_{(\ker E)^\perp}$。取 $E=AH$，得

$$
AH(Ax)=Ax,\quad \operatorname{im}(AH)\subseteq R
\Longrightarrow \operatorname{im}(AH)=R
\Longrightarrow AH=P_R .
$$

另一方面，

$$
HAx=0\ \Longrightarrow\ Ax=AHAx=0,\qquad
Ax=0\ \Longrightarrow\ HAx=0.
$$

故 $\ker(HA)=N$，$HA=P_{N^\perp}$。由

$$
Hb=HAHb\in N^\perp,\qquad B(Hb)=AHb=P_Rb
$$

及 $B$ 的单射性，

$$
Hb=B^{-1}P_Rb=Gb.
$$

> [!note]- Remark
> 为何还要条件 $HAH=H$？取 $A=\operatorname{diag}(1,0)$、$H=\operatorname{diag}(1,t)$。无论 $t$ 取何值，$AH=HA=A$ 且 $AHA=A$，但 $He_2=te_2$ 可以任意改变。$HAH=H$ 才迫使 $t=0$，排除了输出中多余的核分量。

**Step 3**　由[[03 子空间正交投影矩阵与误差分解|正交投影的误差分解]]，$Ax-P_Rb\in R$，$b-P_Rb\in R^\perp$，

$$
\begin{aligned}
\|Ax-b\|^2&=\|Ax-P_Rb\|^2+\|b-P_Rb\|^2,\\
x\text{ 使残差最小}&\iff Ax=P_Rb=AA^+b\iff x=A^+b+v,\quad v\in N.
\end{aligned}
$$

由 $A^+b\in N^\perp$，

$$
\|A^+b+v\|^2=\|A^+b\|^2+\|v\|^2\ge\|A^+b\|^2,
$$

等号恰在 $v=0$ 时成立。

## 证明的直观思路

从正规方程 $A'Ax=A'b$ 出发，很容易想到左乘 $(A'A)^{-1}$。一旦列向量线性相关，这一步就走不通了。事实上，

$$
A'Ax=0\ \Longleftrightarrow\ \|Ax\|^2=0
\ \Longleftrightarrow\ x\in\ker A.
$$

这也说明了为什么再多列几个等价方程都无济于事。沿核的方向移动，拟合结果根本不变。要选出最短的解，就应当从每个解中减去它在核上的分量。这样一来，原先无法求逆的 $A$，在真正需要的两个子空间之间恰好可逆。

## 复盘

$AA^+$ 和 $A^+A$ 的次序不能互换。前者作用在数据空间，去掉任何 $Ax$ 都无法拟合的分量。后者作用在未知量空间，去掉对拟合毫无影响的分量。只有当 $A$ 满行秩时才有 $AA^+=I_m$，只有当 $A$ 满列秩时才有 $A^+A=I_n$。

## 其它视角

在[[09 奇异值、线性映射伴随与 SVD 分解|奇异值分解]]中，设 $Aq_i=\sigma_i p_i$，$1\le i\le r=\operatorname{rank}A$，其中 $\sigma_i>0$。两组单位正交向量分别张成 $N^\perp$ 与 $R$。把 $b$ 投影到 $R$，再沿每个方向除以相应的伸缩倍数，就得到

$$
A^+b=\sum_{i=1}^{r}\frac{p_i'b}{\sigma_i}q_i.
$$

若数据沿 $p_i$ 改变 $\delta p_i$，解便改变 $(\delta/\sigma_i)q_i$。很小的正奇异值会放大测量误差。恰好为零的奇异值对应的方向则根本无法从数据中恢复。

## 高阶/现代视角

**小奇异值与正则化。** 为削弱噪声放大，可在残差平方中加上 $\alpha\|x\|^2$，$\alpha>0$。因 $A'A+\alpha I$ 正定，极小点唯一，且

$$
x_\alpha=(A'A+\alpha I)^{-1}A'b
=\sum_{i=1}^r\frac{\sigma_i}{\sigma_i^2+\alpha}(p_i'b)q_i .
$$

固定 $\alpha$ 时，每个放大因子至多为 $1/(2\sqrt\alpha)$，因为 $(\sigma_i-\sqrt\alpha)^2\ge0$。固定数据再令 $\alpha\downarrow0$，则 $x_\alpha\to A^+b$。这说明 Tikhonov 正则化如何在拟合精度与噪声放大之间作取舍。

**两个极限的次序。** 取 $A_\delta=\operatorname{diag}(1,\delta)$，$b=e_2$，$\delta>0$。此时
$$
A_\delta^+b=\delta^{-1}e_2,\qquad
x_{\alpha,\delta}=\frac{\delta}{\delta^2+\alpha}e_2 .
$$
若先固定 $\alpha>0$ 令 $\delta\downarrow0$，则 $x_{\alpha,\delta}\to0=A_0^+b$。若先去掉正则项，所得解的长度却随 $\delta\downarrow0$ 趋于无穷。这说明固定矩阵时的收敛无法在秩即将下降的矩阵族上保持一致。

## 可提炼出的技术和思想

[[正交分解与最小范数代表元|在仿射解集中取垂直于核的代表元]]。第一次投影在数据空间中选出允许的拟合值，第二次投影在定义域中消去不改变拟合值的自由度。

## 应用和例子

回到开头的方程组。此时

$$
A=\begin{pmatrix}1&1\\0&0\end{pmatrix},\qquad
b=\binom{2}{1},\qquad
\|Ax-b\|^2=(x_1+x_2-2)^2+1.
$$

全部最小二乘解为 $(1+t,1-t)'$，它们的长度平方为 $2+2t^2$。因而最短的解是 $(1,1)'$。此例中

$$
A^+=\frac12\begin{pmatrix}1&0\\1&0\end{pmatrix},\qquad
AA^+=\begin{pmatrix}1&0\\0&0\end{pmatrix},\qquad
A^+A=\frac12\begin{pmatrix}1&1\\1&1\end{pmatrix}.
$$

在数据平面上，$AA^+$ 把 $(2,1)'$ 投影到横轴。在未知量平面上，$A^+A$ 把任一最小二乘解投影到直线 $x_1=x_2$。

---
[[14 减号逆、斜投影与相容方程的通解|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[16 满秩分解下的广义逆与逆序律|下一页]]
