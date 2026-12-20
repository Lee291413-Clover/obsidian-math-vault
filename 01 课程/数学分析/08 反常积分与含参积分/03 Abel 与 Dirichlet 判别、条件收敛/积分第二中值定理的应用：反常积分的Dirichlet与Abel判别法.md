---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 方法/反常积分
  - 方法/积分中值
aliases:
  - 反常积分Dirichlet判别法
  - 反常积分Abel判别法
  - "03 积分第二中值定理的应用：反常积分的Dirichlet与Abel判别法"
  - "14 积分第二中值定理的应用：反常积分的Dirichlet与Abel判别法"
理论块: 中值理论
理论代码: M
块内顺序: 14
块内总数: 28
知识大类: "反常积分与含参积分"
大类序号: 8
专题: "Abel 与 Dirichlet 判别、条件收敛"
专题序号: 3
专题内顺序: 2
专题内总数: 6
---

## 命题

利用积分第二中值定理的 Bonnet 单边形式，把任意有限尾段 $\int_A^B fg$ 转化为“端点的单调权值乘以原函数在某子段上的积分”，一举证明无穷积分的 Dirichlet 判别法（原函数有界 + 权单调趋零）与 Abel 判别法（积分收敛 + 权单调有界）。

设 $f,g$ 在任意有限闭区间 $[a,b]$（$b>a$）上 Riemann 可积：
1. **Dirichlet 判别法**：若变上限积分 $F(x)=\int_a^x f(t)\,dt$ 在 $[a,+\infty)$ 上**有界**（存在 $M>0$ 使 $|F(x)|\le M$），且 $g(x)$ 在 $[a,+\infty)$ 上**单调趋于 $0$**（即单调且 $\lim_{x\to+\infty}g(x)=0$），则反常积分 $\int_a^{+\infty}f(x)g(x)\,dx$ 收敛。
2. **Abel 判别法**：若反常积分 $\int_a^{+\infty}f(x)\,dx$ **收敛**，且 $g(x)$ 在 $[a,+\infty)$ 上**单调有界**，则反常积分 $\int_a^{+\infty}f(x)g(x)\,dx$ 收敛。

## 直观理解

震荡函数（如 $\sin x$）本身在无穷区间上无法收敛，但它的正负面积来回抵消，使得变上限积分 $F(x)=\int_a^x f$ 始终被关在一个有限的盒子里。此时只要乘上一个单调压低的衰减因子 $g(x)\to 0$，积分第二中值定理就会把尾段 $\int_A^B fg$ 变成“极小系数 $g(A)$ 乘以一个有界盒子的宽度”，尾巴瞬间被压到零；而在 Abel 判别法中，既然 $\int_a^\infty f$ 自己的尾巴已经足够小，乘上一个单调有界的放大器 $g(x)$ 最多把尾巴放大一个固定倍数，依然收敛。

## 证明

### Step 1：证明 Dirichlet 判别法

不妨设 $g(x)$ 单调递减趋于 $0$（若单调递增趋于 $0$，则 $g(x)\le 0$，考察 $-g$ 即可）。于是 $g(x)\ge 0$。

任取 $B>A\ge a$。在区间 $[A,B]$ 上，$g$ 单调递减且非负，由积分第二中值定理的 Bonnet 单边形式，存在 $\xi\in[A,B]$ 使
$$
\int_A^B f(x)g(x)\,dx = g(A)\int_A^\xi f(x)\,dx = g(A)\bigl(F(\xi)-F(A)\bigr).
$$
由 $|F(x)|\le M$，得一致性尾部估计：
$$
\left|\int_A^B f(x)g(x)\,dx\right|\le |g(A)|\bigl(|F(\xi)|+|F(A)|\bigr)\le 2M\,g(A).
$$
因为 $\lim_{A\to+\infty}g(A)=0$，对任意 $\varepsilon>0$，存在 $X\ge a$ 使当 $B>A>X$ 时 $2M\,g(A)<\varepsilon$。由 Cauchy 收敛准则，反常积分 $\int_a^{+\infty}f(x)g(x)\,dx$ 收敛。

### Step 2：由 Dirichlet 判别法推导出 Abel 判别法

设 $g(x)$ 单调有界，故极限 $L=\lim_{x\to+\infty}g(x)$ 存在且有限。令
$$
h(x)=g(x)-L.
$$
则 $h(x)$ 在 $[a,+\infty)$ 上单调趋于 $0$。又因为 $\int_a^{+\infty}f(x)\,dx$ 收敛，变上限积分 $F(x)=\int_a^x f(t)\,dt$ 在 $[a,+\infty)$ 上连续且当 $x\to+\infty$ 时有极限，从而必然**有界**。

对 $f(x)h(x)$ 应用已证的 Dirichlet 判别法，知 $\int_a^{+\infty}f(x)h(x)\,dx$ 收敛。最后分解
$$
f(x)g(x)=f(x)h(x)+L\,f(x),
$$
由于右端两项的反常积分均收敛，故 $\int_a^{+\infty}f(x)g(x)\,dx$ 收敛。

> [!note]- Remark：直接用一般第二中值定理做 Cauchy 估计
> 若不拆出 $h(x)=g(x)-L$，也可直接对 $[A,B]$ 用主定理 (1)：
> $$
> \int_A^B fg = g(A)\int_A^\xi f + g(B)\int_\xi^B f,
> $$
> 设 $|g(x)|\le K$，当 $B>A>X$ 使任意子段 $|\int_u^v f|<\varepsilon/(2K)$ 时，立即有 $|\int_A^B fg|\le 2K\cdot \frac{\varepsilon}{2K}=\varepsilon$，同样一步证毕。

## 证明的直观思路

直接把 $|g(x)|$ 放进绝对值里估计 $\int_A^B |fg|$ 是行不通的，因为 $\int_0^\infty \frac{|\sin x|}{x}\,dx=+\infty$（绝对发散）。积分第二中值定理的真正价值，在于它**不破坏 $f$ 内部的正负相消**——它只是把单调的 $g$ 抽出来放在括号外面，让 $\int_A^\xi f$ 保持原本的积分相消结构，从而只需要 $F$ 有界而非 $\int |f|$ 有界。

## 复盘

- **黄金搭档**：判别振荡反常积分（如 $\int_1^\infty \frac{\sin x}{x^p}\,dx$，Fresnel 积分 $\int_0^\infty \sin(x^2)\,dx$ 等）几乎清一色靠 Dirichlet 判别法。
- **两大陷阱**：(1) 忘记检验 $g$ 的**单调性**（例如 $g(x)=\frac{1}{x}+\frac{\sin x}{x}$ 虽趋于 $0$ 但不单调，需先拆项再判别）；(2) 误将条件记为 $f$ 有界而非原函数 $F(x)=\int_a^x f$ 有界。

## 补充

### 古典视角：Dirichlet 积分的精确尾部上界与 Fresnel 积分判敛

利用上述证明中的不等式 $\left|\int_A^B f g\right|\le 2M g(A)$，不仅能定性判敛，还能提供极紧的**定量余项估计**：
1. **Dirichlet 积分 $\int_0^{+\infty}\frac{\sin x}{x}\,dx$**：对 $A>0$，取 $f(x)=\sin x$，$g(x)=1/x$。由于 $\left|\int_A^\xi \sin x\,dx\right|=|\cos A-\cos\xi|\le 2$，立刻得
   $$
   \left|\int_A^B \frac{\sin x}{x}\,dx\right|\le \frac{2}{A},
   $$
   这是研究 Fourier 级数局部收敛性时控制 Dirichlet 核尾部震荡的标准估计。
2. **Fresnel 积分 $\int_0^{+\infty}\sin(x^2)\,dx$**：被积函数本身连趋于零都做不到！但做换元 $u=x^2$（$x\ge 1$），积分化为
   $$
   \int_1^{+\infty}\frac{\sin u}{2\sqrt{u}}\,du,
   $$
   瞬间落入 $f(u)=\sin u$、$g(u)=\frac{1}{2\sqrt{u}}$ 的 Dirichlet 判别法射程之内，从而条件收敛。

### 现代视角：级数判别法的连续同构与分布函数配对

将反常积分的 Dirichlet / Abel 判别法与无穷级数的 Dirichlet / Abel 判别法并置，可以看到两者共享完全相同的代数骨架：
- **离散端**：Abel 分部求和 $\sum_{k=m}^n a_k b_k = b_n(A_n-A_{m-1})-\sum_{k=m}^{n-1}(A_k-A_{m-1})\Delta b_k$。
- **连续端**：Riemann–Stieltjes 分部积分 $\int_A^B f(x)g(x)\,dx = g(B)\bigl(F(B)-F(A)\bigr)-\int_A^B \bigl(F(x)-F(A)\bigr)\,dg(x)$。

在现代广义函数（Distribution）理论中，当 $g$ 单调趋于 $0$ 且 $F$ 有界时，如果将 $g$ 视为紧支集测试函数的逼近极限，上述分部积分公式实质上说明：虽然 $f$ 在 $L^1(\mathbb R_+)$ 中并不存在，但只要它的原函数 $F\in L^\infty(\mathbb R_+)$ 而 $g\in BV(\mathbb R_+)$ 且 $g(\infty)=0$，则乘积积分 $\int_0^\infty fg$ 就能通过弱导数配对 $-\int_0^\infty F\,dg$ 获得完全良定义的有限值（其中 $|\langle F, dg\rangle| \le \|F\|_\infty \int_0^\infty |dg| = \|F\|_\infty |g(0)|$）。

## 自检

> [!question]- 提示
> 反常积分 $\int_1^{+\infty} \frac{\sin x}{x+\sin x}\,dx$ 中，$\frac{1}{x+\sin x}$ 在 $x\to+\infty$ 时趋于 $0$，能直接对 $f(x)=\sin x$ 和 $g(x)=\frac{1}{x+\sin x}$ 使用 Dirichlet 判别法吗？如果不能，该如何处理？

> [!tip]- 答案
> 不能直接套用，因为 $g'(x)=\frac{-(1+\cos x)}{(x+\sin x)^2}\le 0$ 倒是真的单调递减！等等——这里 $1+\cos x\ge 0$ 恒成立，所以 $\frac{1}{x+\sin x}$ **确实**单调递减！但如果把题目换成 $\frac{\sin x}{x+2\sin x}$，其导数分子为 $-(1+2\cos x)$ 会变号，此时不单调，必须先做泰勒拆分：
> $$
> \frac{\sin x}{x+2\sin x}=\frac{\sin x}{x}-\frac{2\sin^2 x}{x(x+2\sin x)},
> $$
> 第一项用 Dirichlet 判别法收敛，第二项被 $\frac{2}{x(x-2)}$ 控制而绝对收敛（正项积分比较判别法），从而发散与否一清二楚。

---

> **知识大类**　[[00 反常积分与含参积分总览|08 · 反常积分与含参积分]]
> **所属专题**　[[00 反常积分与含参积分总览#03 · Abel 与 Dirichlet 判别、条件收敛|Abel 与 Dirichlet 判别、条件收敛]]　·　专题内顺序 **02 / 06**
> **专题路线**　上一篇：[[Abel–Dirichlet判别法：部分积分有界乘单调趋零因子|01 · Abel–Dirichlet判别法：部分积分有界乘单调趋零因子]]　｜　下一篇：[[周期零均值因子的条件收敛：以指数三角复合为分子除以x|03 · 周期零均值因子的条件收敛：以指数三角复合为分子除以x]]　｜　[[数学分析导读|返回专题地图]]

## 相关页面

- [[分部求和法（Abel 变换）]]、[[头尾分段与上极限截断法]]
