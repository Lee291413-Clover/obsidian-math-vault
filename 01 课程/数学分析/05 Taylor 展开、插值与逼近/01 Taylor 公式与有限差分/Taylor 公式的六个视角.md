---
tags:
  - math
  - 数学分析
  - 类型/公式
  - 细讲
aliases:
  - 泰勒公式的六个视角
  - 泰勒展开的六种理解
知识大类: Taylor 展开、插值与逼近
大类序号: 5
专题: Taylor 公式与有限差分
专题序号: 1
专题内顺序: 1
专题内总数: 7
来源: 泰勒猫爱丽丝
顺序: 182
---

## theorem

设 $n\ge1$ 为整数，$f$ 为实值函数，在 $a$ 处 $n$ 次可微。记 $h=x-a$，约定 $f^{(0)}=f$，定义

$$
T_{n,a}f(x)=\sum_{k=0}^n\frac{f^{(k)}(a)}{k!}(x-a)^k,
\qquad R_{n,a}(x)=f(x)-T_{n,a}f(x).
$$

**Peano 余项**　当 $h\to0$ 时，

$$
R_{n,a}(a+h)=o(|h|^n).
$$

在所有次数不超过 $n$ 的多项式中，只有 $T_{n,a}f$ 能达到这一精度。

**Lagrange 余项**　固定 $x\ne a$。若 $f$ 在以 $a,x$ 为端点的闭区间上连续，在开区间内 $n+1$ 次可微，并在 $a$ 处有直到 $n$ 阶的导数，则存在严格介于 $a$ 与 $x$ 之间的 $\xi$，使

$$
\boxed{\displaystyle
f(x)=\sum_{k=0}^n\frac{f^{(k)}(a)}{k!}(x-a)^k
+\frac{f^{(n+1)}(\xi)}{(n+1)!}(x-a)^{n+1}.}
$$

端点处的导数可按区间内侧理解。这里不要求 $f^{(n+1)}$ 连续，也不要求它在端点存在。$n=0$ 时第二式就是微分中值定理。

## 直观理解

一阶微分把函数的增量分成线性主部和高阶小量。再提高一阶时，已经匹配的函数值与导数都应保持不变。一般地，若某个多项式在 $a$ 处从函数值到第 $k-1$ 阶导数都为零，它便含有因子 $(x-a)^k$。因此，要修正第 $k$ 阶导数，最低只需添上 $c_k(x-a)^k$。这一项的第 $k$ 阶导数恰为 $k!c_k$。

这样就确定了多项式。余项还涉及两件不同的事。让 $x$ 趋向 $a$，关心的是**误差消失得有多快**。固定 $x$，关心的则是**从 $a$ 到 $x$ 的整段变化怎样决定这一次的误差**。前者只需一点的可微性，后者必须利用区间上的信息。

[[#一、微分与局部逼近|微分]] 与 [[#二、反复分部积分与积分余项|积分]] 从两个方向研究误差。[[#三、Newton 插值与重节点|插值]] 与 [[#四、幂基与对偶基|线性代数]] 解释为什么恰有这一个多项式满足条件。[[#五、系数递推与幂级数|系数递推]] 与 [[#六、圆周上的 Taylor 展开与 Fourier 系数|Fourier 展开]] 则分别从下标和频率考察同一列系数。

## proof

### 一、微分与局部逼近

**Step 1**　逐阶匹配微分

记 $r(u)=f(a+u)-\sum_{k=0}^n c_ku^k$。要求 $r$ 在原点的前 $n$ 阶导数及函数值全部为零，就必须有

$$
0=r^{(j)}(0)=f^{(j)}(a)-j!c_j,\qquad 0\le j\le n.
$$

因此 $c_j=f^{(j)}(a)/j!$。若用高阶微分表示，第 $k$ 次修正量就是

$$
\frac1{k!}\,d^kf_a[h,\ldots,h]=\frac{f^{(k)}(a)}{k!}h^k.
$$

**Step 2**　从一点的可微性推出 Peano 余项

由 $r^{(n-1)}(0)=r^{(n)}(0)=0$ 和导数定义，

$$
r^{(n-1)}(u)=o(|u|).
$$

若已知 $r^{(j+1)}(u)=o(|u|^m)$，对 $r^{(j)}$ 在 $0$ 与 $h$ 之间用中值定理，则有 $\eta_h$ 严格介于两点之间，且

$$
\begin{aligned}
r^{(j)}(h)&=h\,r^{(j+1)}(\eta_h),\\
\frac{|r^{(j)}(h)|}{|h|^{m+1}}
&=\frac{|r^{(j+1)}(\eta_h)|}{|\eta_h|^m}
  \left|\frac{\eta_h}{h}\right|^m\longrightarrow0.
\end{aligned}
$$

每下降一阶导数，误差就多出一阶。依次得到 $r(h)=o(|h|^n)$。

> [!note]- Remark　逼近条件本身也能确定多项式
> 若两个次数不超过 $n$ 的多项式都达到这一精度，它们的差 $Q(h)$ 就是 $o(|h|^n)$。假设其最低次非零项为 $b_mh^m$，则 $m\le n$，而 $Q(h)/h^m$ 既要趋于 $b_m\ne0$，又要趋于 $0$，矛盾。这个论证避开了对只知道阶数的余项求导。

**Step 3**　固定终点，为 Lagrange 余项构造辅助函数

固定 $h=x-a\ne0$，记 $E=R_{n,a}(x)$。沿线段 $a+th$ 考察误差。它在 $t=0$ 处已有 $n+1$ 个零条件，如果能再让它在 $t=1$ 处为零，反复应用 Rolle 定理便有希望确定第 $n+1$ 阶导数。

在不改变起点任何一个零条件的前提下，次数最低且在 $1$ 处等于 $1$ 的多项式恰为 $t^{n+1}$。因此令

$$
G(t)=f(a+th)-\sum_{k=0}^n\frac{f^{(k)}(a)}{k!}(th)^k-Et^{n+1},
\qquad 0\le t\le1.
$$

于是

$$
G(0)=G'(0)=\cdots=G^{(n)}(0)=0,\qquad G(1)=0.
$$

**Step 4**　由重零点确定余项

令 $t_0=1$。对 $j=1,\ldots,n$，由 $G^{(j-1)}(0)=G^{(j-1)}(t_{j-1})=0$，在 $[0,t_{j-1}]$ 上应用 Rolle 定理，得到

$$
0<t_n<\cdots<t_1<1,\qquad G^{(j)}(t_j)=0\quad(1\le j\le n).
$$

现在 $G^{(n)}(0)=G^{(n)}(t_n)=0$。若 $G^{(n)}$ 在 $0$ 处连续，再用一次 Rolle 定理即可。即使没有这条连续性，下面的论证仍保证存在 $\theta\in(0,t_n)$ 使 $G^{(n+1)}(\theta)=0$。

> [!note]- Remark　最后一次 Rolle 定理的端点问题
> 令 $H=G^{(n)}$。对 $G^{(n-1)}$ 在 $[0,s]$ 上用中值定理，有 $u_s\in(0,s)$ 满足
> $$
> H(u_s)=\frac{G^{(n-1)}(s)-G^{(n-1)}(0)}s
> \longrightarrow G^{(n)}(0)=0\qquad(s\downarrow0).
> $$
> 这只说明有一列点趋向 $0$ 时，$H$ 沿这列点趋于 $0$，但已经够用。
>
> 若 $H$ 在 $(0,t_n)$ 上恒为零，结论显然。否则取 $v\in(0,t_n)$ 使 $H(v)\ne0$，再取 $s<v$ 使 $|H(u_s)|<|H(v)|$。因为 $H(t_n)=0$，连续函数 $H^2$ 在 $[u_s,t_n]$ 上的正最大值必在内点 $\theta$ 取得。于是
> $$
> 2H(\theta)H'(\theta)=0,\qquad H(\theta)\ne0,
> $$
> 故 $H'(\theta)=G^{(n+1)}(\theta)=0$。整个论证没有使用 $H$ 在 $0$ 处连续。

对 $G$ 求 $n+1$ 次导数，次数至多为 $n$ 的部分全部消失，所以

$$
\begin{aligned}
0=G^{(n+1)}(\theta)
&=h^{n+1}f^{(n+1)}(a+\theta h)-(n+1)!\,E,\\
R_{n,a}(x)&=\frac{f^{(n+1)}(\xi)}{(n+1)!}(x-a)^{n+1},
\qquad \xi=a+\theta h .
\end{aligned}
$$

当 $x<a$ 时，$t$ 仍由 $0$ 增至 $1$，因而不必另行讨论符号。若 $|f^{(n+1)}|\le M$，就进一步得到

$$
|R_{n,a}(x)|\le\frac{M}{(n+1)!}|x-a|^{n+1}.
$$

### 二、反复分部积分与积分余项

微分证明把区间上的信息归结到某个中值点。若希望保留各处的导数对误差的贡献，就从微积分基本定理出发。以下仍记 $h=x-a$，令 $\varphi(t)=f(a+th)$。先设 $f\in C^{n+1}$。

**Step 1**　选择在终点消失的原函数

由 $\varphi(1)-\varphi(0)=\int_0^1\varphi'(t)\,dt$，若直接取 $t$ 为原函数，边界项中会出现 $\varphi'(1)$。为使每个边界项只含展开中心的导数，选取同样满足导数为 $1$ 的 $t-1$，于是

$$
\begin{aligned}
\int_0^1\varphi'(t)\,dt
&=\big[(t-1)\varphi'(t)\big]_0^1+\int_0^1(1-t)\varphi''(t)\,dt\\
&=\varphi'(0)+\int_0^1(1-t)\varphi''(t)\,dt .
\end{aligned}
$$

**Step 2**　写出任意阶的递推式

记 $I_k=\dfrac1{k!}\int_0^1(1-t)^k\varphi^{(k+1)}(t)\,dt$。每次都选取在 $1$ 处消失的原函数，就有

$$
\frac{(1-t)^k}{k!}\,dt=-d\!\left(\frac{(1-t)^{k+1}}{(k+1)!}\right),
\qquad
I_k=\frac{\varphi^{(k+1)}(0)}{(k+1)!}+I_{k+1}
\quad(0\le k<n).
$$

从 $\varphi(1)=\varphi(0)+I_0$ 逐次代入，利用 $\varphi^{(k)}(t)=h^kf^{(k)}(a+th)$ 得

$$
\begin{aligned}
R_{n,a}(x)
&=\frac{h^{n+1}}{n!}\int_0^1(1-t)^n f^{(n+1)}(a+th)\,dt\\
&=\frac1{n!}\int_a^x(x-u)^n f^{(n+1)}(u)\,du .
\end{aligned}
$$

**Step 3**　用同一个权函数比较两种余项

将权函数归一化，令 $w_n(t)=(n+1)(1-t)^n$。因为 $w_n\ge0$ 且 $\int_0^1w_n(t)\,dt=1$，

$$
\frac{(n+1)!}{h^{n+1}}R_{n,a}(a+h)
=\int_0^1 w_n(t) f^{(n+1)}(a+th)\,dt .
$$

右边是第 $n+1$ 阶导数沿线段的加权平均。若导数连续，由 [[积分中值定理的权法]]，它就等于某个内点的导数值。这说明积分余项怎样化成 Lagrange 余项。第一节的微分证明在更弱的条件下仍然成立。

> [!note]- Remark　积分表示的适用条件
> 若 $f^{(n)}$ 在闭线段上绝对连续，则 $f^{(n+1)}$ 几乎处处存在且可积。由 [[48 绝对连续与积分还原]]，上述逐次分部积分依然成立，积分按 Lebesgue 意义理解。此时加权平均仍有意义，但仅凭绝对连续性，不能断言最高阶导数在某个点恰好取到该平均值。

### 三、Newton 插值与重节点

给定互异节点 $x_0,\ldots,x_n$，令 $P_k$ 是在前 $k+1$ 个节点上与 $f$ 取值相同、次数至多为 $k$ 的多项式。与微分视角中逐阶增加导数条件相对应，这里每一步增加一个取值条件。

**Step 1**　保留已有插值条件

因为 $P_k-P_{k-1}$ 在所有旧节点上为零，其次数又不超过 $k$，故

$$
\begin{aligned}
P_k(x)&=P_{k-1}(x)+b_k\prod_{j=0}^{k-1}(x-x_j),\\
b_k&=\frac{f(x_k)-P_{k-1}(x_k)}{\prod_{j=0}^{k-1}(x_k-x_j)}
=f[x_0,\ldots,x_k].
\end{aligned}
$$

这里 $b_k$ 是 $P_k$ 的 $k$ 次项系数，即 $k$ 阶差商。从 $P_0=f(x_0)$ 开始，逐项相加得到 Newton 展开

$$
P_n(x)=\sum_{k=0}^n f[x_0,\ldots,x_k]\prod_{j=0}^{k-1}(x-x_j),
$$

其中空积为 $1$。差商按节点递推计算的过程见 [[差商表与重节点Newton插值：从导数条件恢复多项式|差商表与重节点 Newton 插值]]。

**Step 2**　让节点以任意方式趋向 $a$

设 $f\in C^n$。当各节点仍互异时，$f-P_k$ 有 $k+1$ 个零点，反复用 Rolle 定理可得位于这些节点之间的 $\xi_k$，使

$$
0=(f-P_k)^{(k)}(\xi_k)=f^{(k)}(\xi_k)-k!b_k.
$$

当 $x_0,\ldots,x_n\to a$ 时，$\xi_k\to a$，不必限制节点间距的比例。因此

$$
\begin{aligned}
f[x_0,\ldots,x_k]&\longrightarrow\frac{f^{(k)}(a)}{k!},\\
\prod_{j=0}^{k-1}(x-x_j)&\longrightarrow(x-a)^k,
\end{aligned}
\qquad
P_n(x)\longrightarrow T_{n,a}f(x).
$$

这解释了重节点差商中 $k!$ 的来历。$k$ 阶差商本来就是插值多项式的最高次系数，对这个多项式求 $k$ 次导数，恰好要乘以 $k!$。

**Step 3**　任意重数下的统一余项

设互异节点 $a_1,\ldots,a_s$ 的重数分别为 $m_i\ge1$，$\sum_i m_i=n+1$。记 $\mathcal P_n$ 为次数不超过 $n$ 的多项式空间。要求 $H_n\in\mathcal P_n$ 满足

$$
H_n^{(j)}(a_i)=f^{(j)}(a_i),\qquad 0\le j<m_i.
$$

记 $\omega(u)=\prod_i(u-a_i)^{m_i}$。若两个解之差非零，它必须被次数为 $n+1$ 的 $\omega$ 整除，矛盾。再由 $\dim\mathcal P_n=n+1$ 与条件数相同，知解存在且唯一。

设 $f$ 在包含上述节点及 $x$ 的区间上属于 $C^{n+1}$，且 $x$ 不在节点中。令

$$
B(u)=f(u)-H_n(u)-\frac{f(x)-H_n(x)}{\omega(x)}\omega(u).
$$

$B$ 在各 $a_i$ 处分别至少有 $m_i$ 重零点，另有零点 $x$。按重数计至少有 $n+2$ 个零点，反复应用 Rolle 定理，某个内点 $\xi$ 满足 $B^{(n+1)}(\xi)=0$。因为 $\omega$ 是首一多项式，

$$
f(x)-H_n(x)=\frac{f^{(n+1)}(\xi)}{(n+1)!}
\prod_{i=1}^s(x-a_i)^{m_i}.
$$

当全部条件集中在 $a$ 时，$\omega(x)=(x-a)^{n+1}$，$H_n=T_{n,a}f$，便得到第一节的余项。这里直接对重节点使用 Rolle 定理，避免了对随节点变化的中值点取极限。

> [!note]- Remark　重零点如何计数
> 求导一次，重数为 $m_i$ 的零点至少保留 $m_i-1$ 重。相邻两个不同的零点之间又至少增加一个导数零点。因此若原来按重数计有 $N$ 个零点，求导后至少还有 $N-1$ 个。详见 [[Hermite插值余项的Rolle证明：带重数的节点与一个待定常数|Hermite 插值余项的 Rolle 证明]]。

### 四、幂基与对偶基

在含 $a$ 的区间上，记所有在 $a$ 处 $n$ 次可微的函数所成的线性空间为 $V$。我们希望从 $f\in V$ 中取出一个多项式，保留 $f$ 在 $a$ 处的函数值与前 $n$ 阶导数。

**Step 1**　确定坐标泛函

令 $e_j(x)=(x-a)^j$，$L_k(f)=f^{(k)}(a)/k!$。当 $j<k$ 时，$e_j$ 求 $k$ 次导数后恒为零。当 $j>k$ 时，求导后仍含 $x-a$。于是

$$
L_k(e_j)=\delta_{kj},\qquad
L_k\!\left(\sum_{j=0}^n c_je_j\right)=c_k.
$$

因此 $L_0,\ldots,L_n$ 限制在 $\mathcal P_n$ 上恰为幂基的对偶基。只要知道一个线性泛函在各个基向量上的值，就知道了它在整个多项式空间上的作用。这里无须先选择内积。

**Step 2**　由坐标恢复投影

把这些泛函作用于一般的 $f$，再用幂基重建多项式，

$$
T_{n,a}=\sum_{k=0}^n e_k L_k,\qquad
T_{n,a}f=\sum_{k=0}^n L_k(f)e_k.
$$

由于 $L_j(T_{n,a}f)=L_j(f)$，有 $T_{n,a}^2=T_{n,a}$。记

$$
N_{n,a}=\bigcap_{k=0}^n\ker L_k
=\{g\in V:g(a)=g'(a)=\cdots=g^{(n)}(a)=0\}.
$$

于是

$$
V=\mathcal P_n\oplus N_{n,a},\qquad
f=\underbrace{T_{n,a}f}_{\in\mathcal P_n}
+\underbrace{(f-T_{n,a}f)}_{\in N_{n,a}}.
$$

从这个角度看，Taylor 多项式是沿 $N_{n,a}$ 到 $\mathcal P_n$ 的投影。[[03 子空间正交投影矩阵与误差分解|正交投影]] 的余项必须与目标空间正交。这里余项满足的条件是各阶导数在同一点消失。

> [!note]- Remark　一般线性插值与 Dirac 记号
> 对任意一组线性条件 $\ell_0,\ldots,\ell_n$ 和任意一组基 $p_0,\ldots,p_n$，若 $A_{ij}=\ell_i(p_j)$ 可逆，插值多项式的系数即为
> $$
> c=A^{-1}(\ell_0(f),\ldots,\ell_n(f))^{\mathsf T}.
> $$
> Taylor 插值恰好选取了彼此对偶的基与泛函，所以 $A=I$。用 Dirac 记号可写成 $T_{n,a}=\sum_{k=0}^n|e_k\rangle\langle L_k|$。左矢表示取坐标的泛函，并不默认等于与同名幂函数作积分内积。
>
> 若用分布表示，在光滑测试函数上有 $\langle\delta_a^{(k)},\varphi\rangle=(-1)^k\varphi^{(k)}(a)$，故 $L_k=(-1)^k\delta_a^{(k)}/k!$。

### 五、系数递推与幂级数

**Step 1**　任意有限阶展开都可以递推取系数

令 $g_0(h)=f(a+h)$。每次减去常数项再除以 $h$，就将下一项变为常数项。定义

$$
c_k=g_k(0),\qquad
g_{k+1}(h)=\frac{g_k(h)-c_k}{h}\quad(h\ne0),
$$

只要右侧在 $h\to0$ 时有极限，就用该极限定义 $g_{k+1}(0)$。由第一节的 Peano 公式，逐次相减、相除得到

$$
g_k(h)=\sum_{j=k}^n\frac{f^{(j)}(a)}{j!}h^{j-k}
+o(|h|^{n-k}),\qquad 0\le k\le n.
$$

因此 $g_k(0)=f^{(k)}(a)/k!$。把递推式 $g_k(h)=c_k+h g_{k+1}(h)$ 逐层代回，还有精确的余项表示

$$
R_{n,a}(a+h)=h^n\big(g_n(h)-g_n(0)\big).
$$

这里没有用到无穷级数。若函数在 $a$ 附近解析，则可以继续取出整列系数，在 $a$ 的某个邻域内由幂级数还原函数。

**Step 2**　将函数方程与系数递推互相转化

设 $F(h)=\sum_{k\ge0}c_kh^k$，记 $\Theta=h\,d/dh$。普通求导同时改变系数与幂次，乘回 $h$ 后恰好保留幂次。因此对任意多项式 $P$，

$$
\Theta h^k=kh^k,\qquad
P(\Theta)F(h)=\sum_{k\ge0}P(k)c_kh^k.
$$

再记 $SF=(F(h)-F(0))/h$，在 $0$ 处按连续性补定义。$S$ 的作用是将数列下标移一位，即 $S^jF=\sum_{k\ge0}c_{k+j}h^k$。于是任意多项式系数的齐次线性递推都有对应的函数关系，

$$
\sum_{j=0}^m P_j(k)c_{k+j}=0\quad(k\ge0)
\quad\Longleftrightarrow\quad
\sum_{j=0}^m P_j(\Theta)S^jF=0.
$$

等价性只需逐项比较系数，在形式幂级数中也成立。若要把等式解释为函数恒等式，就在收敛圆内使用 [[14 幂级数的逐项求导|幂级数的逐项求导]]。这个对应也解释了 [[生成函数法解线性递推：一阶微分方程与奇点位置|生成函数法]] 中为什么会自然出现微分方程。

**Step 3**　相邻系数之比为有理函数时

若递推只涉及相邻两项，且相邻比是下标的有理函数，可将分子分母在复数域中分解为一次因式。把 $k+1$ 单独写出，必要时在分子分母同时乘以它，得到

$$
(k+1)\prod_{j=1}^q(k+\beta_j)c_{k+1}
=\lambda\prod_{i=1}^p(k+\alpha_i)c_k .
$$

设每个分母参数都满足 $\beta_j\notin\{0,-1,-2,\ldots\}$。记 $(b)_0=1$，$(b)_k=\prod_{\ell=0}^{k-1}(b+\ell)$。将递推式逐次相乘，

$$
c_k=c_0\frac{\prod_i(\alpha_i)_k}{\prod_j(\beta_j)_k}
\frac{\lambda^k}{k!}.
$$

这正是广义超几何级数的系数。在收敛范围内，

$$
F(h)=c_0\,{}_pF_q(\alpha_1,\ldots,\alpha_p;
\beta_1,\ldots,\beta_q;\lambda h).
$$

这类函数的 Taylor 系数都满足**一阶有理递推**。一般 Taylor 系数未必有这种关系。

> [!note]- Remark　参数怎样进入微分方程
> 将递推式两边乘以 $h^{k+1}$ 后求和，左边把下标 $k+1$ 改为 $m$，因子 $m$ 使常数项自动消失，得到
> $$
> \left[\Theta\prod_{j=1}^q(\Theta+\beta_j-1)
> -\lambda h\prod_{i=1}^p(\Theta+\alpha_i)\right]F=0.
> $$
> 当上参数为非正整数时，级数会终止。若不终止且 $\lambda c_0\ne0$，由相邻项比值可知，$p\le q$ 时收敛半径为无穷，$p=q+1$ 时为 $1/|\lambda|$，$p>q+1$ 时为零。最后一种情形只保留形式级数意义。

### 六、圆周上的 Taylor 展开与 Fourier 系数

设 $F$ 在圆盘 $|z-a|<R$ 内全纯。取 $0<r<R$，把 $F$ 限制在圆周上，记

$$
g_r(\theta)=F(a+re^{i\theta}),\qquad
\widehat g_r(m)=\frac1{2\pi}\int_0^{2\pi}g_r(\theta)e^{-im\theta}\,d\theta .
$$

**Step 1**　用圆周上的正交性提取系数

若 $F(a+h)=\sum_{k\ge0}c_kh^k$，代入 $h=re^{i\theta}$，便有

$$
g_r(\theta)=\sum_{k\ge0}c_kr^ke^{ik\theta}.
$$

固定 $\theta$ 时，$k$ 是半径的幂次。固定 $r$ 时，同一个 $k$ 是角变量的频率。由于 [[幂级数的内闭一致收敛|幂级数在圆内的闭圆盘上一致收敛]]，可逐项积分。利用 $\frac1{2\pi}\int_0^{2\pi}e^{i(k-m)\theta}\,d\theta=\delta_{km}$，得到

$$
\widehat g_r(m)=
\begin{cases}
r^m F^{(m)}(a)/m!,&m\ge0,\\
0,&m<0.
\end{cases}
$$

所以对每个 $m\ge0$，$r^{-m}\widehat g_r(m)$ 都与所取的半径无关。圆心处的求导泛函与圆周上的积分泛函，在全纯函数空间上确定的是同一个坐标。

**Step 2**　从圆周上的值反推有限阶公式与余项

不预先使用无穷 Taylor 展开，也能由 [[30 Cauchy 积分公式|Cauchy 积分公式]] 直接求出余项。当 $|h|<r$ 时，令 $w=(h/r)e^{-i\theta}$，沿圆周参数化得

$$
F(a+h)=\frac1{2\pi}\int_0^{2\pi}
\frac{g_r(\theta)}{1-w}\,d\theta .
$$

把有限几何恒等式 $\dfrac1{1-w}=\sum_{k=0}^n w^k+\dfrac{w^{n+1}}{1-w}$ 代入。由 [[33 Cauchy 高阶导数公式|Cauchy 高阶导数公式]]，每个 $h^k$ 的系数为 $r^{-k}\widehat g_r(k)=F^{(k)}(a)/k!$，从而

$$
\begin{aligned}
F(a+h)&=\sum_{k=0}^{n}\frac{\widehat g_r(k)}{r^k}h^k+R_{n,a}(a+h),\\
R_{n,a}(a+h)&=\frac1{2\pi}\int_0^{2\pi}
g_r(\theta)\frac{w^{n+1}}{1-w}\,d\theta .
\end{aligned}
$$

设 $M_r=\max_{|z-a|=r}|F(z)|$。因为 $|w|=|h|/r<1$，

$$
|R_{n,a}(a+h)|\le M_r\frac{(|h|/r)^{n+1}}{1-|h|/r}
\xrightarrow[n\to\infty]{}0.
$$

这次固定了 $h$，让次数增加。之所以能证明 Taylor 级数还原原函数，是因为可以在待求点外再取一条位于全纯区域内的圆周。

> [!note]- Remark　负频率与收敛圆周
> 若 $F$ 只在圆环 $\rho<|z-a|<R$ 内全纯，由 [[09 圆环上的 Laurent 分解与唯一性|Laurent 展开]] 得
> $$
> F(a+h)=\sum_{k\in\mathbb Z}b_kh^k,\qquad
> \widehat g_r(k)=b_kr^k\quad(\rho<r<R).
> $$
> 此时可以有负频率。即使 $F$ 在整个圆盘内全纯，取实部也会因共轭而引入负频率。以上证明始终取 $r<R$，不能据此断定最外层边界上的级数收敛。

## 证明的直观思路

为什么会想到为 Lagrange 余项多添一个 $n+1$ 次项？Taylor 多项式已经用全部 $n+1$ 个系数满足了起点的条件。现在还想满足终点的一个条件，就需要再增加一个自由度。为了不影响起点的条件，修正项必须含有 $(u-a)^{n+1}$。于是下一步几乎已经确定，

$$
f(u)-T_{n,a}f(u)-K(u-a)^{n+1}.
$$

让它在 $x$ 处为零，$K$ 就等于待求的 $R_{n,a}(x)/(x-a)^{n+1}$。再求 $n+1$ 次导数，已知的多项式完全消失，未知的 $K$ 恰好成为常数。这也是 Hermite 插值余项证明中选用节点多项式的原因。

## 复盘

**条件决定多项式，区间上的信息决定怎样估计余项。** 匹配导数、合并插值节点、取对偶坐标，三种做法确定的是同一个有限阶多项式。要研究误差，还需要根据已知条件选择结论。

| 已知条件 | 可得到的结论 |
| --- | --- |
| 在 $a$ 处 $n$ 次可微 | 固定 $n$，$h\to0$ 时有 Peano 余项 |
| 另有闭区间连续、开区间内 $n+1$ 次可微 | 对每个固定终点，存在 Lagrange 中值点 |
| $f^{(n)}$ 在闭线段上绝对连续 | 余项有精确的加权积分表示 |
| 圆盘内全纯 | 在任一严格较小的闭圆盘上，Taylor 余项随 $n$ 一致趋于零 |

相邻系数的递推能帮助求出各项，却不能单独保证所得幂级数的和等于原函数。即使每个固定的 $n$ 都有 $R_{n,a}(a+h)=o(|h|^n)$，这里允许 $h$ 取多小仍可能依赖 $n$。要让 $h$ 固定而 $n\to\infty$，还须另证余项趋于零。

## 补充

**多元函数的高阶微分与 Lagrange 余项**

设 $U\subset\mathbb R^d$ 为开集，$f:U\to\mathbb R$，线段 $[a,a+h]\subset U$。设 $f$ 在线段上连续，在 $a$ 处 $n$ 次可微，在线段内部 $n+1$ 次可微。令 $\varphi(t)=f(a+th)$，每次求导时方向 $h$ 都保持不变。由链式法则，

$$
\varphi^{(k)}(t)=D^kf(a+th)[h,\ldots,h].
$$

将一元公式用于 $\varphi(1)$，存在 $\theta\in(0,1)$，使

$$
\begin{aligned}
f(a+h)&=f(a)+\sum_{k=1}^n\frac1{k!}D^kf(a)[h,\ldots,h]\\
&\quad+\frac1{(n+1)!}D^{n+1}f(a+\theta h)[h,\ldots,h].
\end{aligned}
$$

若 $f\in C^{n+1}(U)$，高阶微分具有对称性。将 $k$ 个方向按坐标展开，同一组偏导数恰有 $k!/\alpha!$ 种排列，故

$$
\frac1{k!}D^kf(a)[h,\ldots,h]
=\sum_{|\alpha|=k}\frac{\partial^\alpha f(a)}{\alpha!}h^\alpha,
\qquad
\alpha!=\prod_{j=1}^d\alpha_j!,\quad
h^\alpha=\prod_{j=1}^d h_j^{\alpha_j}.
$$

这就是 [[多元 Taylor 公式的一元归约证法]] 中多重指标系数的来源。余项中各个混合偏导在同一个点 $a+\theta h$ 取值，因为中值定理只对一个实值函数 $\varphi$ 使用了一次。

## 推广

### 用导数的连续模估计余项

若在连接 $x,y$ 的区间上 $|f'(s)-f'(t)|\le\omega(|s-t|)$，其中 $\omega$ 连续且 $\omega(0)=0$，则
$$
|f(y)-f(x)-f'(x)(y-x)|
=\left|\int_x^y(f'(t)-f'(x))\,dt\right|
\le\int_0^{|y-x|}\omega(u)\,du.
$$
特别地，$\omega(u)=Lu^\alpha$ 时右侧为 $L|y-x|^{1+\alpha}/(1+\alpha)$。当 $\alpha=1$，无需二阶导数存在，仍有通常的二次误差界，且 $f(t)=Lt^2/2$ 取等。

## 应用和例子

**练习**

设 $f\in C^{n+1}$，固定 $a\ne x$。如果保持终点 $x$ 不动，让展开中心从 $a$ 移向 $x$，能否通过一次求导同时得到积分余项和 Lagrange 余项？

> [!question]- 提示
> 考察 $A(t)=\sum_{k=0}^n f^{(k)}(t)(x-t)^k/k!$。相邻两项的导数会怎样抵消？

> [!tip]- 答案
> 对系数和幂分别求导，第二个和式将第一个和式的前 $n$ 项全部消去，
> $$
> \begin{aligned}
> A'(t)
> &=\sum_{k=0}^n\frac{f^{(k+1)}(t)}{k!}(x-t)^k
> -\sum_{k=1}^n\frac{f^{(k)}(t)}{(k-1)!}(x-t)^{k-1}\\
> &=\frac{f^{(n+1)}(t)}{n!}(x-t)^n.
> \end{aligned}
> $$
> $A(x)-A(a)=R_{n,a}(x)$，故直接积分即得积分余项。另令 $B(t)=-(x-t)^{n+1}/(n+1)!$，则 $B'(t)=(x-t)^n/n!$ 在开区间内不为零。对 $A,B$ 用 Cauchy 中值定理，
> $$
> \frac{R_{n,a}(x)}{(x-a)^{n+1}/(n+1)!}
> =\frac{A'(\xi)}{B'(\xi)}=f^{(n+1)}(\xi).
> $$
> 改变比较函数 $B$，还可得到 [[Taylor余项的Cauchy形式：p次幂与待定常数|更一般的带权余项]]。

### 切于恒等映射的有限次复合

若 $f(x)=x+ax^p+o(x^p)$，$g(x)=x+bx^p+o(x^p)$，$p\ge2$ 为整数，则因 $g(x)/x\to1$，
$$
f(g(x))=g(x)+a g(x)^p+o(g(x)^p)=x+(a+b)x^p+o(x^p).
$$
归纳得 $f^{\circ m}(x)=x+ma x^p+o(x^p)$。例如正切与正弦各自复合 $m$ 次后，两者之差除以 $x^3$ 趋于 $m(1/3+1/6)=m/2$。这里 $m$ 必须先固定。若复合次数随 $x$ 增长，余项也可能累积。

### 局部系数决定全局常数

若 $\cosh x\le e^{ax^2}$ 对一切实数成立，在零点比较二阶项即得 $a\ge1/2$。这个必要条件也是充分的。由 $(2k)!=2^kk!(2k-1)!!\ge2^kk!$，
$$
\cosh x=\sum_{k\ge0}\frac{x^{2k}}{(2k)!}
\le\sum_{k\ge0}\frac{x^{2k}}{2^kk!}=e^{x^2/2}.
$$
从局部推到全局，额外用到了所有项同号且两个级数在全轴收敛。若仅知有限阶展开，无法这样比较。

### 指数级数的正项余量

记 $P_n(x)=\sum_{k=0}^n x^k/k!$。当 $x\ge0,\ n\ge1$ 时，对余下的正项从每个分母取出一个因子 $k\ge n+1$，
$$
0\le e^x-P_n(x)
=x\sum_{k=n+1}^\infty\frac{x^{k-1}}{k(k-1)!}
\le\frac{x}{n+1}(e^x-1).
$$
若要在整个 $[0,n]$ 上积分，这个估计比只看原点的余项阶数更方便。令 $F(x)=\int_0^x e^{-t}P_n(t)\,dt$。由于 $0<e^{-t}P_n(t)<1$ 对 $t>0$ 成立，$F$ 严格递增且 $F(n/2)<n/2$。又
$$
F(n)\ge\int_0^n\left(1-\frac{t}{n+1}\right)dt>\frac n2,
$$
故 $F(x)=n/2$ 在 $(n/2,n)$ 内有唯一解。

> [[00 Taylor 展开、插值与逼近总览|05 · Taylor 展开、插值与逼近]]　›　[[00 Taylor 展开、插值与逼近总览#01 · Taylor 公式与有限差分|Taylor 公式与有限差分]]　·　专题内顺序 **01 / 07**

---
[[数学分析导读|数学分析导读]]　·　[[Taylor余项的Cauchy形式：p次幂与待定常数|下一页]]
