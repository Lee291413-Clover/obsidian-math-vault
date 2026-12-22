---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
aliases:
  - Jordan–Chevalley 分解
  - 半单幂零分解
顺序: 79
出处: 线性代数.docx
原稿段: 134–138
原稿链接: "[线性代数.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0.docx)"
原稿定位: ["H136"]
---

## theorem

**Jordan–Chevalley 分解定理：** 设复方阵 $A\in M_n(\mathbb{C})$ 的 Jordan 标准型分解为 $A=PJP^{-1}$，把 $J$ 拆分为对角部分 $M$ 与严格上三角幂零部分 $N$：

$$
A = PJP^{-1} = P(M+N)P^{-1} = PMP^{-1} + PNP^{-1} = B + C,
$$

其中

$$
M=\begin{pmatrix}\lambda_1 I_{r_1}&&&\\&\lambda_2 I_{r_2}&&\\&&\ddots&\\&&&\lambda_k I_{r_k}\end{pmatrix}_{n\times n},\qquad
N=\operatorname{diag}(N_{r_1},\dots,N_{r_k}),\quad
N_{r_i}=\begin{pmatrix}0&1&&\\&0&\ddots&\\&&\ddots&1\\&&&0\end{pmatrix}_{r_i\times r_i}.
$$

则分解 $A=B+C$ 满足：

1. $B$ 可对角化（半单部分），$C$ 是幂零矩阵（幂零部分），且二者可交换：$BC=CB$；
2. 满足上述条件（可对角化 + 幂零 + 可交换）的分解**唯一**；
3. 存在多项式 $f(x),g(x)\in\mathbb{C}[x]$（可由中国剩余定理显式构造），使得

$$
B = f(A), \qquad C = A - f(A) = g(A).
$$

> [!note]- Remark
> 1. **原稿记号澄清：** 原稿将 $N$ 简画作一整条主对角线上方全为 $1$ 的 $n\times n$ 矩阵；严格地说，$N$ 是与 $M$ 按**相同块阶数** $r_1,\dots,r_k$ 分块的对角阵 $\operatorname{diag}(N_{r_1},\dots,N_{r_k})$，在相邻两个 Jordan 块的交界处上斜线元素为 $0$ 而非 $1$——正是这个块边界上的 $0$ 保证了 $MN=NM$（若跨不同特征值的块交界处为 $1$，则 $MN\ne NM$）。
> 2. **无常数项多项式版本：** 若希望 $f(0)=g(0)=0$（从而 $B=f(A)$ 与 $C=g(A)$ 保持 $A$ 的每一个不变子空间、且当 $A$ 奇异时零特征值约束自动满足），只需在中国剩余定理同余方程组中，当 $0$ 不是 $A$ 的特征值时再追加一条同余条件 $f(x)\equiv 0\pmod{x}$ 即可。

## 直观理解

[[20 Jordan 标准型与矩阵多项式函数|Jordan 标准型]]把矩阵化简为 $PJP^{-1}$，但过渡矩阵 $P$ 并不唯一；相比之下，Jordan–Chevalley 分解 $A=B+C$ 却是**绝对唯一、完全不依赖基选取**的典范分解：它直接把线性算子 $A$ 劈成了两股互不干扰（$BC=CB$）的纯净成分——负责纯伸缩的可对角化部分 $B$，与负责纯移位耦合的幂零部分 $C$。

因为 $B$ 与 $C$ 可交换，计算矩阵指数立即可直接拆开：

$$
e^{tA} = e^{t(B+C)} = e^{tB}e^{tC} = e^{tB}\left(I + tC + \frac{t^2}{2!}C^2 + \cdots + \frac{t^{r-1}}{(r-1)!}C^{r-1}\right).
$$

左因子 $e^{tB}$ 是纯振荡/指数增长，右因子 $e^{tC}$ 是有限次多项式——微分方程与李群理论中这一分解因此无处不在。

为何中国剩余定理造出的多项式表示 $B=f(A)$ 如此关键？因为它一举解决了「唯一性证明中的可交换性障碍」：假如存在另一组分解 $A=B'+C'$（满足 $B'C'=C'B'$），我们原本并不知道 $B'$ 是否与 $B$ 交换；然而 $B'$ 显然与 $A=B'+C'$ 交换，而 $B=f(A)$ 是 $A$ 的多项式，于是 $B'$ 必然与 $B$ 交换！一旦两个可对角化矩阵可交换，它们就能同时对角化，唯一性便水到渠成。

## proof

**Step 1**　（存在性与可交换性）

取 $A$ 的 Jordan 标准型 $A=PJP^{-1}$，其中 $J=\operatorname{diag}(J_1,\dots,J_k)$，$J_i=\lambda_i I_{r_i}+N_{r_i}$。令 $M=\operatorname{diag}(\lambda_1 I_{r_1},\dots,\lambda_k I_{r_k})$、$N=\operatorname{diag}(N_{r_1},\dots,N_{r_k})$，则 $J=M+N$。在每一个分块上，标量阵 $\lambda_i I_{r_i}$ 与 $N_{r_i}$ 显然可交换，故分块对角阵满足 $MN=NM$。令

$$
B = PMP^{-1}, \qquad C = PNP^{-1},
$$

则 $A=B+C$，$B$ 相似于对角阵 $M$ 因而可对角化；取 $r=\max_{1\le i\le k} r_i$，则 $N^r=0$ 从而 $C^r=PN^rP^{-1}=0$（即 $C$ 幂零）；且

$$
BC = PMNP^{-1} = PNMP^{-1} = CB.
$$

**Step 2**　（中国剩余定理构造 $B=f(A)$ 与 $C=g(A)$）

设 $A$ 的**互不相同**的特征值为 $\mu_1,\dots,\mu_s$，其极小多项式为

$$
m_A(x)=\prod_{j=1}^{s}(x-\mu_j)^{m_j},
$$

其中 $m_j$ 是属于 $\mu_j$ 的最大 Jordan 块阶数。由于各因子 $(x-\mu_j)^{m_j}$（$j=1,\dots,s$）两两互素，由多项式环 $\mathbb{C}[x]$ 中的中国剩余定理，存在多项式 $f(x)\in\mathbb{C}[x]$ 满足同余方程组

$$
f(x) \equiv \mu_j \pmod{(x-\mu_j)^{m_j}} \qquad (j=1,\dots,s).
$$

（若 $0\notin\{\mu_1,\dots,\mu_s\}$，还可附设 $f(x)\equiv 0\pmod{x}$ 以使 $f$ 无常数项。）

检验 $f(J_i)$：对任一属于特征值 $\mu_j$、阶数为 $r_i\le m_j$ 的 Jordan 块 $J_i=\mu_j I_{r_i}+N_{r_i}$，由同余式知存在多项式 $q_j(x)$ 使得 $f(x)-\mu_j = q_j(x)(x-\mu_j)^{m_j}$。代入 $J_i$ 并利用 $(J_i-\mu_j I_{r_i})^{m_j}=N_{r_i}^{m_j}=0$，得

$$
f(J_i) - \mu_j I_{r_i} = q_j(J_i)(J_i-\mu_j I_{r_i})^{m_j} = 0 \implies f(J_i) = \mu_j I_{r_i}.
$$

汇总全部对角块得 $f(J)=M$，再经相似变换即得

$$
f(A) = Pf(J)P^{-1} = PMP^{-1} = B.
$$

令 $g(x)=x-f(x)$，立得 $C=A-B=g(A)$。

**Step 3**　（唯一性证明）

设 $A=B'+C'$ 是另一组分解，其中 $B'$ 可对角化、$C'$ 幂零且 $B'C'=C'B'$。于是 $B'$ 与 $A=B'+C'$ 交换，进而 $B'$ 与 $A$ 的任意多项式都交换，特别地与 $B=f(A)$ 交换；同理 $C'$ 与 $C=g(A)$ 交换。

考虑等式

$$
B - B' = C' - C.
$$

1. **左端 $B-B'$ 可对角化：** 因 $B,B'$ 均可对角化且 $BB'=B'B$，对 $B$ 的每个特征子空间 $V_\mu=\ker(B-\mu I)$，任取 $v\in V_\mu$ 有 $B(B'v)=B'(Bv)=\mu B'v$，故 $V_\mu$ 是 $B'$-不变子空间。限制算子 $B'|_{V_\mu}$ 的极小多项式整除 $m_{B'}(x)$（无重根），故 $B'|_{V_\mu}$ 在 $V_\mu$ 上可对角化。将各 $V_\mu$ 中 $B'$ 的特征基拼接，即得到同时使 $B$ 与 $B'$ 对角化的公共基，从而 $B-B'$ 也在该基下对角化。
2. **右端 $C'-C$ 幂零：** 设 $C^p=0$、$(C')^q=0$。因 $CC'=C'C$，应用二项式定理展开 $(C'-C)^{p+q}$：

$$
(C'-C)^{p+q}=\sum_{t=0}^{p+q}\binom{p+q}{t}(-1)^t (C')^{p+q-t} C^t.
$$

每一项中必有 $t\ge p$ 或 $p+q-t\ge q$，故各项全为零，即 $(C'-C)^{p+q}=0$。

3. **结论：** 矩阵 $D:=B-B'=C'-C$ 既可对角化又幂零。若 $D=Q\Lambda Q^{-1}$ 且 $D^m=0$，则 $\Lambda^m=0$，故对角阵 $\Lambda=0$，从而 $D=0$。因此 $B'=B$ 且 $C'=C$，分解唯一。

## 证明的直观思路

分三步完成全部证明：第一步直接从 Jordan 标准型拆分 $J=M+N$ 确立存在性与可交换性；第二步列出以互异特征值的极小多项式因子为模的中国剩余定理同余方程组，构造出多项式 $f(x)$ 使得 $f(A)=B$ 与 $g(A)=C$；第三步由「与 $A$ 交换 $\implies$ 与 $f(A)$ 交换」推出任何两组分解之间互相交换，再利用「同时可对角化 + 幂零且可对角化必为零」证得唯一性。

## 复盘

回顾整个唯一性论证，最精妙的一步是借助中国剩余定理把「依赖特定过渡矩阵 $P$ 构造的 $B$」变成了「只依赖 $A$ 本身的多项式 $f(A)$」——这一转换瞬间把 $B$ 放进了 $A$ 的双中心化子（commutant）里，从而自动与任何跟 $A$ 交换的矩阵交换。在李代数理论与代数群中，这一完全相同的多项式技巧把 Jordan–Chevalley 分解无缝推广到了抽象有限维半单李代数。

## 补充

对 $A=S+N$ 的交换分解取对易映射，两个新算子仍可交换，分别可对角化与幂零。[[11 Sylvester 算子的 Jordan 块与对易映射|对易映射的块长]]进一步刻画了幂零部分会延续几步。

## 推广

### 分离可对角化部分与幺幂部分

设 $A=B+C$ 是上面的交换分解，$B$ 可对角化，$C$ 幂零。若 $A$ 可逆，则 $B$ 的对角形上没有零，故
$$
A=BU=UB,\qquad U=I+B^{-1}C .
$$
因 $B^{-1}$ 与 $C$ 交换，$(B^{-1}C)^n=B^{-n}C^n=0$，故 $U$ 幺幂，即 $U-I$ 幂零。$U=AB^{-1}$ 也是 $A$ 的多项式，因为 $B$ 是 $A$ 的多项式，而[[12 极小多项式、零化理想与逆算子的多项式表示|可逆算子的逆可由多项式表示]]。

若另有 $A=B_1U_1=U_1B_1$ 满足相同条件，改写为 $A=B_1+B_1(U_1-I)$。第二项幂零且与第一项交换，由加法分解的唯一性有 $B_1=B$，再由可逆性得 $U_1=U$。两个唯一性问题就这样归为同一个问题。

## 应用和例子

**练习**

设 $A=\begin{pmatrix}2&1&0\\0&2&0\\0&0&3\end{pmatrix}$。直接写出其 Jordan–Chevalley 分解 $A=B+C$，并用中国剩余定理求一个次数不超过 $2$ 的多项式 $f(x)$ 使 $f(A)=B$。

> [!question]- 提示
> $A$ 已呈 Jordan 标准型，直接读出 $B,C$；极小多项式为 $(x-2)^2(x-3)$，解同余方程组 $f(x)\equiv 2\pmod{(x-2)^2}$ 与 $f(x)\equiv 3\pmod{x-3}$。

> [!tip]- 答案
> 1. 直接拆分得 $B=\operatorname{diag}(2,2,3)$，$C=\begin{pmatrix}0&1&0\\0&0&0\\0&0&0\end{pmatrix}$。
> 2. 由 $f(x)\equiv 2\pmod{(x-2)^2}$ 可设 $f(x)=2+c(x-2)^2$。代入 $f(3)=3$ 得 $2+c(3-2)^2=3\implies c=1$，故
> $$
> f(x)=2+(x-2)^2=x^2-4x+6.
> $$
> 检验：$f(2)=2$、$f'(2)=0$、$f(3)=3$，确有 $f(A)=\operatorname{diag}(2,2,3)=B$。

在每个广义特征子空间上，把半单部分指定为 $\lambda I$。用[[Bézout 恒等式与互素分解|互素因子构造的投影]] $P_\lambda$ 拼接即得 $S=\sum_\lambda\lambda P_\lambda$。余下的 $A-S$ 在每个分量上都幂零，取各幂零指数的最大值即可同时消去。

### 怎样选一个能把谱点变成模平方的矩阵

设 $\mathcal A\subseteq\mathcal B\subseteq M_n(\mathbb C)$ 为线性子空间，置
$$
\mathcal M=\{X:[X,\mathcal B]\subseteq\mathcal A\}.
$$
若 $X\in\mathcal M$ 且 $\operatorname{tr}(XY)=0$ 对每个 $Y\in\mathcal M$ 成立，则 $X$ 幂零。

**Step 1**　对 $X,\mathcal A,\mathcal B$ 同时换基，迹配对和交换子条件保持不变。设 $X=S+N$ 为 Jordan 形，其中 $S=\operatorname{diag}(a_i)$，$N$ 严格上三角且与 $S$ 交换。记 $D_H(Z)=HZ-ZH$。则
$$
D_X=D_S+D_N,\qquad D_S(E_{ij})=(a_i-a_j)E_{ij}.
$$
左乘与右乘 $N$ 交换且都在 $n$ 次后为零，二项式展开即得 $D_N^{2n-1}=0$。又 $D_S,D_N$ 交换，所以这是 $D_X$ 的 Jordan–Chevalley 分解。由半单部分的无常数项多项式表示，$D_S$ 是 $D_X$ 的无常数项多项式。因 $D_X\mathcal B\subseteq\mathcal A\subseteq\mathcal B$，有
$$
D_X^j\mathcal B\subseteq D_X\mathcal B\subseteq\mathcal A\quad(j\ge1)
\ \Longrightarrow\ D_S\mathcal B\subseteq\mathcal A .
$$

**Step 2**　现在取 $Y=\operatorname{diag}(\overline{a_i})$。只在有限个不同的差 $a_i-a_j$ 上插值，取多项式 $p$ 满足 $p(a_i-a_j)=\overline{a_i-a_j}$。差中含零，故 $p(0)=0$。对每个矩阵单位，
$$
p(D_S)E_{ij}=p(a_i-a_j)E_{ij}
=(\overline{a_i}-\overline{a_j})E_{ij}=D_YE_{ij}.
$$
因此 $D_Y=p(D_S)$。同第一步，每个 $D_S$ 的正次幂都将 $\mathcal B$ 映入 $\mathcal A$，故 $Y\in\mathcal M$。此时
$$
0=\operatorname{tr}(XY)=\sum_i |a_i|^2,
$$
所以 $S=0$。这里取共轭只针对 Jordan 坐标中的对角元，并未假定 $\mathcal M$ 对取伴随封闭。

---
[[30 单个矩阵的双中心化子定理|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[32 循环子空间与根子空间的几何分层|下一页]]
