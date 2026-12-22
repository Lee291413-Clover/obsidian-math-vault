---
tags:
  - math
  - 线性代数
  - 类型/定理
  - 细讲
顺序: 102
---

## theorem

设 $A,B$ 为 $n$ 阶正定 Hermite 矩阵，$0<t<1$。则
$$
\begin{aligned}
\det(A+B)^{1/n}&\ge(\det A)^{1/n}+(\det B)^{1/n},\\
\ln\det((1-t)A+tB)&\ge(1-t)\ln\det A+t\ln\det B .
\end{aligned}
$$
第一式取等当且仅当 $B=cA$，$c>0$。第二式取等当且仅当 $A=B$。

## 证明

**Step 1**　由[[19 正定矩阵对的同时相合与广义特征值|正定矩阵对的同时相合]]，取 $Q$ 使 $Q^*AQ=I,\ Q^*BQ=\operatorname{diag}(\lambda_i)$，各 $\lambda_i>0$。相合使每个行列式乘上 $|\det Q|^2$，所以第一式两端乘同一个正数，第二式两端加同一个实数。只需证明
$$
\left(\prod_i(1+\lambda_i)\right)^{1/n}\ge 1+\left(\prod_i\lambda_i\right)^{1/n},
\qquad
\sum_i\ln(1-t+t\lambda_i)\ge t\sum_i\ln\lambda_i .
$$

**Step 2**　记 $g=(\prod_i\lambda_i)^{1/n}$。把 $\prod_i(1+\lambda_i)$ 按选取的 $\lambda$ 的个数展开。所有含 $j$ 个因子的乘积共 $\binom nj$ 项，每个 $\lambda_i$ 出现 $\binom{n-1}{j-1}$ 次。故对 $1\le j\le n$，
$$
\frac{1}{\binom nj}\sum_{|S|=j}\prod_{i\in S}\lambda_i
\ge\left(\prod_i\lambda_i\right)^{\binom{n-1}{j-1}/\binom nj}
=g^j .
$$
加上常数项求和，得下界 $(1+g)^n$。取等时仅看 $j=1$ 便知所有 $\lambda_i$ 相同，反之显然。这恰好等价于 $B=cA$。

**Step 3**　第二式逐项使用 $\ln$ 的严格凹性，$\ln((1-t)\cdot1+t\lambda_i)\ge t\ln\lambda_i$。取等需要每个 $\lambda_i=1$，即 $A=B$。

## 证明的直观思路

两个矩阵不一定能在同一组正交坐标中对角化。行列式在相合时多出的因子只依赖于换基矩阵，因而可以放开正交限制，把一个矩阵先变成单位阵。此后第一式比较各阶乘积的平均，第二式比较各方向的对数。

## 复盘

第一式用于 $(1-t)A,tB$ 就得到 $\det^{1/n}$ 的凹性。它是一次齐次函数，在同一条正射线上必为线性函数，所以不能严格凹。取对数以后，这条射线上的不等式也可以变成严格的。

对于半正定矩阵，给 $A,B$ 分别加 $\varepsilon I$ 再取极限可保留第一式。此时若两者有公共非零核向量，三个行列式全为零，即使不成比例仍然取等，例如 $\operatorname{diag}(1,0,0)$ 和 $\operatorname{diag}(0,1,0)$。

## 补充

### 对数行列式的凹性有多强

令 $H=B-A,\ X(t)=A+tH,\ f(t)=\ln\det X(t)$。沿这条线段用[[07 矩阵微分、迹与行列式的导数|行列式的导数]]，并对 $X^{-1}X=I$ 求导，得到
$$
\begin{aligned}
f'(t)&=\operatorname{tr}(X^{-1}H),\\
-f''(t)&=\operatorname{tr}(X^{-1}HX^{-1}H)
=\|X^{-1/2}HX^{-1/2}\|_F^2 .
\end{aligned}
$$
最后一步用到中间的矩阵是自伴的。设 $A,B\le MI$，则 $X(t)\le MI$。在 $X(t)$ 的标准正交特征基下，上式是 $\sum_{i,j}|h_{ij}|^2/(\lambda_i\lambda_j)$，故至少为 $c=\|H\|_F^2/M^2$。对凹函数 $f(t)+ct^2/2$ 用弦线不等式，便有
$$
f(t)-(1-t)f(0)-tf(1)
\ge\frac{t(1-t)}{2M^2}\|B-A\|_F^2 .
$$
所以只要谱有共同上界，弦线与曲线之间的距离就能反过来控制矩阵之差。

## 其它视角

作代换 $\lambda_i=e^{s_i}$。函数 $\phi(s)=\ln(1+e^s)$ 满足 $\phi''(s)=e^s/(1+e^s)^2>0$。在 $\bar s$ 处写[[凸性与支撑线：从割线单调到正则性|凸函数的支撑线]]并对 $s_i$ 求和，得到 $\sum_i\phi(s_i)\ge n\phi(\bar s)$。重新取指数正好是第一式。这个证法把乘积的几何平均化为对数坐标下的算术平均。

## 可提炼出的技术和思想

对可逆的 $S$，先写[[相合变换与正定二次型的标准化|相合变换]]的公共因子。$\det(S^*AS)^{1/n}=|\det S|^{2/n}\det(A)^{1/n}$，故一次齐次的行列式不等式两边都乘以同一个正数。取对数时则都增加 $2\log|\det S|$，这次要靠两项权重之和为一来消去。

---
[[21 Fischer 行列式不等式与分组体积|上一页]]　·　[[线性代数导读|线性代数目录]]　·　[[23 Löwner–Heinz 不等式与矩阵分数次幂的保序性|下一页]]
