---
tags:
  - math
  - 数学分析
  - 类型/公式
  - 细讲
知识大类: "曲线、曲面与向量分析"
大类序号: 13
专题: "重积分换元与等值面分层"
专题序号: 8
专题内顺序: 7
专题内总数: 8
顺序: 596
---

## theorem

在 $\Delta_n=\{x_j>0,\ \sum_{j=1}^nx_j<1\}$ 内补一个坐标 $x_{n+1}=1-\sum_{j=1}^nx_j$。若 $\alpha_j>0$，则
$$
\int_{\Delta_n}\prod_{j=1}^{n+1}x_j^{\alpha_j-1}\,dx_1\cdots dx_n
=\frac{\prod_{j=1}^{n+1}\Gamma(\alpha_j)}
{\Gamma(\sum_{j=1}^{n+1}\alpha_j)} .
$$
在一般非退化单纯形中，若顶点为 $v_1,\ldots,v_{n+1}$，则均匀密度下的形心是 $\sum_jv_j/(n+1)$。

## 证明

**Step 1**　将 $n+1$ 个[[Gamma 积分与阶乘|Gamma 积分]]相乘，由非负性可在各分量均为正的区域上积分。对 $y_j>0$ 令
$$
t=\sum_{j=1}^{n+1}y_j,\qquad x_j=y_j/t .
$$
于是 $t>0$ 与 $(x_1,\ldots,x_n)\in\Delta_n$ 可以独立变化。记 $x=(x_1,\ldots,x_n)^{\mathsf T}$，$\mathbf1$ 为 $n$ 维全一列向量。因 $y_{n+1}=t(1-\sum_{j=1}^n x_j)$，按 $(x_1,\ldots,x_n,t)$ 排列变量，[[重积分换元的区域、重数与体积因子|换元因子]]为
$$
\begin{aligned}
\det\frac{\partial y}{\partial(x,t)}
&=\det\begin{pmatrix} tI_n&x\\-t\mathbf1^{\mathsf T}&x_{n+1}\end{pmatrix}\\
&=t^n\det\begin{pmatrix} I_n&x\\0&x_{n+1}+\sum_{j=1}^n x_j\end{pmatrix}=t^n.
\end{aligned}
$$
第二行先从前 $n$ 列各提出 $t$，再把前 $n$ 行加到末行。

**Step 2**　记 $A=\sum\alpha_j$。指数因子变成 $e^{-t}$，幂次与行列式合并，得
$$
\prod_j\Gamma(\alpha_j)
=\int_0^\infty e^{-t}t^{A-1}\,dt
\int_{\Delta_n}\prod_jx_j^{\alpha_j-1}\,dx.
$$
第一因子为有限正数 $\Gamma(A)$。取各参数为一，体积为 $1/n!$。单独把第 $j$ 个参数取二，就得到 $\int_{\Delta_n}x_j\,dx=1/(n+1)!$。

**Step 3**　仿射变换 $v=\sum x_jv_j$ 的导数以 $v_j-v_{n+1}$（$j\le n$）为列。行列式为非零常数，计算均值时约去。记像单纯形为 $D$，由第二步，
$$
\frac1{|D|}\int_D v\,dv
=\sum_{j=1}^{n+1}v_j\frac{\int_{\Delta_n} x_j\,dx}{|\Delta_n|}
=\frac1{n+1}\sum_{j=1}^{n+1}v_j .
$$
例如三角形上仿射函数的积分等于面积乘以三个顶点处函数值的平均。

## 证明的直观思路

逐一积分会不断改变剩下的上限。先增加总量 $t$，把各坐标的比例单独留下，约束就只涉及比例，指数衰减只涉及总量。这正是[[Beta 与 Gamma 积分|Beta 与 Gamma 积分的联系]]在多维中的形式。

## 复盘

有 $n+1$ 个正分量时只有 $n$ 个独立比例，伸缩因子是 $t^n$。若某个参数不大于零，在相应面内部附近，其余坐标可保持远离零，法向积分发散。

## 高阶/现代视角

### 把总量与比例分开的概率模型

设 $Y_j$ 独立且在 $y>0$ 上有密度 $y^{\alpha_j-1}e^{-y}/\Gamma(\alpha_j)$。令 $T=\sum_jY_j$、$X_j=Y_j/T$、$A=\sum_j\alpha_j$。正文的换元不仅算出归一化常数，还把联合密度分成两项，
$$
\frac{t^{A-1}e^{-t}}{\Gamma(A)}
\cdot\frac{\Gamma(A)}{\prod_j\Gamma(\alpha_j)}
\prod_{j=1}^{n+1} x_j^{\alpha_j-1}.
$$
两个因子在各自的定义域内都积分为一，所以总量 $T$ 与比例向量 $X$ 独立。第二个因子定义了单纯形上的 **Dirichlet 分布**，密度相对于前 $n$ 个坐标的体积元计算。

把 $\alpha_i$ 增加一相当于在积分中多乘 $x_i$。用 $\Gamma(z+1)=z\Gamma(z)$ 比较归一化常数，可得
$$
\mathbb E X_i=\frac{\alpha_i}A,\qquad
\mathbb E(X_iX_j)=\frac{\alpha_i\alpha_j}{A(A+1)}
\quad(i\ne j).
$$
因此不同分量的协方差为 $-\alpha_i\alpha_j/(A^2(A+1))$。原来的 $Y_i,Y_j$ 相互独立，除以同一个总量后，比例之和必须等于一。所有 $\alpha_j=1$ 时密度恒定，均值恰好还原正文的形心公式。

## 可提炼出的技术和思想

令所有 $\alpha_j=1$，右端等于 $1/n!$。再将比例坐标依次累加成 $s_k=x_1+\cdots+x_k$，行列式为一，区域恰好变成 $0<s_1<\cdots<s_n<1$。这也解释了[[从有序积分区域看迭代中的阶乘|逐次积分里相同的阶乘]]。

## 应用和例子

### 只取一个比例

在 $x,y,z>0,\ x+y+z<1$ 上，取 $t=x+y+z,\ u=z/t,\ v=x/t$，则 $0<v<1-u$，体积元为 $t^2\,dt\,du\,dv$。于是
$$
\iiint h\left(\frac z{x+y+z}\right)\,dx\,dy\,dz
=\frac13\int_0^1(1-u)h(u)\,du .
$$
取 $h=\sin$ 得 $(1-\sin1)/3$。保留总量时，可对照[[正则等值面的余面积公式|坐标和的截面密度]]。

### 边界只含两个变量的和

设 $a,b,c>0$。取 $x=aru,\ y=br(1-u)$，其中 $r=x/a+y/b,\ 0<u<1$，面积元为 $abr\,dr\,du$。第一象限中 $(x/a+y/b)^3=xy$ 的闭环内部满足 $0<r<ab\,u(1-u)$，故面积为
$$
\frac{a^3b^3}{2}\int_0^1u^2(1-u)^2\,du=\frac{a^3b^3}{60}.
$$
若改成第一卦限内 $(x/a+y/b)^2+(z/c)^2\le1$，固定 $z$ 时 $r$ 从零到 $\sqrt{1-(z/c)^2}$，体积就是 $\frac{ab}2\int_0^c(1-z^2/c^2)\,dz=abc/3$。

### 指数与分量总数相同的原因

设 $\Sigma=\{x_j\ge0,\ \sum_{j=1}^n x_j=1\}$，$p_j>0$。正象限上 $\int e^{-\sum p_jy_j}\,dy=1/\prod p_j$。按证明中的换元 $y=tx$，
$$
\frac1{\prod p_j}
=\int_{\Delta_{n-1}}\!\int_0^\infty
t^{n-1}e^{-t\sum p_jx_j}\,dt\,dx_1\cdots dx_{n-1}.
$$
先积 $t$ 得 $(n-1)!/(\sum p_jx_j)^n$。由图像 $x_n=1-\sum_{j<n}x_j$ 的面积元 $dS=\sqrt n\,dx_1\cdots dx_{n-1}$，得
$$
\int_\Sigma\frac{dS}{(\sum p_jx_j)^n}
=\frac{\sqrt n}{(n-1)!\prod p_j}.
$$

> [[00 曲线、曲面与向量分析总览|13 · 曲线、曲面与向量分析]]　›　[[00 曲线、曲面与向量分析总览#08 · 重积分换元与等值面分层|重积分换元与等值面分层]]　·　专题内顺序 **07 / 08**

---
[[旋转体的面积、体积与 Pappus 形心定理|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[Andréief 积分恒等式与矩行列式|下一页]]
