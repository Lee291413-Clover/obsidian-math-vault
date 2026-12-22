---
tags:
- math
- 实分析
- 类型/命题
- 细讲
顺序: 278
出处: 实分析.docx
原稿段: 1280–1283
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Proposition:**  $F\in \mathrm{NBV}\Rightarrow F\in L^{1}(m)$ , moreover $\mu_{F}\perp m\iff{F'}=0$ a.e.

$$
\mu_{F}\ll m\iff F(x)=\int_{-\infty}^{x}{F'}(t)dt
$$

> [!note]- Remark　可积的是导数
> 原稿首行写成了 $F\in L^1(m)$，这在一般情形下并不成立，应为 $F'\in L^1(m)$。例如 $F=\mathbf1_{[0,\infty)}\in\mathrm{NBV}$，其在实线上的积分发散；它对应的测度为点质量 $\delta_0$，导数几乎处处为零，直接积分导数会漏掉该跳跃。

## 直观理解

累积函数 $F$ 同时记录了测度 $\mu_F$ 的离散跳跃、奇异连续部分以及绝对连续密度所产生的全部增量；而局部差商在几乎处处意义下只能提取出绝对连续部分的密度 $f$。因此，将 $F'$ 积分后能否还原出 $F$，完全取决于 $\mu_F$ 是否含有奇异部分。

## proof

**Step 1**

$d\mu_{F}=d\lambda+f\,dm$ , ${F'}=\mathop{\lim}\limits_{r\to0}\frac{\mu_{F}(E_{r})}{m(E_{r})}=f$ , $E_{r}=(x,x+r]$ or $(x-r,x]$ ( $\mu_{F}$ is regular)

> [!note]- Remark
> 两个单侧半开区间 $(x,x+r]$ 与 $(x-r,x]$ 的长度均为 $r$，都包含于球 $B(x,2r)$ 内且占其测度的 $1/4$，故均向 $x$ 规则收缩。由[[16 测度的局部比值与奇异部分|测度的局部比值与奇异部分]]，左右差商几乎处处同时收敛到 $f(x)$，且由 $f\,dm$ 是 $\mu_F$ 的绝对连续部分可知 $F'=f\in L^1(m)$，满足
>
> $$
> \int_{\mathbb R}|F'|\,dm=\int_{\mathbb R}|f|\,dm\le|\mu_F|(\mathbb R)<\infty.
> $$

### 两个等价关系

沿用前一步的 Lebesgue 分解 $d\mu_F=d\lambda+f\,dm$（其中 $\lambda\perp m$ 且 $F'=f$ $m$-a.e.，并有 $F'\in L^1(m)$）。

**Step 1**　证明 $\mu_F\perp m \iff F'=0$ a.e.。由[[37 复测度的 Lebesgue 分解|复测度的 Lebesgue 分解]]的唯一性，$\mu_F$ 自身即为奇异部分当且仅当其绝对连续部分 $f\,dm$ 为零测度：

$$
\mu_F\perp m \iff f\,dm=0 \iff f=0\;(m\text{-a.e.}) \iff F'=0\;(m\text{-a.e.}).
$$

**Step 2**　证明 $\mu_F\ll m \iff F(x)=\int_{-\infty}^x F'(t)\,dt$。正向，若 $\mu_F\ll m$，同样由 Lebesgue 分解的唯一性知奇异部分 $\lambda=0$，即 $d\mu_F=F'\,dm$；在任意下射线 $(-\infty,x]$ 上取测度便得

$$
F(x)=\mu_F((-\infty,x])=\int_{-\infty}^x F'(t)\,dt,\qquad \forall x\in\mathbb R.
$$

反向，若上述积分等式对一切 $x\in\mathbb R$ 成立，令有限复 Borel 测度 $\nu(E):=\int_E F'(t)\,dt$（因 $F'\in L^1(m)$，故 $\nu$ 有限且 $\nu\ll m$），则 $\mu_F$ 与 $\nu$ 在所有下射线上完全一致：

$$
\mu_F((-\infty,x])=F(x)=\int_{-\infty}^x F'(t)\,dt=\nu((-\infty,x]),\qquad \forall x\in\mathbb R.
$$

由[[34 NBV 与 Stieltjes 测度|NBV 与 Stieltjes 测度]]的唯一性立得 $\mu_F=\nu=F'\,dm$，从而 $\mu_F\ll m$。

## 证明的直观思路

将 $F$ 在 $x$ 处的左右差商改写为测度 $\mu_F$ 在半开区间 $(x,x+r]$ 与 $(x-r,x]$ 上的平均比值，借助测度微分定理确定极限几乎处处等于 Lebesgue 分解中的密度 $f$，再由分解的唯一性刻画奇异与绝对连续两种极端情形。

## 复盘

导数描述的是相对于长度测度的密度。积分导数只能恢复绝对连续部分，跳跃和奇异连续部分都可能被遗漏。因此 $F'=0$ 几乎处处只能说明相应测度奇异，不能推出一般的 $F$ 恒定。

## 应用和例子

取 $F(x)=\mathbf1_{[0,\infty)}(x)+\int_{-\infty}^x e^{-|t|}\,dt$。此时几乎处处有 $F'(x)=e^{-|x|}$，但将 $F'$ 从 $-\infty$ 积分到 $x$ 时，在 $x\ge 0$ 处会少掉高度为 $1$ 的阶跃——所差部分恰好等于奇异部分 $\lambda=\delta_0$ 在 $(-\infty,x]$ 上的测度 $\lambda((-\infty,x])$。

---
[[42 Stieltjes 测度全变差与总变差函数的对应|上一页]]　·　[[实分析导读|实分析目录]]　·　[[44 函数的绝对连续性|下一页]]
