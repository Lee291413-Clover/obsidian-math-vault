---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 241
出处: 实分析.docx
原稿段: 1138–1150
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

**Theorem:**  $f\in L_{\mathrm{loc}}^{1}\Rightarrow$ 

$$
\begin{aligned}&\mathop{\lim}\limits_{r\to0}A_{r}f(x)=f(x)\\&\quad \iff\mathop{\lim}\limits_{r\to0}\frac{1}{m(B(r,x))}\int_{B(r,x)}[f(y)-f(x)]dy=0\end{aligned}
$$

a.e.

## 直观理解

对 $f\in L^1_{\mathrm{loc}}(\mathbb R^n)$，几乎处处有 $\lim_{r\downarrow0}A_rf(x)=f(x)$。连续函数的情形只需利用邻域内振幅小即可直接看出；一般的 $L^1$ 函数虽可用连续函数在 $L^1$ 范数下逼近，但真正的难点在于如何把这种整体积分误差转化为对每个点上**所有小半径同时成立**的逐点平均误差控制。

## proof

**Step 1**

$N\in\mathbb{N}$ , $A_{r}f(x)\to f$ a.e.with $|x|\le N$

as $|x|\le N$ , $r\le1$ , $A_{r}f(x)$ depend only on $f(y)$ for $|y|\le N+1$

replacing $f$ with $f\chi_{B(N+1,0)}$ , so we can assume $f\in L^{1}$

> [!note]- Remark
> 当 $|x|\le N$ 且 $r\le 1$ 时，球 $B(x,r)$ 完全包含于 $B(0,N+1)$ 内，因此 $A_rf(x)$ 只依赖 $f$ 在 $B(0,N+1)$ 上的取值，可将 $f$ 截断为 $f\chi_{B(N+1,0)}\in L^1$。对每个 $N\in\mathbb{N}$ 证完后，将对应的可数个零测例外集取并，便得全空间上的结论。

**Step 2**

given $\varepsilon>0$ ,构造 $g$ (简单函数连续化),such that $\int|g-f|<\varepsilon$

for $g$ is continuous, $\forall x\in\mathbb{R}^{n}$ , $\delta>0$ , $\exists r>0$ such that $|g(y)-g(x)|<\delta$ whenever $|y-x|<r$

hence 

$$
\begin{aligned}&|A_{r}g(x)-g(x)|\\&\quad =\frac{1}{m(B(r,x))}|\int_{B(r,x)}(g(y)-g(x))dy|<\delta\end{aligned}
$$

therefore $A_{r}g(x)\to g(x)$ as $r\to0$ for $\forall x$

> [!note]- Remark
> 由[[19 矩形阶梯函数与紧支集连续函数的稠密性|矩形阶梯函数与紧支集连续函数的稠密性]]，可取紧支集连续函数 $g$ 使 $\|f-g\|_1<\varepsilon$。由 $g$ 的连续性，$|A_rg(x)-g(x)|$ 不超过球 $B(r,x)$ 上 $|g(y)-g(x)|$ 的上确界，因此对每一个 $x\in\mathbb R^n$ 都有 $A_rg(x)\to g(x)$。

**Step 3**

let $E_{\alpha}=\{x:\mathop{\lim}\limits_{r\to0}\sup|A_{r}g(x)-f(x)|>\alpha\}$ , $F_{\alpha}=\{x:|f-g|(x)>\alpha\}$

$$
\begin{aligned}&\mathop{\lim}\limits_{r\to0}\sup|A_{r}g(x)-f(x)|\\&\quad =\mathop{\lim}\limits_{r\to0}\sup|A_{r}(f-g)(x)+(A_{r}g-g)(x)+(g-f)(x)|\\&\quad \le H(f-g)(x)+0+|f-g|(x)\end{aligned}
$$

hence $E_{\alpha}\subset F_{\alpha/2}\cup\{x:H(f-g)(x)>\frac{\alpha}{2}\}$

> [!note]- Remark
> 原稿定义坏集 $E_\alpha$ 时把球平均里的 $f$ 误写成了 $g$，应改为 $A_rf(x)$，这样左端集合才不依赖于逼近函数 $g$ 的选取。由于 $r\mapsto A_rf(x)$ 连续，计算 $r\downarrow 0$ 的上极限时可只遍历有理半径，从而 $Df$ 是可测函数，且满足
>
> $$
> \begin{aligned}&Df(x):=\limsup_{r\downarrow0}|A_rf(x)-f(x)|\\&\quad \le H(f-g)(x)+|g(x)-f(x)|.\end{aligned}
> $$

**Step 4**

$\frac{\alpha}{2}m(F_{\alpha/2})\le\int_{F_{\alpha/2}}|f-g|<\varepsilon$ ,so $m(E_{\alpha})\le\frac{2\varepsilon}{\alpha}+\frac{2C\varepsilon}{\alpha}\to0$

> [!note]- Remark
> 固定 $\alpha>0$，若 $Df(x)>\alpha$，则右端两项中至少有一项大于 $\alpha/2$。对 $H(f-g)$ 用[[04 Hardy–Littlewood 极大不等式|Hardy–Littlewood 极大不等式]]，对 $|f-g|$ 用[[05 Markov 不等式|Markov 不等式]]，即得
>
> $$
> m(Df>\alpha)\le\frac{2(3^n+1)}{\alpha}\|f-g\|_1<\frac{2(3^n+1)}{\alpha}\varepsilon.
> $$

**Step 5**

thus $m(E_{\alpha})=0$ for $\forall\alpha>0$ , $\mathop{\lim}\limits_{r\to0}A_{r}f(x)=f(x)$ for $\forall x\notin\bigcup\limits_{1}^{\infty} E_{1/n}$

> [!note]- Remark
> 这里可以令 $\varepsilon\downarrow 0$ 推出 $m(E_\alpha)=0$，关键在于集合 $E_\alpha=\{Df>\alpha\}$ 只依赖 $f$ 与 $\alpha$，不随逼近函数 $g$ 变化；因此让 $g$ 随 $\varepsilon$ 任意逼近 $f$ 时，左端始终是同一个集合的测度。最后取 $\alpha=1/n$ 并对 $n\in\mathbb{N}$ 取可数并，即得几乎处处收敛。

## 证明的直观思路

先通过截断将局部可积函数化归为全局 $L^1$ 函数，再把 $f$ 拆成连续逼近 $g$ 与 $L^1$ 范数很小的余项 $f-g$。连续部分 $g$ 的球平均逐点收敛到 $g(x)$；余项则在误差上界中产生两项——球平均项 $H(f-g)(x)$ 与逐点差项 $|f(x)-g(x)|$，分别用极大不等式与 Markov 不等式控制其超水平集的测度。

## 复盘

这是[[稠密子集逼近法]]中较具代表性的一类情形：连续逼近本身只能保证积分误差小，无法直接控制所有半径上的球平均，正是极大不等式补上了从 $L^1$ 逼近到几乎处处收敛的关键一环。下一页将把绝对值移入积分内部，得到更强的 Lebesgue 点结论。

如果只对单个固定半径 $r$ 估计 $\|A_r(f-g)\|_1$，不同半径对应的例外集各不相同，不可数并起来未必仍小；而极大函数 $H(f-g)$ 把所有半径上的偏差统一纳入同一个超水平集，恰好匹配 $\limsup_{r\downarrow0}$ 的需求。

## 高阶/现代视角

### 极大不等式为什么能传递逐点收敛

只知道平均算子 $A_r$ 各自有界，很难比较无穷多个半径。若把目标先改成“当半径足够小时，任意两次平均相差很小”，就能在还不知道极限值时先证明极限存在。

对 $f\in L^1(\mathbb R^d)$，定义
$$
\omega_f(x)=\lim_{\delta\downarrow0}\sup_{0<r,s<\delta}
|A_rf(x)-A_sf(x)|.
$$
由[[02 球平均关于球心与半径的联合连续性|球平均关于半径的连续性]]，只取正有理半径也可得到同一上确界，所以 $\omega_f$ 可测。若 $g\in C_c$，则 $\omega_g=0$。对任意 $r,s$，余项的两次平均都不超过 $H(f-g)$，从而
$$
\omega_f\le 2H(f-g),\qquad
m\{\omega_f>\varepsilon\}\le\frac{2C}{\varepsilon}\|f-g\|_1.
$$
取 $g$ 逐渐逼近 $f$，便知 $\omega_f=0$ 几乎处处。由 Cauchy 判据，极限存在。最后由[[21 L1 空间中平移的连续性|平移连续性]]知 $\|A_rf-f\|_1\to0$，沿一列半径再抽取几乎处处收敛的子列，就能确定已经存在的极限正是 $f$。

这样，极大不等式负责全体半径下的极限存在性，范数收敛只负责辨认极限。若别的问题中更容易证明两次近似彼此接近，也可以先研究振幅。

## 可提炼出的技术和思想

归一化球核构成[[近似恒等与质量集中|近似恒等]]，所以对 $L^1$ 函数可先得到范数收敛。可是抽取一次子列只能处理某列半径。要使半径任意趋零，须在估计余项时先对**所有**半径取上确界，再估计超标集的测度。这正是极大不等式多做的一步。

---
[[05 非中心 Hardy–Littlewood 极大函数与弱型估计|上一页]]　·　[[实分析导读|实分析目录]]　·　[[07 Lebesgue 点|下一页]]
