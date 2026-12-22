---
tags:
- math
- 复分析
- 类型/命题
顺序: 37
出处: 复分析.docx
原稿段: 78–79
同一原稿另引: '75'
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Proposition:**  $f:D\to\mathbb{C}$ ,smooth curve $\alpha:[a,b]\to\mathbb{C}$ , $\alpha([a,b])\subset D\subset\mathbb{C}$

3\. $\int_{\alpha} f=F(\alpha(b))-F(\alpha(a))$ if ${F'}=f$

## proof

**Step 1**　当 $\alpha$ 光滑时，$(F\circ\alpha)'(t)=f(\alpha(t))\alpha'(t)$；由微积分基本定理即得

$$
\begin{aligned}&\int_\alpha f(z)\,dz=\int_a^b (F\circ\alpha)'(t)\,dt\\&\quad =F(\alpha(b))-F(\alpha(a)).\end{aligned}
$$

**Step 2**　当 $\alpha$ 分段光滑时，将各光滑段的结果相加，所有中间端点都以相反符号各出现一次，按[[望远镜求和]]依次相消，只剩首尾两端。

## 证明的直观思路

一般路径上的切向会随参数改变，直接积分很难看出只剩端点值。若能认出速度因子来自复合函数求导，就可以把整个问题化成一元微积分。

沿曲线考察复合函数 $F(\alpha(t))$，链式法则产生的速度因子正好与复线积分定义中的 $\alpha'(t)$ 吻合。

## 复盘

### 为什么原函数能使积分与路径无关

例如从 $0$ 到 $1+i$ 沿任意这样的曲线积分 $z\,dz$，都得到 $(1+i)^2/2=i$。特别地，有原函数时每条闭曲线的积分都为零。逆命题要由积分构造原函数，见[[15 原函数与闭路积分|原函数与闭路积分]]。

## 应用和例子

![[07 数学插图/复分析专题/竖直线段上的指数积分与圆弧位移.png|600]]

![[07 数学插图/复分析专题/一般路径上指数函数与积分折线.png|600]]

当 $z=A+it$，$d(e^z)=ie^{A+it}dt$，小段沿半径 $e^{\Re A}$ 的圆周相接。换任意路径，$e^z$ 的像仍从 $e^A$ 到 $e^B$。积分就是此曲线的总位移。

![[07 数学插图/复分析专题/原函数像曲线的弦与积分总位移.png|600]]

一般情形须用 $F'=f$ 的 $F$ 来画像。$f(z)\Delta z$ 是 $F(z+\Delta z)-F(z)$ 的一阶近似。加常数只会平移整幅图。对 $(FG)'$ 积分，得

$$
\int_K F\,G'\,dz=F(B)G(B)-F(A)G(A)-\int_K F'G\,dz.
$$

例如 $\int_{-\theta}^\theta ze^{iz}\,dz=2i(\sin\theta-\theta\cos\theta)$，任意连接这两个实端点的路径都相同。

给定速度 $V(t)=e^{ct}$，$c=a+ib\ne0$。取 $Z(t)=e^{ct}/c$，则 $Z'=V$，有向位移

$$
Z(1)-Z(0)=\int_0^1V(t)\,dt
=\frac{e^c-1}{c}=\frac{e^a\cos b-1+ie^a\sin b}{a+ib}.
$$

当 $ab\ne0$，这条弦的两个端点在[[03 Euler 公式与等角螺线|等角螺线]]上。实部和虚部分别是弦在两坐标轴上的投影，将分子和分母同乘 $\bar c$ 即得带 $e^{at}$ 权的余弦和正弦积分。沿轨道走过的长度却为 $\int_0^1 e^{at}\,dt$。

---
[[09 共轭积分、有向面积与外摆线|上一页]]　·　[[复分析导读|复分析目录]]　·　[[11 圆周上整数次幂的积分|下一页]]
