---
tags:
- math
- 数学分析
- 类型/定义
顺序: 34
出处: 数分.docx
原稿段: 132–133
---

$$
G:=\sum\limits_{0}^{\infty}\frac{(-1)^{n}}{(2n+1)^{2}}=\int_{0}^{1}\frac{\arctan x}{x}dx=0.9159\cdots
$$

## 证明思路

为什么会想到用反正切函数来表示 $G$？因为 $\arctan x$ 的幂级数展开自带一个奇数分母 $2n+1$；再除以 $x$ 并从 $0$ 积到 $1$，就恰好又多出一个相同的分母。

## 补证

**Step 1（幂级数展开）**　对任意 $0\le t<1$，展开几何级数 $\frac{1}{1+t^2}=\sum_{n=0}^\infty (-1)^n t^{2n}$。该级数在任意闭子区间 $[0,x]\subset[0,1)$ 上一致收敛，逐项积分得

$$
\arctan x = \int_0^x \frac{dt}{1+t^2} = \sum_{n=0}^{\infty} (-1)^n \frac{x^{2n+1}}{2n+1} \qquad (0 \le x < 1).
$$

**Step 2（除以 $x$ 并验证可换序）**　将上式两边同除以 $x$（在 $x=0$ 处以极限值 $1$ 补充定义）：

$$
\frac{\arctan x}{x} = \sum_{n=0}^{\infty} (-1)^n \frac{x^{2n}}{2n+1} \qquad (0 \le x < 1).
$$

检验各项绝对值的积分之和有限：

$$
\sum_{n=0}^{\infty} \int_0^1 \left|(-1)^n \frac{x^{2n}}{2n+1}\right| dx = \sum_{n=0}^{\infty} \frac{1}{(2n+1)^2} < \infty.
$$

由[[00 Fubini 与 Tonelli 定理|Fubini 与 Tonelli 定理]]，可以合法交换求和与积分顺序，从而

$$
\begin{aligned}
\int_0^1 \frac{\arctan x}{x}\,dx
&= \sum_{n=0}^{\infty} (-1)^n \int_0^1 \frac{x^{2n}}{2n+1}\,dx \\
&= \sum_{n=0}^{\infty} \frac{(-1)^n}{(2n+1)^2} = G.
\end{aligned}
$$

> [!note] Remark
> 这里并未在 $x=1$ 处直接套用几何级数，而是先对每个 $x\in[0,1)$ 展开 $\arctan x$，再借绝对积分之和有限完成换序；单个端点的取值不影响积分结果。

## 从级数反推积分

将 $1/(2n+1)^2$ 改写成二重积分 $\int_0^1\int_0^1(xy)^{2n}\,dx\,dy$，两个相同分母的来历便一目了然。同样因绝对积分之和有限，交换求和与积分即得

$$
G=\int_0^1\int_0^1\frac{1}{1+x^2y^2}\,dy\,dx=\int_0^1\frac{\arctan x}{x}\,dx.
$$

至于如何在对数三角积分中认出这一表达式，参见[[28 Catalan 常数与对数三角积分|Catalan 常数与对数三角积分]]。

---
[[24 Euler 常数与调和和式|上一页]]　·　[[数学分析导读|数学分析目录]]　·　[[26 Lobachevsky 函数的对数余弦表示|下一页]]　·　[数分.docx](file:///C:/Users/djh/Desktop/%E6%95%B0%E5%88%86.docx)
