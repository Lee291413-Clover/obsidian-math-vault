---
tags:
- math
- 拓扑
- 类型/定理
顺序: 145
出处: 拓扑.docx
原稿段: 348–349
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## 命题

定理 局部可度量化+T3+Lindelof $\Rightarrow$ 可度量化

## proof

**Step 1**　（缩小局部可度量邻域并取可数子覆盖）　对每个 $x\in X$，先取可度量化的开邻域 $U_x$，再由正则性将邻域连同闭包缩进 $U_x$ 内部；利用 $X$ 的 Lindelöf 性从 $\{V_x\}_{x\in X}$ 中抽出可数子覆盖：

$$
\begin{aligned}
\forall\,x\in X,\ \exists\,V_x\text{ 开}: &\quad x\in V_x\subseteq\overline{V_x}\subseteq U_x\quad (U_x\text{ 可度量化}), \\
X\text{ 为 Lindelöf} &\implies \exists\,\{x_n\}_{n=1}^\infty:\quad X = \bigcup_{n=1}^\infty V_n \qquad (V_n:=V_{x_n},\ U_n:=U_{x_n}).
\end{aligned}
$$

**Step 2**　（导出每个 $V_n$ 的第二可数性）　每个 $\overline{V_n}$ 既是 Lindelöf 空间 $X$ 的闭子空间，又是可度量化空间 $U_n$ 的子空间，从而同时兼具 Lindelöf 性与可度量化性：

$$
\left.
\begin{aligned}
\overline{V_n}\subseteq X\text{ 闭} &\implies \overline{V_n}\text{ 为 Lindelöf} \\
\overline{V_n}\subseteq U_n &\implies \overline{V_n}\text{ 可度量化}
\end{aligned}
\right\}
\implies \overline{V_n}\text{ 第二可数} \implies V_n\subseteq\overline{V_n}\text{ 第二可数}.
$$

其中由「可度量化 $+$ Lindelöf $\implies$ 第二可数」依据[[24 度量空间中可分、Lindelöf 与第二可数的等价性|度量空间中可分、Lindelöf 与第二可数的等价性]]。

**Step 3**　（合并可数基并套用 Urysohn 度量化）　设 $\mathcal B_n$ 为 $V_n$ 的可数基（因 $V_n$ 在 $X$ 中开，各 $B\in\mathcal B_n$ 也在 $X$ 中开），合并为总族 $\mathcal B$：

$$
\begin{aligned}
\mathcal B &:= \bigcup_{n=1}^\infty \mathcal B_n, \qquad |\mathcal B|\le\aleph_0, \\
\forall\,U\text{ 开},\ \forall\,x\in U,\ \exists\,n:\ x\in U\cap V_n &\implies \exists\,B\in\mathcal B_n\subseteq\mathcal B:\ x\in B\subseteq U\cap V_n\subseteq U.
\end{aligned}
$$

因此 $\mathcal B$ 是 $X$ 的可数基；结合 $T_3$ 条件，由[[23 Urysohn 度量化与嵌入|Urysohn 度量化与嵌入]]即得 $X$ 可度量化。

## 证明的直观思路

各局部开邻域虽然各自带有度量，但在交叠处这些度量未必相容，不能直接拼接。由于目标只是证明空间存在某个相容度量，不妨绕开直接拼距离的做法：先从每个局部可度量邻域提取出可数基，合并为整个空间的可数基，再套用全局度量化定理。

## 复盘

### 为什么先把邻域缩小

之所以必须先缩小一次邻域，是因为开子空间未必继承 Lindelöf 性，直接看 $U_n$ 无法保证它仍是 Lindelöf 空间，而闭子空间 $\overline V_n$ 则必然继承 Lindelöf 性。若缺少 Lindelöf 条件，则需改用仿紧性构造局部有限加细，见 [[42 Smirnov 度量化定理|Smirnov 度量化定理]]。

---
[[25 紧 Hausdorff 空间的可度量化判据|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[27 局部有限族与加细|下一页]]
