---
tags:
  - math
  - 拓扑
  - 类型/定理
  - 细讲
顺序: 20
---

## theorem

设 $kA=\overline A$，$cA=X\setminus A$，$iA=A^\circ$。从任意 $A\subseteq X$ 出发，反复取闭包与补集，至多得到十四个集合。在通常实线上可以达到此上界。

## 证明

**Step 1**

由[[15 内部、闭包和边界|内部与闭包的对偶性]]，
$$
kc=ci,\qquad ic=ck,\qquad c^2=1,\qquad i^2=i,\qquad k^2=k.
$$
先把每个 $c$ 向左移，再消去相邻的两个 $c$ 并合并重复的 $i,k$。余下的 $i,k$ 必然交替出现。

> [!note]- Remark
> 复合从右向左作用。例如
> $$
> kckci=cikci=cicii=cckii=ki .
> $$
> 每把补集向左移过一个算子，闭包与内部便互换一次。

**Step 2**

若 $U$ 开，则 $U\subseteq ikU\subseteq kU$，因而 $kU=kikU$。代入 $U=iA$，再取补对偶，得
$$
kiki=ki,\qquad ikik=ik.
$$
所以至多有七种无补运算
$$
1,\quad i,\quad k,\quad ik,\quad ki,\quad iki,\quad kik.
$$
再允许在左侧加一次 $c$，总数不超过十四。

**Step 3**

令 $P=(0,1)\cup(1,2),\ Q=(3,4)\cap\mathbb Q$，取 $A=P\cup Q\cup\{5\}$。逐次计算得
$$
\begin{aligned}
iA&=P,&kA&=[0,2]\cup[3,4]\cup\{5\},\\
ikA&=(0,2)\cup(3,4),&kiA&=[0,2],\\
ikiA&=(0,2),&kikA&=[0,2]\cup[3,4].
\end{aligned}
$$
连同 $A$，七个集合两两不同且有界。补集均无界且两两不同。

![[拓扑·三种缺口如何区分七个集合.svg]]

## 证明的直观思路

逐个列出所有操作次序很快就会失去头绪。先把补集移到一边，问题便只剩下如何缩短交替出现的内部与闭包。对开集先取闭包再取内部，可能填平一道裂缝，但新添的点全都在原闭包内，所以再取闭包时已无处可扩张。

## 复盘

要让上界取到，例子须同时区分三件事。删去 $1$ 使开集与其闭包的内部有别，稠密的 $Q$ 使先取内部与先取闭包的结果不同，孤立点 $5$ 让闭包与闭包内部的闭包也不同。把这些现象安排在互不接触的区间里，彼此便不会干扰。

## 其它视角

对开集 $U$ 考虑 $r(U)=\operatorname{int}\overline U$。因
$$
U\subseteq r(U)\subseteq\overline U,\qquad
\overline{r(U)}=\overline U,\qquad r(r(U))=r(U),
$$
重复这对操作不会再产生新集合。满足 $r(U)=U$ 的开集叫**正则开集**。$r(U)$ 还是包含 $U$ 的最小正则开集，这从 $U\subseteq V\Rightarrow r(U)\subseteq r(V)$ 立即可见。

例如 $(0,1)$ 与 $(1,2)$ 都正则开，它们的并却不正则开。若只在正则开集中求两者的最小上界，应取 $r((0,1)\cup(1,2))=(0,2)$。回到任意集合 $A$，取 $U=ikA$。由 $U\subseteq kA$ 得 $U\subseteq ikU\subseteq ikA=U$，这就解释了十四集证明里的消去关系 $ikik=ik$。

---
[[19 边界与并交差的运算|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[21 连续映射的等价判据|下一页]]
