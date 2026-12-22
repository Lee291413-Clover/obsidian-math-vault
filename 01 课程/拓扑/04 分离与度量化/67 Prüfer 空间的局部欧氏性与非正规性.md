---
tags:
  - math
  - 拓扑
  - 类型/例子
  - 细讲
顺序: 243
---

## proposition

存在局部同胚于 $\mathbb R^2$、满足 Hausdorff 公理却不正规的空间。

## 证明

**Step 1**

取公共右半平面 $A=\{(x,y,0):x>0\}$，再为每个 $c\in\mathbb R$ 取一个左半平面 $B_c=\{(x,y,c):x\le0\}$。在 $X=A\cup\bigcup_cB_c$ 上令
$$
f_c(s,t)=
\begin{cases}(s,c+st,0),&s>0,\\(s,t,c),&s\le0.\end{cases}
$$
规定 $U$ 开当且仅当各 $f_c^{-1}(U)$ 开。每个 $f_c$ 是到 $A\cup B_c$ 的双射。两图交叠只在 $s>0$，其变换为
$$
f_d^{-1}f_c(s,t)=(s,t+(c-d)/s).
$$
它在该开半平面上是同胚，故每个图的开集在所有图中的原像均开。于是各 $A\cup B_c$ 都开且 $f_c$ 是同胚。

**Step 2**

同图两点可用平面邻域分开。不同左片的点若有一个在左片内部，取它的内部邻域，另一点用自身坐标图即可分离。若均在边界，设两点为 $f_c(0,t_1), f_d(0,t_2)$，其中 $c\ne d$。取
$$
M>\max\{|t_1|,|t_2|\},\quad
\delta=\frac{|c-d|}{3M},\quad R=(-\delta,\delta)\times(-M,M).
$$
若 $f_c(R),f_d(R)$ 相交，交点必在 $A$ 内，故存在 $0<s<\delta$ 及 $|u|,|v|<M$ 使
$$
c+su=d+sv
\ \Longrightarrow\ |c-d|=s|v-u|<2\delta M=\tfrac23|c-d|,
$$
矛盾。

![[拓扑·两张坐标图在公共半平面内的张开角.svg]]

**Step 3**

令 $L=\{(0,0,c):c\in\mathbb R\}$。任意 $E\subseteq L$ 与各开图至多交于一点，故 $E$ 和 $L\setminus E$ 在 $X$ 中都闭。若 $X$ 正规，由[[03 Urysohn 引理|Urysohn 引理]]可取连续 $h_E:X\to[0,1]$，使
$$
h_E|_L=\mathbf1_E,\qquad
h_E(0,0,c)=\lim_n h_E(f_c(1/n,0))=\lim_n h_E(1/n,c,0).
$$
所以 $E\mapsto h_E|_A$ 为单射。由 $A$ 可分及[[33 Hausdorff 性的闭对角线判据与连续延拓的唯一性|连续函数在稠密集上的唯一性]]，
$$
2^{\mathfrak c}=|\mathcal P(L)|\le |C(A,[0,1])|
\le\mathfrak c^{\aleph_0}=\mathfrak c,
$$
矛盾。

## 证明的直观思路

若直接把不可数个左半平面接在同一边界上，不同副本的点会难以分离。把公共右半平面上的邻域改成按斜率张开的楔形，中心不同的楔形在靠近边界时可以彼此错开。

## 复盘

不可数个左半平面本身阻碍整空间可分。因此不能直接对整个空间照搬[[08 Sorgenfrey 平面的非正规性|Sorgenfrey 平面的计数论证]]。只需注意所有待区分点都在同一个可分子空间的闭包内，就足以限制能实现的函数值。

---
[[66 紧空间的局部坐标与有限维欧氏嵌入|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[01 完备性与度量选择|下一页]]
