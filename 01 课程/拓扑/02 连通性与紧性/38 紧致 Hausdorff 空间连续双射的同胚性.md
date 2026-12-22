---
tags:
- math
- 拓扑
- 类型/定理
顺序: 103
出处: 拓扑.docx
原稿段: 177–178
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## theorem

定理 连续双射 $f:X\to Y$ , $X$ 紧致, $Y$ 豪斯多夫 $\Rightarrow f$ 是同胚

## proof

**Step 1**　**证 $f$ 是闭映射。** 任取闭集 $F\subseteq X$，沿「闭子集 $\to$ 紧集 $\to$ 连续像紧 $\to$ Hausdorff 中闭」依次传递：

$$
F\subseteq X\text{ 闭} \xrightarrow{\ X\text{ 紧}\ } F\text{ 紧} \xrightarrow{\ f\text{ 连续}\ } f(F)\text{ 紧} \xrightarrow{\ Y\text{ Hausdorff}\ } f(F)\subseteq Y\text{ 闭}.
$$

**Step 2**　**由双射性导出逆映射连续。** 记逆映射 $g:=f^{-1}:Y\to X$。对任意闭集 $F\subseteq X$，逆映射原像恰为正向像集：

$$
g^{-1}(F) = f(F)\quad\text{（在 } Y\text{ 中闭）} \implies g = f^{-1}\text{ 连续}.
$$

因此 $f$ 是同胚。

双射条件只在最后一步将像集改写为逆映射原像时用到；去掉双射假设，第一步本身就证明了[[37 紧致 Hausdorff 空间连续映射的闭性|紧至 Hausdorff 空间连续映射的闭性]]。在实际应用中，例如证明将区间两端粘合得到圆周，通常正是先构造连续双射，再借助本定理省去直接验证逆映射连续的繁琐工作。

## 证明的直观思路

要验证逆映射连续，等价于检验 $X$ 中每个闭集在逆映射下的原像都在 $Y$ 中闭。对双射而言，逆映射的原像恰好就是正向映射的像；借助定义域的紧致性与目标空间的 Hausdorff 性，正好可以把闭性传递到像空间。

## 复盘

### 两个条件各在何处用到

若去掉定义域的紧致性，映射 $f:[0,2\pi)\to S^1,\ t\mapsto e^{it}$ 是连续双射，但不是同胚：当 $n\to\infty$ 时 $e^{i(2\pi-1/n)}\to 1$，而它们的原像 $2\pi-1/n$ 并不趋于 $f^{-1}(1)=0$——在点 $1$ 附近，圆周上一段小弧的两侧分别对应靠近 $0$ 与靠近 $2\pi$ 的角度。

若去掉目标空间的 Hausdorff 性，将带离散拓扑的二点集通过恒等映射双射到同一底集上的平凡拓扑，它显然是连续双射，但单点闭集的像不再是闭集，逆映射不连续。这两个反例正好分别击破了第一步中的「闭集紧」与「紧集闭」。

## 应用和例子

### 紧 Hausdorff 拓扑的极大性与极小性

设 $\tau\subseteq\sigma$ 是同一集合 $X$ 上的两套拓扑。

**Step 1**

由于 $\sigma$ 较细，恒等映射 $\mathrm{id}:(X,\sigma)\to(X,\tau)$ 连续。由[[36 紧致性在连续映射下的保持|连续像保持紧性]]和不交开邻域的定义，
$$
\begin{aligned}
(X,\sigma)\ \text{紧}&\ \Longrightarrow\ (X,\tau)\ \text{紧},\\
(X,\tau)\ \text{为 Hausdorff 空间}&\ \Longrightarrow\ (X,\sigma)\ \text{为 Hausdorff 空间}.
\end{aligned}
$$

**Step 2**

若较细的 $\sigma$ 紧，较粗的 $\tau$ 满足 Hausdorff 公理，上述连续双射就是同胚。故
$$
\mathrm{id}^{-1}:(X,\tau)\to(X,\sigma)\ \text{连续}
\ \Longrightarrow\ \sigma\subseteq\tau\ \Longrightarrow\ \sigma=\tau .
$$
将紧 Hausdorff 拓扑严格细化会失去紧性，严格粗化会失去 Hausdorff 性。因此同一底集上不同的紧 Hausdorff 拓扑按包含关系不可比。

---
[[37 紧致 Hausdorff 空间连续映射的闭性|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[39 管状引理与紧因子投影的闭性|下一页]]
