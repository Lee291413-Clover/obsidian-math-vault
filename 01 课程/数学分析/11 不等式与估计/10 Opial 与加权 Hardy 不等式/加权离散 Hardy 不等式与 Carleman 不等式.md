---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 细讲
知识大类: "不等式与估计"
大类序号: 11
专题: "Opial 与加权 Hardy 不等式"
专题序号: 10
专题内顺序: 6
专题内总数: 7
顺序: 533
---

## theorem

设 $\lambda_j>0$，$\Lambda_j=\sum_{i=1}^j\lambda_i$，$A_j=\sum_{i=1}^j\lambda_i a_i/\Lambda_j$。对 $p>1$ 取 $a_j\ge0$，对 $p<0$ 取 $a_j>0$。令 $K=p/(p-1)$。则
$$
\sum_{j=1}^N\lambda_j A_j^p+K\Lambda_N A_N^p
\le K^p\sum_{j=1}^N\lambda_j a_j^p .
$$
去掉左侧末项时，右侧的常数 $K^p$ 仍是对所有 $N$ 和所有权重成立的最佳常数。

对非负数列还有加权 Carleman 不等式
$$
\sum_{j\ge1}\lambda_j
\left(\prod_{i=1}^j a_i^{\lambda_i}\right)^{1/\Lambda_j}
\le e\sum_{j\ge1}\lambda_j a_j .
$$
当右端有限时，等号只在全部 $a_i=0$ 时成立。这里 $e$ 也不能一致地减小。

## 证明

**Step 1**　记 $B_0=0$，对 $j\ge1$ 记 $B_j=\Lambda_j A_j^p$。两段指数范围内 $t^p$ 均下凸。对 $j\ge2$，在 $A_j$ 处作切线，
$$
A_{j-1}^p\ge A_j^p+pA_j^{p-1}(A_{j-1}-A_j).
$$
利用 $\Lambda_j A_j-\Lambda_{j-1}A_{j-1}=\lambda_j a_j$，
$$
\begin{aligned}
B_j-B_{j-1}
&\le\lambda_j A_j^p+p A_j^{p-1}\Lambda_{j-1}(A_j-A_{j-1})\\
&=p\lambda_j A_j^{p-1}a_j-(p-1)\lambda_j A_j^p .
\end{aligned}
$$
$j=1$ 时由 $A_1=a_1$ 直接有 $B_1-B_0=p\lambda_1 A_1^{p-1}a_1-(p-1)\lambda_1 A_1^p$。

**Step 2**　再将同一条切线与 $K a_j$ 比较，
$$
\begin{aligned}
(Ka_j)^p&\ge A_j^p+pA_j^{p-1}(Ka_j-A_j),\\
p A_j^{p-1}a_j&\le K^{p-1}a_j^p+\frac{p-1}{K}A_j^p .
\end{aligned}
$$
由于 $(p-1)(1-1/K)=1/K$，代入第一步并乘 $K>0$ 得
$$
\lambda_j A_j^p+K(B_j-B_{j-1})
\le K^p\lambda_j a_j^p .
$$
求和后中间各项消去。全程只除以正数 $K$，所以 $p<0$ 时不另行改变方向。

**Step 3**　取 $\lambda_j=1,\ a_j=j^{-1/p}$。由[[幂对数级数的部分和与尾和渐近|幂和的主项]]，
$$
\frac{A_j}{a_j}=\frac{\sum_{i=1}^ji^{-1/p}}{j^{1-1/p}}\longrightarrow K.
$$
分母的和 $\sum_{j\le N}a_j^p=\sum_{j\le N}1/j$ 发散，将前面固定有限项分离，就有
$$
\frac{\sum_{j\le N}A_j^p}{\sum_{j\le N}a_j^p}
=\frac{\sum_{j\le N}j^{-1}(A_j/a_j)^p}{\sum_{j\le N}j^{-1}}\longrightarrow K^p.
$$

**Step 4**　用 $a_i^{1/p}$ 替换 $a_i$，令 $p\to+\infty$。对固定的 $j$，若前 $j$ 项均为正，记 $G_j=\prod_{i=1}^j a_i^{\lambda_i/\Lambda_j}$，则
$$
p\ln\left(\sum_{i=1}^j\frac{\lambda_i}{\Lambda_j}e^{(\ln a_i)/p}\right)
=\sum_{i=1}^j\frac{\lambda_i}{\Lambda_j}\ln a_i+O_j(1/p)
\longrightarrow\ln G_j .
$$
若含零项，括号内极限小于一，取 $p$ 次幂后也趋于 $G_j=0$。由 $K^p\to e$，第二步逐项变为
$$
\lambda_j G_j+\Lambda_j G_j-\Lambda_{j-1}G_{j-1}
\le e\lambda_j a_j .
$$
约定初始项 $\Lambda_0G_0=0$。若并非全零，记 $r$ 为第一个正项的下标。在 $j=r$ 处，左边为 $2\lambda_1a_1$（$r=1$）或零（$r>1$），都严格小于右边。记此处差额为 $\delta>0$。对任意 $N\ge r$ 求和得
$$
\sum_{j=1}^N\lambda_jG_j+\Lambda_N G_N+\delta
\le e\sum_{j=1}^N\lambda_ja_j .
$$
舍去 $\Lambda_N G_N\ge0$ 再令 $N\to\infty$，右端有限时仍有严格差额。全零时显然取等。

> [!note]- Remark
> 上面的 $O_j(1/p)$ 只对固定的 $j$ 有效。先在每一条有限的局部不等式中令 $p\to\infty$，便无须把这个余项对无穷多个 $j$ 求和。

**Step 5**　取单位权，$a_j=1/j$ 到 $N$ 为止，之后全部取零。由[[Wallis 公式的修正项与 Stirling 公式|Stirling 公式]]，$G_j=(j!)^{-1/j}\sim e/j$（$j\le N$）。从 $j=N+1$ 起 $G_j=0$。由第三步同样的加权平均，
$$
\frac{\sum_{j\ge1} G_j}{\sum_{j\ge1} a_j}
=\frac{\sum_{j=1}^N j^{-1}\,[j(j!)^{-1/j}]}{\sum_{j=1}^N j^{-1}}
\longrightarrow e .
$$
故 $e$ 最佳。

## 证明的直观思路

把每个平均直接用 Jensen 不等式估计，再交换求和，固定的 $a_i^p$ 会在以后所有平均中重复出现。等权时它会积累一个调和和，常数随 $N$ 增大。相邻平均的分子却只相差 $\lambda_j a_j$，所以要先估计 $\Lambda_j A_j^p$ 的增量。第一条切线留下混合项，第二条切线才把它和原数列比较。

## 复盘

为什么比较点选 $K a_j$？若改为 $c a_j$，消去混合项后得到的系数是 $c^p/[(p-1)(c-1)]$。要求 $(p-1)(c-1)>0$，对数导数为 $p/c-1/(c-1)$，在 $c=K$ 处由负变正。这个选择和[[Hardy 平均算子的积分不等式与最佳常数|连续 Hardy 不等式]]中的临界幂 $x^{-1/p}$ 相合。负指数中取 $p=-1$，便得到前缀调和平均之和至多为原数列和的两倍，只需把 $a_j$ 再换成倒数。

## 可提炼出的技术和思想

遇到累计平均时，试用 $\Lambda_j A_j-\Lambda_{j-1}A_{j-1}=\lambda_j a_j$ 恢复单项。作[[望远镜求和]]之前先记下最后一个端点的系数，它携带着有限截断时可保留的改进量。

## 应用和例子

### 倒数和控制哪些平均

若 $b_j>0$，在 $p>1$ 的不等式中取 $\lambda_j=b_j,\ a_j=1/b_j$。分子里的每个乘积都等于一，故
$$
\sum_{j\ge1}\frac{j^p b_j}{(b_1+\cdots+b_j)^p}
\le \left(\frac p{p-1}\right)^p\sum_{j\ge1}\frac1{b_j^{p-1}}.
$$
特别地，$p=2$ 时，只需 $\sum 1/b_j<\infty$，右边就是这一和的四倍。

另一个方向是 $\sum_{k\le n}k^\alpha b_k$ 整体出现在分母，$\alpha\ge0$。只留 $n/2<k\le n$ 的项，权重就都与 $n^\alpha$ 同阶。再由 Cauchy 不等式，
$$
\frac{n^{\alpha+1}}{\sum_{k\le n}k^\alpha b_k}
\le \frac{2^\alpha n}{\sum_{n/2<k\le n}b_k}
\le \frac{2^{\alpha+2}}n\sum_{n/2<k\le n}\frac1{b_k}.
$$
固定 $k$ 的权重只出现于 $k\le n<2k$，$\sum_{n=k}^{2k-1}1/n\le1$。所以对 $n$ 求和后，右端至多为 $2^{\alpha+2}\sum 1/b_k$。若从第一项起平均，同一个倒数会反复出现，变成无法控制的调和尾和。

若 $a_k>0$ 且 $\sum a_k<\infty$，在上述后一半区间上取 $b_k=1/a_k$，Cauchy 不等式直接给出
$$
\frac{n^2}{\sum_{k=1}^n1/a_k}\le4\sum_{n/2<k\le n}a_k\longrightarrow0 .
$$
若从首项开始取 Cauchy 不等式，只能得到有界性。

### 哪种权能让无限和达到最大值

设 $a_k>0,\ \sum_{k\ge1}a_k=1$，求
$$
S=\sum_{n\ge1}\frac{n}{2^n}(a_1\cdots a_n)^{1/n}
$$
的最大值。若直接用算术平均代替几何平均，最后各个 $a_k$ 的系数不同。先把 $a_k$ 写成 $r^k b_k$，其中 $0<r<1$。对 $b_1,\ldots,b_n$ 用算术几何平均不等式，交换非负项的求和次序，得到
$$
\begin{aligned}
S&\le\sum_{n\ge1}2^{-n}r^{(n+1)/2}\sum_{k=1}^nr^{-k}a_k\\
&=\frac{\sqrt r}{1-\sqrt r/2}
\sum_{k\ge1}\left(\frac1{2\sqrt r}\right)^k a_k .
\end{aligned}
$$
令 $2\sqrt r=1$ 使各系数相同，得到 $S\le2/3$。取等要求每个初段的 $b_k$ 全相等，故必须且只须 $a_k=3\cdot4^{-k}$。这里先由换序后的系数反求权重，等号数列也就随之确定。

> [[00 不等式与估计总览|11 · 不等式与估计]]　›　[[00 不等式与估计总览#10 · Opial 与加权 Hardy 不等式|Opial 与加权 Hardy 不等式]]　·　专题内顺序 **06 / 07**

---
[[Hilbert 积分不等式与齐次核的最佳常数|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[左端为零函数的加权积分与梯度估计|下一页]]
