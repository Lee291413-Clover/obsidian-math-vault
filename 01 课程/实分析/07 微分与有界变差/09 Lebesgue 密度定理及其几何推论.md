---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 244
---

## theorem

设 $E\subseteq\mathbb R^d$ 可测，称满足
$$
\lim_{r\downarrow0}\frac{m(E\cap B(x,r))}{m(B(x,r))}=1
$$
的 $x$ 为 $E$ 的密度点。则几乎每个 $x\in E$ 都是其密度点，几乎每个 $x\notin E$ 处上式的极限为零。在任一密度点 $x$ 处还有
$$
\operatorname{dist}(x+h,E)=o(|h|)\qquad(h\to0).
$$

## 证明

**Step 1**　由 $\chi_E\in L^1_{\rm loc}$ 及[[06 球平均的几乎处处收敛（Lebesgue 微分推论）|球平均的逐点收敛]]，
$$
\frac{m(E\cap B(x,r))}{m(B(x,r))}=A_r\chi_E(x)\longrightarrow\chi_E(x)
\quad\text{几乎处处}.
$$

**Step 2**　若存在 $\varepsilon\in(0,1)$ 和 $h_j\to0$，$h_j\ne0$，使 $\operatorname{dist}(x+h_j,E)\ge\varepsilon |h_j|$，则
$$
B(x+h_j,\varepsilon|h_j|)\subseteq B(x,2|h_j|)\setminus E,\qquad
\frac{m(B(x,2|h_j|)\setminus E)}{m(B(x,2|h_j|))}
\ge(\varepsilon/2)^d,
$$
与密度为一矛盾。

## 证明的直观思路

即使 $E$ 是闭集，密度点也可能紧挨着许多缝隙。若某条缝隙的半径与它到 $x$ 的距离同阶，那么扩大到两倍距离后，整个缝隙在球内仍占一个固定比例。这与补集占比趋零直接冲突。

## 复盘

密度是体积信息。要从中提取距离信息，必须先在补集中找到一个能估计体积的球。对闭集 $E$，第二步还说明距离函数在几乎每个 $x\in E$ 可微，导数是零映射。

## 高阶/现代视角

### 密度点处的局部放大与切测度

固定 $x$，对 $r>0$ 把 $x$ 平移到原点，再将长度放大 $1/r$ 倍。记
$$
E_{x,r}=\{z:x+rz\in E\},\qquad B_R=B(0,R).
$$
对每个固定的 $R>0$，换元得
$$
\begin{aligned}
\int_{B_R}|\chi_{E_{x,r}}-1|\,dm
&=r^{-d}m\bigl(B(x,rR)\setminus E\bigr)\\
&=m(B_R)\frac{m(B(x,rR)\setminus E)}{m(B(x,rR))}.
\end{aligned}
$$
因此 $x$ 是密度点，当且仅当 $r\downarrow0$ 时 $\chi_{E_{x,r}}$ 在 $L^1_{\mathrm{loc}}$ 中趋于 $1$。反向只需取 $R=1$。即使 $E$ 没有内点，在密度点处放大时，每个固定球内缺少的体积也趋于零。

设 $x$ 是密度点。对 Borel 集 $A$ 令 $\mu(A)=m(E\cap A)$，$T_{x,r}(y)=(y-x)/r$。对 $\varphi\in C_c(\mathbb R^d)$，
$$
\int\varphi\,d\bigl(r^{-d}(T_{x,r})_{\#}\mu\bigr)
=\int\varphi(z)\chi_{E_{x,r}}(z)\,dz
\longrightarrow\int\varphi\,dm .
$$
这里 $(T_{x,r})_{\#}\mu(A)=\mu(x+rA)$。若 $\operatorname{supp}\varphi\subset B_R$，上式的误差至多为 $\|\varphi\|_\infty m(B_R\setminus E_{x,r})$。

还可以改变归一化因子。设 $\nu$ 是非零正 Borel 测度，在紧集上有限，对 Borel 集内、外正则。若存在 $r_j\downarrow0$ 和 $c_j>0$，使
$$
\int\varphi\,d\bigl(c_j(T_{x,r_j})_{\#}\mu\bigr)
\longrightarrow\int\varphi\,d\nu\qquad(\varphi\in C_c(\mathbb R^d)),
$$
就称 $\nu$ 为 $\mu$ 在 $x$ 处的**切测度**。

取 $\varphi_0\ge0$，$\varphi_0\in C_c$ 且 $\int\varphi_0\,dm=1$。分母趋于 $1$，故对充分大的 $j$ 有
$$
c_jr_j^d=
\frac{\int\varphi_0\,d\bigl(c_j(T_{x,r_j})_{\#}\mu\bigr)}
     {\int\varphi_0\chi_{E_{x,r_j}}\,dm}
\longrightarrow \int\varphi_0\,d\nu=:c .
$$
再对任意 $\varphi$ 检验，得 $\int\varphi\,d\nu=c\int\varphi\,dm$。由[[24 正线性泛函的 Riesz 表示定理|表示测度的唯一性]]，$\nu=c\,m$。因 $\nu\ne0$，必有 $c>0$。反过来取 $c_j=c\,r_j^{-d}$，每个正倍数都能得到。

边界处可能保留完全不同的形状。例如 $E=\{y:y_d>0\}$，$x=0$ 时 $E_{0,r}=E$，每次放大都只占球的一半，相应极限为半空间上的体积测度。

## 可提炼出的技术和思想

要把体积估计变成距离估计，可以先问一个离 $E$ 很远的点周围有多大的球完全避开 $E$。设 $x\in\overline E$，$|y-x|\le r$，$\rho=d(y,E)$。若 $\rho>0$，则 $\rho\le r$，且
$$
B(y,\rho)\subseteq B(x,2r)\setminus E
\quad\Longrightarrow\quad
\sup_{|y-x|\le r}\frac{d(y,E)}r
\le 2\left(\frac{m(B(x,2r)\setminus E)}{m(B(x,2r))}\right)^{1/d}.
$$
因此补集占比若为 $O(r^\beta)$，其中 $\beta>0$，距离就一致地为 $O(r^{1+\beta/d})$。在[[内外平行集与边界层估计]]中，同一关系还可反过来用，先规定距离，再计算相应区域的体积。

## 应用和例子

### 同时满足有限多个伸缩条件

若 $0$ 是 $E$ 的密度点，给定有限多个非零实数 $a_j$，则
$$
\frac{m(B(0,r)\setminus a_j^{-1}E)}{m(B(0,r))}
=\frac{m(B(0,|a_j|r)\setminus E)}{m(B(0,|a_j|r))}\longrightarrow0.
$$
取有限并估计补集，$\bigcap_j a_j^{-1}E$ 仍以零为密度点。故可取非零 $x_n\to0$ 使每个 $a_jx_n\in E$。例如令 $a_j$ 依次为 $1,-1,2$。

### 局部比例的刚性

若 $E\subseteq[0,1]$ 可测且每个子区间 $I$ 上都有 $m(E\cap I)\ge\alpha m(I)$，其中 $\alpha>0$ 固定，则 $m(E)=1$。否则补集在 $(0,1)$ 中有密度点，与比例下界矛盾。

### 可数个平移几乎覆盖实线

设 $E\subseteq\mathbb R$ 可测且 $m(E)>0$。对每个 $n$，在一个密度点附近取长度 $\ell_n<1$ 的区间 $I_n$，使 $m(I_n\setminus E)<2^{-n}\ell_n$。令
$$
U_n=\bigcup_{k\in\mathbb Z}(E+k\ell_n).
$$
在 $[-M,M]$ 中至多需要 $2M/\ell_n+2$ 个相邻平移区间，端点不影响测度，故
$$
m([-M,M]\setminus U_n)\le (2M+2)2^{-n}.
$$
令 $n\to\infty$ 得 $\bigcup_n U_n$ 的补集在每个有界区间内都为零测集。比[[13 正测度集的区间高密度引理|区间高密度引理]]多用的一步是按所选区间的长度平移，使同一相对误差在各段上都成立。

---
[[08 Lebesgue 点的几乎处处存在性|上一页]]　·　[[实分析导读|实分析目录]]　·　[[10 向一点规则收缩的集合族|下一页]]
