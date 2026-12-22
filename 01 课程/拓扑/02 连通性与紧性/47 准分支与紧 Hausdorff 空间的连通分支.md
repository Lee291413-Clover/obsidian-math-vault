---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 112
---

## definition

令 $Q(x)$ 是所有含 $x$ 的开闭集的交，称为 $x$ 的**准分支**。两点同属一个准分支，恰当没有开闭集把它们分开。记 $C(x)$ 为连通分支，则
$$
C(x)\subseteq Q(x).
$$
当 $X$ 局部连通或紧 Hausdorff 时，等号成立。

## 证明

**Step 1**

若 $y\in Q(x)$，对开闭集 $D$ 及其补集同时考察可知
$$
x\in D\iff y\in D .
$$
故 $Q(x)=Q(y)$，这也证明了等价关系。连通集不能跨越 $D$ 的两侧，因而 $C(x)\subseteq Q(x)$。局部连通时，[[27 局部连通与开集的分支|分支开]]且分支总闭，故 $Q(x)\subseteq C(x)$。

**Step 2**

设 $X$ 紧 Hausdorff，记 $\mathcal D_x=\{D:x\in D,\ D\text{ 开闭}\}$。若 $Q(x)=A\sqcup B$ 为分离，$x\in A$，则 $A,B$ 是闭集 $Q(x)$ 中的不交紧集，取不交开邻域 $U,V$。由
$$
D_1,D_2\in\mathcal D_x\ \Longrightarrow\ D_1\cap D_2\in\mathcal D_x,\qquad
\bigcap\mathcal D_x=Q(x)\subseteq U\cup V,
$$
用[[46 紧连通集的递减交与邻域逼近|紧集族的邻域逼近]]，可取 $D\in\mathcal D_x$ 使 $D\subseteq U\cup V$。于是
$$
E=D\cap U=D\setminus V\in\mathcal D_x,\qquad
\varnothing\ne B\subseteq Q(x)\subseteq E,\qquad B\cap E=\varnothing,
$$
矛盾。故 $Q(x)$ 连通，由分支的极大性 $Q(x)\subseteq C(x)$。

> [!note]- Remark
> 同一个 $E$ 有两种写法。写成 $D\cap U$ 可见它开，写成 $D\setminus V$ 可见它闭。若直接在 $Q(x)$ 内取 $A$，只能得到相对开性，未必能在 $X$ 中分开这两部分。

## 证明的直观思路

开闭集的交一般不再开，不能把准分支当作一个最小开闭邻域。若它真有分离，只需先找一个稍大的开闭集，使它也分成两半。留下含 $x$ 的那一半就足以否定交集的定义。

## 复盘

令 $X$ 由线段 $\{1/n\}\times[0,1]$ 与两点 $a=(0,0), b=(0,1)$ 组成。第一投影的像完全不连通，所以 $a,b$ 的分支都是单点。每个含 $a$ 的开闭集包含充分靠后的各线段的下端点，由连通性包含整段，再由闭性包含 $b$。每条竖线段又单独开闭，故 $Q(a)=\{a,b\}$。

## 高阶/现代视角

令 $D=\{0,1\}$ 取离散拓扑。开闭集恰是连续函数 $u:X\to D$ 的 $1$ 水平集，故
$$
\Phi:X\to D^{C(X,D)},\qquad \Phi(x)=(u(x))_u,\qquad
\Phi(x)=\Phi(y)\iff y\in Q(x).
$$
若 $X$ 紧 Hausdorff，则 $Q(x)=C(x)$。把每个连通分支缩为一点后，$\Phi$ 诱导从分支商到 $\Phi(X)$ 的连续双射。商空间紧，积空间 Hausdorff，故它是同胚。分支商因而有开闭集构成的基，直接取有限坐标条件即可。

例如 $X=\{0,1\}^{\mathbb N}\times[0,1]$。每个区间纤维连通，不同纤维可由某个二进位分开，所以分支商正是 Cantor 空间。

## 应用和例子

在紧 Hausdorff 空间里若所有分支都是单点，则各点都有开闭邻域基。事实上 $Q(x)=\{x\}\subseteq U$，第二步的同一逼近立即产生 $x\in D\subseteq U$。

---
[[46 紧连通集的递减交与邻域逼近|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[48 Tychonoff 乘积定理|下一页]]
