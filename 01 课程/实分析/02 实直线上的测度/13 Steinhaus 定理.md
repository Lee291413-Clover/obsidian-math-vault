---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 54
出处: 实分析.docx
原稿段: 370–380
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## 命题

Steinhaus Theorem: $E\in\mathcal{L}$ , $m(E)>0$ , $E-E:=\{x-y:x,y\in E\}$

then $E-E$ contains an open neighbourhood of $0$

## 直观理解

当 $E=(0,1)$ 时，显然 $E-E=(-1,1)$。这个定理真正令人意外的地方在于：即便 $E$ 本身不含任何非退化区间（例如[[15 两种广义 Cantor 集的测度|正测度的胖 Cantor 集]]），其差集 $E-E$ 依然包住零点的一个开邻域。注意这里的 $E-E$ 是代数差集（所有两点之差），与集合差 $E\setminus E=\varnothing$ 不同。

### 为什么加法结构会从测度里出现

之所以引入平移，是因为 $t=x-y$ 等价于 $x=y+t$，从而 $t\in E-E$ 当且仅当 $E$ 与 $E+t$ 相交。问题于是转化为：平移量 $t$ 要多小，才能保证集合与它的平移副本必定重叠？

原本需要对每个 $t$ 寻找具体的点对 $(x,y)$；化归为相交问题后，完全不必指认点在哪里——只要两份集合的测度之和超过了容纳它们的共同区间的长度，由鸽巢原理的测度版本立知交集非空。

## proof

**Step 1**

choose $\alpha\in(\frac{1}{2},1)$ , $\exists I=(a,b)$ , $m(E\cap I)>\alpha m(I)$ ,let $A=E\cap I$

> [!note]- Remark
> 这里调用[[12 正测度集的区间高密度引理|正测度集的区间高密度引理]]。一旦选定 $I$，接下来同一个区间 $I$ 将对所有充分小的 $t$ 统一生效。

**Step 2**

if $|t|<(2\alpha-1)m(I)$ ,then $m(A+t)=m(A)$

$A\subset I\cup(I+t)$ , $A+t\subset I\cup(I+t)$ , $m(I\cup(I+t))\le m(I)+|t|$

> [!note]- Remark
> [[11 Lebesgue 测度的平移与伸缩|平移不变性]]对一切 $t$ 均成立，对 $|t|$ 的约束将在 Step 3 比较长度时用到。记 $L=b-a$，并集 $I\cup(I+t)$ 包含于区间 $(a+\min(0,t),b+\max(0,t))$ 内，故其测度不超过 $L+|t|$。

**Step 3**

Suppose $A\cap(A+t)=\varnothing$ ,then $m(A\cup(A+t))=2m(A)>2\alpha m(I)$

$$
\begin{aligned}&2\alpha m(I)<m(A\cup(A+t))\\&\quad \le m(I\cup(I+t))\le m(I)+|t|\end{aligned}
$$

thus $|t|>(2\alpha-1)m(I)$ 矛盾, $A\cap(A+t)\ne\varnothing$

**Step 4**

hence $\exists x,y\in A$ , $x=y+t$ , $\Rightarrow t=x-y\in E-E$

$$
(-(2\alpha-1)m(I),(2\alpha-1)m(I))\subset E-E
$$

## 证明的直观思路

仅凭两个集合的测度都为正，无法保证它们相交。要让 $E$ 和一个小平移必然重叠，应在同一个有限区间里比较二者所占的比例。

先找一个开区间 $I$，使 $E$ 在其中占据的比例严格超过一半（即 $\alpha>1/2$）。将 $A=E\cap I$ 平移很小的距离 $t$ 时，两份集合的测度均保持不变，而容器 $I\cup(I+t)$ 的长度至多增加 $|t|$；只要这点增量还不足以让容器装下两份互不相交的 $A$，它们就必然相交。

## 复盘

为什么预先要求 $\alpha>1/2$？因为在平移之前，两份 $A$ 的测度之和已超出 $L$ 至少 $(2\alpha-1)L$，这正为后续平移预留了安全余量。举个具体数字：若 $\alpha=3/4$、$L=2$，每份测度大于 $1.5$，那么只要 $|t|<1$，两份仍被装在长度小于 $3$ 的共同区间内，必然发生重叠。

若在 Step 3 改用容斥公式而非反证，还能直接得到定量下界 $m(A\cap(A+t))\ge 2m(A)-L-|t|$，可见这里实际上还得到了交集测度的正下界。

## 其它视角

### 另一个视角

> [!tip]- 另证 · 看重叠量怎样随平移变化
> 先截取 $E$ 中一个有限正测度子集 $A$，考察卷积函数 $g(t)=\int\mathbf1_A(x)\mathbf1_A(x-t)\,dx=m(A\cap(A+t))$。显然 $g(0)=m(A)>0$，且 $|g(t)-g(0)|\le\|\mathbf1_A(\cdot-t)-\mathbf1_A\|_1$。借助[[10 可测集的有限开区间对称差逼近|可测集的有限开区间对称差逼近]]，先对有限个开区间之并验证右端在 $t\to0$ 时趋零，再用平移保持 $L^1$ 范数与三角不等式推广到一般的 $A$，便知 $g$ 在原点连续，从而在原点附近严格为正。这一证法还顺带说明了 $t\to0$ 时重叠测度趋于 $m(A)$，参见[[稠密子集逼近法]]。

## 应用和例子

例如，若 $H\subseteq\mathbb R$ 是具有正测度的可测加法子群，则由 $H-H=H$ 及本定理立知 $H$ 包含原点的一个开区间；对任意 $x\in\mathbb R$，只需取充分大的正整数 $n$ 使 $x/n$ 落入该区间，将其自加 $n$ 次便得 $x\in H$，故必有 $H=\mathbb R$。

---
[[12 正测度集的区间高密度引理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[14 三分 Cantor 集|下一页]]
