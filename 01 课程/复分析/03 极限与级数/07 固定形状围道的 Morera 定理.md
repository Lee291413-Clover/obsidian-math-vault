---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 73
---

## theorem

设 $\gamma$ 为分段光滑闭路，有向面积

$$
A=\frac1{2i}\oint_\gamma\bar w\,dw\ne0.
$$

若 $f$ 在开集 $D$ 上连续，且对每个 $a\in D$ 及所有足够小的平移伸缩围道 $a+r\gamma$ 都有

$$
\oint_{a+r\gamma} f(z)\,dz=0,
$$

其中许可半径在每个紧子集上可统一选取，则 $f$ 全纯。特别地，只检验所有内含圆周或所有等边三角形就够了。

## 证明

**Step 1**　若 $f\in C^1$，在 $\gamma$ 上一致有

$$
f(a+rw)=f(a)+r f_z(a)w+r f_{\bar z}(a)\bar w+o(r).
$$

由于 $1,w$ 有原函数，

$$
0=r\oint_\gamma f(a+rw)\,dw
=2iA r^2 f_{\bar z}(a)+o(r^2)
\quad\Longrightarrow\quad f_{\bar z}(a)=0.
$$

由[[25 Wirtinger 导数与全纯判别|Wirtinger 判据]]得全纯。

**Step 2**　对一般连续 $f$，固定 $\overline{B(a,3d)}\subset D$，取非负光滑函数 $\varphi$ 支在闭单位盘内且积分为一，例如将 $e^{-1/(1-|w|^2)}$ 在盘外补零后归一化。令 $\varphi_\epsilon(w)=\epsilon^{-2}\varphi(w/\epsilon)$，$0<\epsilon<d$。于 $B(a,2d)$，

$$
f_\epsilon(z)=\int f(z-w)\varphi_\epsilon(w)\,dA(w)
=\int_{B(a,3d)}f(v)\varphi_\epsilon(z-v)\,dA(v).
$$

后式可对光滑核逐次微分，因各阶导数在固定紧集有界。对 $b\in B(a,d)$ 和充分小的 $r$，由连续积分换序，

$$
\oint_{b+r\gamma}f_\epsilon(z)\,dz
=\int\varphi_\epsilon(w)\oint_{b-w+r\gamma} f(v)\,dv\,dA(w)=0.
$$

故 $f_\epsilon$ 在 $B(a,d)$ 全纯。

**Step 3**　紧集一致连续性保证

$$
\sup_{|z-a|\le d}|f_\epsilon(z)-f(z)|
\le\sup_{\substack{|z-a|\le d\\|w|\le\epsilon}}|f(z-w)-f(z)|\to0.
$$

由[[04 全纯函数列的局部一致极限|全纯函数的局部一致极限]]，$f$ 在每个这样的圆盘中全纯。

## 证明的直观思路

等边三角形并不能直接拼成任意指定的三角形。转而看越来越小的围道，常数项和复线性项的积分都为零，唯一留下的是 $\bar w$ 项。困难在于连续函数还未必有一阶展开。把函数对附近的平移求平均，既能产生导数，又不改变零积分条件。

## 复盘

[[09 共轭积分、有向面积与外摆线|有向面积公式]]说明选圆周、矩形或任意简单正向围道都有效。若取方向相反、面积相等的两瓣组成的闭路，则 $A=0$，$f(z)=\bar z$ 在它的每个平移伸缩上积分都为零，却处处不全纯。检验能力恰好取决于面积是否抵消。

这里使用[[微分转移至积分核|微分转移至积分核]]时，还有一个额外要求。平滑以后，小围道积分仍须为零。卷积只把同一条围道平移，所以只要紧集上的许可半径统一，换序后每一条小围道都仍满足原假设。

---
[[06 Montel 正规族定理与全纯函数的紧性|上一页]]　·　[[复分析导读|复分析目录]]　·　[[08 全纯级数的正规收敛|下一页]]
