---
tags:
  - math
  - 数学分析
  - 反常积分
  - 细讲
aliases:
  - 分部积分消去高阶振荡
顺序: 351
状态: 已精修
created: 2026-12-18
updated: 2026-12-19
---

## 命题

无穷积分

$$
I=\int_0^\infty x\sin(x^4)\sin x\,dx
$$

**条件收敛**（即原积分收敛，但 $\int_0^\infty |x\sin(x^4)\sin x|\,dx=+\infty$）。

## 直观理解：这个命题揭示了什么

初看被积函数 $x\sin(x^4)\sin x$，振幅因子 $x$ 趋于 $+\infty$，似乎绝不可能收敛。之所以还能收敛，是因为 $\sin(x^4)$ 的频率以 $4x^3$ 的惊人速度暴涨，正负交替快到足以压倒振幅的线性增长！面对这种“振幅发散、频率更快发散”的高频振荡积分，直接用 Dirichlet 判别法会卡在 $\sin x$ 不单调上。破局的关键是先做**相位标准化换元 $y=x^4$**，把高频振荡变成标准 $\sin y$，再用**分部积分**把一次求导转移到缓慢变化的振幅上，瞬间把幂次压到绝对可积区间。

## 证明

### Step 1：相位换元与分部积分证明收敛

被积函数在 $[0,1]$ 上连续，故只需考察 $[1,\infty)$。令 $y=x^4$（$x\ge 1$），则 $x=y^{1/4}$、$x\,dx=\frac{1}{4}y^{-1/2}\,dy$，积分化为

$$
\int_1^\infty x\sin(x^4)\sin x\,dx=\frac{1}{4}\int_1^\infty a(y)\sin y\,dy,\qquad a(y)=y^{-1/2}\sin(y^{1/4}).
$$

对任意 $R>1$，利用 $\sin y\,dy=-\mathrm{d}(\cos y)$ 分部积分：

$$
\frac{1}{4}\int_1^R a(y)\sin y\,dy=\frac{1}{4}\bigl[-a(y)\cos y\bigr]_1^R+\frac{1}{4}\int_1^R a'(y)\cos y\,dy.
$$

计算导数 $a'(y)$：

$$
a'(y)=-\frac{1}{2}y^{-3/2}\sin(y^{1/4})+\frac{1}{4}y^{-5/4}\cos(y^{1/4}).
$$

- **边界项**：因 $|a(R)\cos R|\le R^{-1/2}\to 0$（$R\to+\infty$），边界项有有限极限。
- **余项积分**：$|a'(y)\cos y|\le\frac{1}{2}y^{-3/2}+\frac{1}{4}y^{-5/4}$，而 $\int_1^\infty y^{-3/2}\,dy<\infty$ 且 $\int_1^\infty y^{-5/4}\,dy<\infty$，故 $\int_1^\infty a'(y)\cos y\,dy$ 绝对收敛。

因此 $I$ 收敛。

### Step 2：构造同号大区间证明绝对值积分发散

取 $\sin x\ge\frac{1}{2}$ 的区间 $E_m=[\alpha_m,\beta_m]$，其中 $\alpha_m=2\pi m+\frac{\pi}{6}$、$\beta_m=2\pi m+\frac{5\pi}{6}$（$m\ge 1$）。记 $E_m$ 在 $y=x^4$ 下的像为 $[A_m,B_m]=[\alpha_m^4,\beta_m^4]$。在 $[A_m,B_m]$ 上 $|\sin(y^{1/4})|\ge\frac{1}{2}$ 且 $y^{-1/2}\ge B_m^{-1/2}$，故

$$
\int_{E_m}|x\sin(x^4)\sin x|\,dx=\frac{1}{4}\int_{A_m}^{B_m}y^{-1/2}|\sin y||\sin(y^{1/4})|\,dy\ge\frac{1}{8\sqrt{B_m}}\int_{A_m}^{B_m}|\sin y|\,dy.
$$

由于 $|\sin y|$ 以 $\pi$ 为周期且每周期积分为 $2$，在长度为 $L=B_m-A_m$ 的区间上至少包含 $\lfloor L/\pi\rfloor\ge\frac{L}{\pi}-1$ 个完整周期，故

$$
\int_{A_m}^{B_m}|\sin y|\,dy\ge\frac{2}{\pi}(B_m-A_m-\pi).
$$

注意到 $\beta_m-\alpha_m=\frac{2\pi}{3}$，从而 $B_m-A_m=\beta_m^4-\alpha_m^4\sim c_1 m^3$（$c_1>0$），而 $\sqrt{B_m}=\beta_m^2\sim c_2 m^2$（$c_2>0$）。因此第 $m$ 段的贡献至少为常数倍的 $\frac{m^3}{m^2}=m\to+\infty$。因为各 $E_m$ 互不相交，所以 $\int_0^\infty|x\sin(x^4)\sin x|\,dx=+\infty$。综上，$I$ 条件收敛。

> [!note]- Remark
> - **幂次门槛在哪里**：一般地，若考察 $\int_1^\infty x^\alpha\sin(x^\beta)\sin x\,dx$（$\beta>1$），令 $y=x^\beta$ 后振幅化为 $y^{\frac{\alpha+1}{\beta}-1}\sin(y^{1/\beta})$；要使边界项趋零需要 $\frac{\alpha+1}{\beta}-1<0$（即 $\alpha<\beta-1$），而对内层 $\sin(y^{1/\beta})$ 求导会产生 $y^{\frac{\alpha+2}{\beta}-2}$，它**一次分部积分即绝对可积**的要求是 $\frac{\alpha+2}{\beta}-2<-1\iff\alpha<\beta-2$。当 $\beta-2\le\alpha<\beta-1$ 时，做多次分部积分（或用低频振荡因子再配 Dirichlet 判别法）依然可以收敛！
> - **不要求 $a(y)$ 单调**：分部积分法的优势在于只需振幅导数 $a'(y)$ 绝对可积（甚至有限次分部积分后可积），完全不需要振幅函数本身单调。

## 证明的直观思路

面对 $\int x^\alpha\sin(x^\beta)\cdots dx$ 形式的高频振荡积分，**第一步永远是令 $y=x^\beta$ 标准化相位**；一旦相位变成线性 $\sin y$，每一次分部积分 $\int a(y)\sin y\,dy=[-a(y)\cos y]+\int a'(y)\cos y\,dy$ 都会把振幅的衰减阶数往下压一层（这里因为内层只有 $y^{1/4}$，所以每积分一次至少多赚 $y^{-3/4}$ 的衰减）。

## 复盘

至此，第 27 章《无穷积分的尾部控制》18 节内容全部精修完毕：从最初的面积控制点态子列（01–05），到尺度变换与比阶（06–10），再到 Taylor 展开、高频振荡分解与分部积分（11–18），构成了完整的反常积分尾部控制工具箱。

## 补充

### 参数规律对照：一般高频复合积分 $\int_1^\infty x^\alpha\sin(x^\beta)\sin x\,dx$（$\beta>1$）

| 参数范围 | 边界项 $y^{\frac{\alpha+1}{\beta}-1}$ | 一次求导主余项 $y^{\frac{\alpha+2}{\beta}-2}$ | 收敛性结论 | 处理策略 |
| --- | --- | --- | --- | --- |
| $\alpha<-1$ | 趋零 | 绝对可积 | **绝对收敛** | 直接用 $|x^\alpha|$ 比较 |
| $-1\le\alpha<\beta-2$ | 趋零 | **一次即绝对可积** | **条件收敛** | 换元 $y=x^\beta$ + 一次分部积分 |
| $\beta-2\le\alpha<\beta-1$ | 趋零 | 暂不绝对可积 | **条件收敛** | 需二次（或多次）分部积分，或积化和差 |
| $\alpha\ge\beta-1$ | 不趋于零 | — | **发散** | 相位速度 $\beta x^{\beta-1}$ 不再压倒振幅 $x^\alpha$ |

### 推广：不换元的直接“相位微分”分部积分与 van der Corput 引理

1. **直接写 $\sin(x^4)\,dx=\frac{1}{4x^3}\,d(-\cos(x^4))$**：在原变量下也可以直接分部积分，无需显式换元 $y=x^4$：
   $$
   \int x\sin(x^4)\sin x\,dx=-\frac{\sin x}{4x^2}\cos(x^4)+\int\left(\frac{\sin x}{4x^2}\right)'\cos(x^4)\,dx,
   $$
   因为 $\left(\frac{\sin x}{x^2}\right)'=\frac{\cos x}{x^2}-\frac{2\sin x}{x^3}=O(x^{-2})$ 已经绝对可积！这一写法甚至比换元更短，且一眼看穿临界条件就是**振幅除以相位导数 $\frac{x}{4x^3}=\frac{1}{4x^2}\to 0$**（即 $\alpha-(\beta-1)<0$）！
2. **多次分部积分降阶**：只要 $\alpha<\beta-1$，记 $\delta=\beta-1-\alpha>0$，每次把 $\sin(x^\beta)\,dx$ 吸收进微分都会从振幅里额外除以一个 $x^{\beta-1}$ 同时求导至多乘一个 $x^0$（来自 $\sin x$ 求导）或 $x^{-1}$，因此每做一次分部积分衰减阶就变好 $\min(\beta-1, 1)$，有限步内必落入绝对可积区间。

### 高阶视角：稳相法（Stationary Phase Method）与 Fresnel 振荡积分

在调和分析与渐近分析中，处理一般振荡积分 $\int a(x)e^{i\phi(x)}\,dx$ 的核心定理是 **van der Corput 引理**与**非稳相原理（Non-stationary Phase Principle）**：只要相位导数 $\phi'(x)$ 不为零且单调增长（无驻点），每次分部积分借助算子 $L=\frac{1}{i\phi'(x)}\frac{d}{dx}$ 都能任意提升衰减阶数。本节中 $\phi(x)=x^4\pm x$ 的相位导数 $\phi'(x)=4x^3\pm 1$ 在无穷远处单调趋于 $+\infty$，没有任何驻点，这正是高频振荡能够完美压制振幅发散的根本几何原因。

### 联系

- [[04 Abel–Dirichlet判别法：部分积分有界乘单调趋零因子|04 Abel–Dirichlet判别法]]：Dirichlet 判别法要求前因子单调趋零，而本节的“换元 + 分部积分”是处理前因子不单调（含 $\sin x$）时的强力升级版。
- [[14 周期零均值因子的条件收敛：以指数三角复合为分子除以x|14 周期零均值因子的条件收敛]]：14 节靠周期抵消使原函数有界，本节靠相位加速振荡使加权原函数衰减。

### 应用：快速判定一般多项式相位的 Fresnel 型振荡积分

遇到 $\int_1^\infty\frac{\sin(e^x)}{1}$、$\int_1^\infty x^2\cos(x^5)\,dx$ 或 $\int_1^\infty\sin(x^2)\cos x\,dx$ 时，直接检查**振幅除以相位导数** $\frac{A(x)}{\phi'(x)}$ 是否趋于零：若趋于零，则多次分部积分必能证明收敛；若不趋于零（如 $\int_1^\infty x\sin(x^2)\,dx$ 中 $\frac{x}{2x}=\frac{1}{2}\not\to 0$），则大概率振荡发散。

## 自检

仿照本节方法，判断反常积分 $\int_1^\infty\sin(x^2)\cos x\,dx$ 是否收敛（提示：先换元 $y=x^2$，看一次分部积分后余项是否绝对可积）。

> [!question]- 提示
> 令 $y=x^2$，则 $dx=\frac{1}{2}y^{-1/2}\,dy$，被积函数化为 $\frac{1}{2}y^{-1/2}\cos(y^{1/2})\sin y$。求导时内层 $\cos(y^{1/2})$ 产生 $y^{-1/2}$，乘上外层的 $y^{-1/2}$ 正好是 $y^{-1}$！

> [!tip]- 答案
> **收敛（但需要再用一次 Dirichlet 判别法或第二次分部积分）。** 令 $y=x^2$ 得 $\frac{1}{2}\int_1^\infty y^{-1/2}\cos(y^{1/2})\sin y\,dy$。做一次分部积分后，边界项 $y^{-1/2}\cos(y^{1/2})\cos y\to 0$，余项出现两项：
> 1. $-\frac{1}{2}y^{-3/2}\cos(y^{1/2})\cos y$（绝对可积）；
> 2. $-\frac{1}{2}y^{-1}\sin(y^{1/2})\cos y$（仅 $O(y^{-1})$，**不**绝对可积！）。
> 
> 对第二项继续对 $\cos y$ 再做一次分部积分（产生 $y^{-3/2}$ 与 $y^{-2}$ 绝对可积余项），即可证明其收敛；或者更简单地，直接在原变量下用积化和差 $\sin(x^2)\cos x=\frac{1}{2}\bigl[\sin(x^2+x)+\sin(x^2-x)\bigr]$，配方化为 Fresnel 积分即可。

---

[[17 周期函数的拉普拉斯积分：相邻周期按几何比衰减|上一页]]　·　[[00 无穷积分的尾部控制|本章目录]]　·　[[01 Dini定理：非负连续参数积分的逐点连续性升级为一致收敛|下一页]]　·　[[数学分析导读|数学分析]]

## 相关页面

- [[分部求和法（Abel 变换）]]、[[头尾分段与上极限截断法]]
- [[无穷积分尾部控制与对数尺度判别]]

