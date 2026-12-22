---
tags:
  - math
  - 数学分析
  - 类型/命题
  - 细讲
知识大类: "极值与变分问题"
大类序号: 12
专题: "局部极值与全局最小值"
专题序号: 1
专题内顺序: 8
专题内总数: 8
顺序: 552
---

## lemma

设 $g\in C^1(\mathbb R^d)$ 有下界，$g_*=\inf g$。若 $M>0$、$0<\alpha\le1$ 且
$$
\|\nabla g(x)-\nabla g(y)\|\le M\|x-y\|^\alpha ,
$$
则
$$
\|\nabla g(x)\|^{1+\alpha}\le M\left(\frac{1+\alpha}{\alpha}\right)^\alpha(g(x)-g_*)^\alpha.
$$
特别地，梯度 Lipschitz 时 $\|\nabla g\|^2\le2M(g-g_*)$。无需假设最小值取到。

## 证明

**Step 1**　固定 $x$，记 $h=\|\nabla g(x)\|$。若 $h=0$，结论显然。否则沿单位方向 $u=-\nabla g(x)/h$ 考察 $\phi(t)=g(x+tu)$。对 $t\ge0$，
$$
\phi'(0)=-h,\qquad
\phi'(t)-\phi'(0)=\langle\nabla g(x+tu)-\nabla g(x),u\rangle\le Mt^\alpha .
$$

**Step 2**　积分并用下界，得到
$$
g(x)-g_*\ge g(x)-\phi(t)\ge ht-\frac M{1+\alpha}t^{1+\alpha}.
$$
右端在 $t=(h/M)^{1/\alpha}$ 取得最大值 $\frac{\alpha}{1+\alpha}h^{1+1/\alpha}M^{-1/\alpha}$，整理即得。

## 证明的直观思路

当前坡度越陡，沿负梯度能下降得越快。梯度的连续模限制了坡度回到零所需的最短距离。在这段距离内对 $h-Mt^\alpha$ 求面积，就是再走一步至少能减少的函数值。

## 复盘

只有起点选定方向的方向导数绝对值必等于梯度模。沿途只需控制方向导数的增量。若 $\alpha>1$，等分线段求和给出 $\|\Delta\nabla g\|\le M\|x-y\|^\alpha n^{1-\alpha}\to0$，梯度恒定，由下界知只能为零。

取 $g(s)=M(s_+)^{1+\alpha}/(1+\alpha)$。因 $|s_+^\alpha-t_+^\alpha|\le|s-t|^\alpha$，它满足假设，且在正半轴处处取等。

## 推广

与[[内部取得最低值：二阶导数上界至少8|用两端高差反推曲率]]相同，控制斜率只用到一小段上的信息。若只在 $\|y-x\|\le R$ 时有 $\|\nabla g(y)-\nabla g(x)\|\le M_x\|y-x\|$，令 $t=\min(h/M_x,R)$，$M_x=0$ 时取 $R$。由第二步 $g(x)-g_*\ge ht/2$，所以
$$
h^2\le 2\max(M_x,h/R)\,(g(x)-g_*).
$$
例如 $M_x=L_0+L_\rho h^\rho$、$R=1/L_\rho$，$L_\rho>0$。截短步长正是为了始终留在已知估计的范围内。

## 高阶/现代视角

### 减去支撑平面后，能控制两个梯度的距离

设 $\alpha=1$，另加 $g$ 下凸。固定 $y$，从 $g$ 中减去它在 $y$ 处的[[支撑切线：下凸函数的图像始终在切线上方|支撑平面]]，
$$
h_y(x)=g(x)-g(y)-\langle\nabla g(y),x-y\rangle\ge0 .
$$
$h_y(y)=0$，梯度的 Lipschitz 常数仍为 $M$。正文估计立即给出
$$
\|\nabla g(x)-\nabla g(y)\|^2\le2M h_y(x).
$$
交换 $x,y$ 后相加，写 $d=x-y$、$v=\nabla g(x)-\nabla g(y)$，得
$$
\langle d,v\rangle\ge M^{-1}\|v\|^2 .
$$
这比梯度的单调性 $\langle d,v\rangle\ge0$ 多出了一项，恰好可以抵消梯度迭代 $T_t(x)=x-t\nabla g(x)$ 展开平方后的正项，
$$
\|T_t(x)-T_t(y)\|^2\le\|d\|^2-t(2/M-t)\|v\|^2 .
$$
因此 $0\le t\le2/M$ 时两点间的距离不会增大。取 $g(x)=M\|x\|^2/2$，临界步长 $2/M$ 把 $x$ 送到 $-x$。即使距离不扩大，迭代也可能一直振荡。

## 可提炼出的技术和思想

若只知道一般连续模 $\omega$，也可从当前点沿负梯度单位方向走 $s$，估计下降量至少为 $s|\nabla f(x)|-\int_0^s\omega(t)\,dt$。[[平衡最坏情形与最优参数|选择最有利的参数]]时，先找 $\omega(s)=|\nabla f(x)|$ 的位置，再查这段线是否还在定义域内。

## 应用和例子

### 正函数接近零时能否除以它的幂

设 $f>0$ 为 $2\pi$ 周期的 $C^2$ 函数，$\int_0^{2\pi}|f''|^2\le1$。对 $k\ge4$，积分
$$
\int_0^{2\pi}\frac{|f'|^k}{f^\alpha}
$$
在这个函数类上一致有界，当且仅当 $0\le\alpha\le(k+2)/3$。

**Step 1**　对任意两点先用周期性将间距缩至一周期内，再用 Cauchy 得 $|f'(x)-f'(y)|\le|x-y|^{1/2}$。周期内有一处 $f'=0$，故 $\|f'\|_\infty\le\sqrt{2\pi}$。上面的下降估计取指数 $1/2$，得 $|f'|^3\le3f$。在一个周期上分部积分，
$$
I=\int\frac{(f')^4}{f^2}
=3\int\frac{(f')^2f''}f\le 3\sqrt I,
$$
故 $I\le9$。在 $\alpha=(k+2)/3$ 处，
$$
\int_0^{2\pi}\frac{|f'|^k}{f^{(k+2)/3}}
=\int_0^{2\pi}\frac{(f')^4}{f^2}
\left(\frac{|f'|^3}{f}\right)^{(k-4)/3}
\le9\cdot3^{(k-4)/3},
$$
其中 $k=4$ 时最后一个因子直接取一。其余指数在 $f\le1$ 和 $f>1$ 两部分分别用右、左端点估计。

**Step 2**　当 $\alpha<0$ 时，给任意合乎条件的非常值函数加大正常数即可。对另一端，固定非负非常值 $\phi\in C_c^\infty(-1,1)$，在 $[0,2\pi]$ 上取
$$
f_\varepsilon(x)=c\varepsilon^{3/2}\bigl(1+\phi((x-\pi)/\varepsilon)\bigr),
$$
再作周期延拓。取固定 $c>0$ 使 $c^2\int|\phi''|^2\le1$，则二阶导数能量与 $\varepsilon$ 无关。换元 $t=(x-\pi)/\varepsilon$ 后，
$$
\int_0^{2\pi}\frac{|f_\varepsilon'|^k}{f_\varepsilon^\alpha}\,dx
=c^{k-\alpha}\varepsilon^{1+k/2-3\alpha/2}
\int_{-1}^1\frac{|\phi'(t)|^k}{(1+\phi(t))^\alpha}\,dt .
$$
当 $\alpha>(k+2)/3$ 时它趋向无穷。

> [[00 极值与变分问题总览|12 · 极值与变分问题]]　›　[[00 极值与变分问题总览#01 · 局部极值与全局最小值|局部极值与全局最小值]]　·　专题内顺序 **08 / 08**

---
[[从积分不等式恢复系数矩阵的椭圆性|上一页]]　·　[[数学分析导读|数学分析导读]]
