---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 121
---

## theorem

设 $f:[a,b]\to\mathbb R$，$a<b$。给定分割 $P:a=t_0<\cdots<t_m=b$，在每个小区间任选标记点 $\xi_j\in[t_{j-1},t_j]$。记

$$
\|P\|=\max_{1\le j\le m}(t_j-t_{j-1}),\qquad
R(f,P,\xi)=\sum_{j=1}^m f(\xi_j)(t_j-t_{j-1}).
$$

下列两个条件等价。

1. $f$ 有界，而且对每个 $\varepsilon>0$，存在一个分割 $P$ 使[[56 局部上下包络与 Darboux 和|Darboux 上下和]]满足 $S_Pf-s_Pf<\varepsilon$。
2. 存在 $L\in\mathbb R$，对每个 $\varepsilon>0$，存在 $\delta>0$，只要 $\|P\|<\delta$，就对**任意**一组标记点有
   $|R(f,P,\xi)-L|<\varepsilon$。

此时 $f$ 的 Riemann 积分等于 $L$。

## 直观理解

第一个条件只要求找到一个合适的分割，第二个条件却要求所有足够细的分割都合适。分割越细，上下和之差越小，这句话中的“细”有两种含义。

例如把 $[0,1]$ 等分成 $101$ 段，网格已经很小，但 $1/2$ 仍在某段的内部。若原先的分割恰好在 $1/2$ 处分开了一个跳跃，新分割就有一个小区间跨过了这个点。好在横跨旧分点的区间数有固定上界，它们的总长度随网格趋于零。

## 证明

**Step 1**　设条件 1 成立。由公共加细 $P\cup Q$，

$$
\begin{aligned}
s_P f&\le s_{P\cup Q}f\le S_{P\cup Q}f\le S_Q f,\\
0&\le\inf_Q S_Q f-\sup_Q s_Q f\le S_P f-s_P f.
\end{aligned}
$$

故 $L:=\inf_Q S_Q f=\sup_Q s_Q f$。取有 $N$ 段的 $P_0$ 使 $S_{P_0}f-s_{P_0}f<\varepsilon/2$。对任意加细 $P'\supseteq P_0$，

$$
s_{P_0}f\le s_{P'}f\le R(f,P',\xi')\le S_{P'}f\le S_{P_0}f,
\qquad |R(f,P',\xi')-L|<\varepsilon/2.
$$

**Step 2**　设 $|f|\le M$。任取 $(P,\xi)$，令 $P'=P\cup P_0$，未切分的区间沿用原标记。记被切分的区间族为 $\mathcal J$，则 $\#\mathcal J\le N-1$，且

$$
\begin{aligned}
|R(f,P,\xi)-R(f,P',\xi')|
&\le\sum_{I\in\mathcal J}\sum_{I_k\subseteq I}
|f(\xi_I)-f(\xi'_{I_k})|\,|I_k|\\
&\le 2M\sum_{I\in\mathcal J}|I|
\le 2M(N-1)\|P\|.
\end{aligned}
$$

取 $\delta>0$ 使 $2M(N-1)\delta<\varepsilon/2$。则

$$
\|P\|<\delta\ \Longrightarrow\
|R(f,P,\xi)-L|<2M(N-1)\delta+\varepsilon/2<\varepsilon.
$$

> [!note]- Remark
> 任意细分割未必含有 $P_0$ 的那些分点。每个被切开的区间内部至少有一个 $P_0$ 的内分点，而不同区间不能共用这个内分点。因此误差只与固定的 $N$ 有关，与后来选取的分割有多少段无关。

**Step 3**　反过来，设条件 2 成立。取 $\varepsilon=1$ 对应的细分割 $P$。在同一段 $I$ 上只将标记 $y_I$ 改为 $x$，则

$$
\begin{aligned}
|f(x)-f(y_I)|\,|I|&=|R_x-R_{y_I}|<2,\\
\sup_{[a,b]}|f|&\le\max_{I\in P}\left(|f(y_I)|+2/|I|\right)<\infty.
\end{aligned}
$$

**Step 4**　选 $P$ 使一切标记和满足 $|R-L|<\varepsilon/3$。各段分别取 $f(\xi_I)>\sup_I f-\eta$，则

$$
0\le S_Pf-\sup_\xi R(f,P,\xi)\le\eta(b-a).
$$

令 $\eta\downarrow0$，下和同理。于是

$$
L-\varepsilon/3\le s_Pf=\inf_\xi R
\le\sup_\xi R=S_Pf\le L+\varepsilon/3.
$$

故 $S_Pf-s_Pf<\varepsilon$。由极限唯一性，$\int_a^b f=L$。$\square$

## 证明的直观思路

固定一个使上下和很接近的分割之后，最直接的想法是要求后来所有分割都包含它的分点。可无论怎样限制网格，都不能迫使一个指定的点恰好成为分点。

既然如此，就主动补入这些分点，问补前补后的 Riemann 和最多相差多少。被改动的区间总长度可控，因此只要 $f$ 有界，取样位置造成的误差就随之消失。反方向则利用标记可以任意选择，先单独改变一个标记来检验有界性，再让所有标记同时逼近各段的上下确界。

## 复盘

对任意有界函数，在固定分割上，所有标记和的上确界与下确界之差，恰好等于 $S_Pf-s_Pf$。因此 Darboux 和量化的正是取样的不确定性。若只检验一条等分序列上的右端点和，就没有检验这种不确定性。例如在 $[0,1]$ 上，$\mathbf1_{\mathbb Q}$ 的等分右端点和恒为 $1$，换成无理标记则恒为 $0$。

## 可提炼出的技术和思想

让任意细分割 $Q$ 与事先选好的 $P$ 作[[共同加细法|共同加细]]时，只需追踪含有 $P$ 内分点的那些 $Q$ 小段。若 $P$ 有 $k$ 个内分点，$|f|\le M$，保持其余标记不动，和的变化至多为 $2Mk\|Q\|$。所以要先固定 $P$，再令 $\|Q\|$ 变小。

---
[[56 局部上下包络与 Darboux 和|上一页]]　·　[[实分析导读|实分析目录]]　·　[[58 Riemann 可积的 Lebesgue 判据|下一页]]
