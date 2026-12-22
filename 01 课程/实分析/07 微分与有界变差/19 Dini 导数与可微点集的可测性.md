---
tags:
  - math
  - 实分析
  - 类型/命题
  - 细讲
顺序: 254
---

## definition

对 $F:[a,b]\to\mathbb R$，记 $q(x,y)=(F(y)-F(x))/(y-x)$。在内点定义四个 Dini 导数
$$
D^+F(x)=\limsup_{y\downarrow x}q(x,y),\quad
D_+F(x)=\liminf_{y\downarrow x}q(x,y),\quad
D^-F(x)=\limsup_{y\uparrow x}q(x,y),\quad
D_-F(x)=\liminf_{y\uparrow x}q(x,y).
$$
若 $F$ 连续或只有至多可数个间断点，四者均 Borel 可测。可微点集 $D$ 为 Borel 集，$F'|_D$ 也是 Borel 可测的。端点按单侧导数理解。

## 证明

**Step 1**　记间断点集为 $J$。$F$ 在 $J^c$ 上的限制连续，在 $J$ 上任一函数都 Borel 可测，故 $F$ 可测。取
$$
S=J\cup(\mathbb Q\cap[a,b])\cup\{a,b\}.
$$
固定 $x$。对 $y\notin S$，可取 $y_j\in S$ 在 $x$ 同一侧趋近 $y$，使 $q(x,y_j)\to q(x,y)$。故
$$
\sup_{x<y<x+1/n,\ y\in[a,b]}q(x,y)
=\sup_{\substack{y\in S\\x<y<x+1/n}}q(x,y).
$$

**Step 2**　右侧对每个固定 $y$，在条件不成立处令该项为 $-\infty$，即得可数个 Borel 函数的上确界。再令 $n\to\infty$，得 $D^+F$ 可测。取下确界时改补 $+\infty$，左侧差商同理。

**Step 3**　置 $L=\max(D^+F,D^-F)$，$l=\min(D_+F,D_-F)$。则
$$
D\cap(a,b)=\{-\infty<l=L<\infty\},\qquad F'|_{D\cap(a,b)}=L|_{D\cap(a,b)}.
$$
两端点的取舍不影响 Borel 可测性。

> [!note]- Remark
> 只取有理步长可能跳过孤立改值。这里取可数个终点，并特意补进所有间断点。例如绝对可和的跳跃级数在全体跳点之外连续，因为尾项一致小而有限部分在该点附近为常数。

## 证明的直观思路

固定一列步长只会得到一列差商的极限，无法判定其他步长是否趋向同一值。要检验所有差商，又会遇到不可数上确界。可利用终点处的连续性，把任意一次差商逼近到足够精确，剩下的间断点逐个保留即可。

## 复盘

可数集的选择取决于需要逼近的是哪个变量。这里先固定起点，再逼近终点。这样一个可数集合同时适用于所有起点。

## 推广

若只知 $F$ Lebesgue 可测且几乎处处可导，以常数延拓到区间右侧，取
$$
g(x)=\limsup_n n\bigl(F(x+1/n)-F(x)\bigr).
$$
则 $g$ Lebesgue 可测且在所有内可微点等于 $F'$。利用完备性，任一与 $F'$ 几乎处处相同的延拓也 Lebesgue 可测。此论证只保证 Lebesgue 可测性。

---
[[18 单调函数间断点的可数性|上一页]]　·　[[实分析导读|实分析目录]]　·　[[20 凸函数的单侧导数与积分表示|下一页]]
