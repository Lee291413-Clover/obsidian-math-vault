---
tags:
  - math
  - 数学分析
  - 类型/例题
  - 细讲
aliases:
  - tanx等于x的正根渐近
  - 正切方程的大根
  - "30 正切方程的正根：πn加二分之π再减πn分之一"
  - "34 正切方程的正根：πn加二分之π再减πn分之一"
理论块: 渐近分析理论
理论代码: A
块内顺序: 34
块内总数: 45
知识大类: "渐近分析与求和"
大类序号: 9
专题: "隐式方程根的渐近展开"
专题序号: 9
专题内顺序: 4
专题内总数: 6
---

## 命题

设 $\{x_n\}_{n\ge 1}$ 是方程 $x = \tan x$ 的全部正根按从小到大排列而成的数列。证明 $\{x_n\}$ 满足渐近展开

$$
x_n = n\pi + \frac{\pi}{2} - \frac{1}{\pi n} + o\!\left(\frac{1}{n}\right) \qquad (n\to\infty).
$$

特别地，存在唯一常数 $A,B,C$ 使 $\lim_{n\to\infty} n(x_n - An - B) = C$，其值为 $A = \pi$，$B = \dfrac{\pi}{2}$，$C = -\dfrac{1}{\pi}$。

## 直观理解：

直线 $y=x$ 穿过 $\tan x$ 的每一条周期分支，随着 $n$ 增大，交点纵坐标越爬越高，横坐标便被越紧地挤向垂直渐近线 $x = n\pi + \frac{\pi}{2}$ 的左侧。

真正的难点有两处：其一是**起始区间 $(0,\frac{\pi}{2})$ 里到底有没有正根**——这直接决定第 $n$ 个正根的标号会不会整体错位一个周期；其二是**在 $\tan x$ 趋于无穷的奇点附近如何量出偏离速度**。只要用反正切把隐式方程翻转为有界不动点恒等式，再把大自变量倒成小自变量，就能像剥洋葱一样逐阶抽出系数。

## 证明

### Step 1：按周期分支定位全部正根

令 $h(x) = \tan x - x$。在 $\tan x$ 的每个连续区间内，$h'(x) = \sec^2 x - 1 = \tan^2 x \ge 0$，且导数仅在孤立点 $x = k\pi$（$k\in\mathbb{Z}$）处为零，故 $h$ 在每个连续分支上严格递增。逐段考察 $x>0$：

- 在 $\bigl[0,\frac{\pi}{2}\bigr)$ 上，$h(0)=0$ 且 $h$ 严格递增，故在 $\bigl(0,\frac{\pi}{2}\bigr)$ 内恒有 $h(x)>0$，无正根；
- 对任意整数 $n\ge 1$，在 $\bigl(n\pi-\frac{\pi}{2},\, n\pi\bigr]$ 上有 $\tan x \le 0 < x$，故 $h(x)<0$，无根；
- 对任意整数 $n\ge 1$，在 $I_n := \bigl(n\pi,\, n\pi+\frac{\pi}{2}\bigr)$ 上，$h$ 连续且严格递增，又满足 $h(n\pi) = -n\pi < 0$ 与 $\lim_{x\to(n\pi+\pi/2)^-} h(x) = +\infty$，由介值定理与严格单调性知 $h$ 在 $I_n$ 内恰有一个零点。

因此，全部正根从小到大依次位于 $I_1, I_2, \dots$ 中，可唯一写作

$$
x_n = n\pi + \theta_n, \qquad \theta_n \in \left(0,\frac{\pi}{2}\right) \quad (n\ge 1).
$$

![[数分09-30 正切方程的正根与渐近线之间的距离.svg]]

> [!note]- Remark
> 核查 $\bigl(0,\frac{\pi}{2}\bigr)$ 无正根绝不可省：一旦此处多出一个正根，全部标号前移一位，常数项 $B$ 就会变成 $-\frac{\pi}{2}$。此外，$h'(n\pi)=0$ 属于孤立驻点，不影响 $h$ 在整个分支上的严格递增性。

### Step 2：经反正切反转，确立主项 $n\pi + \frac{\pi}{2}$

由周期性与方程本身，有 $\tan\theta_n = \tan(x_n - n\pi) = \tan x_n = x_n$。因为 $\theta_n \in \bigl(0,\frac{\pi}{2}\bigr)$ 恰在主值反正切的值域内，于是得到精确不动点恒等式

$$
\theta_n = \arctan x_n, \qquad x_n = n\pi + \arctan x_n.
$$

由 $x_n > n\pi \to +\infty$ 立得 $\theta_n = \arctan x_n \to \frac{\pi}{2}$，进而

$$
\lim_{n\to\infty}\frac{x_n}{n} = \lim_{n\to\infty}\left(\pi + \frac{\arctan x_n}{n}\right) = \pi, \qquad \lim_{n\to\infty}(x_n - n\pi) = \frac{\pi}{2}.
$$

> [!note]- Remark
> 不能直接对 $\tan x_n = x_n$ 两边取 $\arctan$ 写成 $x_n = \arctan x_n$，因为 $\arctan$ 只还原 $\bigl(-\frac{\pi}{2},\frac{\pi}{2}\bigr)$ 内的主值相位；必须先在 Step 1 中剥去周期项 $n\pi$。

### Step 3：用余角恒等式分离 $\frac{1}{n}$ 阶余项

对一切 $x>0$ 恒有 $\arctan x + \arctan\frac{1}{x} = \frac{\pi}{2}$。代入 $x_n = n\pi + \arctan x_n$，得偏离渐近线的精确表示：

$$
x_n - n\pi - \frac{\pi}{2} = \arctan x_n - \frac{\pi}{2} = -\arctan\frac{1}{x_n}.
$$

因 $x_n\to+\infty$，有 $\frac{1}{x_n}\to 0$。结合 $\lim_{u\to 0}\frac{\arctan u}{u}=1$ 与 Step 2 中的 $\frac{n}{x_n}\to\frac{1}{\pi}$，得

$$
\lim_{n\to\infty} n\!\left(x_n - n\pi - \frac{\pi}{2}\right) = -\lim_{n\to\infty}\frac{n}{x_n}\cdot\frac{\arctan(1/x_n)}{1/x_n} = -\frac{1}{\pi}\cdot 1 = -\frac{1}{\pi}.
$$

由此成立 $x_n = n\pi + \frac{\pi}{2} - \frac{1}{\pi n} + o\!\left(\frac{1}{n}\right)$。若另有常数 $A,B,C$ 满足 $n(x_n-An-B)\to C$，依次除以 $n^2$、除以 $n$ 再直接取极限，必唯一推出 $A=\pi$、$B=\frac{\pi}{2}$、$C=-\frac{1}{\pi}$。$\square$

> [!note]- Remark
> 余角公式 $\frac{\pi}{2}-\arctan x = \arctan\frac{1}{x}$ 仅对 $x>0$ 成立（$x<0$ 时右边变为 $-\frac{\pi}{2}$），借此可将 $x_n\to+\infty$ 处的无穷大奇点，一步转换为 $u = 1/x_n \to 0^+$ 处的常规无穷小问题。

## 证明的直观思路

若停留在原方程 $\tan x = x$ 里硬算，渐近线附近正切函数发散到无穷，常规泰勒展开直接失效。真正的转折在于连续两次视角翻转：先借周期性与反正切把“发散方程”改写为有界不动点方程 $x_n = n\pi + \arctan x_n$，再用余角关系 $\frac{\pi}{2}-\arctan x_n = \arctan\frac{1}{x_n}$ 把大数 $x_n$ 倒成无穷小 $\frac{1}{x_n}$。一旦进入小量区间，只需把已得的粗糙主项 $x_n\sim \pi n$ 回代进去，下一阶系数就自动显现。

## 复盘

- **起始分支定标号**：含周期分支的超越方程求第 $n$ 个正根，务必先核实起始区间 $(0,\frac{\pi}{2})$ 内有几个根，避免常数项 $B$ 差一个周期。
- **反函数 + 倒数反转**：面对贴近垂直渐近线的根，先用 $\arctan$ 消除奇性，再用 $\frac{\pi}{2}-\arctan x = \arctan\frac{1}{x}$ 将大自变量转为无穷小。
- **自举迭代（Bootstrapping）**：把低阶渐近估计反复回代进精确恒等式 $x_n = n\pi + \frac{\pi}{2} - \arctan\frac{1}{x_n}$，每轮迭代自动多榨出一阶精确系数。

## 补充

### 自举到高阶：换用自然中心 $t_n$ 消去偶次项

记第 $n$ 条渐近线位置为 $t_n := \bigl(n+\frac{1}{2}\bigr)\pi$，偏移量为 $\delta_n := t_n - x_n = \arctan\frac{1}{x_n}$。利用 $\delta_n = \frac{1}{t_n} + O(t_n^{-3})$ 将

$$
\frac{1}{x_n} = \frac{1}{t_n - \delta_n} = \frac{1}{t_n} + \frac{\delta_n}{t_n^2} + O(t_n^{-5}) = \frac{1}{t_n} + \frac{1}{t_n^3} + O(t_n^{-5})
$$

代入 $\arctan u = u - \frac{u^3}{3} + O(u^5)$，偶次幂全部消失，立得极简展开

$$
x_n = t_n - \frac{1}{t_n} - \frac{2}{3\,t_n^3} + O\!\left(\frac{1}{t_n^5}\right).
$$

反过来，若强行按 $\frac{1}{n}$ 展开，由 $\frac{1}{t_n} = \frac{1}{\pi n}\bigl(1+\frac{1}{2n}\bigr)^{-1} = \frac{1}{\pi n} - \frac{1}{2\pi n^2} + O(n^{-3})$ 会平白生出一个二次项：

$$
x_n = n\pi + \frac{\pi}{2} - \frac{1}{\pi n} + \frac{1}{2\pi n^2} + O\!\left(\frac{1}{n^3}\right).
$$

以渐近线 $t_n$ 为中心不仅更整洁，精度也惊人：即使在最小正根 $x_1\approx 4.49341$ 处，三项近似 $t_1 - t_1^{-1} - \frac{2}{3}t_1^{-3} \approx 4.49381$ 的误差也仅约 $4.0\times 10^{-4}$。

### 变体对照：改变斜率或符号会动到哪一项

对同族方程的全部正根（从小到大记为 $y_n$），起始区间是否生根决定了主项偏移：

| 方程 | 区间 $(0,\pi/2)$ 内正根数 | 第 $n$ 个正根渐近式 |
| --- | --- | --- |
| $\tan x = ax\ (0<a<1)$ | $0$（因 $\tan x > x > ax$） | $n\pi + \dfrac{\pi}{2} - \dfrac{1}{a\pi n} + o\!\left(\dfrac{1}{n}\right)$ |
| $\tan x = ax\ (a>1)$ | $1$（因 $h'(0) = 1-a < 0$） | $(n-1)\pi + \dfrac{\pi}{2} - \dfrac{1}{a\pi n} + o\!\left(\dfrac{1}{n}\right)$ |
| $\tan x = -x$ | $0$（因 $\tan x > 0 > -x$） | $\left(n-\dfrac{1}{2}\right)\pi + \dfrac{1}{\pi n} + o\!\left(\dfrac{1}{n}\right)$ |

### 联系

- [[零点存在定理：闭区间套与符号二分]]：提供各周期分支内根存在与唯一的根基。
- [[隐式方程的根：对数尺度的边界渐近]] 与 [[指数方程的隐式根：小参数迭代与渐近展开]]：展示同类的“先隔离区间、再化为小量不动点迭代”路线。
- [[Lambert W的渐近展开：固定点迭代与对数校正]]：同属自举迭代逐阶提取隐式根系数的经典范例。

## 自检

把原方程改为 $\tan x = 2x$，仍将其全部正根按从小到大记为 $\{y_n\}_{n\ge 1}$。求极限 $\lim_{n\to\infty} n(y_n - An - B) = C$ 中的三个常数 $A,B,C$，并指出哪一项因为斜率跨过 $1$ 发生了整整一个周期的跳变。

> [!question]- 提示
> 计算 $h(x) = \tan x - 2x$ 在 $x=0$ 处的导数符号，先判断区间 $\bigl(0,\frac{\pi}{2}\bigr)$ 里有没有正根。

> [!tip]- 答案
> $A = \pi$，$B = -\dfrac{\pi}{2}$，$C = -\dfrac{1}{2\pi}$；发生整周期跳变的是常数项 $B$（从 $\frac{\pi}{2}$ 跌至 $-\frac{\pi}{2}$）。
>
> 令 $h(x) = \tan x - 2x$，有 $h(0)=0$ 且 $h'(0) = 1 - 2 = -1 < 0$。因此 $h$ 在 $0$ 右侧先降为负，随 $x\to\frac{\pi}{2}^-$ 升至 $+\infty$，在 $\bigl(0,\frac{\pi}{2}\bigr)$ 内多出了第 $1$ 个正根 $y_1\approx 1.1656$。其余各区间 $I_k = \bigl(k\pi, k\pi+\frac{\pi}{2}\bigr)$（$k\ge 1$）仍各含一根，故第 $n$ 个正根落在 $I_{n-1}$ 内，满足
>
> $$
> y_n = (n-1)\pi + \arctan(2y_n) = n\pi - \frac{\pi}{2} - \arctan\frac{1}{2y_n} = n\pi - \frac{\pi}{2} - \frac{1}{2\pi n} + o\!\left(\frac{1}{n}\right).
> $$

---

> **知识大类**　[[00 渐近分析与求和总览|09 · 渐近分析与求和]]
> **所属专题**　[[00 渐近分析与求和总览#09 · 隐式方程根的渐近展开|隐式方程根的渐近展开]]　·　专题内顺序 **04 / 06**
> **专题路线**　上一篇：[[部分和方程的根：端点逼近与比值图|03 · 部分和方程的根：端点逼近与比值图]]　｜　下一篇：[[唯一正根与指数极限：x^n+nx=a|05 · 唯一正根与指数极限：x^n+nx=a]]　｜　[[数学分析导读|返回专题地图]]

## 相关页面

- [[隐式方程根的尺度定位与自举展开]]
