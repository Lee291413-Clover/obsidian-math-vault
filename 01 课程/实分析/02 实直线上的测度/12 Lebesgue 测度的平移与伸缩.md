---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 58
出处: 实分析.docx
原稿段: 360–362
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

**Theorem:** Lebesgue measure space $(\mathbb{R},\mathcal{L},m)$

$m(E+s)=m(E)$ $m(rE)=|r|m(E)$ $m(AE)=|\det(A)|m(E)$

记 $E+s=\{x+s:x\in E\}$，$rE=\{rx:x\in E\}$。前两式在实线上，末式中 $A$ 是 $\mathbb R^n$ 上的线性变换，$m$ 表示 $n$ 维体积。

奇异矩阵的像测度为零，此时若 $m_n(E)=\infty$，乘积按 $0\cdot\infty=0$ 解释。

## 直观理解

将区间 $[1,3]$ 乘以 $-2$ 会得到 $[-6,-2]$：左右顺序虽然颠倒，长度却只是从 $2$ 放缩为 $4$。高维情形中行列式同样同时记录了体积伸缩与定向翻转，测度只取其绝对值；而平移保持一切相对位置，体积自然不变。

## proof

**Step 1**　**对任意子集建立一维仿射变换的外测度公式。** 设 $T(x)=rx+s$（$r\ne0$）。任取 $E\subseteq\mathbb R$ 的一列区间覆盖 $E\subseteq\bigcup_{j=1}^\infty I_j$，则 $\{T(I_j)\}$ 覆盖 $T(E)$，且每个像区间的长度满足 $m(T(I_j))=|r|\,m(I_j)$，于是

$$
m^*\bigl(T(E)\bigr)\le\sum_{j=1}^{\infty}m\bigl(T(I_j)\bigr)=|r|\sum_{j=1}^{\infty}m(I_j).
$$

对所有覆盖取下确界得 $m^*(T(E))\le|r|\,m^*(E)$。再对逆仿射变换 $T^{-1}(y)=r^{-1}(y-s)$ 与集合 $T(E)$ 套用同一不等式，得

$$
m^*(E)=m^*\bigl(T^{-1}(T(E))\bigr)\le |r|^{-1}m^*\bigl(T(E)\bigr) \implies |r|\,m^*(E)\le m^*\bigl(T(E)\bigr).
$$

两方向合并即对任意子集 $E\subseteq\mathbb R$ 成立

$$
m^*\bigl(T(E)\bigr)=|r|\,m^*(E).
$$

**Step 2**　**验证可测性在 $T$ 下的保持。** 若 $E\in\mathcal L$ 且 $r\ne0$，任取测试集 $H\subseteq\mathbb R$ 并记 $G=T^{-1}(H)$。由于 $T$ 是双射，$H\cap T(E)=T(G\cap E)$ 且 $H\setminus T(E)=T(G\setminus E)$，代入 Step 1 的外测度公式及 $E$ 的[[32 Carathéodory 可测性|分割等式]]：

$$
\begin{aligned}
m^*(H) &= m^*\bigl(T(G)\bigr) = |r|\,m^*(G) \\
&= |r|\Bigl(m^*(G\cap E)+m^*(G\setminus E)\Bigr) \\
&= m^*\bigl(T(G\cap E)\bigr)+m^*\bigl(T(G\setminus E)\bigr) \\
&= m^*\bigl(H\cap T(E)\bigr)+m^*\bigl(H\setminus T(E)\bigr).
\end{aligned}
$$

故 $T(E)\in\mathcal L$ 且 $m(T(E))=|r|\,m(E)$。特别地，取 $r=1$ 得平移不变性 $m(E+s)=m(E)$，取 $s=0$ 得伸缩性 $m(rE)=|r|\,m(E)$；而当 $r=0$ 时，$0\cdot E$ 为 $\varnothing$ 或 $\{0\}$，均有 $m(0\cdot E)=0=0\cdot m(E)$。

**Step 3**　**高维线性变换 $m(AE)=|\det A|\,m(E)$。** 当 $\det A\ne 0$ 时，借助初等矩阵分解与截面积分的完整证明见[[30 可逆线性变换下的体积与积分|可逆线性变换下的体积与积分]]。当 $\det A=0$ 时，像空间 $W=A(\mathbb R^n)$ 是真子空间，必包含于某个超平面 $H=\{x\in\mathbb R^n:\langle v,x\rangle=0\}$（$v=(v_1,\dots,v_n)\ne 0$）。不妨设 $v_n\ne 0$，则对每个固定前 $n-1$ 个坐标 $x'=(x_1,\dots,x_{n-1})\in\mathbb R^{n-1}$，截面仅含单点：

$$
H_{x'}=\{x_n\in\mathbb R:(x',x_n)\in H\}=\left\{-\frac{1}{v_n}\sum_{k=1}^{n-1}v_k x_k\right\} \implies m_1(H_{x'})=0.
$$

由[[09 Tonelli 定理|Tonelli 定理]]得超平面测度为零：

$$
m_n(H)=\int_{\mathbb R^{n-1}} m_1(H_{x'})\,dm_{n-1}(x')=0.
$$

因为 $AE\subseteq H$ 且 $n$ 维 Lebesgue 测度完备，所以 $AE$ 可测且 $m_n(AE)=0=|\det A|\,m_n(E)$。

## 证明的直观思路

先考察仿射变换对单个区间长度的作用，再把同一变换作用到整套覆盖上：正向变换得到外测度上界，逆变换得到反向不等式。得出对任意子集都成立的外测度伸缩公式后，再回头验证可测集的像仍满足分割等式。

## 复盘

### 这里能反复使用的办法

连续映射直接控制的是开集的**原像**，单凭连续性并不能断言一般可测集的**像**仍然可测。Step 1 特意先对所有子集建立外测度等式，正是为了让 Step 2 有权把任意测试集 $H$ 拉回成 $G=T^{-1}(H)$；而遇到不可逆的奇异线性变换时，虽然没有逆变换可拉回，但像集完全落入零测超平面这一事实提供了另一条证明路径。

## 可提炼出的技术和思想

对于 $a\ne0$，把 $E\mapsto m(aE+b)$ 视为一个新测度。它仍平移不变，因为原集合平移 $h$ 只使像集平移 $ah$。由[[对称性与测度的唯一性]]，只须再算单位区间的像。这也能解释为什么反向的 $m\{x:ax+b\in E\}$ 会带因子 $1/|a|$。

---
[[11 可测集的有限开区间对称差逼近|上一页]]　·　[[实分析导读|实分析目录]]　·　[[13 正测度集的区间高密度引理|下一页]]
