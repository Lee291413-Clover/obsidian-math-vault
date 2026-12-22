---
tags:
  - math
  - 实分析
  - 类型/命题
  - 细讲
顺序: 392
---

## definition

沿用[[37 Daniell–Stone 积分表示定理|向量格 $V$ 与初等积分 $L$]] 的条件。先不引入测度。令
$$
V^\uparrow=\{h:h_n\uparrow h,\ h_n\in V\},\quad
L^\uparrow(h)=\lim_nL(h_n),\quad
V^\downarrow=-V^\uparrow,\quad L^\downarrow(g)=-L^\uparrow(-g).
$$
对任意扩展实值函数 $f$，定义
$$
\overline L(f)=\inf_{\substack{h\in V^\uparrow\\h\ge f}}L^\uparrow(h),
\qquad
\underline L(f)=\sup_{\substack{g\in V^\downarrow\\g\le f}}L^\downarrow(g).
$$
空集的下确界取 $+\infty$，上确界取 $-\infty$。上述定义与逼近列无关，且 $\underline L(f)\le\overline L(f)$。若二者相等且有限，称 $f$ **可和**，记共同值为 $J(f)$。等价地，
$$
\forall\varepsilon>0,\quad
\exists g\in V^\downarrow,\ h\in V^\uparrow,\qquad
g\le f\le h,\quad L^\uparrow(h-g)<\varepsilon.
$$
$J$ 延拓 $L$，在实值可和函数上是正线性泛函。可和函数对 $\wedge,\vee$ 及 $f\mapsto f\wedge1$ 封闭。

## 证明

**Step 1**　设 $v_m\uparrow u\le h$，$h_n\uparrow h$，其中 $v_m,h_n\in V$。先固定 $m$，依次令 $n,m\to\infty$，
$$
\begin{aligned}
(v_m-h_n)^+&\downarrow0,\qquad L((v_m-h_n)^+)\downarrow0,\\
L(v_m)&\le L(h_n)+L((v_m-h_n)^+),\\
\lim_m L(v_m)&\le\lim_n L(h_n).
\end{aligned}
$$
若 $u=h$，交换两列即得等号。取负得下降情形。

**Step 2**　对 $u_n\uparrow u,\ v_n\uparrow v$，$u_n,v_n\in V$，$a,b\ge0$，有
$$
\begin{aligned}
au_n+bv_n&\uparrow au+bv,\\
u_n\star v_n&\uparrow u\star v\qquad(\star\in\{\vee,\wedge\}),\\
L^\uparrow(au+bv)&=aL^\uparrow(u)+bL^\uparrow(v),\\
L^\uparrow(u\vee v)+L^\uparrow(u\wedge v)&=L^\uparrow(u)+L^\uparrow(v).
\end{aligned}
$$
若 $g\in V^\downarrow,\ h\in V^\uparrow$ 且 $g\le f\le h$，则
$$
\begin{aligned}
0&\le L^\uparrow(h-g)=L^\uparrow(h)-L^\downarrow(g),\\
L^\downarrow(g)&\le\underline L(f)\le\overline L(f)\le L^\uparrow(h).
\end{aligned}
$$
两端之差可任意小时，中间两值相等且有限。反之若共同值为 $c\in\mathbb R$，可取
$$
c-\varepsilon/2<L^\downarrow(g)\le c\le L^\uparrow(h)<c+\varepsilon/2.
$$
对 $f\in V$ 取 $g=h=f$，得 $J(f)=L(f)$。

> [!note]- Remark
> 递增列有实值首项作下界，故 $L^\uparrow$ 不取 $-\infty$。同理 $L^\downarrow$ 不取 $+\infty$。因此 $L^\uparrow(h)-L^\downarrow(g)$ 始终有定义，这个差有限时两项都有限。零倍数按 $0\cdot\infty=0$ 处理。

**Step 3**　设 $h_m\in V^\uparrow$，$h_m\uparrow h$，取 $v_{m,k}\in V$ 使 $v_{m,k}\uparrow_k h_m$。令 $w_n=\bigvee_{m\le n}v_{m,n}$，则
$$
\begin{aligned}
v_{m,n}\le w_n\le h_n\le h\quad(n\ge m),\qquad
w_n&\le w_{n+1},\\
h_m\le\lim_n w_n\le h\quad(\forall m)
&\Longrightarrow w_n\uparrow h,\\
L(w_n)\le L^\uparrow(h_n)\le L^\uparrow(h)
&\Longrightarrow L^\uparrow(h_n)\uparrow L^\uparrow(h).
\end{aligned}
$$

> [!note]- Remark
> 单取对角项 $v_{n,n}$ 可能始终偏小。例如在常数函数格中，取 $v_{m,k}(x)=1$ 当 $k>m$，其余取零，每一行都趋于 $1$，对角项却恒为零。取有限最大值后，每个固定行的尾部都参与比较。

**Step 4**　对可和的 $f_i$ 取 $g_i\le f_i\le h_i$，记 $\Delta_i=h_i-g_i$，$L^\uparrow(\Delta_i)<\varepsilon$。若 $f_1+f_2$ 处处有定义，则
$$
\begin{aligned}
g_1+g_2&\le f_1+f_2\le h_1+h_2,\\
L^\uparrow(\Delta_1+\Delta_2)&<2\varepsilon,\\
\left|J(f_1+f_2)-J(f_1)-J(f_2)\right|&\le L^\uparrow(\Delta_1+\Delta_2)\to0.
\end{aligned}
$$
正数倍直接缩放，取负交换上下界。由格运算及 Stone 条件，$g_i\wedge1\in V^\downarrow$，$h_i\wedge1\in V^\uparrow$，且
$$
\begin{aligned}
0&\le(h_1\star h_2)-(g_1\star g_2)\le\Delta_1+\Delta_2,\\
0&\le(h_i\wedge1)-(g_i\wedge1)\le\Delta_i.
\end{aligned}
$$
故上述运算保持可和性，且 $J$ 由单调性为正。特别地，
$$
f\text{ 可和}\iff f^+,f^-\text{ 可和},\qquad J(f)=J(f^+)-J(f^-).
$$

## 证明的直观思路

两列函数可以在不同点以完全不同的速度逼近同一极限。要把第 $m$ 项整体放在另一列某一项下面，通常找不到统一的编号。固定这一项，只计算它超过另一列的正部，正部逐点递减到零，正好符合初等积分唯一的连续性假设。

## 复盘

递增极限可以取 $+\infty$，递减极限可以取 $-\infty$。将上、下两类分开，才使 $h-g$ 以及它的积分始终有定义。检验新运算能否保持可和性时，通常只需估计新上下界之间的差。

## 可提炼出的技术和思想

[[格运算与正部截断]]用 $(v-h_n)^+$ 衡量次序不等式的误差。[[对角线抽取]]在第三步还配合了有限最大值，使新列既递增，又最终包含每一行的逼近信息。

---
[[37 Daniell–Stone 积分表示定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[39 Daniell 积分的收敛定理与可忽略集|下一页]]
