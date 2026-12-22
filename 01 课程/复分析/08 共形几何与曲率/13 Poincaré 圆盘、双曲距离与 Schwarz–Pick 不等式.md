---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 205
---

## theorem

Cayley 变换 $D(z)=i(z-i)/(z+i)$ 把上半平面等距地映到单位圆盘 $E$，圆盘的线元和距离为

$$
d\hat s=\frac{2|dw|}{1-|w|^2},\qquad
d_E(a,w)=2\operatorname{artanh}\left|\frac{w-a}{1-\bar a w}\right|.
$$

全纯自映射 $f:E\to E$ 都满足 $d_E(f(a),f(w))\le d_E(a,w)$。若一对不同点等号成立，$f$ 必为自同构。

## 直观理解

![[07 数学插图/复分析专题/半平面与圆盘的反演对应及盘内的五类圆弧.png|600]]

以 $-i$ 为中心、过 $\pm1$ 的圆反演把 $i$ 映到 $0$，再关于实轴反射就是 $D$。正交于实轴的广义圆变为正交于单位圆的广义圆。图中 $L$ 和 $I$ 相交，$A$ 与 $L$ 渐近，$U$ 与 $L$ 超平行。$E$ 形弧与 $L$ 共端点，$H$ 形圆与理想边界相切，$C$ 形圆完全在内部。

## 证明

**Step 1**　置 $w=D(z)$，$z=x+iy$。则

$$
1-|w|^2=\frac{4y}{|z+i|^2},\quad |D'(z)|=\frac2{|z+i|^2}
\Longrightarrow\frac{2|dw|}{1-|w|^2}=\frac{|dz|}y.
$$

由[[11 双曲测地线、距离与平行角|上半平面的最短路线]]，盘内过 $0$ 的测地线是直径，故

$$
d_E(0,w)=\int_0^{|w|}\frac{2\,dr}{1-r^2}=2\operatorname{artanh}|w|.
$$

**Step 2**　令 $\varphi_a(w)=(a-w)/(1-\bar a w)$。由

$$
|\varphi_a'(w)|=\frac{1-|a|^2}{|1-\bar a w|^2}
=\frac{1-|\varphi_a(w)|^2}{1-|w|^2},\qquad
\varphi_a^2=\mathrm{id}
$$

可知它等距。因此 $d_E(a,w)=d_E(0,\varphi_a(w))$。

**Step 3**　由[[21 Schwarz–Pick 不等式|Schwarz–Pick 不等式]]和 $\operatorname{artanh}$ 的严格递增性，

$$
|\varphi_{f(a)}(f(w))|\le|\varphi_a(w)|
\ \Longrightarrow\ d_E(f(a),f(w))\le d_E(a,w).
$$

若 $w\ne a$ 时取等，$\varphi_{f(a)}\circ f\circ\varphi_a$ 在非零点 $\varphi_a(w)$ 达到 Schwarz 引理的等号，必为旋转，故 $f$ 是自同构。

> [!note]- Remark
> 这里 $\varphi_a^2$ 指复合两次。若把两点取成同一点，距离不等式总取等，常值映射也不例外。所以刚性结论必须用一对不同点。

## 证明的直观思路

把欧氏长度沿像曲线积分，看见的是随位置变化的 $|f'|$。例如盘自同构在某处可以把欧氏长度放大许多倍。先把一个端点移到原点，另一点的模就有了内蕴意义，恢复距离只差一个沿半径的积分。

## 复盘

![[07 数学插图/复分析专题/等距曲线的夹角与圆盘尺度中的弦幂.png|600]]

在半平面，高度 $y$ 处的水平小段 $\epsilon$ 使从正下方边界点发出的方向改变 $\arctan(\epsilon/y)$，一阶项正是双曲长度。在圆盘，把起点旋到 $r$，沿垂直于直径的方向移 $\epsilon$，作过 $\pm1$ 和 $r+i\epsilon$ 的圆。若圆心为 $ib$，则

$$
r^2+\epsilon^2-2b\epsilon=1,\qquad
2|b||\epsilon|=1-r^2-\epsilon^2.
$$

圆弧与直径在端点的锐夹角满足 $\tan\delta=1/|b|$，所以 $\delta\sim2|\epsilon|/(1-r^2)$。图中的相交弦乘积 $(1-r)(1+r)$ 正是分母的来历。

## 高阶/现代视角

### 用全纯试探函数恢复距离

对 $a,w\in E$，取所有全纯映射 $g:E\to E$ 且 $g(a)=0$。上面的不等式表明

$$
\sup_g 2\operatorname{artanh}|g(w)|=d_E(a,w).
$$

上界来自压缩性，下界取 $g=\varphi_a$ 即达。

把定义域换成任意平面域 $D$，沿用曲率 $-1$ 的尺度。对每个全纯映射 $h:D\to E$，复合盘自同构 $\varphi_{h(a)}$ 后，$a$ 的像为零。因盘自同构等距，Carathéodory 伪距离有两种等价的写法，

$$
c_D(a,w)=\sup_{\substack{g:D\to E\ \text{全纯}\\g(a)=0}}2\operatorname{artanh}|g(w)|
=\sup_{h:D\to E\ \text{全纯}}d_E(h(a),h(w)).
$$

第二式中所有点对共用同一族 $h$。先对每个 $h$ 用三角不等式，再取上确界，即有 $c_D(a,w)\le c_D(a,b)+c_D(b,w)$。要说明上界有限，可在 $D$ 中用折线连接两点。折线紧含于 $D$，可选 $\rho>0$ 使线上每一点的 $\rho$ 邻域都在域内。把折线分成 $N$ 段，每段长小于 $\rho/2$。对每段起点的 $\rho$ 圆盘缩放后用 Schwarz–Pick 不等式，便得

$$
c_D(a,w)\le 2N\operatorname{artanh}(1/2)<\infty.
$$

若 $F:D\to D'$ 全纯，每个全纯试探函数 $h:D'\to E$ 复合 $F$ 后都是 $D$ 上的试探函数。因此

$$
c_{D'}(F(a),F(w))\le c_D(a,w).
$$

对 $D=\mathbb C$，Liouville 定理使所有试探函数都为常数，故不同点间的值也可能为零。若 $D$ 可双全纯映到圆盘，用这个映射及其逆分别作复合，上确界就等于像点的双曲距离。

## 应用和例子

双曲半径为 $\rho$ 的圆移至原点后，欧氏半径 $r=\tanh(\rho/2)$。周长和面积为

$$
L=\frac{4\pi r}{1-r^2}=2\pi\sinh\rho,\qquad
A=\int_0^\rho 2\pi\sinh s\,ds=2\pi(\cosh\rho-1).
$$

与[[08 大圆距离、球面三角形与球面反射|球面圆周长]] $2\pi R\sin(\rho/R)$ 对照，形式上取 $R=i$ 即得双曲周长。这是三角函数的恒等式，实际的度量仍为实正定。

记 $\rho(z,w)=|(z-w)/(1-\bar w z)|$。先以 $\varphi_z$ 将 $z$ 移至零，再作旋转，使 $w$ 的像为 $\rho(z,w)\in[0,1)$。若把 $|dz|/(1-|z|^2)$ 选为长度元，等价于这里的 $R=1/2$。此时曲率为 $-4$，两点距离为

$$
d(z,w)=\operatorname{artanh}\rho(z,w)=\tfrac12\log\frac{1+\rho(z,w)}{1-\rho(z,w)}.
$$

改用曲率 $-1$ 时，长度和距离都加倍，面积乘四，等距映射和压缩不等式不变。[[14 双曲运动的反射分解与不动点分类|双曲运动的分类]]还说明，不预设全纯性时，保持距离的映射可以反向。

径向代换 $w=2z/(1+|z|^2)$ 把测地线拉直为弦。代价是同一点的径向和横向伸缩比例不同，[[15 半球面模型、Klein 圆盘与射影度量|Klein 圆盘]]上不能再把一般的欧氏角当作双曲角。

---
[[12 双曲三角形的角亏与面积|上一页]]　·　[[复分析导读|复分析目录]]　·　[[14 双曲运动的反射分解与不动点分类|下一页]]
