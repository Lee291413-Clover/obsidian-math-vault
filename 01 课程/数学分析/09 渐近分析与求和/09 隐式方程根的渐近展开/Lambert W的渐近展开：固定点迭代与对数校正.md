---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 方法/渐近分析
  - 细讲
aliases:
  - Lambert W的渐近展开
  - x e^x=n的正根渐近
  - "24 Lambert W的渐近展开：固定点迭代与对数校正"
  - "31 Lambert W的渐近展开：固定点迭代与对数校正"
理论块: 渐近分析理论
理论代码: A
块内顺序: 31
块内总数: 45
知识大类: "渐近分析与求和"
大类序号: 9
专题: "隐式方程根的渐近展开"
专题序号: 9
专题内顺序: 1
专题内总数: 7
顺序: 413
---

## theorem

设 $x_n>0$ 为超越方程

$$
x_n e^{x_n}=n,\qquad n=1,2,\dots \tag{1}
$$

的唯一正实根（即 Lambert $W$ 函数值 $W(n)$）。记 $L:=\ln n$，则当 $n\to\infty$ 时成立渐近展开：

$$
x_n=L-\ln L+\frac{\ln L}{L}+O\!\left(\frac{(\ln L)^2}{L^2}\right). \tag{2}
$$

其中主项为 $\ln n$，首层负对数修正为 $-\ln\ln n$，下一阶正修正为 $\frac{\ln\ln n}{\ln n}$。

## 直观理解

对 $x_n e^{x_n}=n$ 两边取对数，立刻得到自洽固定点方程 $x_n=L-\ln x_n$。如果先粗略忽略小量 $\ln x_n$，得到零阶近似 $x_n\approx L$；代回右边一次得到 $x_n\approx L-\ln L$。这一步已经抓住了发散的主体，但误差有多大？

把 $x_n\approx L-\ln L$ 再代回 $\ln x_n$ 时，由于 $\ln(L-\ln L)=\ln L+\ln(1-\frac{\ln L}{L})\approx\ln L-\frac{\ln L}{L}$，这个负的相对修正经过外层的负号 $-\ln x_n$ 翻转后，恰好变成一个**正的** $\frac{\ln L}{L}$！在渐近分析中，对数函数把乘法压缩成加法，使我们可以用“粗夹逼确立相对小量 + 对数线性化”精准剥离出一层又一层的 $\ln L/L$ 修正。

## proof

**Step 1**　利用单调性建立粗夹逼与零阶对数渐近

对 $n>e$，有 $L=\ln n>1$，从而

$$
L e^L=L n>n=x_n e^{x_n}.
$$

因函数 $t\mapsto t e^t$ 在 $(0,\infty)$ 上导数为 $(t+1)e^t>0$，故严格单调递增，由此得 $x_n<L$。将 $x_n<L$ 代入固定点关系 $x_n=L-\ln x_n$，立刻得到下界：

$$
x_n=L-\ln x_n>L-\ln L. \tag{3}
$$

于是 $L-\ln L<x_n<L$（当 $L>e$ 时下界为正）。两边同取对数并利用 $\ln(L-\ln L)=\ln L+\ln\left(1-\frac{\ln L}{L}\right)=\ln L+O\!\left(\frac{\ln L}{L}\right)$，由夹逼得

$$
\ln x_n=\ln L+O\!\left(\frac{\ln L}{L}\right). \tag{4}
$$

> [!note]- Remark
> 这一步看似只给了 $\ln x_n=\ln L+o(1)$ 的粗估计，却足以保证下一步中的相对误差比值 $u=\frac{\ln x_n}{L}$ 严格趋于零，从而使 $\ln(1-u)$ 的 Taylor 线性化完全合法。

**Step 2**　引入相对小量 $u$ 并对固定点方程线性化

令

$$
u:=\frac{\ln x_n}{L}.
$$

由 $(4)$ 式知 $\ln x_n\sim\ln L$，故 $u=\frac{\ln L}{L}+O\!\left(\frac{\ln L}{L^2}\right)\to 0$，且 $u^2=O\!\left(\frac{(\ln L)^2}{L^2}\right)$。将固定点方程写作 $x_n=L(1-u)$，两边取对数并展开 $\ln(1-u)=-u+O(u^2)$：

$$
\ln x_n=\ln L+\ln(1-u)=\ln L-u+O(u^2)=\ln L-\frac{\ln x_n}{L}+O\!\left(\frac{(\ln L)^2}{L^2}\right).
$$

> [!note]- Remark
> 这里没有盲目套用固定点迭代序列收敛定理，而是直接把未知量 $\ln x_n$ 留在方程两端作渐近自洽求解，一步就锁定了 $O\bigl((\ln L)^2/L^2\bigr)$ 级别的误差控制。

**Step 3**　解出 $\ln x_n$ 的二阶展开并回代 $x_n$

将上式右端的 $-\frac{\ln x_n}{L}$ 移至左端：

$$
\left(1+\frac{1}{L}\right)\ln x_n=\ln L+O\!\left(\frac{(\ln L)^2}{L^2}\right).
$$

两边同乘 $\left(1+\frac{1}{L}\right)^{-1}=1-\frac{1}{L}+O\!\left(\frac{1}{L^2}\right)$，得

$$
\ln x_n=\left(1-\frac{1}{L}+O\!\left(\frac{1}{L^2}\right)\right)\ln L+O\!\left(\frac{(\ln L)^2}{L^2}\right)=\ln L-\frac{\ln L}{L}+O\!\left(\frac{(\ln L)^2}{L^2}\right).
$$

将其代回固定点关系 $x_n=L-\ln x_n$，即得

$$
x_n=L-\ln L+\frac{\ln L}{L}+O\!\left(\frac{(\ln L)^2}{L^2}\right),
$$

证毕 $(2)$ 式。

> [!note]- Remark
> 注意 $\frac{\ln L}{L}$ 是正项，且其量级严格大于余项 $O\bigl((\ln L)^2/L^2\bigr)$（二者之比为 $O(\ln L/L)\to 0$）。因此较粗的写法 $x_n=L-\ln L+o(1)$ 虽然依然正确，却把具有明确符号和领头系数的 $\frac{\ln\ln n}{\ln n}$ 吞进了 $o(1)$ 中。

## 证明的直观思路

整个证明采用“单调夹逼定阶 + 隐式对数线性化”的策略。先利用 $t e^t$ 递增得到粗糙但绝对可靠的区间 $L-\ln L<x_n<L$，由此确认 $u=\ln x_n/L$ 是趋零小量；随后把 $x_n=L(1-u)$ 代入对数并展开到一阶，把超越方程转化为关于 $\ln x_n$ 的线性渐近方程，解出后回代即自动弹出正修正 $\frac{\ln L}{L}$ 与二次误差界。

## 复盘

- **先确定余项的大小。** 第一步的夹逼用来证明 $u\to 0$ 且确定 $u=O(\ln L/L)$，从而控制住 $\ln(1-u)$ 展开的平方余项 $O(u^2)$。
- **自洽求解优于机械迭代**：固定点映射 $T(x)=L-\ln x$ 的导数 $T'(x)=-1/x\approx -1/L$ 确实是局部压缩，但直接对 $\ln x_n$ 移项求解 $(1+1/L)^{-1}$ 更简洁，无需验证压缩映射不动点收敛速率。
- **第三项的符号与主导性**：$\frac{\ln L}{L}>0$ 表明 $L-\ln L$ 总是从下方逼近 $x_n$，且偏差以 $\frac{\ln L}{L}$ 的速度缓慢趋零。

## 补充

与正无穷处的对数迭代不同，实主支左端要先开平方，再用[[Lagrange 反演公式与分数幂展开|Lagrange 反演]]逐项确定系数。

### 继续迭代提取更高阶的渐近项

若将 $\ln x_n=\ln L-\frac{\ln L}{L}+O\bigl((\ln L)^2/L^2\bigr)$ 进一步精细化，把 $\ln(1-u)=-u-\frac{u^2}{2}+O(u^3)$ 展开到二阶并代入 $u=\frac{\ln L}{L}-\frac{\ln L}{L^2}+O\bigl((\ln L)^2/L^3\bigr)$，可继续导出下一阶展开：

$$
x_n=L-\ln L+\frac{\ln L}{L}+\frac{(\ln L)^2-2\ln L}{2L^2}+O\!\left(\frac{(\ln L)^3}{L^3}\right).
$$

一般地，Lambert $W$ 函数在无穷远处具有关于 $\frac{\ln L}{L}$ 与 $\frac{1}{L}$ 的完整双参数渐近级数（de Bruijn 展开）。

### 参数尺度变化与一般超越方程 $x e^{ax}=n$

对于一般方程 $y e^{ay}=M$（$a>0$，$M\to+\infty$），只需令 $x=ay$、$n=aM$，即化归为标准形式 $x e^x=n$。因此

$$
y=\frac{1}{a}\left[\ln(aM)-\ln\ln(aM)+\frac{\ln\ln(aM)}{\ln(aM)}+O\!\left(\frac{(\ln\ln M)^2}{(\ln M)^2}\right)\right].
$$

系数 $a$ 首先缩放整体尺度，其次以 $\ln a$ 的形式进入对数内部，并不改变主导渐近结构。

## 可提炼出的技术和思想

- [[指数截断的积分：欧拉常数与指数积分余项]]：同样通过提取主导项与对数修正来刻画大参数渐近行为。

## 应用和例子

**练习**

设 $y_n>0$ 满足 $y_n^2 e^{y_n}=n$（$n\ge 1$），求 $y_n$ 直到 $o(1)$ 阶（或 $O\bigl(\frac{\ln\ln n}{\ln n}\bigr)$ 阶）的渐近展开。

> [!question]- 提示
> 两边同时开平方并除以 $2$，将 $y_n^2 e^{y_n}=n$ 变形为 $\frac{y_n}{2} e^{y_n/2}=\frac{\sqrt{n}}{2}$，直接化归为本节标准方程 $x e^x=M$。

> [!tip]- 答案
> 令 $x_n=\frac{y_n}{2}$、$M=\frac{\sqrt{n}}{2}$，则方程化为 $x_n e^{x_n}=M$。记 $L_M=\ln M=\frac{1}{2}\ln n-\ln 2$。由 $(2)$ 式得
> 
> $$
> x_n=L_M-\ln L_M+\frac{\ln L_M}{L_M}+O\!\left(\frac{(\ln L_M)^2}{L_M^2}\right).
> $$
> 
> 注意 $\ln L_M=\ln\left(\frac{1}{2}\ln n-\ln 2\right)=\ln\ln n-\ln 2+O\!\left(\frac{1}{\ln n}\right)$，回代 $y_n=2x_n$ 得
> 
> $$
> y_n=\ln n-2\ln\ln n+O\!\left(\frac{\ln\ln n}{\ln n}\right).
> $$
> 
> （保留常数项时精确到 $o(1)$ 为 $\ln n-2\ln\ln n+O\bigl(\frac{\ln\ln n}{\ln n}\bigr)$，其中常数 $-2\ln 2+2\ln 2=0$ 恰好相互抵消！）

> [[00 渐近分析与求和总览|09 · 渐近分析与求和]]　›　[[00 渐近分析与求和总览#09 · 隐式方程根的渐近展开|隐式方程根的渐近展开]]　·　专题内顺序 **01 / 07**

---
[[数学分析导读|数学分析导读]]　·　[[Lagrange 反演公式与分数幂展开|下一页]]
