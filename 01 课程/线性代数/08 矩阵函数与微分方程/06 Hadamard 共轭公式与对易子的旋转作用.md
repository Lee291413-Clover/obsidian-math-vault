---
tags:
  - math
  - 线性代数
  - 类型/公式
  - 细讲
顺序: 144
---

## definition

对复方阵定义 $\operatorname{ad}_A(B)=[A,B]=AB-BA$。

## lemma

$$
e^{tA}Be^{-tA}=e^{t\operatorname{ad}_A}(B)
=\sum_{k=0}^{\infty}\frac{t^k}{k!}\operatorname{ad}_A^k(B).
$$

## proposition

特别地，若 $[A,B]=C,\ [B,C]=A,\ [C,A]=B$，则
$$
e^{tA}Be^{-tA}=B\cos t+C\sin t,\qquad e^{4\pi A}=I .
$$

## 证明

**Step 1**　在矩阵空间上引入左乘 $L(X)=AX$ 和右乘 $R(X)=XA$。结合律给出 $LR=RL$，所以由[[04 矩阵指数、交换性与单参数群|可交换算子的指数乘法公式]]，
$$
e^{t\operatorname{ad}_A}(B)=e^{tL}e^{-tR}(B)
=e^{tL}(Be^{-tA})=e^{tA}Be^{-tA}.
$$
最后两步只用了 $L^k(X)=A^kX$ 与 $R^k(X)=XA^k$。

**Step 2**　由 $[A,B]=C$ 和 $[A,C]=-B$，
$$
\operatorname{ad}_A^{2j}B=(-1)^jB,\qquad
\operatorname{ad}_A^{2j+1}B=(-1)^jC.
$$
将指数级数按奇偶次拆开，即得 $e^{tA}Be^{-tA}=B\cos t+C\sin t$。

**Step 3**　设 $X=e^{\pi A/2}$，$Y=e^{\pi B/2}$。取 $t=\pi$ 可知 $X^2BX^{-2}=-B$，对调 $A,B$ 后同样有 $Y^2AY^{-2}=-A$。在指数级数中逐项共轭，得到
$$
X^2YX^{-2}=Y^{-1},\qquad Y^2XY^{-2}=X^{-1}.
$$
于是 $YX^2Y=X^2$、$XY^2X=Y^2$。分别将这两个关系连续代入两次，
$$
\begin{aligned}
(X^2Y^2)^2&=X^2Y(YX^2Y)Y=X^2(YX^2Y)=X^4,\\
(X^2Y^2)^2&=X(XY^2X)XY^2=(XY^2X)Y^2=Y^4.
\end{aligned}
$$

**Step 4**　记 $P=X^2,\ Q=Y^2$。由 $P^2=(PQ)^2=Q^2$，得
$$
P=QPQ=Q^2PQ^2=P^5
\ \Longrightarrow\ e^{4\pi A}=X^8=P^4=I,
$$
末步用 $P$ 可逆。

## 证明的直观思路

直接研究 $A$ 的幂很难利用三个对易关系。改看共轭，重复求对易子只在 $B,C$ 张成的平面内来回，因而出现旋转。转过半圈会把另一个生成元变号，也就把相应的指数变成逆。最后只剩乘法与消去。

## 复盘

共轭作用回到起点只说明相应矩阵与被作用的对象交换。要从这个结论走到矩阵本身等于单位阵，还需要第三、四步。这里展开的是共轭作用，和求 $\log(e^Ae^B)$ 的展开是两个问题。

## 推广

### 反对称矩阵上的对易映射

设 $V$ 为实 $n$ 阶反对称矩阵空间，$A,B\in V$。转置可见 $[A,B]\in V$，展开四项得
$$
\bigl[A,[B,X]\bigr]-\bigl[B,[A,X]\bigr]=\bigl[ [A,B],X\bigr].
$$
所以 $[\operatorname{ad}_A,\operatorname{ad}_B]=\operatorname{ad}_{[A,B]}$。三阶时取 $F_{ij}=E_{ij}-E_{ji}$，在 $F_{12},F_{23},F_{13}$ 这组基上，$\operatorname{ad}_{F_{12}}$ 依次把基向量送到 $0,F_{13},-F_{23}$。

一般地，赋予 $V$ 内积 $\langle X,Y\rangle=\frac12\operatorname{tr}(X^TY)$。由 $A^T=-A$ 和迹的循环性，
$$
\begin{aligned}
2\langle[A,X],Y\rangle
&=\operatorname{tr}\big((AX^T-X^TA)Y\big)\\
&=\operatorname{tr}\big(X^T(YA-AY)\big)
=-2\langle X,[A,Y]\rangle ,
\end{aligned}
$$
故 $\operatorname{ad}_A^*=-\operatorname{ad}_A$。各 $F_{ij}$（$i<j$）组成标准正交基。记 $u\wedge v=uv^T-vu^T$，直接相乘得
$$
[A,F_{ij}]=(Ae_i)\wedge e_j+e_i\wedge(Ae_j).
$$
第一项只含与 $j$ 相接而不含 $i$ 的基向量，第二项只含与 $i$ 相接而不含 $j$ 的基向量。因此
$$
\begin{aligned}
-\operatorname{tr}(\operatorname{ad}_A^2)
&=\sum_{i<j}\|[A,F_{ij}]\|^2\\
&=\sum_{i<j}\big(\|Ae_i\|^2+\|Ae_j\|^2-2a_{ij}^2\big)
\\
&=(n-1)\sum_i\|Ae_i\|^2-2\sum_{i<j}a_{ij}^2
=(n-2)\|A\|_F^2 .
\end{aligned}
$$
上式第一行的范数取自 $V$，第二行的向量用欧氏范数。将 $A$ 换成 $A+B$ 再减去两条平方公式，得到
$$
-\tfrac12\operatorname{tr}(\operatorname{ad}_A\operatorname{ad}_B)
=\tfrac{n-2}{2}\operatorname{tr}(A^TB).
$$
故 $n\ge3$ 时左边是内积。二阶时所有反对称矩阵都是同一矩阵的倍数，左边恒为零。

## 高阶/现代视角

### 观测量的振荡频率为何由能级差决定

设有限维系统的 Hamilton 算子为 $H=\sum_a E_aP_a$，每个 $P_a$ 投影到一个完整的能量特征空间，不同下标的能量互异。令 $U(t)=e^{-itH/\hbar}$。若态从 $\psi$ 演化到 $U(t)\psi$，则观测量 $B$ 的期望值也可以在初态上用 $B(t)=U(t)^*BU(t)$ 计算。由共轭公式，
$$
\begin{aligned}
B'(t)&=\frac{i}{\hbar}[H,B(t)],\\
B(t)&=\sum_{a,b}e^{it(E_a-E_b)/\hbar}P_aBP_b .
\end{aligned}
$$
这正是[[11 Sylvester 算子的 Jordan 块与对易映射|对易映射的特征值]]出现在时间演化中的方式。给 $H$ 加上 $cI$ 只给态乘一个公共相位，所有观测频率都不变。若 $P_aBP_b=0$，这一对能级就不会给 $B(t)$ 贡献相应的振荡项。

非零频率的指数在 $[0,T]$ 上的平均值趋于零，因此
$$
\lim_{T\to\infty}\frac1T\int_0^T B(t)\,dt=\sum_aP_aBP_a .
$$
即使取无限长时间的平均，同一简并能级内部的非对角元也会完整保留。

## 可提炼出的技术和思想

只需找 $\operatorname{ad}_A$ 由 $B$ 生成的[[循环子空间与不变量分解|循环子空间]]。若第一次出现关系 $\operatorname{ad}_A^2(B)=-\omega^2 B$，其中 $\omega>0$，则奇偶次幂分别求和，得到 $B\cos(\omega t)+[A,B]\sin(\omega t)/\omega$。这条关系只须在 $B$ 上成立。

## 应用和例子

取
$$
A=\frac12\begin{pmatrix}i&0\\0&-i\end{pmatrix},\quad
B=\frac12\begin{pmatrix}0&i\\i&0\end{pmatrix},\quad
C=\frac12\begin{pmatrix}0&-1\\1&0\end{pmatrix}.
$$
直接相乘有 $AB=C/2,\ BC=A/2,\ CA=B/2$，反序相乘各变号。此时 $e^{2\pi A}=-I$，所以矩阵的周期确实可能是共轭作用周期的两倍。

---
[[05 矩阵指数的小步迭代与 Lie–Trotter 乘积公式|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[07 矩阵微分、迹与行列式的导数|下一页]]
