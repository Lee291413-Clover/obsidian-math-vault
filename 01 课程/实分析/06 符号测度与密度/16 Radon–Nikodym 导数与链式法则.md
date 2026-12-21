---
tags:
- math
- 实分析
- 类型/命题
- 细讲
顺序: 186
出处: 实分析.docx
原稿段: 1102–1106
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## 命题

**Proposition:**  $\sigma$ -finite signed $\nu$ , $\sigma$ -finite $\mu$ $\lambda$ ,and $\nu\ll\mu\ll\lambda$

1.if $g\in L^{1}(\nu)$ then $g\frac{d\nu}{d\mu}\in L^{1}(\mu)$ , $\int gd\nu=\int g\frac{d\nu}{d\mu}d\mu$

2\. $\nu\ll\lambda$ , $\frac{d\nu}{d\lambda}=\frac{d\nu}{d\mu}\frac{d\mu}{d\lambda}$

## 直观理解

例如在 $[0,1]$ 上取 $d\mu=2x\,dx$、$d\nu=3x\,d\mu$，则以 $dx$ 为基准时 $\nu$ 的密度为 $6x^2$。链式法则的实质，正是连续两次更换积分测度时局部权重的相乘。

## proof

**Step 1**

$g=\chi_{E}\to$ simple functions $\mathop{\to}\limits^{\mathrm{MCT}}$ $f$

> [!note]- Remark
> 先假设 $\nu$ 为非负测度。当 $g=\mathbf{1}_E$ 时，第一式即[[15 Radon–Nikodym 导数|Radon–Nikodym 导数]]的定义；由线性性推广到非负简单函数，再由单调收敛定理推广到一般非负可测函数，最后拆分为正负部与实虚部即得一般情形。对符号测度则用 Jordan 分解：若 $p=d\nu/d\mu$，则 $d|\nu|=|p|\,d\mu$，从而 $\int|gp|\,d\mu=\int|g|\,d|\nu|<\infty$。

### 链式法则

**Step 1**

记 $p=d\nu/d\mu$、$q=d\mu/d\lambda$。对非负测度，任取可测集 $E$ 并连续两次应用第 1 条，有

$$
\nu(E)=\int_E p\,d\mu=\int_E pq\,d\lambda.
$$

由[[15 Radon–Nikodym 导数|密度唯一性]]即得 $d\nu/d\lambda=pq$（$\lambda$-a.e.）。符号测度只需按正负部分分别应用后再相减。

## 证明的直观思路

先将密度定义中的集合积分等式，按标准逼近步骤推广到一般可积函数；连续做两次换测度后，两个权重自然乘在一起；最后对一切指示函数核对积分等式，便确定了复合后的新密度。

## 复盘

### 这个乘积为何不依赖代表

若 $p$ 的两个代表元仅在一个 $\mu$-零集 $N$ 上不同，则 $0=\mu(N)=\int_N q\,d\lambda$，由此可知 $q=0$ 在 $N$ 上 $\lambda$-几乎处处成立。因此即便 $\lambda(N)>0$，乘积 $pq$ 在 $\lambda$-几乎处处意义下依然不变。

---
[[15 Radon–Nikodym 导数|上一页]]　·　[[实分析导读|实分析目录]]　·　[[17 等价测度的密度互为倒数|下一页]]
