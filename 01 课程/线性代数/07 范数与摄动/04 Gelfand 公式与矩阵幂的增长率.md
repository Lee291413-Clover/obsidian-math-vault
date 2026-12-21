---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
顺序: 92
---

## 命题

设 $A\in\mathbb C^{n\times n}$，$\rho(A)=\max_{\lambda\in\sigma(A)}|\lambda|$。对矩阵空间上的任一范数，均有

$$
\lim_{k\to\infty}\|A^k\|^{1/k}=\rho(A).
$$

特别地，$A^k\to0$ 当且仅当 $\rho(A)<1$。

## 证明

**Step 1**　先用诱导无穷范数。取 $Av=\lambda v$，$|\lambda|=\rho(A)$，$\|v\|_\infty=1$，则

$$
\|A^k\|_\infty\ge\|A^kv\|_\infty=\rho(A)^k.
$$

**Step 2**　由[[01 正规算子的基本性质与 Schur 三角化定理|Schur 三角化]]写 $Q^*AQ=T=(t_{ij})$。令 $D=\operatorname{diag}(1,t,\ldots,t^{n-1})$，$0<t<1$，$S=QD$。给定 $\varepsilon>0$，取 $t$ 充分小，使

$$
\begin{aligned}
\|S^{-1}AS\|_\infty
&=\max_i\Bigl(|t_{ii}|+\sum_{j>i}t^{j-i}|t_{ij}|\Bigr)
\le\rho(A)+\varepsilon,\\
\|A^k\|_\infty
&\le\|S\|_\infty\,\|S^{-1}\|_\infty(\rho(A)+\varepsilon)^k.
\end{aligned}
$$

> [!note]- Remark
> 三角化保证每个非对角项都带正次幂 $t^{j-i}$。若下三角也有非零项，同一缩放会放大其中一些。$t$ 可以随 $\varepsilon$ 改变，但先固定它再令 $k\to\infty$，才能保证换基代价的 $k$ 次方根趋于一。

**Step 3**　由[[01 有限维赋范空间的范数等价性与完备性|范数等价性]]取 $c,C>0$。记 $K=\|S\|_\infty\|S^{-1}\|_\infty$，则

$$
c^{1/k}\rho(A)\le\|A^k\|^{1/k}\le(CK)^{1/k}(\rho(A)+\varepsilon).
$$

先令 $k\to\infty$ 比较上下极限，再令 $\varepsilon\downarrow0$，即得公式。并且

$$
\rho(A)<q<1\ \Longrightarrow\ \|A^k\|\le q^k\quad(k\text{ 充分大}),\qquad
A^k\to0\ \Longrightarrow\ \rho(A)^k\to0 .
$$

## 证明的直观思路

若取诱导范数，从 $\|A^k\|\le\|A\|^k$ 出发，开方后仍然只得到 $\|A\|$。例如 $\begin{pmatrix}0&M\\0&0\end{pmatrix}$ 的范数可以很大，平方却已为零。要分清一次伸缩和长期增长，关键在于允许一次很昂贵的换基。只要此后每次作用的代价都不超过 $\rho(A)+\varepsilon$，换基的固定代价在极限中就消失了。

## 复盘

极限丢掉了次指数增长。若 $A=I+N$ 且 $N^2=0\ne N$，则 $A^k=I+kN$ 无界，增长率仍为一。所以 $\rho(A)=1$ 时，还须检查单位圆上的 Jordan 块。[[06 Gershgorin 圆盘定理与严格对角占优|圆盘分离问题]]也要重新分配非对角元的大小，但目标变成了让两个盘群之间留出间隙。

## 高阶/现代视角

### Banach 代数中的谱半径

无法对算子作有限维三角化时，怎样从幂的增长看出谱的位置？先看 $(1-za)^{-1}$ 在 $z=0$ 附近的展开。设 $\mathcal A$ 为含单位元 $1$ 的复 Banach 代数，即乘法结合、双线性，范数完备且 $\|ab\|\le\|a\|\|b\|$，这里取 $\|1\|=1$。例如非零复 Banach 空间上的[[12 有界线性算子空间 L(X,Y) 的完备性|有界线性算子]]以复合为乘法。定义

$$
\sigma(a)=\{\lambda\in\mathbb C:\lambda 1-a\ \text{不可逆}\}.
$$

**Step 1**　$\|b\|<1$ 时，几何级数绝对收敛，且 $(1-b)\sum_{j=0}^N b^j=1-b^{N+1}$，右乘同样成立。故

$$
(\lambda 1-a)^{-1}=\sum_{j=0}^\infty\frac{a^j}{\lambda^{j+1}}
\qquad(|\lambda|>\|a\|).
$$

若 $R_0=(\lambda_0 1-a)^{-1}$ 存在，则在 $|h|\|R_0\|<1$ 时，
$$
((\lambda_0+h)1-a)^{-1}
=R_0\sum_{j=0}^\infty(-hR_0)^j .
$$

因此谱闭且有界。若谱为空，则对每个连续线性泛函 $\ell$，$\ell((\lambda 1-a)^{-1})$ 都是整函数且在无穷远趋于零。由[[38 Liouville 定理]]它恒为零。由[[18 复 Hahn–Banach 延拓定理|连续线性泛函分离点]]，逆元本身只能为零，矛盾。故 $r=\max_{\lambda\in\sigma(a)}|\lambda|$ 存在。

**Step 2**　若 $\lambda\in\sigma(a)$，则 $\lambda^k1-a^k$ 也不可逆。它分解为 $\lambda 1-a$ 与一个可交换因子的乘积，若乘积可逆，另一因子乘以乘积的逆就会成为 $\lambda 1-a$ 的双侧逆。因此 $r^k\le\|a^k\|$。

任取 $s>r$。在 $|z|\le1/s$ 上，$F(z)=(1-za)^{-1}$ 处处存在，且由同样的局部几何级数可知它在邻域内解析。记 $M_s=\max_{|z|=1/s}\|F(z)\|$。在原点附近 $F(z)=\sum_{k\ge0}z^ka^k$，对标量函数 $\ell(F(z))$ 用[[34 Cauchy 估计]]，

$$
|\ell(a^k)|\le\|\ell\|M_s s^k,\qquad
r^k\le\|a^k\|=\sup_{\|\ell\|\le1}|\ell(a^k)|\le M_s s^k .
$$

中间等号只须在 $a^k$ 张成的直线上取范数为一的泛函再保范延拓，$a^k=0$ 时显然。先取 $k$ 次根令 $k\to\infty$，再令 $s\downarrow r$，便得到相同的谱半径公式。

**例。** 在 $C[0,1]$ 上用上确界范数和逐点乘法，$a(t)=t$。当 $\lambda\notin[0,1]$ 时逆元是连续函数 $1/(\lambda-t)$，否则 $\lambda-a$ 有零点。因此 $\sigma(a)=[0,1]$，而 $\|a^k\|_\infty=1$。这与[[02 复正规矩阵的酉谱分解|同一函数在平方可积空间上的乘法作用]]有相同的谱。

## 可提炼出的技术和思想

[[对角缩放与加权范数|对角缩放]]让每一行都接近只剩对角元。[[02 诱导矩阵范数与相容性|把换基写成加权范数]]后得到更强的结论

$$
\rho(A)=\inf_{p}\|A\|_{p\to p},
$$

其中 $p$ 遍历所有向量范数。下确界未必能取到。例如 $A\ne0$ 且 $A^2=0$ 时，谱半径为零，但每个诱导范数都严格为正。

当 $A$ 逐项非负时，还能把同一个估计反过来用。若 $x>0$ 且 $Ax\ge mx$，$m\ge0$，则 $A^kx\ge m^kx$。这给出[[非负矩阵的逐项比较与谱半径界|谱半径的下界]] $\rho(A)\ge m$。

## 注意

谱半径不满足范数的正定性，非零幂零矩阵的谱半径为零。取 $A=E_{12}$，$B=E_{21}$，其中 $E_{ij}$ 只有第 $(i,j)$ 项为一，则 $\rho(A+B)=1>\rho(A)+\rho(B)$。若 $A,B$ 都是 Hermite 阵，则 $A+B$ 也自伴，由酉对角化知三者的谱半径都等于谱范数，此时三角不等式成立。

---
[[03 谱范数、Frobenius 范数与酉不变性|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[05 线性方程组的条件数与扰动估计|下一页]]
