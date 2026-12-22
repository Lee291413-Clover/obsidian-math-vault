---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
顺序: 97
---

## definition

设 $A=A^*\in\mathbb C^{n\times n}$，特征值按 $\lambda_1\ge\cdots\ge\lambda_n$ 排列。若 $U\in\mathbb C^{n\times k}$ 且 $U^*U=I_k$，称 $U^*AU$ 为 $A$ 在 $\operatorname{im}U$ 上的压缩。

## theorem

其特征值 $\mu_1\ge\cdots\ge\mu_k$ 满足
$$
\lambda_j\ge\mu_j\ge\lambda_{j+n-k}\quad(1\le j\le k),\qquad
\max_{U^*U=I_k}\operatorname{tr}(U^*AU)=\sum_{j=1}^k\lambda_j .
$$

## 证明

**Step 1**　由于 $\|Uy\|=\|y\|$，在 $\mathbb C^k$ 上求压缩矩阵的 Rayleigh 商等价于在 $L=\operatorname{im}U$ 内求 $A$ 的商 $R_A$。由[[16 Rayleigh 商与 Courant–Fischer 极值原理|Courant–Fischer 原理]]，
$$
\begin{aligned}
\mu_j&=\max_{\substack{S\subseteq L\\ \dim S=j}}\min_{0\ne x\in S}R_A(x)\le\lambda_j,\\
\mu_j&=\min_{\substack{S\subseteq L\\ \dim S=k-j+1}}\max_{0\ne x\in S}R_A(x)\ge\lambda_{n-k+j}.
\end{aligned}
$$
第二行去掉 $S\subseteq L$ 的限制后，子空间的维数仍是 $k-j+1=n-(n-k+j)+1$，这决定了下标。

**Step 2**　将各项上界相加，
$$
\operatorname{tr}(U^*AU)=\sum_{j=1}^k\mu_j\le\sum_{j=1}^k\lambda_j .
$$
以对应于 $\lambda_1,\ldots,\lambda_k$ 的一组标准正交特征向量为列，则 $U^*AU=\operatorname{diag}(\lambda_1,\ldots,\lambda_k)$，故上界可达。

**Step 3**　哪些子空间可以取到最大值？令 $P=UU^*$，$e_i$ 为 $A$ 的一组标准正交特征向量，记 $w_i=\|Pe_i\|^2$。由[[20 矩阵的迹、循环不变性与迹配对|迹的循环不变性]]，$\sum_iw_i=\operatorname{tr}P=k$，且 $\operatorname{tr}(U^*AU)=\sum_i\lambda_iw_i$。于是
$$
\sum_{i=1}^k\lambda_i-\operatorname{tr}(U^*AU)
=\sum_{i\le k}(\lambda_i-\lambda_k)(1-w_i)
+\sum_{i>k}(\lambda_k-\lambda_i)w_i .
$$
右端逐项非负。由 $1-w_i=\|(I-P)e_i\|^2$，取等恰好要求
$$
\bigoplus_{\lambda>\lambda_k}\ker(A-\lambda I)
\ \subseteq L\subseteq\
\bigoplus_{\lambda\ge\lambda_k}\ker(A-\lambda I),
$$
其中直和按不同特征值取。

## 证明的直观思路

只取一个方向时能得到最大特征值。若要求同时选出 $k$ 个正交方向，不能把最大的那个方向重复使用。投影的对角元 $w_i$ 正好记下了每个特征方向分到了多少，单个方向最多占一份，总共只能分 $k$ 份。

## 复盘

记 $s_k(A)=\sum_{i=1}^k\lambda_i(A)$。对另一个 Hermite 矩阵 $B$，取使 $A+B$ 达到最大值的 $U$，则
$$
s_k(A+B)=\operatorname{tr}(U^*AU)+\operatorname{tr}(U^*BU)
\le s_k(A)+s_k(B).
$$
等号成立恰当有同一个 $k$ 维子空间能使两项同时最优，不要求两矩阵有整组共同特征向量。取 $k=n$ 时恒为等号。若 $\lambda_k=\lambda_{k+1}$，第三步也说明最优子空间可以不唯一。

## 推广

### 由分块矩阵的对角元估计迹

设 $A,B\succeq0$，$f$ 在 $[0,\infty)$ 上凸且 $f(0)=0$。则
$$
\operatorname{tr} f(A+B)\ge \operatorname{tr} f(A)+\operatorname{tr} f(B).
$$
令 $U=[A^{1/2}\ \ B^{1/2}]$。则 $UU^*=A+B$，$H=U^*U$ 的对角块是 $A,B$。由[[07 矩形矩阵乘积的非零谱与特征多项式|矩形乘积的非零谱]]和 $f(0)=0$，有 $\operatorname{tr} f(H)=\operatorname{tr} f(A+B)$。

在两个坐标块内分别选 $A,B$ 的标准正交特征基，合为 $e_j$。于是 $\langle He_j,e_j\rangle$ 依次是两组特征值。将 $e_j$ 按 $H$ 的标准正交特征基 $u_i$ 展开，记特征值 $\lambda_i$。由标量凸性，
$$
f(\langle He_j,e_j\rangle)\le\sum_i|\langle e_j,u_i\rangle|^2 f(\lambda_i).
$$
对 $j$ 求和，每个 $i$ 的权重总和为一，便得所求。取 $f(t)=t^\gamma,\ \gamma\ge1$ 得到幂迹不等式。若 $\gamma>1$，则严格凸性使取等当且仅当每个 $e_j$ 只落在 $H$ 的一个特征空间内。也就是这组基同时对角化了 $H$。因两个对角块在各自的基中已经对角化，这等价于非对角块为零，即
$$
A^{1/2}B^{1/2}=0
\ \Longleftrightarrow\ \operatorname{im}B^{1/2}\subseteq\ker A^{1/2}
\ \Longleftrightarrow\ \operatorname{im}B\subseteq\ker A
\ \Longleftrightarrow\ AB=0.
$$
中间用到半正定平方根保持核与像。

## 高阶/现代视角

### 迹接近最大值时，子空间能偏离多远

设 $k<n$，谱隙 $\delta=\lambda_k-\lambda_{k+1}>0$。令 $P$ 为前 $k$ 个特征方向上的正交投影，$Q=UU^*$ 为任一秩 $k$ 的正交投影。取相应的标准正交特征基 $v_i$，写 $w_i=\|Qv_i\|^2$。则
$$
a=\sum_{i\le k}(1-w_i)=\sum_{i>k}w_i=k-\operatorname{tr}(PQ).
$$
前一组损失的每份权至少值 $\lambda_k$，后一组补回的每份权至多值 $\lambda_{k+1}$。所以
$$
\begin{aligned}
s_k(A)-\operatorname{tr}(QA)
&\ge\delta a
=\frac{\delta}{2}\|P-Q\|_F^2\\
&=\delta\sum_{j=1}^k\sin^2\theta_j .
\end{aligned}
$$
第一处等号用 $P^2=P,Q^2=Q$ 展开平方。第二处用[[10 余弦正弦分解与两个子空间的主角|主角公式]]，$\operatorname{tr}(PQ)$ 正是两组正交基之间的内积矩阵的奇异值平方和。

只把 $v_k$ 向 $v_{k+1}$ 旋转 $\theta$，其余方向不动，损失恰为 $\delta\sin^2\theta$，故系数不能提高。若 $\delta=0$，同一旋转可以改变子空间而毫无损失。

## 可提炼出的技术和思想

要估计前几个特征值的和，把它写成对一族固定投影求 $\operatorname{tr}(PA)$ 的最大值。于是对 $A$ 的线性关系可以先在每个 $P$ 上使用，再取上界。要找取等空间，就把分界值 $\lambda_k$ 乘以总权重后减掉，让每一项都留下[[保留非负余项与取等条件|非负差额]]。

把特征方向按特征值降序排列。每个方向最多放一份权，总质量为 $k$。把还没放满的前段与后段交换质量，和不会减小。这是[[单交点比较法与矩估计|单交点比较]]的离散形式。若在分界值处有重根，质量可在对应特征空间内重分配，因而最优投影可能不唯一。

## 应用和例子

三阶实对称矩阵限制到二维平面上，两个压缩特征值相等时只能同时等于中间特征值。[[18 二次曲面的圆截面与限制二次型|二次曲面的圆截面]]把这个必要条件转化为平面方向的限制。

### 把一个极值向量分别投到两个坐标块

设 $M=\begin{pmatrix}A&B\\B^*&C\end{pmatrix}$ 自伴，两对角块均非空。则
$$
\lambda_{\min}(M)+\lambda_{\max}(M)
\le \lambda_{\max}(A)+\lambda_{\max}(C).
$$
取 $M$ 的最大特征值对应的单位向量 $(x,y)$。各块分别取单位向量 $u,v$，方向与 $x,y$ 一致，某分量为零时该块任选单位向量。在 $(u,0),(0,v)$ 张成的平面上作压缩，
$$
H=\begin{pmatrix}u^*Au&u^*Bv\\v^*B^*u&v^*Cv\end{pmatrix}.
$$
此平面包含最大特征向量，故 $\lambda_{\max}(H)=\lambda_{\max}(M)$。再由 Rayleigh 商，
$$
\begin{aligned}
\lambda_{\min}(M)+\lambda_{\max}(M)
&\le\lambda_{\min}(H)+\lambda_{\max}(H)=\operatorname{tr}H\\
&=u^*Au+v^*Cv\le\lambda_{\max}(A)+\lambda_{\max}(C).
\end{aligned}
$$

---
[[16 Rayleigh 商与 Courant–Fischer 极值原理|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[18 二次曲面的圆截面与限制二次型|下一页]]
