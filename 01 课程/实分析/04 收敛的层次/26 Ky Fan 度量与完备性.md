---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 149
出处: 实分析.docx
原稿段: 713–726
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
原稿定位: ["第 723 段"]
---

## theorem

**Theorem:** Ky Fan度量的完备性

$d_{KF}(f,g)=\inf\{\varepsilon>0|\mu(|f-g|\ge\varepsilon)\le\varepsilon\}$ is complete

在几乎处处相等的可测函数等价类上，[[24 Ky Fan 距离与依测度收敛|Ky Fan 度量]]是完备的。一般测度空间按前页作有界截断。也就是说，即使事先没有候选极限，依测度柯西仍能确定一个可测函数作为极限。

## 直观理解

### 为什么不能直接取极限

仅知道序列是依测度柯西列，仍可能出现每一点都反复振荡的情形（如[[28 四个区分收敛方式的例子|四个区分收敛方式的例子]]的第四例）；反过来，即使已经找到逐点极限，在无限测度空间上也未必随之推出依测度收敛（如平移的区间指示函数）。证明需要同时解决“构造逐点极限”和“将收敛拉回度量”这两步。

## proof

**Step 1**

use强柯西子列 $\{x_{n_{k}}\}$

$$
\begin{aligned}&\sum\limits_{k=1}^{\infty}\inf\{\varepsilon>0|\mu(f_{n_{k}}-f_{n_{k+1}}|\ge\varepsilon)\le\varepsilon\}\\&\quad =\sum\limits_{k=1}^{\infty} d(f_{n_{k}},f_{n_{k+1}})\mathop{=}\limits^{\mathrm{def}}\sum\limits_{k=1}^{\infty} d_{k}<\infty\end{aligned}
$$

> [!note]- Remark
> 记 $u_k=f_{n_k}$。若采用截断距离 $\min(1,d_{KF})$，只要令每步距离小于 $2^{-k}$，便已进入不受截断影响的区域。此外，第一个测度表达式中 $f_{n_k}$ 左侧漏了一条绝对值竖线。

**Step 2**

use inf definition $\forall k$ , $\exists\varepsilon_{k}\in\{\varepsilon>0|\mu(|f_{n_{k}}-f_{n_{k+1}}|\ge\varepsilon)\le\varepsilon\}$ so that $\varepsilon_{k}\le d_{k}+2^{-k}$

$\sum\limits_{1}^{\infty}\varepsilon_{k}\le\sum\limits_{1}^{\infty} d_{k}+2^{-k}<\infty+1=\infty$ , $\mu(|f_{n_{k}}-f_{n_{k+1}}|\ge\varepsilon_{k})\mathop{=}\limits^{\mathrm{def}}\mu(E_{k})\le\varepsilon_{k}$

> [!note]- Remark
> 下确界 $d_k$ 未必可取，必须另选实际满足不等式的 $\varepsilon_k$。留下 $2^{-k}$ 余量，是为了保证
>
> $$
> \begin{aligned}&\sum_k\mu(E_k)\le\sum_k\varepsilon_k\le\sum_k d_k+\sum_k 2^{-k}\\&\quad =\sum_k d_k+1<\infty.\end{aligned}
> $$

**Step 3**

$\sum\limits_{1}^{\infty}\mu(E_{k})\le\sum\limits_{1}^{\infty}\varepsilon_{k}<\infty$ use Borel-Cantelli lemma $\Rightarrow$ a.e. $x\in\underline{\lim}(E_{k}^{C})$

means $|f_{n_{k}}-f_{n_{k+1}}|\le\varepsilon_{k}$ a.e. for sufficiently large k.

$\forall\delta>0$ , $|f_{n_{j}}-f_{n_{k}}|\le\sum\limits_{i=k}^{j-1}|f_{n_{i}}-f_{n_{i+1}}|\le\sum\limits_{i=k}^{j-1}\varepsilon_{i}\to0$ a.e. $\Rightarrow$ $f_{n_{k}}\mathop{\to}\limits^{\mathrm{point}}f$

> [!note]- Remark
> 这里的 sufficiently large k 可以随 $x$ 改变。由[[25 Borel–Cantelli 引理|Borel–Cantelli 引理]]，$x\notin\limsup_k E_k$ 时，$u_k(x)$ 终将满足所有步长估计。实数或复数完备，因此有极限，在 $\limsup_k E_k$ 上补零即可。

**Step 4**

for sufficiently large m, $\forall\delta>0$ , $\sum\limits_{i=m}^{\infty}\varepsilon_{i}<\delta$ ,then $\mu(\bigcup\limits_{k=m}^{\infty} E_{k})\le\sum\limits_{k=m}^{\infty}\mu(E_{k})\le\sum\limits_{k=m}^{\infty}\varepsilon_{k}<\delta$

when $x\notin\bigcup\limits_{k=m}^{\infty} E_{k}$ , $k\ge m$ ,then $|f_{n_{k}}-f|=\mathop{\lim}\limits_{p\to\infty}|f_{n_{k}}-f_{p}|\le\sum\limits_{i=k}^{\infty}\varepsilon_{i}<\delta$

thus 

$$
\begin{aligned}&\mu(|f_{n_{k}}-f|\ge\delta)\le\mu(\bigcup\limits_{k=m}^{\infty} E_{k})<\delta\\&\quad \Rightarrow d(f_{n_{k}},f)=\inf\mu(|f_{n_{k}}-f|\ge\delta)\le\delta\end{aligned}
$$

> [!note]- Remark
> 先给定 $\delta$，再选取 $m$。这里令 $p\to\infty$ 时只能沿已抽出的子列取极限，故 $f_p$ 应读作 $f_{n_p}$。最后一步中，$d_{KF}$ 取下确界的对象是所有合格的阈值：既然已有 $\mu(|u_k-f|\ge\delta)<\delta$，便直接推出 $d_{KF}(u_k,f)\le\delta$。

**Step 5**

$f_{n_{k}}\mathop{\to}\limits^{d}f$ ,as $n_{k},n>N$ 

$$
d(f_{n},f)\le d(f_{n_{k}},f_{n})+d(f_{n_{k}},f)<\frac{\varepsilon}{2}+\frac{\varepsilon}{2}=\varepsilon
$$

## 证明的直观思路

先抽出一条[[强柯西子列]]，使每一步同时控制相邻增量的高度和例外集的测度。高度之和收敛，保证在例外集之外可以逐点加出极限；测度之和收敛，则允许将整条尾部的例外集一并删去，从而在余下区域上得到对整段尾部一致的误差界。

## 复盘

柯西条件只比较两项，尚无可用于取极限的候选函数。先让相邻误差的高度与超标测度都可求和，便能在例外集之外逐点构造极限。最后由整个序列的柯西性消除抽取子列带来的限制。

## 补充

### 一个可复用的极大值估计

仍记 $s_m=\sum_{i\ge m}\varepsilon_i$，同一估计还说明

$$
\mu\!\left(\sup_{j\ge m}|u_j-f|>s_m\right)\le s_m.
$$

这比对每个 $j$ 分别估计强得多：即便无穷多项各自只在很小的例外集上超标，这些小集合的并集通常也可能很大；而此处整条尾部被统一约束在同一块测度不超过 $s_m$ 的例外集内。

## 推广

### 这个证明实际上得到了更强的结论

记 $B_m=\bigcup_{k=m}^\infty E_k$，删去 $B_m$ 后，误差上界 $s_k=\sum_{i\ge k}\varepsilon_i$ 与点 $x$ 无关，因此抽出的子列实际上[[00 依测度收敛与几乎一致收敛|几乎一致收敛]]到 $f$。证明中两处用到了级数收敛——一处控制例外集测度之和，一处控制函数值增量之和——两处其实可选用不同的收敛级数。与[[07 L1 空间的完备性|L1 空间的完备性]]相比，那里只需将全部增量收进同一个可积控制函数中即可。

---
[[25 Ky Fan 距离与依测度收敛的等价性|上一页]]　·　[[实分析导读|实分析目录]]　·　[[27 依测度收敛的积分度量与 Ky Fan 度量|下一页]]
