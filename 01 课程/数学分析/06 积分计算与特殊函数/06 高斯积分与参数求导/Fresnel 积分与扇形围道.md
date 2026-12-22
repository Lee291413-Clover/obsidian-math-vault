---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 定积分
  - 细讲
aliases:
  - "Fresnel积分：把高斯积分沿四十五度扇区旋转"
  - Fresnel积分
  - 菲涅尔积分
  - "03 Fresnel积分：把高斯积分沿四十五度扇区旋转"
  - "49 Fresnel积分：把高斯积分沿四十五度扇区旋转"
状态: 已精修
created: 2026-12-18
updated: 2026-12-19
理论块: 定积分理论
理论代码: I
块内顺序: 49
块内总数: 62
知识大类: "积分计算与特殊函数"
大类序号: 6
专题: "高斯积分与参数求导"
专题序号: 6
专题内顺序: 5
专题内总数: 5
顺序: 238
---

## theorem

两个 Fresnel 反常积分均收敛，且成立

$$
\int_0^\infty\cos(x^2)\,dx
=\int_0^\infty\sin(x^2)\,dx
=\frac{\sqrt{2\pi}}{4}
=\frac12\sqrt{\frac{\pi}{2}}.
$$

## 直观理解

单独看 $\cos(x^2)$ 或 $\sin(x^2)$，它们都在实轴上剧烈振荡且不绝对可积；但把两者合写成复指数

$$
e^{ix^2}=\cos(x^2)+i\sin(x^2),
$$

它恰好就是整函数 $e^{-z^2}$ 沿着复平面射线 $z=e^{-i\pi/4}t$（$t\ge0$）的取值——实轴上的高斯衰减被顺时针旋转 $45^\circ$ 后，变成了模长为 $1$ 的高频振荡。

本命题要解决的核心矛盾，是**“整函数允许旋转积分路径”与“连接弧段端点处被积函数不衰减”之间的冲突**。在圆弧连接段上，当接近射线 $z=R e^{-i\pi/4}$ 时，$\operatorname{Re}(z^2)$ 趋于 $0$，导致 $|e^{-z^2}|\to1$；我们必须证明这段“失去指数衰减的端点边界层”足够窄，窄到整条圆弧的积分依然在 $R\to\infty$ 时趋于零。

## proof

**Step 1**　扇形围道与 Cauchy 定理

取 $R>0$，在第四象限构造半径为 $R$、张角为 $\pi/4$ 的扇形，按逆时针方向绕行边界：先从原点沿射线 $z=e^{-i\pi/4}t$ 走到 $Re^{-i\pi/4}$，再沿圆弧 $\Gamma_R: z=Re^{i\theta}$（$\theta\in[-\pi/4,0]$）上行至 $R$，最后沿实轴回到原点。

由于 $e^{-z^2}$ 在整个复平面上解析，由 Cauchy 积分定理可得

$$
e^{-i\pi/4}\int_0^R e^{it^2}\,dt
+\int_{\Gamma_R}e^{-z^2}\,dz
-\int_0^R e^{-x^2}\,dx=0. \tag{1}
$$

> [!note]- Remark
> 这里把三条边写成有限 $R$ 下的等式，因此尚不需要预先假设 $\int_0^\infty\cos(t^2)\,dt$ 与 $\int_0^\infty\sin(t^2)\,dt$ 收敛——它们的收敛性将由 Step 2 和 Step 3 直接推出。

**Step 2**　圆弧积分的衰减估计

在圆弧 $\Gamma_R$ 上，$z=Re^{i\theta}$（$\theta\in[-\pi/4,0]$），于是

$$
|e^{-z^2}|=e^{-\operatorname{Re}(z^2)}=e^{-R^2\cos 2\theta}.
$$

利用弧长元 $|dz|=R\,d\theta$ 并作对称换元 $\varphi=-\theta$ 与 $\psi=\pi/4-\varphi$（此时 $\cos 2\varphi=\sin 2\psi$），有

$$
\left|\int_{\Gamma_R}e^{-z^2}\,dz\right|
\le R\int_{-\pi/4}^0 e^{-R^2\cos 2\theta}\,d\theta
=R\int_0^{\pi/4}e^{-R^2\sin 2\psi}\,d\psi.
$$

当 $0\le\psi\le\pi/4$ 时，$0\le2\psi\le\pi/2$。由正弦函数的凹性下界 $\sin u\ge\frac{2u}{\pi}$（$u\in[0,\pi/2]$），得 $\sin 2\psi\ge\frac{4\psi}{\pi}$。代入上式直接积分：

$$
\begin{aligned}
0\le\left|\int_{\Gamma_R}e^{-z^2}\,dz\right|
&\le R\int_0^{\pi/4}e^{-4R^2\psi/\pi}\,d\psi\\
&=\frac{\pi}{4R}(1-e^{-R^2})
\le\frac{\pi}{4R}\longrightarrow0\qquad(R\to\infty).
\end{aligned} \tag{2}
$$

> [!note]- Remark
> 在弧的下端点 $\theta=-\pi/4$（$\psi=0$）处，$|e^{-z^2}|=1$ 确实不衰减；但指数因子 $e^{-4R^2\psi/\pi}$ 显示非衰减区间的有效宽度仅为 $O(R^{-2})$，乘上弧长因子 $R$ 后总贡献只有 $O(R^{-1})$。

**Step 3**　取极限并分离实虚部

由[[高斯积分的极坐标证法|高斯积分]]已知 $\int_0^\infty e^{-x^2}\,dx=\frac{\sqrt\pi}{2}$。在 (1) 中令 $R\to\infty$，结合 (2) 立刻保证复极限存在且满足

$$
e^{-i\pi/4}\lim_{R\to\infty}\int_0^R e^{it^2}\,dt=\frac{\sqrt\pi}{2},
$$

从而

$$
\lim_{R\to\infty}\int_0^R e^{it^2}\,dt
=\frac{\sqrt\pi}{2}e^{i\pi/4}
=\frac{\sqrt\pi}{2}\cdot\frac{1+i}{\sqrt2}
=\frac{\sqrt{2\pi}}{4}(1+i).
$$

因为对有限 $R$ 成立

$$
\int_0^R e^{it^2}\,dt=\int_0^R\cos(t^2)\,dt+i\int_0^R\sin(t^2)\,dt,
$$

复极限的存在等价于实部与虚部极限同时存在。比较两边实、虚部，即得

$$
\int_0^\infty\cos(t^2)\,dt=\int_0^\infty\sin(t^2)\,dt=\frac{\sqrt{2\pi}}{4}. \qquad\square
$$

> [!note]- Remark
> - **无需预先假定收敛性**：等式 (1) 在有限 $R$ 时成立，高斯积分收敛且圆弧积分趋于零直接**推出了**两个实反常积分的收敛性。作为独立核对，令 $u=t^2$ 后两者化为 $\frac12\int_0^\infty u^{-1/2}\cos u\,du$ 与 $\frac12\int_0^\infty u^{-1/2}\sin u\,du$，由 Dirichlet 判别法亦知其条件收敛。
> - **上半平面旋转的对称性**：若改在第一象限沿 $z=e^{i\pi/4}t$ 旋转，同样的围道计算得到 $\int_0^\infty e^{-it^2}\,dt=\frac{\sqrt\pi}{2}e^{-i\pi/4}=\frac{\sqrt{2\pi}}{4}(1-i)$，正是上式的复共轭，对应 $\cos(t^2)-i\sin(t^2)$，实积分结果完全不变。

## 证明的直观思路

面对 $\int_0^\infty\cos(x^2)\,dx$，最天真的想法是做代换 $u=x^2$ 化为 $\frac12\int_0^\infty u^{-1/2}\cos u\,du$，但这依然没有初等原函数，只能判定收敛而算不出值。而在复围道中，第二个常见障碍是用最粗糙的模长上界估计圆弧积分：由于 $\sup_{\Gamma_R}|e^{-z^2}|=1$，直接乘以弧长 $\frac{\pi R}{4}$ 只会得到发散的上界。

破局依赖两步组合：**先用 $e^{ix^2}$ 把两个实积分打包成旋转后的高斯核**，再利用凹函数不等式 $\sin 2\psi\ge\frac{4\psi}{\pi}$ 把弧上指数衰减的定量速率提取出来，从而用 $O(R^{-1})$ 彻底消去边界余项。

## 复盘

至此，三种基本积分在方法论上形成完整对照：高斯积分靠**升维极坐标**造出径向微分因子；Dirichlet 积分靠**阻尼因子 + 一致尾部估计**合法换序；Fresnel 积分靠**复平面旋转 + 线性下界控弧**把实振荡归约为实轴高斯衰减。

## 推广

### 推广：一般振荡幂指数 $\int_0^\infty e^{ix^p}\,dx$（$p>1$）

将旋转角从 $\pi/4$ 改为 $\frac{\pi}{2p}$（即沿射线 $z=e^{i\pi/(2p)}t$，其中 $z^p=i t^p$），在张角 $\frac{\pi}{2p}$ 的扇形上对 $e^{-z^p}$ 应用同样的 Cauchy 围道与 Jordan 型线性下界估计，立得对任意 $p>1$：

$$
\int_0^\infty e^{ix^p}\,dx=e^{i\pi/(2p)}\int_0^\infty e^{-t^p}\,dt=e^{i\pi/(2p)}\,\Gamma\!\left(1+\frac{1}{p}\right).
$$

取 $p=2$ 就回到 Fresnel 积分 $\frac12\sqrt{\pi}e^{i\pi/4}$。若 $p=1$，则扇形张角达到 $\pi/2$，实部积分 $\int_0^\infty\cos x\,dx$ 不再收敛。

## 其它视角

### 其它视角：纯实分析的算路（Fubini / Laplace 阻尼法）

如果不借用复变函数的 Cauchy 围道定理，完全可以在实数域内按 [[Dirichlet 积分的 Laplace 参数法|Dirichlet 积分]] 的思路完成：

1. 作代换 $u=x^2$ 化为 $\frac12\int_0^\infty u^{-1/2}\cos u\,du$ 与 $\frac12\int_0^\infty u^{-1/2}\sin u\,du$；
2. 利用 Gamma 恒等式 $\frac{1}{\sqrt u}=\frac{1}{\sqrt\pi}\int_0^\infty y^{-1/2}e^{-uy}\,dy$ 并引入阻尼因子 $e^{-\varepsilon u}$（$\varepsilon>0$）交换积分次序；
3. 算得阻尼积分值后，再由分部积分一致估计尾项，就可以令 $\varepsilon\to0^+$，即得 $\frac{\sqrt{2\pi}}{4}$。

两条路线对比可以看出：复围道之所以简洁，是因为它用整函数的路径无关性一次性绕开了阻尼参数与二次换序。

## 可提炼出的技术和思想

- [[高斯积分的极坐标证法]]：Fresnel 积分的精确值直接继承自实轴高斯积分 $\frac{\sqrt\pi}{2}$。
- [[Dirichlet 积分的 Laplace 参数法]]：两者都是条件收敛而非 Lebesgue 绝对可积（$\int_0^\infty|\cos(x^2)|\,dx=\infty$），但 Fresnel 积分通过 $u=x^2$ 转化为 $u^{-1/2}\cos u$，比 $\frac{\sin x}{x}$ 的 $1/x$ 衰减更慢，因此局部振荡更剧烈。
- **平稳相方法（Stationary Phase Method）**：对形如 $\int_a^b g(x)e^{i\lambda \phi(x)}\,dx$（$\lambda\to\infty$）的振荡积分，主要贡献来自相位 $\phi'(x_0)=0$ 的驻点；在驻点附近作二阶 Taylor 展开 $\phi(x)\approx\phi(x_0)+\frac12\phi''(x_0)(x-x_0)^2$，局部分析立刻归约为 Fresnel 积分！

- [[含参积分的升维构造：微分闭环与坐标旋转]]　沿角度 $\pi/4$ 的射线转动高斯积分，指数衰减转成振荡。扇形圆弧的贡献需另行估计。

## 应用和例子

### 应用：菲涅尔衍射与羊角螺线（Cornu 螺线）

1. **光学近场衍射**：平面波经过半无限直边障碍物时，屏后的光强分布可用两个 Fresnel 积分 $C(w)=\int_0^w\cos\!\left(\frac{\pi}{2}t^2\right)dt$ 与 $S(w)=\int_0^w\sin\!\left(\frac{\pi}{2}t^2\right)dt$ 表示。当 $w\to\pm\infty$ 时 $(C(w),S(w))\to\pm\bigl(\frac12,\frac12\bigr)$，正是本节结果 $\int_0^\infty\cos(x^2)\,dx=\frac12\sqrt{\frac{\pi}{2}}$ 经变量缩放后的归一化极限。
2. **公路与铁路缓和曲线（羊角螺线 / Euler 螺线）**：曲率与弧长成正比的曲线 $\kappa(s)=cs$，其平面参数坐标恰好就是 $(C(s),S(s))$，弧长趋于无穷时盘旋收敛到点 $\bigl(\frac12,\frac12\bigr)$，使列车从直线平稳过渡到圆弧弯道而不产生离心力突变。

**练习**

对任意实参数 $a>0$，求反常积分 $\int_0^\infty\cos(ax^2)\,dx$ 与 $\int_{-\infty}^\infty e^{-it^2}\,dt$。

> [!question]- 提示
> 第一问作缩放代换 $u=\sqrt{a}\,x$；第二问利用被积函数的偶性与本节 Remark 中的复共轭结论。

> [!tip]- 答案
> 1. 令 $u=\sqrt{a}\,x$（$a>0$），则 $dx=\frac{du}{\sqrt{a}}$，于是
> $$
> \int_0^\infty\cos(ax^2)\,dx=\frac{1}{\sqrt{a}}\int_0^\infty\cos(u^2)\,du=\frac{1}{2}\sqrt{\frac{\pi}{2a}}.
> $$
> 2. 由 $e^{-it^2}$ 为偶函数及 $\int_0^\infty e^{-it^2}\,dt=\frac{\sqrt{2\pi}}{4}(1-i)$，得
> $$
> \int_{-\infty}^\infty e^{-it^2}\,dt=2\int_0^\infty e^{-it^2}\,dt=\sqrt{\frac{\pi}{2}}(1-i)=\sqrt{\pi}\,e^{-i\pi/4}.
> $$

### 上半平面的旋转方向

![[07 数学插图/复分析专题/高斯核沿正四十五度射线的围道.png|358]]

图中沿实轴向外、斜边向内。令 $\alpha=\pi/(2p)$，$p>1$，在 $0\le\arg z\le\alpha$ 的去心扇形取 $z^p$，小圆的贡献为 $O(\epsilon)$。沿大弧令 $u=\alpha-\theta$，则

$$
\left|\int_{\text{大弧}}e^{-z^p}dz\right|
\le R\int_0^\alpha e^{-R^p\sin(pu)}du
\le\frac{\pi}{2p}R^{1-p}\to0.
$$

因此从图中方向直接得到的是

$$
e^{i\alpha}\int_0^\infty e^{-it^p}\,dt=\int_0^\infty e^{-t^p}\,dt.
$$

取共轭才得到相位为正的振荡积分。$p=2$ 时这与下半平面的证法相合。若 $p$ 非整数，去掉小圆的步骤还避免了在零点要求全纯。与[[15 扇形围道与幂函数的实积分|幂函数扇形积分]]相比，这里的转角由指数从衰减变为振荡的临界方向决定。

> [[00 积分计算与特殊函数总览|06 · 积分计算与特殊函数]]　›　[[00 积分计算与特殊函数总览#06 · 高斯积分与参数求导|高斯积分与参数求导]]　·　专题内顺序 **05 / 05**

---
[[对数平方的参数求导：代数恒等式拆开积分|上一页]]　·　[[数学分析导读|数学分析导读]]
