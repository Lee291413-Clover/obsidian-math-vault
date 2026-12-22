---
tags:
- math
- 复分析
- 类型/定理
- 细讲
顺序: 172
出处: 复分析.docx
原稿段: 532–537
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## theorem

Hurwitz Theorem:analytic $f_{n}\mathop{\rightrightarrows}\limits^{\mathrm{locally}}f$ , $\forall f_{n}^{-1}(\{0\})=\varnothing$ ,then $f\equiv0$ or $f^{-1}(\{0\})=\varnothing$

这里 $D$ 是域。常数列 $f_n(z)=1/n$ 表明，处处非零的函数可以趋于恒零函数。

## 直观理解

如果极限函数 $f$ 在孤立点 $a$ 处为零，取一个小圆周把 $a$ 围住，其像曲线便会绕原点至少转一圈；而每个 $f_n$ 都无零点，对应的像曲线绕原点都是零圈。原稿的证明比较的正是这个整数绕数。

## proof

**Step 1**

assume $f\not\equiv0$ , $\exists f(a)=0$ ,let $f^{-1}(\{0\})\cap U_{2r}(a)=\varnothing$ , $\overline{U}_{2r}(a)\subset D$

> [!note]- Remark
> 由[[04 全纯函数列的局部一致极限|全纯函数列的局部一致极限]]知 $f$ 全纯，再由[[02 零点孤立与阶数|零点孤立与阶数]]可取小圆盘使其内除 $a$ 外不含其他零点。原稿中的空交集应是对去心圆盘而言，即 $f^{-1}(\{0\})\cap (U_{2r}(a)\setminus\{a\})=\varnothing$。

**Step 2**

$f_{n}\mathop{\rightrightarrows}\limits^{\mathrm{locally}}f\Rightarrow{f'}_{n}/f_{n}\mathop{\rightrightarrows}\limits^{\mathrm{locally}}{f'}/f$ on $\mathop{U}\limits^{\circ}{}_{2r}(a)$ , $f_{n}^{-1}(\{0\})=\varnothing$ , $\Rightarrow\int_{\partial U_{r}(a)}\frac{{f'}_{n}}{f_{n}}(\zeta)d\zeta=0$

> [!note]- Remark
> 记正向圆周 $|z-a|=r$ 为 $\gamma$。因 $\gamma$ 紧致且其上 $f$ 无零点，有 $m=\min_\gamma |f|>0$。由一致收敛性，当 $n$ 充分大时在 $\gamma$ 上 $|f_n|\ge m/2$，且 $f_n'\to f'$ 一致收敛，因此 $f_n'/f_n\to f'/f$ 在 $\gamma$ 上一致收敛。

**Step 3**

$$
\begin{aligned}&0=\mathop{\lim}\limits_{n\to\infty}\frac{1}{2\pi i}\int_{\partial U_{r}(a)}\frac{{f'}_{n}}{f_{n}}(\zeta)d\zeta\\&\quad =\frac{1}{2\pi i}\int_{\partial U_{r}(a)}\frac{{f'}}{f}(\zeta)d\zeta=\operatorname{ord}(f;a)\end{aligned}
$$

since $f(a)=0\Rightarrow \operatorname{ord}(f;a)\ge1$ ,contradiction

> [!note]- Remark
> 先由[[03 局部一致收敛与曲线积分换序|局部一致收敛与曲线积分换序]]交换极限与积分，再由[[24 辐角原理|辐角原理]]知右端恰为 $f$ 在 $a$ 处的零点重数，与左端的 $0$ 矛盾。

## 证明的直观思路

反设非常数极限函数 $f$ 存在孤立零点 $a$，选一个小圆盘使边界上不再有零点。因边界上 $|f|$ 有正下界，对数导数 $f_n'/f_n$ 在边界上一致收敛到 $f'/f$；最后由辐角原理对比圆盘内部的零点数，导出矛盾。

## 复盘

### 为什么不直接在零点处取极限

$f_n(a)\ne0$ 并不妨碍 $f_n(a)\to0$，真正刚性的是 $a$ 周围整条闭曲线上的取值所记录的绕数。这里将逐点问题转化为考察一条不含零点的圆周上，从而避开了分母趋于零的困难。

## 其它视角

> [!tip]- 另证 · 在边界比较函数本身
> 同样取 $m=\min_\gamma|f|>0$。当 $n$ 充分大时在 $\gamma$ 上有 $|f_n-f|<m\le|f|$，由 [[30 Rouché 定理与零点稳定性|Rouché 定理与零点稳定性]] 知 $f_n=f+(f_n-f)$ 与 $f$ 在圆盘内具有相同的零点重数之和，直接推出矛盾。这一证法还顺带说明：若 $f$ 在圆盘内有孤立的 $k$ 重零点，则充分靠后的 $f_n$ 在该圆盘内也恰有按重数计的 $k$ 个零点。

---
[[30 Rouché 定理与零点稳定性|上一页]]　·　[[复分析导读|复分析目录]]　·　[[32 单叶函数的局部一致极限|下一页]]
