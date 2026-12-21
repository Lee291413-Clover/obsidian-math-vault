---
tags:
- math
- 实分析
- 类型/定义
顺序: 242
出处: 实分析.docx
原稿段: 1151–1152
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

**Definition:**  Lebesgue set 

$$
L_{f}:=\{x:\mathop{\lim}\limits_{r\to0}\frac{1}{m(B(r,x))}\int_{B(r,x)}|f(y)-f(x)|dy=0\}
$$

称这样的 $x$ 为 $f$ 的 **Lebesgue 点**。由于要求的是平均**绝对误差**趋于零，不同方向上的正负偏差不能相互抵消。由积分三角不等式，

$$
\begin{aligned}&|A_rf(x)-f(x)|\\&\quad \le\frac1{m(B(x,r))}\int_{B(x,r)}|f(y)-f(x)|\,dy,\end{aligned}
$$

因此成为 Lebesgue 点比球平均 $A_rf(x)\to f(x)$ 更强。

反之，在某个固定点上球平均收敛并不保证该点是 Lebesgue 点。例如在实线上取 $f=\operatorname{sgn}x$ 并令 $f(0)=0$：原点两侧正负相抵，每个对称区间上的球平均都恒为零，但平均绝对误差恒为 $1$，故原点不是 Lebesgue 点。

当 $f=\mathbf{1}_E$ 且 $x\in E$ 时，平均绝对误差正好等于 $m(B(x,r)\setminus E)/m(B(x,r))$。因此 $x$ 成为 $\mathbf{1}_E$ 的 Lebesgue 点，等价于 $E$ 在以 $x$ 为心的球内体积占比趋于 $1$（即 $x$ 为 $E$ 的密度点）。这也从局部几何上刻画了集合边界：若 $x$ 位于半空间边界上，任意小球内 $E$ 与 $E^c$ 恰好各占一半，因而 $x$ 不可能是该指示函数的 Lebesgue 点。

## 注意

若 $f=g$ 几乎处处，每个球上的积分都相同，故球平均有极限的点集与代表元无关。可在原点取 $f\equiv0$、$g=\chi_{\{0\}}$ 作比较。两者球平均处处为零，但在原点，$g$ 的平均绝对偏差恒为一。[[模零等价与代表元的选择]]在这里要区分极限存在与极限是否等于指定点值。

---
[[06 球平均的几乎处处收敛（Lebesgue 微分推论）|上一页]]　·　[[实分析导读|实分析目录]]　·　[[08 Lebesgue 点的几乎处处存在性|下一页]]
