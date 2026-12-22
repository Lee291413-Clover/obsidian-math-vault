---
tags:
  - math
  - 拓扑
  - 类型/命题
  - 细讲
顺序: 394
---

## theorem

设 $E$ 为内积空间。其完备化 $\widehat E$ 自然成为 Hilbert 空间，且
$$
\widehat E\longrightarrow E^*,\qquad y\longmapsto (\,\cdot\,,y)|_E
$$
为共轭线性等距满射。因此 $E$ 的像在 $E^*$ 中稠密。若 $E$ 不完备，则存在闭超平面 $M$ 满足 $M^\perp=\{0\}$。

对实 $E$，若 $C\subset E$ 是非空完备凸集，$f\in E^*$，则 $\|x\|^2+f(x)$ 在 $C$ 上达到唯一最小值。

## 证明

**Step 1**

由[[11 完备化与稠密等距嵌入|度量完备化]]，在 Cauchy 列上逐项加法与数乘。Cauchy 列有界，由
$$
|(x_n,y_n)-(x_m,y_m)|
\le\|x_n-x_m\|\|y_n\|+\|x_m\|\|y_n-y_m\|
$$
知内积极限存在且与代表列无关。极限保持内积公理，平方长度恰为完备化距离的平方。

**Step 2**

由有界性，每个 $f\in E^*$ 都有唯一等范延拓
$$
\widehat f(\lim_n x_n)=\lim_n f(x_n),\qquad
\|\widehat f\|=\|f\| .
$$
由[[14 Hilbert 空间的 Riesz 表示定理|Riesz 表示]]，唯一的 $y\in\widehat E$ 满足 $\widehat f=(\cdot,y)$ 且 $\|y\|=\|f\|$。故表示映射共轭线性、等距且满，$E$ 的像稠密。

**Step 3**

取 $y\in\widehat E\setminus E$，记 $f_y=(\cdot,y)|_E$。若 $f_y=0$，由稠密性得 $(y,y)=0$，矛盾。故 $M=\ker f_y$ 为闭超平面。若 $0\ne z\in E$ 正交于 $M$，则
$$
M\subseteq\ker f_z,\qquad f_z(z)=\|z\|^2>0
\ \Longrightarrow\ M=\ker f_z,
$$
因为两者余维均为一。取 $w\in E$ 使 $f_z(w)=1$，则
$$
x-f_z(x)w\in M
\ \Longrightarrow\ f_y(x)=f_y(w)f_z(x)\quad(x\in E).
$$
由稠密性，等式延续到 $\widehat E$。按第一变量线性的约定，有 $y=\overline{f_y(w)}z\in E$，矛盾。故 $M^\perp=\{0\}$。

**Step 4**

实情形写 $f(x)=(x,y)$，则
$$
\|x\|^2+f(x)=\|x+y/2\|^2-\|y\|^2/4 .
$$
$C$ 在 $\widehat E$ 内完备从而闭，故唯一极小点为 $P_C(-y/2)$。

## 证明的直观思路

若直接在 $E$ 内寻找表示向量，所需的极限可能缺失。先延拓泛函，再到完备化中配方。目标集自身完备，足以保证极小点仍在原空间内。

## 复盘

闭超平面与正交补相加未必等于整个预 Hilbert 空间。上述 $M$ 甚至满足 $M^{\perp\perp}=E\ne M$。

## 应用和例子

延拓到完备化后总能求伴随，能否限制回原空间取决于[[13 伴随算子的范数与预 Hilbert 空间中的存在性|伴随算子的范数与预 Hilbert 空间中的存在性]]中的像空间条件。

---
[[09 完备有界凸集上的凸函数极小值与集合间距离|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[11 闭凸锥的双极定理与 Moreau 正交分解|下一页]]
