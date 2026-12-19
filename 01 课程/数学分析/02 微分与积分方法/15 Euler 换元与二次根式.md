---
tags:
- math
- 数学分析
- 类型/方法
- 细讲
顺序: 24
出处: 数分.docx
原稿段: 95–98
---

3)欧拉替换, $\int R(x,\sqrt{ax^{2}+bx+c})dx$

$a>0$ 令 $\sqrt{ax^{2}+bx+c}=t-\sqrt{a}x$

$c>0$ 令 $\sqrt{ax^{2}+bx+c}=xt+\sqrt{c}$

$ax^{2}+bx+c=a(x-\lambda)(x-\mu)$ 令 $\sqrt{ax^{2}+bx+c}=t(x-\lambda)$

## 直观理解

计算 $\int R(x,\sqrt{ax^2+bx+c})\,dx$ 时，目标是把 $x$ 与根式同时表成新参数 $t$ 的有理函数。记 $y=\sqrt{ax^2+bx+c}$，问题等价于对二次曲线 $y^2=ax^2+bx+c$ 作有理参数化；原稿给出的三种代换，本质上都是为了在两端平方后只留下关于 $x$ 的一次方程。

## 证明思路

一般地，代入线性关系并平方会得到关于 $x$ 的二次方程，反解时又会引回根式。第一种代换直接抵消二次项，后两种则利用曲线上一个已知点，约去对应一次因子后同样只剩关于 $x$ 的一次方程。

## 补证

记 $y=\sqrt{ax^2+bx+c}$，故 $y^2=ax^2+bx+c$。以下三种代换在两端平方后均将二次方程降为关于 $x$ 的一次方程，从而把 $x,y,dx$ 全部表为 $t$ 的有理函数。

**Step 1（$a>0$）**　令 $y = t - \sqrt{a}\,x$，两端平方后 $ax^2$ 项自动相消：

$$
ax^2 + bx + c = t^2 - 2\sqrt{a}\,tx + ax^2 \implies (b + 2\sqrt{a}\,t)x = t^2 - c.
$$

由此解出 $x$，再回代即得 $y$ 与 $dx$ 的有理表达：

$$
x = \frac{t^2 - c}{b + 2\sqrt{a}\,t}, \qquad y = t - \sqrt{a}\,x = \frac{\sqrt{a}\,t^2 + bt + \sqrt{a}\,c}{b + 2\sqrt{a}\,t}.
$$

**Step 2（$c>0$）**　令 $y = xt + \sqrt{c}$，几何上对应过曲线上定点 $(0,\sqrt{c})$ 的直线簇与曲线的另一交点。两端平方后常数项 $c$ 相消：

$$
ax^2 + bx + c = x^2 t^2 + 2\sqrt{c}\,tx + c \implies x\bigl((a - t^2)x + (b - 2\sqrt{c}\,t)\bigr) = 0.
$$

约去对应定点的一支 $x=0$，解得

$$
x = \frac{2\sqrt{c}\,t - b}{a - t^2}, \qquad y = xt + \sqrt{c} = \frac{\sqrt{c}\,t^2 - bt + a\sqrt{c}}{a - t^2}.
$$

**Step 3（有两个实根 $\lambda,\mu$）**　若 $ax^2+bx+c=a(x-\lambda)(x-\mu)$，令 $y = t(x-\lambda)$，几何上是过 $(\lambda,0)$ 的直线簇。两端平方后提出公共因子 $(x-\lambda)$：

$$
a(x-\lambda)(x-\mu) = t^2(x-\lambda)^2 \implies (x-\lambda)\bigl(a(x-\mu) - t^2(x-\lambda)\bigr) = 0.
$$

约去 $x-\lambda=0$ 后解出 $x$ 与 $y$：

$$
x = \frac{a\mu - \lambda t^2}{a - t^2}, \qquad y = t(x-\lambda) = \frac{a(\mu-\lambda)t}{a - t^2}.
$$

三种情形下 $x(t)$ 均为 $t$ 的有理函数，故 $dx = x'(t)\,dt$ 同样是 $t$ 的有理函数乘以 $dt$，原积分彻底有理化。

## 实算一次

例如对 $y=\sqrt{1+x^2}$ 采用第一种代换，有 $t=y+x>0$，反解得 $x=(t-t^{-1})/2$、$y=(t+t^{-1})/2$，于是 $dx/y=dt/t$，立得 $\int\frac{dx}{\sqrt{1+x^2}}=\ln(x+\sqrt{1+x^2})+C$。

使用时需注意：代换应限制在分母非零、$y\ge 0$ 且映射可逆的区间内，被约去的点须回到原式单独核验。参见[[00 有理化换元与二项微分|有理化换元与二项微分]]。

若被开方的二次式恰好有重根，则可直接化为绝对值的常数倍，在重根两侧分段处理往往简捷得多。

---
[[14 分式线性函数开方的有理化|上一页]]　·　[[数学分析导读|数学分析目录]]　·　[[16 二项微分的有理化判别|下一页]]　·　[数分.docx](file:///C:/Users/djh/Desktop/%E6%95%B0%E5%88%86.docx)
