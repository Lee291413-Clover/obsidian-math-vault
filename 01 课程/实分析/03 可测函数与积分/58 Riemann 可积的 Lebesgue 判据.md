---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 122
出处: 实分析.docx
原稿段: 629–654
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
原稿定位: ["原稿第 648 段"]
---

## theorem

**Theorem(R-L Criterion for Riemann Integrability):** bounded $f:[a,b]\to\mathbb{R}$ ,partition $P$

def upper envelope of $f$ at $x$ : $H(x):=\mathop{\lim}\limits_{\delta\to0}\mathop{\sup}\limits_{|y-x|\le\delta}f(y)$

def lower envelope of $f$ at $x$ : $h(x):=\mathop{\lim}\limits_{\delta\to0}\mathop{\inf}\limits_{|y-x|\le\delta}f(y)$

then the following hold:

(1) $H(x)=h(x)$ iff $f$ is continuous at $x$

(2) $H$ and $h$ are L-measurable

$\int_{[a,b]} H=\overline{I_{a}^{b}}:=\inf_{P}S_{P}f$ ,where $G_{P}:=\sum_{1}^{n} M_{j}\chi_{(t_{j-1},t_{j}]}$ , $S_{P}f:=\int G_{P}dm$

$\int_{[a,b]} h=\underline{I_{a}^{b}}:=\sup_{P}s_{P}f$ ,where $g_{P}:=\sum_{1}^{n} m_{j}\chi_{(t_{j-1},t_{j}]}$ , $s_{P}f:=\int g_{P}dm$

(3) $f$ is R-measurable iff $E:=\{x\in[a,b]:f\,is\,\mathrm{discontinuous}\,at\,x\}$ , $m(E)=0$

then $\int_{a}^{b} f\,dx=\int_{[a,b]} f\,dm$

原稿里 R-measurable 指 Riemann 可积。记 $D_f=E$ 为不连续点集，$m$ 为 Lebesgue 测度。

## 直观理解

函数在某点发生跳跃时，包含该点的小区间上的上下确界就会拉开距离；但这种局部跳跃究竟会不会破坏 Riemann 可积性，取决于它所占据的集合有多大。Lebesgue 判据把“能否通过加密分割把总误差压到任意小”精准转化成了“不可消除的局部振荡集中在哪里”。

### 这个判据的核心等式

记[[56 局部上下包络与 Darboux 和|局部上下包络与 Darboux 和]]中定义的局部上下包络为 $H,h$。这里的关键是建立关键恒等式

$$
\overline I_a^b(f)-\underline I_a^b(f)=\int_{[a,b]}(H-h)\,dm.
$$

等式左端是对全体分割取 Darboux 上下和之差的下确界，右端则是局部振幅 $H-h$ 的 Lebesgue 积分。由于 $H-h\ge 0$，右端为零当且仅当 $H=h$ 几乎处处成立，也就是 $f$ 几乎处处连续。

## proof

**Step 1**

Prat(1) ‘ $\Rightarrow$ ’:suppose $H(x)=h(x)=c$ , $\forall\varepsilon>0\exists\delta>0$ such that

$$
c-\varepsilon<\mathop{\inf}\limits_{|y-x|\le\delta}f(y)\le\mathop{\sup}\limits_{|y-x|\le\delta}f(y)<c+\varepsilon
$$

thus $|f(y)-c|<\varepsilon$ whenever $|y-x|\le\delta$ , $\Rightarrow f$ is continuous at $x$ , $f(x)=c$

> [!note]- Remark
> 特别取 $y=x$，便知对一切 $\varepsilon>0$ 都有 $|f(x)-c|<\varepsilon$，因而必有 $c=f(x)$。

**Step 2**

‘ $\Leftarrow$ ’:suppose $f$ is continuous, $\forall\varepsilon>0\forall x,y\exists\delta>0$ such that $|f(y)-f(x)|<\varepsilon$

when $|y-x|\le\delta$ ,then 

$$
f(x)-\varepsilon\le\mathop{\inf}\limits_{|y-x|\le\delta}f(y)\le\mathop{\sup}\limits_{|y-x|\le\delta}f(y)\le f(x)+\varepsilon
$$

thus $H(x)=h(x)=f(x)$

> [!note]- Remark
> 此处 $x$ 是预先固定的，量词次序应写作 $\forall\varepsilon>0\ \exists\delta>0\ \forall y$（原稿把 $\forall y$ 写到了 $\exists\delta$ 之前）；若 $\delta$ 依赖 $y$，就无法同时控制整个 $\delta$-邻域内的函数值。

**Step 3**

Part(2):take $\{P_{k}\}$ of $[a,b]$ ,where $P_{k+1}$ refines $P_{k}$ ,the mesh of $P_{k}\to0$ as $k\to\infty$

$G_{P_{k}}:=\sum\limits_{j} M_{k,j}\chi_{(t_{k,j-1},t_{k,j}]}$ , $M_{k,j}:=\sup_{(t_{k,j-1},t_{k,j}]}f$

$g_{P_{k}}:=\sum\limits_{j} m_{k,j}\chi_{(t_{k,j-1},t_{k,j}]}$ , $m_{k,j}:=\inf_{(t_{k,j-1},t_{k,j}]}f$

> [!note]- Remark
> 例如可取逐次二等分分割。mesh 指分割中各小区间长度的最大值，记作 $\eta_k$。前面在半开区间上取确界，关于闭区间取确界的常见约定及两者为何等价，见[[56 局部上下包络与 Darboux 和|局部上下包络与 Darboux 和]]。

**Step 4**

obviously $G_{P_{k}}\searrow H$ a.e., $g_{P_{k}}\nearrow h$ a.e.

since $G_{P_{k}}$ and $g_{P_{k}}$ are measurable,then $\lim G_{P_{k}}$ a.e.and $\lim g_{P_{k}}$ a.e.are measurable

> [!note]- Remark
> 记 $I_\delta(x)=[x-\delta,x+\delta]\cap[a,b]$，$G_k=G_{P_k}$，$g_k=g_{P_k}$。删去所有分割 $\{P_k\}$ 的全部端点组成的可数集后，对余下的任一点 $x$，包含 $x$ 的小区间 $J_k$ 既含 $x$ 的一个足够小的闭邻域，又整个落在 $I_{\eta_k}(x)$ 之中，从而有夹逼
>
> $$
> \begin{aligned}&H(x)\le G_k(x)\le\sup_{I_{\eta_k}(x)}f,\\&\quad \qquad \inf_{I_{\eta_k}(x)}f\le g_k(x)\le h(x).\end{aligned}
> $$
>
> 因分割逐次加细且 $\eta_k\to 0$，便得 $G_k\downarrow H$、$g_k\uparrow h$ 几乎处处成立。每一项都是可测阶梯函数，结合 Lebesgue 测度的完备性即知 $H,h$ 均可测。

**Step 5**

$$
\int H\,dm\mathop{=}\limits^{\mathrm{DCT}}\lim\int G_{P_{k}}dm=\lim S_{P_{k}}f=\overline{I_{a}^{b}}(f)
$$

$$
\int h\,dm\mathop{=}\limits^{\mathrm{MCT}}\lim\int g_{P_{k}}dm=\lim s_{P_{k}}f=\underline{I_{a}^{b}}(f)
$$

> [!note]- Remark
> 取常数 $M$ 使 $|f|\le M$。常函数 $M$ 在有限区间 $[a,b]$ 上可积，且 $|G_k|,|g_k|\le M$，故两式其实都可直接套用[[49 控制收敛定理|控制收敛定理]]。若直接对下包络使用[[27 单调收敛定理|单调收敛定理]]，且 $f$ 可取负值，只需先给 $g_k$ 统一加上 $M$ 使之非负，取极限后再消去有限项 $M(b-a)$，同样得到 $\int h\,dm=\lim_k s_{P_k}f$。
>
> **补出最优性（为何这一列分割的极限就等于上下积分）。** 对任意分割 $P$，在其有限个分点之外同样有夹逼 $G_P\ge H$ 与 $g_P\le h$，于是
>
> $$
> \begin{aligned}&\int H\le\inf_P S_P f\le\lim_k S_{P_k}f\\&\quad =\int H,\quad\int h\ge\sup_P s_P f\ge\lim_k s_{P_k}f=\int h.\end{aligned}
> $$
>
> 两端夹逼即证 $\int H=\overline{I_a^b}(f)$ 且 $\int h=\underline{I_a^b}(f)$。

**Step 6**

Part(3): $f$ is R-measurable 

$$
\begin{aligned}&\iff\overline{I_{a}^{b}}(f)=\underline{I_{a}^{b}}(f)\\&\quad \iff\int(H-h)dm=0\iff H=h\end{aligned}
$$

a.e.

$f$ is R-measurable $\Rightarrow H=h=f$ a.e. $\Rightarrow\int_{a}^{b} f\,dx=\overline{I_{a}^{b}}(f)=\int H\,dm=\int_{[a,b]} f\,dm$

> [!note]- Remark
> 因 $H-h\ge 0$，由[[30 非负函数积分为零的判别|非负函数积分为零的判别]]可知 $\int(H-h)\,dm=0\iff H=h$ a.e.。当 $m(E)=0$ 时，夹逼 $h\le f\le H$ 说明 $f$ 在零测集 $E$ 之外与可测函数 $H$ 相等，借由 Lebesgue 测度的完备性便推出 $f$ 本身 Lebesgue 可测。

## 证明的直观思路

同一个函数的间断点可以稠密，因此不能靠数间断点来判断可积性。上下和之差量化了局部振幅在全区间上累积的效果，正好能区分稠密性和测度大小。

第一步逐点证明 $H(x)=h(x)$ 等价于 $f$ 在 $x$ 处连续；第二步选取一列不断加细且网格直径趋零的分割，将对应的上下和写成阶梯函数 $G_{P_k},g_{P_k}$ 的积分；第三步证明这两列阶梯函数几乎处处单调收敛于 $H,h$，借由积分收敛定理交换极限与积分，并确认它们的极限恰好等于对一切分割取极值得到的上下积分。

## 复盘

这里之所以出现“几乎处处”，根源在于分割端点：若 $x$ 恰好是某个小区间 $(t_{k,j-1},t_{k,j}]$ 的右端点，该区间落在 $x$ 的左侧，可能完全捕捉不到 $x$ 右侧的振荡。选定可数列分割 $\{P_k\}$ 后，全部端点之和仍是可数集（从而零测），可以一次性略去；但若试图同时略去所有可能分割的分点，整个区间都会被删光，这就是为什么要通过一列分割来过渡。

## 补充

### 两个只在有理点上可能非零的函数

Dirichlet 函数 $\mathbf1_{\mathbb Q\cap[0,1]}$ 几乎处处等于零，Lebesgue 积分为零，但处处不连续，因而非 Riemann 可积。若改作 Thomae 函数——在最简分数 $p/q$ 处取 $1/q$、在无理点处取零——则对任意 $\varepsilon>0$，高于 $\varepsilon$ 的点只有有限个，故它在一切无理点都连续，不连续点集恰为可数集 $\mathbb Q\cap[0,1]$，从而 Riemann 可积且积分仍为零。这说明在零测集上改值不会影响 Lebesgue 可积性，却完全可能改变 Riemann 可积性。

## 其它视角

### 振荡集与有限覆盖

设 $|f|\le M$，记 $K_\eta=\{x:\omega_f(x)\ge\eta\}$。由[[56 局部上下包络与 Darboux 和|振荡的上半连续性]]，$K_\eta$ 在 $[a,b]$ 内紧。若不连续点集为零测集，用总长小于 $\varepsilon$ 的开区间覆盖 $K_\eta$。其余每点都有一个相对开邻域，函数在其中的振幅小于 $\eta$。取这两类开集构成的覆盖的 Lebesgue 数，选网格小于它的分割 $P$。每个小区间或位于第一类开集内，或振幅小于 $\eta$，故
$$
U(f,P)-L(f,P)\le2M\varepsilon+\eta(b-a).
$$
反之，选取上下和差小于 $\eta\varepsilon$ 的分割，所有内部与 $K_\eta$ 相交的小区间的振幅至少为 $\eta$，它们的总长便小于 $\varepsilon$。再加上有限个分点，得 $m(K_\eta)=0$。取 $\eta=1/n$ 并作可数并，即得不连续点集为零测集。

## 可提炼出的技术和思想

[[上下包络与单侧逼近]]把“不连续”转成了一个非负量严格大于零。若振幅为 $\omega$，只须逐个证明 $\{\omega\ge1/k\}$ 零测，便可合并成 $\{\omega>0\}$ 零测。对每个固定的 $k$，总振荡误差就能控制这部分区间的总长度。

## 应用和例子

### Riemann 可积函数未必 Borel 可测

取三分 Cantor 集 $C$ 中的一个[[18 单调映射与可测性的陷阱|非 Borel 子集]] $B$。在 $C$ 外的每一点，$\mathbf1_B$ 都在某个邻域内恒为零，因为 $C$ 闭。因此它的不连续点全在零测集 $C$ 内，按判据可知 $\mathbf1_B$ 在 $[0,1]$ 上 Riemann 可积。但 $\{\mathbf1_B>1/2\}=B$，故它并非 Borel 可测。

### 有界连续函数列的单调极限

现在换成[[17 两种广义 Cantor 集的测度|正测度的胖 Cantor 集]] $K\subseteq[0,1]$。令

$$
f_n(x)=\min\{1,n\,d(x,K)\}.
$$

每个 $f_n$ 连续，且 $0\le f_n\le1$。对 $x\in K$，函数值恒为零。对 $x\notin K$，由 $K$ 闭知 $d(x,K)>0$，故最终 $f_n(x)=1$。于是

$$
f_n\uparrow\mathbf1_{[0,1]\setminus K}.
$$

因为 $K$ 没有内点，极限函数恰在 $K$ 上不连续，因而不再 Riemann 可积。[[27 单调收敛定理|单调收敛定理]]仍保证积分趋于 $1-m(K)$，这里的极限函数须按 Lebesgue 积分理解。

### 连续函数递减时出现的间隙

![[07 数学插图/实分析/间隙上的连续凹口函数.png|490]]

取正测度胖 Cantor 集 $K$。图中 $F_j$ 只在第 $j$ 轮删去的开区间内下降，在中点取零，沿两边线性回升到 $1$，其余地方取 $1$。于是 $f_n=\prod_{j=1}^n F_j$ 连续且递减。极限在 $K$ 上恒为 $1$，却在每个间隙中点为 $0$。任意 $x\in K$ 都能被这样的中点逼近，故极限在正测度集上不连续。与递增的距离函数构造相比，这里只需让每条间隙中有一个低点。

---
[[57 Darboux 判据与带标记 Riemann 和的等价性|上一页]]　·　[[实分析导读|实分析目录]]　·　[[59 Arzelà 有界收敛定理的初等证明|下一页]]
