---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 270
---

## theorem

令 $\gamma=\lim_{N\to\infty}(\sum_{n=1}^N1/n-\log N)$。则 $G=1/\Gamma$ 为一阶整函数，且

$$
G(s)=s e^{\gamma s}\prod_{n\ge1}(1+s/n)e^{-s/n},\qquad
|G(s)|\le C\exp(C|s|\log(2+|s|)).
$$

不存在指数型整函数（即模至多为 $Ae^{B|s|}$）恰以 $0,-1,-2,\ldots$ 为单零点且无其它零点。

## 证明

**Step 1**　由[[01 Gamma 函数的亚纯延拓与反射公式|反射公式和端点展开]]，$G$ 整且零点如上。写 $r=|s|$，$N=\lceil r\rceil$，

$$
G(s)=\frac{\sin\pi s}{\pi}
\left[\sum_{n\ge0}\frac{(-1)^n}{n!(n+1-s)}
+\int_1^\infty e^{-t}t^{-s}dt\right].
$$

对整数 $j$，

$$
\left|\frac{\sin\pi s}{\pi(s-j)}\right|
=\left|\int_0^1\cos(\pi v(s-j))dv\right|\le e^{\pi|\Im s|},\qquad
\left|\int_1^\infty e^{-t}t^{-s}dt\right|\le N!.
$$

故 $|G(s)|\le e^{\pi r}(e+N!)$，由 $N!\le N^N$（$N\ge1$）得上界。由[[04 整函数的增长阶、Taylor 系数与零点密度|零点密度]]知阶恰为一。

**Step 2**　由[[10 Hadamard 因子分解定理与有限阶整函数|Hadamard 因子分解]]，

$$
G(s)=s e^{As+B}\prod_{n\ge1}(1+s/n)e^{-s/n},\qquad
e^B=\lim_{s\to0}G(s)/s=1.
$$

正实轴上 $G(s)>0$，故 $A\in\mathbb R$。代入 $s=1$，记 $H_N=\sum_{n=1}^N1/n$，

$$
1=e^A\lim_{N\to\infty}(N+1)e^{-H_N}=e^{A-\gamma}.
$$

这里用到[[Euler 常数与调和和式|调和和与对数之差的极限]]，所以 $A=\gamma$。

**Step 3**　假设有上述指数型函数 $F$。对它也用同一分解，得 $F=e^{as+b}G$。取 $s=-k-1/2,\ k\ge1$，

$$
|G(s)|=\Gamma(k+3/2)/\pi\ge\frac{\Gamma(3/2)}{\pi}k!,\quad
|F(s)|\ge e^{-C(k+1)}\frac{\Gamma(3/2)}{\pi}k!.
$$

由 $k!\ge(k/2)^{\lfloor k/2\rfloor}$ 与指数型上界矛盾。

## 证明的直观思路

正弦的零点和这里的零点都以单位间隔排列，但正弦有正负两列根可以互相抵消一次项。只保留负半轴，修正项的累积便含有调和和。预先只知道函数的阶时，还差一个线性指数。原点的导数、正实轴的符号和 $1$ 处的函数值共同确定它。

## 复盘

把有限乘积还原为阶乘，因 $e^{s(\gamma-H_N)}N^s\to1$，在非极点处有

$$
\Gamma(s)=\lim_{N\to\infty}\frac{N^s N!}{s(s+1)\cdots(s+N)}.
$$

这也是[[Beta 与 Gamma 积分|通过 Beta 积分逼近]]所得极限在左半平面的延拓。取 $s,-s$ 的乘积，指数因子抵消，

$$
G(s)G(-s)=-s^2\prod_{n\ge1}(1-s^2/n^2)
=-s\sin(\pi s)/\pi.
$$

这一等式和递推式可还原反射公式。若希望证明彼此独立，可先用 Beta 积分的极限在右半平面确定 $G$ 的乘积，再以恒等定理延拓。

## 应用和例子

### 平衡乘积与倍乘公式
对 $a,b>0$，将乘积用于 $G(a+b)/(G(a)G(b))$，再用 $\Gamma(1+s)=s\Gamma(s)$，

$$
\frac{\Gamma(1+a)\Gamma(1+b)}{\Gamma(1+a+b)}
=\prod_{n\ge1}\frac{n(n+a+b)}{(n+a)(n+b)} .
$$

对 $\Re s>0$，在两个分子分别取上面的第 $N$ 个极限式，分母取第 $2N+1$ 个，配对奇偶项，

$$
\begin{aligned}
\frac{\Gamma(s)\Gamma(s+1/2)}{\Gamma(2s)}
&=\lim_N \frac{N^{2s+1/2}2^{2N+2}(N!)^2}{(2N+1)^{2s}(2N+1)!}\\
&=2^{1-2s}\sqrt\pi .
\end{aligned}
$$

最后用[[07 Euler 正弦乘积与余切的部分分式|Wallis 乘积]]的平方根形式

$$
\frac{2^{2N}(N!)^2\sqrt{2N+1}}{(2N+1)!}
=\left(\prod_{j=1}^N\frac{(2j)^2}{(2j-1)(2j+1)}\right)^{1/2}
\to\sqrt{\pi/2}.
$$

两边整理成乘积等式后亚纯延拓。

### 代数奇点的系数
在 $|z|<1$ 取主支，$f=(1-z)^{-\alpha}$。由 $(1-z)f'=\alpha f,\ f(0)=1$，当 $\alpha\notin\{0,-1,\ldots\}$，

$$
[z^n]f=\frac{\alpha(\alpha+1)\cdots(\alpha+n-1)}{n!}
\sim\frac{n^{\alpha-1}}{\Gamma(\alpha)}.
$$

确切地说，右侧极限式取 $s=\alpha,N=n$ 后，系数乘 $n^{1-\alpha}$ 等于该近似式的倒数乘 $n/(n+\alpha)$。若 $\alpha$ 为非正整数，级数终止，不能把等价式写成与零等价。这将[[12 最近极点与 Taylor 系数的渐近行为|极点对系数的影响]]推广到了非整数幂。

---
[[01 Gamma 函数的亚纯延拓与反射公式|上一页]]　·　[[复分析导读|复分析目录]]　·　[[03 Gamma 函数的对数导数与 Raabe 积分|下一页]]
