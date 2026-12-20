---
tags:
  - math
  - 数学分析
  - 定积分
  - 细讲
状态: 待审
created: 2026-12-18
updated: 2026-12-19
理论块: 定积分理论
理论代码: I
aliases:
- "06 对数积分的区间再现：镜像抵消ln-sin的未知积分并配对反正切权"
- "09 对数积分的区间再现：镜像抵消ln-sin的未知积分并配对反正切权"
块内顺序: 9
块内总数: 62
知识大类: "积分计算与特殊函数"
大类序号: 6
专题: "区间再现与对称换元"
专题序号: 4
专题内顺序: 6
专题内总数: 9
---

## 命题

1. 反常积分 $J=\int_0^{\pi/2}\ln(\sin x)\,dx$ 与 $\int_0^{\pi/2}\ln(\cos x)\,dx$ 均绝对收敛，且
$$
J=\int_0^{\pi/2}\ln(\sin x)\,dx=\int_0^{\pi/2}\ln(\cos x)\,dx=-\frac{\pi}{2}\ln 2.
$$
作为直接推论，有 $\int_0^{\pi/2}\ln(\tan x)\,dx=0$。

2. 定积分 $K=\int_0^1\frac{\ln(1+x)}{1+x^2}\,dx$ 满足
$$
K=\int_0^1\frac{\ln(1+x)}{1+x^2}\,dx=\int_0^{\pi/4}\ln(1+\tan\theta)\,d\theta=\frac{\pi}{8}\ln 2.
$$

## 直观理解：
这两个积分共同刻画了**对数函数无法初等积分的困难与三角镜像对称下的代数自洽性之间的张力**。无论是 $\ln(\sin x)$ 还是 $\ln(1+\tan\theta)$，其原函数都超越了初等函数范围，直接积分会立刻受阻；然而对数具有把乘积转化为加法的性质（$\ln(ab)=\ln a+\ln b$），而三角函数在区间中点镜像下又天然满足乘积恒等式，从而让原本求不出原函数的积分在“原式 + 镜像式”的组合中解出自身或直接消元。

两例的对称机制各有侧重：在 $J$ 中，镜像变换 $x\mapsto\frac{\pi}{2}-x$ 把 $\sin x$ 变为 $\cos x$，二倍角公式 $\sin x\cos x=\frac{1}{2}\sin 2x$ 再将和式折回 $J$ 本身，形成关于 $J$ 的一次代数方程；在 $K$ 中，先用 $x=\tan\theta$ 把有理分母 $\frac{1}{1+x^2}$ 吸收进微元 $d\theta$，再借互补正切恒等式 $(1+\tan\theta)\bigl(1+\tan(\frac{\pi}{4}-\theta)\bigr)=2$，使未知对数项在相加时逐点抵消为常数 $\ln 2$。此外，第一例涉及端点对数奇性，必须先确认两个反常积分各自有限才能合并拆项；第二例的被积函数在闭区间上连续，不存在端点奇性。

## 证明的直观思路

面对 $\int_0^{\pi/2}\ln(\sin x)\,dx$，最直接的第一反应是分部积分 $\int\ln(\sin x)\,dx=x\ln(\sin x)-\int x\cot x\,dx$。但这一步立刻撞墙：$\int x\cot x\,dx$ 依然没有初等原函数，分部积分只是把困难转移给了另一个非初等积分。破局的关键在于**放弃寻找原函数，转而利用 [[区间再现：倒序换元把被积函数和它的镜像配对|区间再现]] 配出 $\sin x\cos x$**，再用二倍角公式与 $\sin(\pi-u)=\sin u$ 的对称折叠把积分重新拉回 $J$，从而封闭成方程。

面对 $\int_0^1\frac{\ln(1+x)}{1+x^2}\,dx$，若直接在 $[0,1]$ 上作区间再现 $x\mapsto 1-x$，分母会变成 $1+(1-x)^2$，反而破坏原有对称性；若作分部积分把 $\ln(1+x)$ 求导成 $\frac{1}{1+x}$，则会留下 $\frac{\arctan x}{1+x}$，同样难以初等积分。因此必须**先通过换元 $x=\tan\theta$ 消去 $\frac{1}{1+x^2}$ 这一权重，将积分化为平坦测度 $d\theta$ 上的 $[0,\frac{\pi}{4}]$**，正切差角公式才能在对称中心 $\frac{\pi}{8}$ 处将未知对数项彻底消去。

## 证明

**Step 1**：验证 $J$ 与 $\int_0^{\pi/2}\ln(\cos x)\,dx$ 的绝对收敛性，并建立镜像关系。

当 $x\to 0^+$ 时，$
\sin x\sim x$，故 $\ln(\sin x)=\ln x+\ln\frac{\sin x}{x}=\ln x+O(x^2)$。由于对任意 $\varepsilon\in(0,\pi/2)$ 有
$$
\int_0^\varepsilon|\ln x|\,dx=-\int_0^\varepsilon\ln x\,dx=\bigl[-x\ln x+x\bigr]_0^\varepsilon=\varepsilon-\varepsilon\ln\varepsilon<\infty,
$$
且 $\ln(\sin x)$ 在 $(0,\pi/2]$ 上连续，因此 $J$ 是绝对收敛的反常积分。作倒序换元 $x=\frac{\pi}{2}-t$，由 $\sin(\frac{\pi}{2}-t)=\cos t$ 得
$$
J=\int_0^{\pi/2}\ln(\sin x)\,dx=\int_0^{\pi/2}\ln(\cos t)\,dt.
$$
故 $\int_0^{\pi/2}\ln(\cos x)\,dx$ 同样绝对收敛且等于 $J$（其在 $x\to\frac{\pi}{2}^-$ 处与 $\ln(\frac{\pi}{2}-x)$ 同阶）。

**Step 2**：利用二倍角公式与对称折叠解出 $J$，并推得 $\ln(\tan x)$ 的积分。

因上述两项反常积分各自有限，在开区间 $(0,\pi/2)$ 上合并对数并应用二倍角公式，得
$$
2J=\int_0^{\pi/2}\bigl[\ln(\sin x)+\ln(\cos x)\bigr]\,dx=\int_0^{\pi/2}\ln(\sin x\cos x)\,dx=\int_0^{\pi/2}\ln\left(\frac{\sin 2x}{2}\right)dx.
$$
拆出常数项后，在后一项中令 $u=2x$：
$$
2J=-\frac{\pi}{2}\ln 2+\int_0^{\pi/2}\ln(\sin 2x)\,dx=-\frac{\pi}{2}\ln 2+\frac{1}{2}\int_0^\pi\ln(\sin u)\,du.
$$
由 $\sin(\pi-u)=\sin u$，被积函数关于 $u=\frac{\pi}{2}$ 对称，于是
$$
\int_0^\pi\ln(\sin u)\,du=2\int_0^{\pi/2}\ln(\sin u)\,du=2J.
$$
代回上式，即得一次方程
$$
2J=-\frac{\pi}{2}\ln 2+J\implies J=-\frac{\pi}{2}\ln 2.
$$
进而，由两项各自有限直接相减，有
$$
\int_0^{\pi/2}\ln(\tan x)\,dx=\int_0^{\pi/2}\ln(\sin x)\,dx-\int_0^{\pi/2}\ln(\cos x)\,dx=J-J=0.
$$

> [!note]- Remark
> 对数反常积分 $\int_0^{\pi/2}\ln(\tan x)\,dx=0$ 之所以成立，前提是 $\ln(\sin x)$ 与 $\ln(\cos x)$ 各自在 $[0,\pi/2]$ 上绝对可积。在 $x=0$ 与 $x=\frac{\pi}{2}$ 处，两者都趋于 $-\infty$，不能把端点处的无限大当成普通实数直接相消。

**Step 3**：通过三角换元化简 $K$ 并利用互补正切恒等式消去未知项。

被积函数 $\frac{\ln(1+x)}{1+x^2}$ 在闭区间 $[0,1]$ 上连续。令 $x=\tan\theta$（$0\le\theta\le\frac{\pi}{4}$），则 $dx=(1+\tan^2\theta)\,d\theta=(1+x^2)\,d\theta$，从而
$$
K=\int_0^1\frac{\ln(1+x)}{1+x^2}\,dx=\int_0^{\pi/4}\ln(1+\tan\theta)\,d\theta.
$$
作镜像换元 $\theta\mapsto\frac{\pi}{4}-\theta$。由正切差角公式：
$$
\tan\left(\frac{\pi}{4}-\theta\right)=\frac{1-\tan\theta}{1+\tan\theta}\implies 1+\tan\left(\frac{\pi}{4}-\theta\right)=1+\frac{1-\tan\theta}{1+\tan\theta}=\frac{2}{1+\tan\theta}.
$$
因此镜像后的积分可写为
$$
K=\int_0^{\pi/4}\ln\left(1+\tan\left(\frac{\pi}{4}-\theta\right)\right)d\theta=\int_0^{\pi/4}\bigl[\ln 2-\ln(1+\tan\theta)\bigr]\,d\theta.
$$
将原式与镜像式相加，未知对数项逐点抵消：
$$
2K=\int_0^{\pi/4}\ln 2\,d\theta=\frac{\pi}{4}\ln 2\implies K=\frac{\pi}{8}\ln 2.
$$

## 复盘

- **先拉平测度、再做区间再现**：当对数分子伴随着 $\frac{1}{1+x^2}$ 这类结构权重时，直接对 $x$ 做线性镜像会破坏分母；应先用 $x=\tan\theta$ 把权重吸收进微元 $d\theta$，再在对称区间上启用三角恒等式。
- **两类对数镜像消元的对照**：

| 积分 | 镜像变换 | 触发的代数恒等式 | 消元方式 |
|---|---|---|---|
| $J=\int_0^{\pi/2}\ln(\sin x)\,dx$ | $x\mapsto\frac{\pi}{2}-x$ | $\sin x\cos x=\frac{1}{2}\sin 2x$ | 自洽方程 $2J=-\frac{\pi}{2}\ln 2+J$ |
| $K=\int_0^{\pi/4}\ln(1+\tan\theta)\,d\theta$ | $\theta\mapsto\frac{\pi}{4}-\theta$ | $(1+\tan\theta)\bigl(1+\tan(\frac{\pi}{4}-\theta)\bigr)=2$ | 未知项直接抵消 $2K=\frac{\pi}{4}\ln 2$ |

- **反常对数积分的拆合前提**：对数在零点处的奇性为 $O(\ln x)$ 级，虽比幂函数 $x^{-\alpha}$（$\alpha\ge 1$）温和而可积，但在拆合 $\ln(A/B)$ 或做限域换元前，仍须先确认各项各自绝对收敛。

## 补充

**有理坐标下的等价换元（$K$ 的另证）**：如果不经过三角换元 $x=\tan\theta$，直接在 $[0,1]$ 上作分式线性对合 $x=\frac{1-t}{1+t}$（这正是 $\theta\mapsto\frac{\pi}{4}-\theta$ 在有理坐标下的映射），则 $\frac{dx}{1+x^2}=-\frac{dt}{1+t^2}$ 且 $1+x=\frac{2}{1+t}$，同样能一步得到
$$
2K=\int_0^1\frac{\ln 2}{1+t^2}\,dt=\frac{\pi}{4}\ln 2.
$$
此外，若将 $K$ 推广为一般参数积分 $I(a)=\int_0^1\frac{\ln(1+ax)}{1+x^2}\,dx$，则仅当 $a=1$ 时 $(1+a\tan\theta)\bigl(1+a\tan(\frac{\pi}{4}-\theta)\bigr)$ 才恰巧相消为常数；一般的 $I(a)$ 无法仅靠镜像消元得到初等封闭形式，而需要借助含参变量求导与多重对数函数 $\mathrm{Li}_2$。

## 自检

计算反常积分
$$
M=\int_0^\pi\ln(1-\cos x)\,dx.
$$

> [!question]- 提示
> 先检验 $x\to 0^+$ 时被积函数的阶数以确认收敛性；再利用半角公式 $1-\cos x=2\sin^2\frac{x}{2}$ 将积分化归为本节的 $J$。

> [!tip]- 答案
> 当 $x\to 0^+$ 时，$1-\cos x\sim\frac{x^2}{2}$，故 $\ln(1-\cos x)=2\ln x-\ln 2+o(1)$，在 $x=0$ 处绝对可积。利用 $1-\cos x=2\sin^2\frac{x}{2}$ 并令 $u=\frac{x}{2}$：
> $$
> M=\int_0^\pi\ln\left(2\sin^2\frac{x}{2}\right)dx=\pi\ln 2+2\int_0^\pi\ln\left(\sin\frac{x}{2}\right)dx=\pi\ln 2+4\int_0^{\pi/2}\ln(\sin u)\,du.
> $$
> 代入 $J=-\frac{\pi}{2}\ln 2$，得
> $$
> M=\pi\ln 2+4\left(-\frac{\pi}{2}\ln 2\right)=-\pi\ln 2.
> $$

---

> **知识大类**　[[00 积分计算与特殊函数总览|06 · 积分计算与特殊函数]]
> **所属专题**　[[00 积分计算与特殊函数总览#04 · 区间再现与对称换元|区间再现与对称换元]]　·　专题内顺序 **06 / 09**
> **专题路线**　上一篇：[[反正切的互补角：指数权下的双重对称|05 · 反正切的互补角：指数权下的双重对称]]　｜　下一篇：[[对数权的倒数配对与几何级数：有理分式积分的平方和|07 · 对数权的倒数配对与几何级数：有理分式积分的平方和]]　｜　[[数学分析导读|返回专题地图]]

## 相关页面

- [[对称换元消元法]]
