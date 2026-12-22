---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 细讲
知识大类: "反常积分与含参积分"
大类序号: 8
专题: "含参反常积分的连续性、求导与换序"
专题序号: 7
专题内顺序: 4
专题内总数: 5
顺序: 336
---

## theorem

对 $u\in L^1(0,b)$，记
$$
Au(s)=\int_0^s\frac{u(t)}{\sqrt{s-t}}\,dt .
$$
该积分几乎处处存在，且对 $0<x\le b$ 有
$$
A(Au)(x)=\pi\int_0^x u(t)\,dt .
$$
因而知道 $Au$ 就可在几乎处处意义下恢复 $u$。

## 证明

**Step 1**　对 $0\le t<x$，令 $s=t+(x-t)v$，得到
$$
\int_t^x\frac{ds}{\sqrt{x-s}\sqrt{s-t}}
=\int_0^1\frac{dv}{\sqrt{v(1-v)}}=\pi .
$$
最后一步可令 $v=\sin^2\theta$，也就是[[Beta 积分与递推|Beta 积分]]的半整数情形。

**Step 2**　先对 $|u|$ 作非负换序，得
$$
\int_0^x\frac{ds}{\sqrt{x-s}}\int_0^s\frac{|u(t)|}{\sqrt{s-t}}\,dt
=\pi\int_0^x|u(t)|\,dt<\infty .
$$
取 $x=b$ 知内积分几乎处处有限。对每个 $x$，上式给出所需的[[含参反常积分换序的三种判据|绝对可积性]]，故可换回 $u$ 再交换积分。于是
$$
u(x)=\frac1\pi\frac d{dx}
\int_0^x\frac{Au(s)}{\sqrt{x-s}}\,ds\qquad\text{几乎处处}.
$$
这里所求的是绝对连续原函数的导数。

## 证明的直观思路

根号奇性使直接求导时出现不可积的核。给积分再施加一次同样的变换，两个负二分之一次幂与换元带来的一次幂正好相消，内积分不再依赖两端点。

## 复盘

若连续函数 $f$ 满足 $\int_0^{2\pi} f(r\cos\theta)\,d\theta=0$ 对每个 $r>0$ 成立，令 $g(x)=f(x)+f(-x)$。对称和换元给出
$$
0=2\int_0^r\frac{g(x)}{\sqrt{r^2-x^2}}\,dx
=\int_0^{r^2}\frac{g(\sqrt t)}{\sqrt t\sqrt{r^2-t}}\,dt .
$$
这里 $g(\sqrt t)/\sqrt t$ 在每个有限区间可积，故 $g$ 几乎处处为零，再由连续性得 $f$ 为奇函数。若允许 $f$ 依赖两个坐标，仅知道以原点为圆心的平均为零就不够了。光滑函数 $f(x,y)=xy$ 的这些平均全为零，却在同时反号时保持原值。

## 推广

### 两个不同的阶数

对 $\alpha>0$ 和 $f\in C[0,b]$，定义 Riemann–Liouville 分数阶积分
$$
I^\alpha f(x)=\frac1{\Gamma(\alpha)}\int_0^x(x-t)^{\alpha-1}f(t)\,dt.
$$
另取 $\beta>0$。代入 $s=t+(x-t)u$，由[[Beta 与 Gamma 积分|Beta 与 Gamma 的关系]]有
$$
\int_t^x(x-s)^{\alpha-1}(s-t)^{\beta-1}\,ds
=(x-t)^{\alpha+\beta-1}\frac{\Gamma(\alpha)\Gamma(\beta)}{\Gamma(\alpha+\beta)} .
$$
对 $|f|$ 先作非负换序，所得积分由 $\|f\|_\infty x^{\alpha+\beta}/\Gamma(1+\alpha+\beta)$ 控制（已除以两项归一化因子）。故可对 $f$ 换序，得到 $I^\alpha I^\beta f=I^{\alpha+\beta}f=I^\beta I^\alpha f$。取 $\alpha=\beta=1/2$，便是 $A=\sqrt\pi\, I^{1/2}$ 的情形。

## 可提炼出的技术和思想

若已知的核改成 $(s-t)^{-1/3}$，第二次应选什么？按[[伸缩检验与量纲平衡|区间伸缩]]检验，内层微分贡献一次长度，两个奇性总共也应消去一次长度，故配 $(x-s)^{-2/3}$。阶数配好后才去算 Beta 常数。

## 应用和例子

### 逆变换与极值的逼近

若 $u\in C[0,1]$ 且 $|Au(x)|\le1$，再作一次变换得
$$
\left|\int_0^1u\right|\le\frac1\pi\int_0^1\frac{ds}{\sqrt{1-s}}=\frac2\pi .
$$
因 $|Au(s)|\le2\|u\|_\infty\sqrt{s}$ 在零点附近严格小于一，连续函数不能取等。取 $u_\varepsilon(t)=1/(\pi\sqrt{\max(t,\varepsilon)})$，其变换不超过 $1/(\pi\sqrt t)$ 的变换一，而积分为 $(2-\sqrt\varepsilon)/\pi$，故上确界确为 $2/\pi$。

> [[00 反常积分与含参积分总览|08 · 反常积分与含参积分]]　›　[[00 反常积分与含参积分总览#07 · 含参反常积分的连续性、求导与换序|含参反常积分的连续性、求导与换序]]　·　专题内顺序 **04 / 05**

---
[[含参反常积分换序的三种判据|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[含参反常积分换序的截断证法|下一页]]
