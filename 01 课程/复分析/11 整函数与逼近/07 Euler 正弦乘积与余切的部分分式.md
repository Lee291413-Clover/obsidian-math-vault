---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 252
---

## theorem

在复平面上，

$$
\sin z=z\prod_{k=1}^\infty\left(1-\frac{z^2}{k^2\pi^2}\right),
$$

右侧的部分乘积在每个紧集上一致收敛。

## 直观理解

$\sin z$ 的非零根恰为 $\pm k\pi$，配成一对就对应一个二次因子。但 $e^z\sin z$ 也有完全一样的零点，连在零点 $0$ 处的一阶导数也相同。只看根和一个归一化条件，仍不足以断定这个乘积就是正弦。

## 证明

**Step 1**　令 $B_k(z)=1-z^2/(k\pi)^2$，$F(z)=\sin z/z$，$F(0)=1$。由[[18 余切、余割与整数点上的留数求和|余切的部分分式]]，在 $D=\mathbb C\setminus\{\pm k\pi:k\ge1\}$ 上，

$$
\frac{F'}F=\cot z-\frac1z=\sum_{k\ge1}\frac{2z}{z^2-k^2\pi^2}
=\sum_{k\ge1}\frac{B_k'}{B_k}.
$$

零点 $0$ 处各式按可去延拓理解。对 $|z|\le R,\ k\pi>2R$，单项模至多 $8R/(3k^2\pi^2)$，故可沿 $D$ 内紧路径[[03 局部一致收敛与曲线积分换序|逐项积分]]。

**Step 2**　沿 $D$ 中从 $0$ 到 $z$ 的折线 $\gamma$，由 $H(0)=1$ 可得

$$
H(z)=\exp\int_\gamma\frac{H'}H\,dw
\quad(H=F,B_1,B_2,\ldots).
$$

事实上沿途对 $H(w)\exp(-\int_0^w H'/H)$ 求导为零。因此

$$
F(z)=\lim_{m\to\infty}\exp\left(\sum_{k=1}^m\int_\gamma\frac{B_k'}{B_k}\,dw\right)
=\lim_{m\to\infty}\prod_{k=1}^m B_k(z).
$$

> [!note]- Remark
> 被积路径避开的点是非零的 $\pi$ 整数倍。不同路径的对数增量可相差 $2\pi i$ 的整数倍，取指数以后没有歧义。

**Step 3**　在 $|z|\le R$ 上令 $u_k=R^2/(k\pi)^2$。对 $m>l$，由展开有限乘积，

$$
\left|\prod_{k=1}^m B_k-\prod_{k=1}^l B_k\right|
\le e^{\sum u_k}\left(\exp\sum_{k=l+1}^m u_k-1\right)\longrightarrow0.
$$

故极限局部一致。$z=\pm k\pi$ 时部分乘积从某项开始为零，结论也成立。

## 证明的直观思路

把无限个根像多项式那样直接相乘，既不知道乘积是否收敛，也无法排除一个没有零点的额外因子。对数导数把这个因子也记录下来。先用围道积分确定完整的对数导数，再从 $0$ 积回去，只剩一个确实能由初值决定的常数。

## 复盘

比较 $F$ 的 $z^2$ 项可得

$$
-\frac16=-\sum_{k\ge1}\frac1{\pi^2k^2}.
$$

交换系数与极限的根据是局部一致收敛和[[04 全纯函数列的局部一致极限|全纯极限的导数收敛]]。把 $z$ 换成 $ix$，还得 $\sinh x/x=\prod_{k\ge1}(1+x^2/(k\pi)^2)$。

## 应用和例子

### 周期排列的点源和偶极子
在 $0,\pm\pi,\ldots,\pm n\pi$ 各放强度 $2\pi$ 的源。由[[10 速度势、流函数与复位势|复位势]]的叠加，

$$
\Omega_n=\log\left[z\prod_{k=1}^n\left(1-\frac{z^2}{k^2\pi^2}\right)\right],\qquad
\Omega_n'=\frac1z+\sum_{k=1}^n\frac{2z}{z^2-k^2\pi^2}.
$$

在避开这些点及所有其余 $\pi$ 整数倍的单连通域上，选定基点处相容的对数值。部分乘积局部一致趋于 $\sin z$，在基点附近可选取趋于 $\log\sin z$ 的分支。再沿紧路径积分局部一致收敛的 $\Omega_n'\to\cot z$，便得到 $\Omega_n\to\log\sin z$，收敛在各紧集上一致。具体地，用有限多个闭圆盘覆盖紧集，把各圆心沿固定路径接到基点，盘内再接一条半径，所用路径长度有共同上界。
点源列的速度是 $\overline{\cot z}$。若把 $\cot z$ 本身当作位势，则每个 $k\pi$ 附近都有主部 $1/(z-k\pi)$，相当于一列等向偶极子，其速度为 $-\overline{\csc^2 z}$，流线满足

$$
\Im\cot z=-\frac{\sinh(2y)}{\cosh(2y)-\cos(2x)}=\text{常数}.
$$

### 由周期性确定余切
令

$$
Q(z)=\lim_{N\to\infty}\sum_{n=-N}^N\frac1{z-n}
=\frac1z+\sum_{n\ge1}\frac{2z}{z^2-n^2}.
$$

配对后在避开整数的紧集上正规收敛。记上式的对称部分和为 $Q_N$。由

$$
Q_N(z+1)-Q_N(z)=\frac1{z+N+1}-\frac1{z-N}\to0
$$

知极限以 $1$ 为周期。$H(z)=\pi\cot(\pi z)-Q(z)$ 的全部奇点可去。写 $z=x+iy$，$|x|\le1/2,\ |y|\ge1$，则

$$
|z-n||z+n|\ge y^2+n^2/4,\quad
|Q(z)|\le 1+4|y|\int_0^\infty\frac{dt}{y^2+t^2/4}=1+4\pi .
$$

同时 $\cot(\pi z)=i(e^{2\pi iz}+1)/(e^{2\pi iz}-1)$ 有界。剩余矩形上 $H$ 连续有界，周期性使它在全平面有界。由[[38 Liouville 定理|Liouville 定理]]及奇性 $H(-z)=-H(z)$，得 $H=0$。

### 三个乘积
代入 $z=\pi/2$ 后取倒数，另用 $e^z-1=2e^{z/2}\sinh(z/2)$ 与 $\cos(\pi z)=\sin(2\pi z)/(2\sin(\pi z))$，分别得

$$
\begin{aligned}
\frac\pi2&=\prod_{n\ge1}\frac{(2n)^2}{(2n-1)(2n+1)},\\
e^z-1&=ze^{z/2}\prod_{n\ge1}\left(1+\frac{z^2}{4\pi^2n^2}\right),\\
\cos(\pi z)&=\prod_{n\ge0}\left(1-\frac{4z^2}{(2n+1)^2}\right).
\end{aligned}
$$

最后一式先在非整数处约去分子的偶数项。由[[05 全纯函数的无穷乘积与对数导数|乘积的局部一致收敛]]和恒等定理，等式延拓到整个复平面。对于一般整函数，[[10 Hadamard 因子分解定理与有限阶整函数|有限阶分解]]解释了第二式为何只多出一个线性指数因子。

---
[[06 Blaschke 乘积与有界全纯函数的零点|上一页]]　·　[[复分析导读|复分析目录]]　·　[[08 Weierstrass 因子分解与指定零点的整函数|下一页]]
