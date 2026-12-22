---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
顺序: 103
---

## theorem

若 $A\succeq B\succeq0$ 是 Hermite 矩阵，$0<p\le1$，则 $A^p\succeq B^p$。若 $A\succ B$，结论也严格。这里按[[15 自伴随算子与 Hermite 矩阵的酉对角化|酉对角化]]将非负特征值取 $p$ 次幂，不假定 $A,B$ 可交换。

## 证明

**Step 1**　$p=1$ 时即为假设。下设 $0<p<1$。令
$$
c_p=\left(\int_0^\infty\frac{u^{p-1}}{1+u}\,du\right)^{-1}.
$$
零点附近的幂次为 $p-1>-1$，无穷远处为 $p-2<-1$，所以 $0<c_p<\infty$。对 $a>0$ 令 $t=au$，得
$$
a^p=c_p\int_0^\infty t^{p-1}\frac{a}{a+t}\,dt .
$$
$a=0$ 时两边同为零。

> [!note]- Remark　常数的计算
> 取 $u=s/(1-s)$，由[[Beta 与 Gamma 积分|Beta 积分]]得
> $$
> c_p^{-1}=\int_0^1s^{p-1}(1-s)^{-p}\,ds=B(p,1-p).
> $$
> 比较矩阵时只用到 $c_p>0$。

**Step 2**　分别对角化，在每个特征值上使用上式。因只有有限项，
$$
A^p=c_p\int_0^\infty t^{p-1}\big[I-t(A+tI)^{-1}\big]\,dt.
$$
两矩阵的特征基可以不同。相减得到
$$
A^p-B^p=c_p\int_0^\infty t^p\big[(B+tI)^{-1}-(A+tI)^{-1}\big]\,dt .
$$

**Step 3**　令 $H=B+tI$，$D=H^{-1/2}(A+tI)H^{-1/2}\succeq I$。由[[20 Hermite 矩阵的 Loewner 偏序与逆序律|逆矩阵的逆序律]]，
$$
(B+tI)^{-1}-(A+tI)^{-1}
=H^{-1/2}(I-D^{-1})H^{-1/2}\succeq0 .
$$
若 $A\succ B$，则 $D\succ I$，故 $I-D^{-1}\succ0$。对任意 $x\ne0$，将上式取二次型再按第二步积分，即得 $x^*(A^p-B^p)x\ge0$，严格情形下积分严格为正。

## 证明的直观思路

一个矩阵可以单独对角化，两个矩阵却未必共用一组正交基。将分数次幂拆成带正权的简单分式后，每个分式的大小都可以在原坐标里用逆序律比较。

## 复盘

若 $A,B\succeq0$ 且 $A^m\succ B^m$，取 $p=k/m$，对 $1\le k\le m$ 就有 $A^k\succ B^k$。这个推理从高次走向低次。反向推理会失败。即使 $A-B$ 正定，也可将[[20 Hermite 矩阵的 Loewner 偏序与逆序律|平方不保序的二阶反例]]中的 $A$ 换成 $A+\varepsilon I$。差变成正定，而平方差的行列式在 $\varepsilon=0$ 时为 $-1$，由连续性，充分小的正 $\varepsilon$ 仍使它为负。

## 补充

### 任一大于一的指数都不能保序

固定 $p>1$，取
$$
D=\begin{pmatrix}a&0\\0&1\end{pmatrix},\qquad
H=\begin{pmatrix}1&1\\1&1\end{pmatrix},\qquad
A_t=D+tH,\quad a>1,\quad t>0 .
$$
虽然 $A_t\succeq D$，但
$$
\lim_{t\downarrow0}\frac{A_t^p-D^p}{t}
=\begin{pmatrix}
pa^{p-1}&(a^p-1)/(a-1)\\
(a^p-1)/(a-1)&p
\end{pmatrix}=L .
$$
事实上，$A_t$ 的特征值为
$\lambda_\pm=(a+1+2t\pm\sqrt{(a-1)^2+4t^2})/2$，分别是 $a+t+O(t^2)$ 和 $1+t+O(t^2)$。在两个特征值处作一次插值，
$$
A_t^p=\lambda_-^p I+
\frac{\lambda_+^p-\lambda_-^p}{\lambda_+-\lambda_-}(A_t-\lambda_-I).
$$
这就给出非对角元的极限。两个对角元分别与 $\lambda_+^p,\lambda_-^p$ 只差 $O(t^2)$，故也得到上式。

令 $a=e^{2x}$，$x>0$。因 $\sinh x/x$ 严格递增，
$$
\frac{a^p-1}{a-1}
=a^{(p-1)/2}\frac{\sinh(px)}{\sinh x}
{}>p\,a^{(p-1)/2}.
$$
所以 $\det L<0$，充分小的 $t>0$ 已使 $A_t^p-D^p$ 不定。再把 $A_t$ 加上充分小的 $\varepsilon I$，仍可保留负方向，同时使原矩阵之差严格正定。

## 可提炼出的技术和思想

正定时仍可做[[正权积分表示与矩阵函数的保序性|正权积分比较]]。在 $\log A-\log B$ 中，参照项相消，留下 $\int_0^\infty[(B+tI)^{-1}-(A+tI)^{-1}]\,dt$。每项半正定，且无穷远按 $t^{-2}$ 衰减。若允许零特征值，原先可连续补到零的幂函数和这里的对数就要分开处理。

---
[[22 Minkowski 行列式不等式与对数行列式的凹性|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[24 严格增生矩阵与 Hermite 部分|下一页]]
