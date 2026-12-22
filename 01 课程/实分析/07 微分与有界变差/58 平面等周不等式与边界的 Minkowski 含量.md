---
tags:
  - math
  - 实分析
  - 类型/定理
  - 细讲
顺序: 293
---

## theorem

设 $\Omega\subset\mathbb R^2$ 是有界开集，$\Gamma=\partial\Omega$。则
$$
4\pi m(\Omega)\le\mathcal M_*(\Gamma)^2 .
$$
特别地，若边界是一条长度为 $L$ 的可求长曲线的像，则
$$
4\pi m(\Omega)\le L^2.
$$
不要求边界参数化单射。圆盘达到等号。

## 直观理解

沿边界向外加一层，同时向内去掉一层。两层合起来恰好是边界的整个细邻域。外层增加的面积和内层减少的面积都能用同一个集合加法不等式估计。

![[07 数学插图/实分析/等周不等式的内外平行集.png]]

## 证明

**Step 1**　设 $\Omega\ne\varnothing$，记 $D_\delta=B(0,\delta)$，令
$$
\Omega_+=\{x:d(x,\overline\Omega)<\delta\},\qquad
\Omega_-=\{x:d(x,\Omega^c)\ge\delta\}.
$$
对内部点，到补集的距离等于到边界的距离。对外部点，到闭包的距离等于到边界的距离，因连接内外两点的线段必交边界。于是
$$
\Omega_+=\Omega_-\sqcup\Gamma^\delta,\qquad
\Omega+D_\delta\subseteq\Omega_+,\qquad
\Omega_-+D_\delta\subseteq\Omega .
$$

**Step 2**　当 $\delta$ 充分小时 $\Omega_-\ne\varnothing$。记 $A=m(\Omega)$，$A_\pm=m(\Omega_\pm)$。由于两项 Minkowski 和均开，连续两次用[[29 Brunn–Minkowski 不等式|Brunn–Minkowski 不等式]]，
$$
\sqrt{A_+}\ge\sqrt A+\sqrt\pi\,\delta,\qquad
\sqrt A\ge\sqrt{A_-}+\sqrt\pi\,\delta.
$$
平方相加并消去 $A$，
$$
\frac{m(\Gamma^\delta)}{2\delta}
=\frac{A_+-A_-}{2\delta}
\ge\sqrt\pi(\sqrt A+\sqrt{A_-})+\pi\delta .
$$

**Step 3**　因 $\Omega_-\uparrow\Omega$ 当 $\delta\downarrow0$，有 $A_-\to A$。故
$$
2\sqrt{\pi A}\le\mathcal M_*(\Gamma)\le\mathcal M^*(\Gamma).
$$
若边界可求长，由[[57 曲线的一维 Minkowski 含量|曲线邻域的上界]]，末项不超过 $L$。圆盘半径 $r$ 时，$L=2\pi r$，$A=\pi r^2$，确有等号。

## 证明的直观思路

只向外膨胀一次，Brunn–Minkowski 估计到的是边界外侧的一层。曲线含量却是按两侧总宽 $2\delta$ 归一化，直接相除就少了一半。将内缩后的集合再膨胀回去，便能用同一条不等式补齐另一半，而且全程无须定义法向量。

## 复盘

固定面积时，$2\sqrt{\pi m(\Omega)}$ 是边界下 Minkowski 含量的下界。若边界能由长为 $L$ 的曲线描出，便有
$$
2\sqrt{\pi m(\Omega)}\le\mathcal M_*(\Gamma)\le\mathcal M^*(\Gamma)\le L.
$$
反过来，固定 $L$ 时，面积的**上界**是 $L^2/(4\pi)$。若一段边界被重复走过，弧长会重复计算，邻域的面积却只算一次。

## 可提炼出的技术和思想

[[内外平行集与边界层估计]]将难以直接测量的边界转化成两块同维集合的体积差。这里把内、外两次估计相加，决定了最终的常数 $4\pi$。

---
[[57 曲线的一维 Minkowski 含量|上一页]]　·　[[实分析导读|实分析目录]]　·　[[01 一致度量与连续函数空间|下一页]]
