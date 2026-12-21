---
tags:
- math
- 实分析
- 类型/定理
- 细讲
aliases:
- 勒贝格微分定理
顺序: 198
出处: 实分析.docx
原稿段: 1164–1167
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## 命题

The Lebesgue Differentiation Theorem: $f\in L_{\mathrm{loc}}^{1}$ , $\forall x\in L_{f}$

have 

$$
\begin{aligned}&\mathop{\lim}\limits_{r\to0}\frac{1}{m(E_{r})}\int_{E_{r}}|f(y)-f(x)|dy=0\\&\quad \Rightarrow\mathop{\lim}\limits_{r\to0}\frac{1}{m(E_{r})}\int_{E_{r}} f(y)dy=f(x)\end{aligned}
$$

这里的 $E_r$ 是[[08 向一点规则收缩的集合族|向一点规则收缩的集合族]]，$x$ 为[[06 Lebesgue 点|Lebesgue 点]]。

## 直观理解

### 这个定理加强在哪里

结合[[07 Lebesgue 点的几乎处处存在性|Lebesgue 点的几乎处处存在性]]可知，除去同一个与集合族无关的零测集外，在每一点 $x$ 处，只要集合族 $\{E_r\}$ 规则地收缩于 $x$，其上的平均都收敛到 $f(x)$——不再局限于以 $x$ 为中心的对称球，甚至不必包含 $x$ 本身。

## proof

**Step 1**

$\alpha>0$ , 

$$
\begin{aligned}&\frac{1}{m(E_{r})}\int_{E_{r}}|f(y)-f(x)|dy\\&\quad \le\frac{1}{\alpha m(B(r,x))}\int_{B(r,x)}|f(y)-f(x)|dy\to0\end{aligned}
$$

> [!note]- Remark
> 因 $x\in L_f$，右端为趋于 $0$ 的球平均乘以与 $r$ 无关的常数 $1/\alpha$，故极限为 $0$。再由积分三角不等式，
>
> $$
> \begin{aligned}&\left|\frac{1}{m(E_r)}\int_{E_r} f-f(x)\right|\\&\quad \le\frac{1}{m(E_r)}\int_{E_r}|f(y)-f(x)|\,dy.\end{aligned}
> $$
>
> 从而立即推出普通平均也收敛到 $f(x)$。

## 证明的直观思路

把积分区域从 $E_r$ 扩大到包含它的球 $B(r,x)$ 时，只有被积函数非负才能保证积分单调增大，因此先估计绝对误差 $|f(y)-f(x)|$ 的平均。借助规则收缩条件 $m(E_r)\ge\alpha\,m(B(r,x))$，分子放大到整球后，分母只多出一个与半径无关的常数因子 $1/\alpha$；最后再用积分三角不等式回到普通平均即可。

## 复盘

### 为什么不能跳过绝对值

取符号函数 $f=\operatorname{sgn}$ 并令 $f(0)=0$。在 $x=0$ 处，所有对称球 $(-r,r)$ 上的普通平均恒等于 $0=f(0)$，但在规则收缩于 $0$ 的单侧区间 $(0,r/2]$ 上，平均恒等于 $1\neq 0$。这说明仅凭球平均收敛（正负抵消后的结果）无法推得任意规则收缩族上的平均收敛，必须在定义 [[06 Lebesgue 点|Lebesgue 点]] 时引入绝对值。

## 补充

### 回到一维

设 $F(t)=\int_0^t f(s)\,ds$。对 $h\neq 0$，差商 $\frac{F(x+h)-F(x)}{h}$ 恰好是 $f$ 在以 $x$ 和 $x+h$ 为端点的区间上的平均；该区间长度为 $|h|$，包含于开球 $B(x,2|h|)$ 内且占其长度的四分之一，因此当 $h\to 0$ 时构成向 $x$ 规则收缩的集合族。于是对任意 $x\in L_f$，左右差商均趋于 $f(x)$，即 $F'=f$ 几乎处处成立。详见[[34 绝对连续与积分还原|绝对连续与积分还原]]。

---
[[08 向一点规则收缩的集合族|上一页]]　·　[[实分析导读|实分析目录]]　·　[[10 欧氏空间的正则 Borel 测度|下一页]]
