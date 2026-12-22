---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
顺序: 86
---

## theorem

设 $A,B$ 是有限维向量空间 $V$ 上的线性算子，$A^2=B^2=0$，且 $\ker A=\ker BA,\ \ker B=\ker AB$。令 $D=AB+BA$。则
$$
\ker D=\ker A\cap\ker B,\qquad
V=\ker D\oplus\operatorname{im}A\oplus\operatorname{im}B .
$$
若 $V$ 为实或复内积空间，$A^2=0$，则取 $B=A^*$ 时上述条件自动满足，三项彼此正交。

## definition

$\ker D$ 中的向量称为调和向量。

## 证明

**Step 1**　由 $\ker A=\ker BA$，$B$ 在 $\operatorname{im}A$ 上单射。而 $\operatorname{im}B\subseteq\ker B$，所以两个像的交为零。同理 $A$ 在 $\operatorname{im}B$ 上单射。因此
$$
Dx=0\iff ABx=BAx=0\iff Ax=Bx=0 .
$$

**Step 2**　置 $U=\operatorname{im}A,\ W=\operatorname{im}B$。第一步给出两个单射
$$
B|_U:U\longrightarrow W,\qquad A|_W:W\longrightarrow U .
$$
因此 $\dim U\le\dim W\le\dim U$。两者均为双射，且
$$
D|_U=(A|_W)(B|_U),\qquad D|_W=(B|_U)(A|_W).
$$
故 $D|_{U\oplus W}$ 可逆。对任意 $x\in V$，$Dx\in U\oplus W$，取
$$
w=(D|_{U\oplus W})^{-1}Dx,\qquad x=(x-w)+w .
$$
此时 $D(x-w)=0$，而 $\ker D\cap(U\oplus W)=0$，故分解唯一。

**Step 3**　取 $B=A^*$，则 $(A^*)^2=0$。由 $\langle A^*Ax,x\rangle=\|Ax\|^2$ 和相应的伴随式得两条核等式。由[[05 伴随算子与不变子空间的正交对偶|核与像的正交对偶]]，$\ker D$ 与两个像都垂直。又 $\langle Ax,A^*y\rangle=\langle A^2x,y\rangle=0$，故三个分量两两正交。

## 证明的直观思路

要从 $x$ 中分出调和向量，就要在两个像的和中找到 $w$，使 $Dw=Dx$。困难在于 $A^2=B^2=0$，同一个算子在自己的像上已经恒为零。核条件恰好说明 $B$ 在 $\operatorname{im}A$ 上单射，$A$ 在 $\operatorname{im}B$ 上也单射。交替作用后，$AB$ 在 $\operatorname{im}A$ 上、$BA$ 在 $\operatorname{im}B$ 上都是单射的自映射。有限维性保证它们也都满射，因而可以分别解出 $w$ 的两个分量。余下的 $x-w$ 就是调和部分。

## 复盘

对 $B=A^*$，若 $Ax=0$，则 $x\perp\operatorname{im}A^*$，分解中只剩调和部分和 $\operatorname{im}A$ 部分。因此每个[[09 正合列、上链复形与上同调空间|上同调类]] $[x]\in\ker A/\operatorname{im}A$ 有唯一的调和代表 $h$。所有代表都形如 $h+Ay$，由 $\|h+Ay\|^2=\|h\|^2+\|Ay\|^2$ 知 $h$ 还是唯一的最小范数代表。

## 高阶/现代视角

### 热流的长期极限与上同调类的调和代表

取 $B=A^*$，在 $V$ 上解 $u'=-Du,\ u(0)=x$。由
$$
\langle Du,u\rangle=\|Au\|^2+\|A^*u\|^2
$$
可知 $D$ 的特征值非负。设 $P$ 是到 $\ker D$ 的正交投影。把 $x$ 在每个特征空间上的分量记作 $x_\lambda$，则
$$
u(t)=Px+\sum_{\lambda>0}e^{-\lambda t}x_\lambda,\qquad
\|u(t)-Px\|\le e^{-\lambda_1t}\|x-Px\|,\quad t\ge0 .
$$
这里 $\lambda_1$ 为最小正特征值。若没有正特征值，热流从一开始就不动。

当 $Ax=0$ 时，由 $AD=DA$ 知 $Au(t)=0$，于是 $u'=-AA^*u$ 始终落在 $\operatorname{im}A$ 中。热流沿着同一个上同调类走，最后留下它的调和代表。在[[18 图的拉普拉斯矩阵、连通分支与最大度|图的拉普拉斯矩阵]]上也能看到这个极限。把顶点函数和边函数放在一起，令 $A$ 把顶点函数送到沿边的差，在边函数上取零。此时 $D$ 在顶点上的限制就是 $L$，各分支的示性函数张成零特征空间，热流最终在每个分支上都趋于该分支初值的算术平均。

## 可提炼出的技术和思想

当 $B=A^*$、$A^2=0$ 时，怎样不先知道调和空间的基就算出[[正交分解与最小范数代表元|最小范数代表元]]？给定 $x\in\ker A$，把所求代表写成 $h=x-Ay$。为使 $h\perp\operatorname{im}A$，只需解
$$
A^*Ay=A^*x .
$$
即使 $A^*A$ 不可逆也有解，因为 $\ker A^*A=\ker A$，所以 $\operatorname{im}A^*A=(\ker A)^\perp=\operatorname{im}A^*$。两个解的差在 $\ker A$ 中，故 $h$ 唯一。此时 $Ah=0$ 来自 $A^2=0$，而 $A^*h=0$ 来自所解的方程。任意改动 $h+Az$ 都会把范数平方增加 $\|Az\|^2$。

## 注意

一般的代数分解用到了有限维性。设 $U$ 有可数基 $e_j$（$j\ge1$），$Se_j=e_{j+1}$。在 $U\oplus U$ 上取 $A(u,v)=(v,0)$，$B(u,v)=(0,Su)$，核条件均成立，$D(u,v)=(Su,Sv)$ 单射。但两像的和只是 $U\oplus SU$，漏掉了 $(0,e_1)$。

---
[[05 伴随算子与不变子空间的正交对偶|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[07 保积同构、极化恒等式与酉算子|下一页]]
