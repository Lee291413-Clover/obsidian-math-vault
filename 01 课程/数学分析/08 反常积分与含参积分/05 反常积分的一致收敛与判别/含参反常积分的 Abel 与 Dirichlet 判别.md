---
tags:
- math
- 数学分析
- 类型/判别
- 细讲
出处: 数分.docx
原稿段: 347–351
理论块: 极限理论
理论代码: L
aliases:
- "06 含参反常积分的 Abel 与 Dirichlet 判别"
- "35 含参反常积分的 Abel 与 Dirichlet 判别"
块内顺序: 35
块内总数: 53
知识大类: "反常积分与含参积分"
大类序号: 8
专题: "反常积分的一致收敛与判别"
专题序号: 5
专题内顺序: 3
专题内总数: 4
顺序: 327
原稿链接: "[数分.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%95%B0%E5%88%86.docx)"
---

## theorem

AD判别法: 满足任一组条件即可, $\int_{a}^{\omega}(f\cdot g)(x,y)dx$ 一致收敛 $if$

A: 

$$
\forall b\in[a,\omega),y\in E,|\text{有}\int_{a}^{b} f(x,y)dx|<M
$$

$$
\forall y,g(x,y)\text{在}[a,\omega)\text{对}x\text{单调且}x\to\omega\Rightarrow g(x,y)\rightrightarrows0
$$

D: $\int_{a}^{\omega} f(x,y)dx$ 一致收敛且 $\forall y,g(x,y)\text{在}[a,\omega)\text{对}x\text{单调}$ $\text{使得}|g(x,y)|<M$

> [!note]- Remark
> 这里假定 $f$ 在每个有限截断区间上可积，$g$ 为实值函数。注意原稿中 A 与 D 的字母标记与[[函数项级数的一致 Abel–Dirichlet 判别法|函数级数的对应判别法]]恰好对调；下文依次证明这两条判别法，并逐条标出通常名称。

## proof

固定 $a\le u<v<\omega$ 与参数 $y\in E$，记从尾段起点出发的原函数 $H(s):=\int_u^s f(x,y)\,dx$，并作分部积分（$g$ 关于 $x$ 连续可微时末项即 $\int_u^v H g_x\,dx$；一般单调函数调用[[53 有界变差的分部积分|有界变差的分部积分]]或单调阶梯函数逼近）：

$$
\int_u^v f(x,y)g(x,y)\,dx = H(v)g(v,y) - \int_u^v H(x)\,d_x g(x,y).
$$

记 $M_{u,v}(y):=\sup_{u\le s\le v}|H(s)|$。利用 $g(\cdot,y)$ 单调将其总变差化为端点之差，得统一的尾段估计：

$$
\left|\int_u^v fg\,dx\right| \le M_{u,v}(y)\Bigl(|g(v,y)| + \bigl|g(v,y)-g(u,y)\bigr|\Bigr).
$$

**Step 1**　（Dirichlet 情形，对应原稿 A）　设对一切 $b,y$ 有 $\left|\int_a^b f(x,y)\,dx\right|\le C$，且 $g(x,y)$ 关于 $x$ 单调并一致趋于 $0$。则 $M_{u,v}(y)\le 2C$，且对固定 $y$，$|g(\cdot,y)|$ 单调递减、$g(u,y)$ 与 $g(v,y)$ 同号，故

$$
\begin{aligned}
|g(v,y)| + \bigl|g(v,y)-g(u,y)\bigr| &= |g(u,y)|, \\
\sup_{y\in E}\left|\int_u^v fg\,dx\right| &\le 2C \sup_{y\in E}|g(u,y)| \xrightarrow{u\uparrow\omega} 0.
\end{aligned}
$$

**Step 2**　（Abel 情形，对应原稿 D）　设 $\int_a^\omega f(x,y)\,dx$ 在 $E$ 上一致收敛，且一致有界 $|g(x,y)|\le C$。由一致柯西准则知 $u,v\uparrow\omega$ 时 $\sup_{y\in E}M_{u,v}(y)\to 0$，且括号内因子不超过 $3C$：

$$
\sup_{y\in E}\left|\int_u^v fg\,dx\right| \le 3C \sup_{y\in E} M_{u,v}(y) \xrightarrow{u,v\uparrow\omega} 0.
$$

由一致柯西准则即得两种情形下 $\int_a^\omega fg\,dx$ 均在 $E$ 上一致收敛。

## 证明的直观思路

引入从尾段起点 $u$ 出发的原函数 $H$ 并作分部积分：Dirichlet 情形靠 $H$ 一致有界而 $g$ 一致趋于 $0$，Abel 情形则靠 $H$ 一致趋于 $0$ 而 $g$ 一致有界。$g$ 关于 $x$ 的单调性保证了整段上的总变差只由两个端点值决定。

## 复盘

两种判别法最终都归结为验证[[含参反常积分的一致收敛|一致柯西准则]]，其离散对应即为[[Abel 引理与部分和估计|Abel 引理与部分和估计]]。

对第一条中的例子 $\int_1^\infty\sin(yx)/x\,dx$，也能直接看出为何参数 $y$ 不能任意逼近 $0$：取 $u=1/y,\,v=2/y$，作换元 $t=yx$ 后得 $\int_u^v\sin(yx)/x\,dx=\int_1^2\frac{\sin t}{t}\,dt>0$，该值为正常数，而 $y\downarrow 0$ 时 $u\to\infty$，这正是连续参数版的[[漂移点列反证法]]。

## 补充

在[[分数幂权余弦级数在零点的奇异主项与常数项|去掉积分主项的余弦级数]]中，每个周期内相消得到的 $O(x)$ 正好补偿小频率下的 $1/x$。

## 应用和例子

例如 $\int_1^\infty\sin(yx)/x\,dx$ 在 $y\ge c>0$ 上即满足此条件，因为任意一段正弦积分的绝对值至多为 $2/c$。

再将上例再乘以 $g(x,y)=x/(x+y)$，它对每个 $y>0$ 关于 $x$ 单调递增且界于 $[0,1]$ 内，故乘积积分在 $y\ge c$ 上依然一致收敛。

> [[00 反常积分与含参积分总览|08 · 反常积分与含参积分]]　›　[[00 反常积分与含参积分总览#05 · 反常积分的一致收敛与判别|反常积分的一致收敛与判别]]　·　专题内顺序 **03 / 04**

---
[[反常积分与分段级数一致收敛的等价性|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[Dini定理：非负连续参数积分的逐点连续性升级为一致收敛|下一页]]
