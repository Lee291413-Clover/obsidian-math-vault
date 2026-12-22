---
tags:
- math
- 拓扑
- 类型/命题
顺序: 162
出处: 拓扑.docx
原稿段: 265–266
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## proposition

Proposition:

Lindelof空间的连续像是Lindelof空间

## proof

**Step 1**　（拉回覆盖并取可数子覆盖）　将 $f$ 视为满射 $X\to f(X)$，设 $\{V_i:i\in I\}$ 是 $f(X)$ 的相对开覆盖。由连续性，各原像 $f^{-1}(V_i)$ 在 $X$ 中开，构成 $X$ 的开覆盖；再利用 $X$ 的 Lindelöf 性选出可数指标集 $J\subseteq I$：

$$
\begin{aligned}
X &= \bigcup_{i\in I} f^{-1}(V_i) \\
  &= \bigcup_{i\in J} f^{-1}(V_i), \qquad J\subseteq I,\quad |J|\le\aleph_0.
\end{aligned}
$$

**Step 2**　（推回像空间）　利用满射性质将上式两侧同时取像，即得 $f(X)$ 的可数子覆盖：

$$
\begin{aligned}
f(X) &= f\!\left(\bigcup_{j\in J} f^{-1}(V_j)\right) \\
     &= \bigcup_{j\in J} f\!\left(f^{-1}(V_j)\right) = \bigcup_{j\in J} V_j.
\end{aligned}
$$

这一论证与[[36 紧致性在连续映射下的保持|紧致性在连续映射下的保持]]完全平行，只是把「有限」换成了「可数」。例如连续满射 $[0,\infty)\to[0,1),\ x\mapsto x/(1+x)$ 的像仍是 Lindelöf 空间，尽管定义域和值域都不紧致。

## 证明的直观思路

已知的是像空间上的开覆盖，而具有 Lindelöf 性的是定义域。将开覆盖经 $f^{-1}$ 拉回定义域时保持指标不变，在定义域上选出可数子覆盖后，取对应指标的原开集即可覆盖像空间。

## 复盘

先取原像，便能在定义域使用可数子覆盖。再沿用同一组指标回到像空间，每个像点至少有一个原像点，因此没有点会遗漏。无须假设映射开。

---
[[19 Lindelöf 空间与可数子覆盖|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[21 Lindelöf 空间的闭子空间|下一页]]
