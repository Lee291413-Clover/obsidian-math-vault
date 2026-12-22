---
tags:
  - math
  - 实分析
  - 类型/命题
  - 细讲
顺序: 178
---

## proposition

若 $A\subseteq\mathbb R^p$、$B\subseteq\mathbb R^q$ 均 Lebesgue 可测，则 $A\times B$ 在 $\mathbb R^{p+q}$ 中 Lebesgue 可测，且
$$
m_{p+q}(A\times B)=m_p(A)m_q(B),
$$
其中 $0\cdot\infty=0$。若其中一方为零测集，即使另一方是任意子集，直积也可测且测度为零。

## 证明

**Step 1**　设 $m_p(N)=0$，取 Borel 零测集 $Z\supseteq N$。由 Borel 矩形的乘积公式，

$$
\begin{aligned}
N\times\mathbb R^q&\subseteq\bigcup_{k\ge1}(Z\times[-k,k]^q),\\
m_{p+q}(Z\times[-k,k]^q)&=m_p(Z)(2k)^q=0.
\end{aligned}
$$

由完备性，$\forall B\subseteq\mathbb R^q$，$m_{p+q}(N\times B)=0$。交换坐标同理。

> [!note]- Remark
> 若 $B$ 不可测，$m_q(B)$ 没有定义，连 $0\cdot m_q(B)$ 也无从谈起。先用整个柱集覆盖，便可以完全避开对 $B$ 的测量。

**Step 2**　取 Borel 集 $A'\supseteq A$、$B'\supseteq B$，使 $N=A'\setminus A$、$M=B'\setminus B$ 均为零测集。则

$$
(A'\times B')\setminus(A\times B)
\subseteq (N\times\mathbb R^q)\cup(\mathbb R^p\times M).
$$

由第一步及完备性，$A\times B$ 可测，且

$$
m_{p+q}(A\times B)=m_{p+q}(A'\times B')
=m_p(A')m_q(B')=m_p(A)m_q(B).
\qquad\square
$$

## 证明的直观思路

坐标投影连续，只能立即保证 Borel 集的原像仍是 Borel 集。对完备化之后多出的集合，还要检查每个零测集的逆像。投影下的逆像是无界柱体，所以先沿无界方向截成可数个有界部分。

## 复盘

完备化与直积不宜直接交换。这里之所以能把有界矩形的结论延伸到任意柱集，关键是额外的欧氏空间可以用可数个有限测度的盒子覆盖。下一步考察[[15 差映射与可测函数的联合可测性|差映射与可测函数的联合可测性]]时，还要检查斜向柱集。

## 推广

即使 $A,B$ 不可测，用开矩形分别覆盖两者，再把两族覆盖的直积作为覆盖，就有
$$
m_{p+q}^*(A\times B)\le m_p^*(A)m_q^*(B).
$$
两边因子有限时，右侧来自两列非负级数的乘积再分别取下确界。零与无穷相乘时用第一步。

反过来，若 $A\times B$ 可测且 $m_q^*(B)>0$，则 $A$ 必可测。因为截面不可测的 $y$ 至多构成一个零测集，不可能覆盖 $B$。在 $B$ 中选一个好截面，它恰好等于 $A$。若 $B=\{0\}$，任意 $A$ 都能构成零测直积，这就解释了正外测度的必要性。

## 可提炼出的技术和思想

[[局部化与穷竭]]也能直接用在覆盖代价上。想使 $N\times[-k,k]^m$ 的外测度小于 $\varepsilon 2^{-k}$，只需让覆盖 $N$ 的矩形总体积小于 $\varepsilon 2^{-k}(2k)^{-m}$。这里先固定 $k$ 再选覆盖，就避免了把任意小的正数乘上无穷。

---
[[12 完备乘积与欧氏空间的截面|上一页]]　·　[[实分析导读|实分析目录]]　·　[[14 纵标集的可测性与分层积分公式|下一页]]
