---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 212
---

## proposition

对离散空间 $D$，$\beta D$ 中每个开集的闭包都开，且 $\beta D$ 完全不连通。若 $D$ 可数无穷，则 $|\beta D|=2^{\mathfrak c}$。更一般地，非紧完全正则 $T_1$ 空间的 Stone–Čech 紧化不可度量。

## 证明

**Step 1**

对 $A\subseteq D$，按[[34 Stone–Čech 紧化的泛性质与最大性|泛性质]]将 $\mathbf1_A$ 延拓为到 $\{0,1\}$ 的连续映射 $h$。因 $D$ 稠密且两纤维均开闭，
$$
\overline A=h^{-1}(1),\qquad \overline{D\setminus A}=h^{-1}(0).
$$
若 $U$ 开，则 $U\cap D$ 在 $U$ 中稠密，故 $\overline U=\overline{U\cap D}$ 开闭。任两异点可先选闭包避开另一点的开邻域，其闭包便是分离它们的开闭集。

**Step 2**

记 $I=[0,1]$。由[[32 可分实函数空间与乘积指标集的基数|乘积的可分性]]，$\mathbb R^I$ 有可数稠密集，逐坐标截断到 $I$ 即得 $I^I$ 的可数稠密集。将可数无穷离散集 $D$ 映满该集，延拓后紧像闭且稠密，故
$$
|\beta D|\ge |I^I|=(2^{\aleph_0})^{\mathfrak c}=2^{\mathfrak c}.
$$
另一方面 $|C(D,I)|=\mathfrak c$，由立方体构造得同一上界。

**Step 3**

设 $X$ 正规且 $T_1$，$X$ 中某点列在 $\beta X$ 中趋于 $z\notin X$。有限集闭，可抽成互异点列 $(x_n)$。对每个 $x\in X$，取 $x,z$ 的不交邻域 $U,V$，则
$$
x_n\in V\quad(n\ge N)\ \Longrightarrow\
U\cap\{x_n:n\ge1\}\subseteq\{x_1,\ldots,x_{N-1}\}.
$$
删去有限多个异于 $x$ 的点可知，该点列在 $X$ 中无聚点。故奇偶两组是 $X$ 中不交的闭集。由[[03 Urysohn 引理|Urysohn 引理]]取连续 $f:X\to[0,1]$ 在两组上分别取 $0,1$。若 $\bar f$ 是其连续延拓，则
$$
0=\lim_n f(x_{2n-1})=\bar f(z)=\lim_n f(x_{2n})=1,
$$
矛盾。

**Step 4**

若非紧 $X$ 的 $\beta X$ 可度量，子空间 $X$ 也可度量，从而正规。又 $\beta X\setminus X$ 非空，每个余点由[[61 度量空间的序列引理|度量空间的序列引理]]都是 $X$ 中点列的极限，与第三步矛盾。

## 证明的直观思路

对离散空间，每个子集都可用连续函数区分。若一列互异点想趋向新点，只需给奇偶两组不同的颜色。正规空间里能做同样的事，关键在于先说明两组在原空间中确实闭。

## 复盘

余点仍然属于稠密集的闭包，所以能由[[04 集合闭包的网刻画|网]]逼近。失效的是把所有逼近过程都压缩成一列的能力。

## 高阶/现代视角

一个新点 $p\in\beta D$ 由哪些信息确定？对每个子集 $A\subseteq D$，问 $p$ 是否在 $\overline A$ 中。令
$$
\mathcal U_p=\{A\subseteq D:p\in\overline A\}.
$$
由第一步，取补集对应于取开闭补集。又 $\mathbf1_{A\cap B}=\mathbf1_A\mathbf1_B$，延拓唯一性使 $\overline{A\cap B}=\overline A\cap\overline B$。因此 $\mathcal U_p$ 是[[10 超滤子的二择性与紧致性判据|超滤子]]。

反过来，给定超滤子 $\mathcal U$，闭集族 $\{\overline A:A\in\mathcal U\}$ 有有限交性质。紧性保证交中有点 $p$，极大性又使 $\mathcal U=\mathcal U_p$。若两个点不同，第一步中分开它们的开闭集就是某个 $\overline A$，故这个 $p$ 唯一。

原来的点 $d\in D$ 对应所有含 $d$ 的集合组成的主超滤子。其余点对应不含有限集的自由超滤子。例如 $D=\mathbb N$ 时，偶数集和奇数集的闭包不交，延拓后的 $(-1)^n$ 在这两个开闭集上分别为 $1$ 和 $-1$。

---
[[35 可数序数空间上连续函数的最终常值性|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[37 紧 Hausdorff 空间的可度量化判据|下一页]]
