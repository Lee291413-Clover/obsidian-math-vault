---
tags:
  - math
  - 数学分析
  - 类型/命题
  - 积分不等式
  - 细讲
状态: 待审
created: 2026-12-18
updated: 2026-12-18
理论块: 估计理论
理论代码: E
aliases:
- "39 只知一阶导数界时的梯形估计：中点两段Taylor余项"
- "13 只知一阶导数界时的梯形估计：中点两段Taylor余项"
块内顺序: 13
块内总数: 22
知识大类: "Taylor 展开、插值与逼近"
大类序号: 5
专题: "中点公式与梯形公式的误差"
专题序号: 3
专题内顺序: 6
专题内总数: 6
顺序: 199
---

## proposition

设 $f\in C[a,b]\cap D(a,b)$ 且 $|f'(x)|\le M$，记 $L=b-a$。则梯形平均与积分平均之差满足
 $$
 \left|\frac{1}{L}\int_a^b f(x)\,dx-\frac{f(a)+f(b)}{2}\right|\le\frac{LM}{4}. \tag{1}
 $$
 常数 $\frac{LM}{4}$ 是最佳上界。

## 直观理解

梯形公式用两端函数值的平均 $\frac{f(a)+f(b)}{2}$ 近似区间平均 $\frac{1}{L}\int_a^b f(x)\,dx$。当 $f$ 为仿射函数时误差为零，因此误差只源于函数的弯曲。经典梯形余项需要二阶导数 $|f''|\le M_2$；但在只知道一阶斜率不超过 $M$ 时，函数从两端点向中点 $c=(a+b)/2$ 弯折得最厉害的情况，就是以最大斜率 $M$ 折出一个对称的 $V$ 形折线，此时梯形平均与实际积分平均恰好相差 $\frac{LM}{4}$。

## proof

**Step 1**　用累积函数把区间积分写成中点两段差商

记 $c=\frac{a+b}{2}$，引入累积函数 $F(x)=\int_a^x f(t)\,dt$。则 $F\in C^1[a,b]$，在 $(a,b)$ 内 $F'(x)=f(x)$、$F''(x)=f'(x)$ 存在，且 $|F''(x)|\le M$。

分别在 $a$ 点向右、在 $b$ 点向左展开到中点 $c$，利用带 Lagrange 余项的一阶 Taylor 公式（即二阶余项），存在 $\theta_1\in(a,c)$ 和 $\theta_2\in(c,b)$，使得
$$
F(c)-F(a)=f(a)\frac{L}{2}+\frac{f'(\theta_1)}{2}\left(\frac{L}{2}\right)^2,
$$
$$
F(b)-F(c)=f(b)\frac{L}{2}-\frac{f'(\theta_2)}{2}\left(\frac{L}{2}\right)^2.
$$
第一式直接是 $F(c)=F(a)+F'(a)\frac{L}{2}+\frac{1}{2}F''(\theta_1)(\frac{L}{2})^2$；第二式是将 $F$ 在 $b$ 处向回展开到 $c$（增量 $c-b=-L/2$）后移项所得。

**Step 2**　两式相加消去中点值并放缩一阶导数差

将两式相加得 $F(b)-F(a)=\int_a^b f(x)\,dx$，整理即有
$$
\int_a^b f(x)\,dx=\frac{f(a)+f(b)}{2}L+\frac{f'(\theta_1)-f'(\theta_2)}{2}\cdot\frac{L^2}{4}.
$$
两边除以 $L$：
$$
\frac{1}{L}\int_a^b f(x)\,dx-\frac{f(a)+f(b)}{2}=\frac{L}{8}\bigl[f'(\theta_1)-f'(\theta_2)\bigr]. \tag{2}
$$
括号内两项各自属于 $[-M,M]$，其差的绝对值不超过 $2M$，因此
$$
\left|\frac{1}{L}\int_a^b f(x)\,dx-\frac{f(a)+f(b)}{2}\right|\le\frac{L}{8}\cdot 2M=\frac{LM}{4}. \tag{3}
$$

> [!note]- Remark　条件极弱性与常数 $\frac{LM}{4}$ 的锐度
> 1. **不要求 $f'$ 连续或可积**：上述证明仅用到 $F$ 连续、$F'$ 连续、$F''$ 在 $(a,b)$ 内存在且有界，完全不需要 $f'$ 连续甚至 Riemann 可积（事实上在本题假设下 $f'$ 未必 Riemann 可积，Taylor 余项已足够）。
> 2. **常数 $\frac{LM}{4}$ 不能再减小**：固定 $L>0, M>0$ 与 $c=\frac{a+b}{2}$，取光滑函数族
>    $$
>    f_\varepsilon(x)=M\sqrt{(x-c)^2+\varepsilon^2},\qquad \varepsilon>0.
>    $$
>    则 $f_\varepsilon\in C^\infty[a,b]$，且处处满足 $|f_\varepsilon'(x)|=M\frac{|x-c|}{\sqrt{(x-c)^2+\varepsilon^2}}<M$。当 $\varepsilon\to 0^+$ 时，$f_\varepsilon$ 在 $[a,b]$ 上一致收敛于 $M|x-c|$；后者两端点值均为 $\frac{ML}{2}$、平均积分为 $\frac{ML}{4}$，梯形误差恰为 $\frac{ML}{4}$，从而 $f_\varepsilon$ 的梯形误差也趋于 $\frac{LM}{4}$。
> 3. **与二阶导数界的对比**：若额外已知 $f''$ 连续且 $|f''|\le M_2$，标准梯形余项可得 $\frac{M_2 L^2}{12}$。该估计控制二阶变化率，本命题只控制一阶斜率 $M$，两者依赖不同假设，不可直接比较大小后混用。

## 证明的直观思路

1. **为何在两端点分别向中点展开**：如果从 $a$ 直接展开到 $b$，步长是 $L$，且只用到 $f(a)$ 一个端点，会丢失 $f(b)$ 的对称性（只能得到系数 $LM/2$ 的中矩形/左矩形误差）。从 $a$ 和 $b$ 对称地向中点 $c$ 展开，步长减半为 $L/2$，再相加时正好凑出 $\frac{f(a)+f(b)}{2}$。
2. **用 $f'$ 的振幅代替二阶导数**：$(2)$ 式表明梯形误差正比于左右两半段导数之差 $f'(\theta_1)-f'(\theta_2)$，从而自然产生因子 $2M$，将 $\frac{L}{8}$ 变成 $\frac{LM}{4}$。

## 复盘

- **核心机制**：累积函数在中点 $c$ 处双向一阶 Taylor 展开 + 消去 $F(c)$ 后对 $|f'(\theta_1)-f'(\theta_2)|\le 2M$ 放缩。
- **锐度结论**：常数 $\frac{LM}{4}$ 最佳，极值极限为以最大斜率异号弯折的 $V$ 形函数 $M|x-c|$。
- **易错点**：若试图直接对 $(1)$ 写成 $\frac{1}{L}\int_a^b[f(x)-\frac{f(a)+f(b)}{2}]\,dx$ 再分段用中值定理，同样可行，但中点双向 Taylor 展开在书写上更简洁且无需额外讨论绝对值。

## 补充

### 古典视角：Iyengar 不等式（1938）的退化情形

本命题正是古典数值积分中著名的 **Iyengar 不等式**（1938）的标准形式！当只知道 $f$ 满足 Lipschitz 条件 $|f(x)-f(y)|\le M|x-y|$ 时，Iyengar 不等式进一步考虑了斜率限制下的上下包络线：
$$
\left|\frac{1}{b-a}\int_a^b f(x)\,dx-\frac{f(a)+f(b)}{2}\right|\le\frac{M(b-a)}{4}-\frac{(f(b)-f(a))^2}{4M(b-a)}.
$$
可以看出，当 $f(a)=f(b)$ 时（例如极值函数 $M|x-c|$），右端第二项为零，Iyengar 不等式恰好退化为本命题的 $\frac{LM}{4}$；而当 $f(b)-f(a)=\pm M(b-a)$（函数以极限斜率一路单调走完）时，两项相抵为零，说明此时误差必为零（因为 $f$ 只能是直线）。

## 高阶/现代视角

### 现代视角：Peano 核定理与 $W^{1,\infty}$ 上的最坏情况误差

在现代最优求积理论（Optimal Quadrature / Information-Based Complexity）中，梯形误差泛函在 $[a,b]$ 上的 **Peano 核** 为 $K(x)=x-\frac{a+b}{2}$（即分部积分 $\int_a^b f(x)\,dx-\frac{L}{2}(f(a)+f(b))=-\int_a^b (x-c)f'(x)\,dx$）。若在 Lipschitz 类 $\|f'\|_\infty\le M$ 中求最坏情况误差，其精确上确界即为核的 $L^1$ 范数除以 $L$：
$$
\frac{1}{L}\int_a^b\left|x-\frac{a+b}{2}\right|\,dx\cdot M=\frac{1}{L}\cdot\frac{L^2}{4}\cdot M=\frac{LM}{4}.
$$
这一现代对偶视角不仅绕开了 Lagrange 余项对 $f'$ 逐点存在性的要求（直接适用于所有 $W^{1,\infty}(a,b)$ 函数），还直接揭示了极值导数必取 $f'(x)=\pm M\operatorname{sgn}(x-c)$，即 $V$ 形折线函数。

## 应用和例子

**练习**

1. 如果把梯形公式换成中点矩形公式 $\left|\frac{1}{L}\int_a^b f(x)\,dx-f\left(\frac{a+b}{2}\right)\right|$，在同样条件 $|f'(x)|\le M$ 下，最佳常数也是 $\frac{LM}{4}$ 吗？
2. 如果进一步知道 $f(a)=0$ 且 $f(b)=ML$，此时梯形误差会是多少？为什么？

> [!question]- 提示
> 对 $f(x)-f(m)$ 用导数界，分别在中点两侧积分。再检查端点增量何时用尽了整个斜率上界。

> [!tip]- 答案
> 1. 是的！此时对 $f(x)-f(c)$ 直接使用中值定理 $|f(x)-f(c)|\le M|x-c|$，在 $[a,b]$ 上积分并除以 $L$ 即得 $\frac{1}{L}\int_a^b M|x-c|\,dx=\frac{LM}{4}$；取 $f_\varepsilon(x)=M\sqrt{(x-c)^2+\varepsilon^2}$ 同样可使误差趋于 $\frac{LM}{4}$，因此最佳常数也是 $\frac{LM}{4}$。
> 2. 误差必为 $0$！因为由中值定理，斜率处处不超过 $M$ 且总增量达到 $ML$ 的连续函数只能是斜率恒为 $M$ 的直线 $f(x)=M(x-a)$，而线性函数的梯形公式精确成立。

> [[00 Taylor 展开、插值与逼近总览|05 · Taylor 展开、插值与逼近]]　›　[[00 Taylor 展开、插值与逼近总览#03 · 中点公式与梯形公式的误差|中点公式与梯形公式的误差]]　·　专题内顺序 **06 / 06**

---
[[两端为零时的积分估计与二阶导数界|上一页]]　·　[[数学分析导读|数学分析导读]]
