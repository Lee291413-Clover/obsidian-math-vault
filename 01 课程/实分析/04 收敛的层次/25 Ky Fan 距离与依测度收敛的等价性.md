---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 148
出处: 实分析.docx
原稿段: 727–743
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
原稿定位: ["第 739 段", "第 740 段"]
---

## theorem

**Theorem:**  

$$
d_{KF}(f,g):=\inf\{\varepsilon>0|\mu(|f-g|\ge\varepsilon)\le\varepsilon\}\text{,}
$$

$\rho(f,g)\,:=\int\frac{|f-g|}{1+|f-g|}d\mu$

$$
d_{KF}(f_{n},f)\to0\iff f_{n}\mathop{\to}\limits^{\mu}f
$$

$d_{\rho}(f_{n},f)\to0\iff f_{n}\mathop{\to}\limits^{\mu}f$ iff $\mu(X)=\infty$

> [!note]- Remark
> 第二种距离 $\rho$ 刻画依测度收敛的条件应为 $\mu(X)<\infty$。原稿 Step3 和随后的反例正好说明这一点，详见[[27 依测度收敛的积分度量与 Ky Fan 度量|依测度收敛的积分度量与 Ky Fan 度量]]。

## 直观理解

例如对 $f_n=n\mathbf1_{(0,1/n)}$，当 $n\ge2$ 时可直接算出 $d(f_n,0)=1/n$：与单纯定性地说“依测度收敛”相比，Ky Fan 距离将收敛速度定量地刻画成了一个度量。

## proof

**Step 1**

$$
d_{KF}(f_{n},f)\to0\Rightarrow f_{n}\mathop{\to}\limits^{\mu}f
$$

$d_{KF}(f_{n},f)\to0:\forall\delta>0\exists N$ , 

$$
\begin{aligned}&n>N\Rightarrow d_{KF}(f_{n},f)\\&\quad =\inf\{\varepsilon>0|\mu(|f_{n}-f|\ge\varepsilon)\le\varepsilon\}<\delta\end{aligned}
$$

by definition of inf, $\exists\varepsilon_{n}<\delta$ , $\mu(|f_{n}-f|\ge\varepsilon_{n})\le\varepsilon_{n}<\delta$

$f_{n}\mathop{\to}\limits^{\mu}f:$ $\forall\eta>0$ , $\mu(|f_{n}-f|\ge\eta)\to0$

fix $\eta$ ,let $\delta=\eta$ ,then $\varepsilon_{n}<\eta$ as $n>N$

thus 

$$
\{|f_{n}-f|\ge\eta\}\subset\{|f_{n}-f|\ge\varepsilon_{n}\}
$$

$\Rightarrow$ 

$$
\mu(|f_{n}-f|\ge\eta)\le\mu(|f_{n}-f|\ge\varepsilon_{n})\le\varepsilon_{n}\to0
$$

> [!note]- Remark
> 原稿若只令 $\delta=\eta$，得到的只是固定的上界 $\eta$，不足以说明在同一 $\eta$ 下左端趋于零；必须允许 $\delta$ 独立地任意缩小。
>
> 完整写法如下：设 $d(f_n,f)\to0$，固定函数值门槛 $\eta>0$，再任给测度上界 $\delta>0$。当 $d(f_n,f)<\min(\eta,\delta)$ 时，由下确界定义存在合格的 $r_n<\min(\eta,\delta)$，于是
>
> $$
> \mu(|f_n-f|\ge\eta)\le\mu(|f_n-f|\ge r_n)\le r_n<\delta.
> $$

**Step 2**

$$
f_{n}\mathop{\to}\limits^{\mu}f\Rightarrow d_{KF}(f_{n},f)\to0
$$

we should find $\exists N$ ,for $\forall\delta>0$ , $d_{KF}(f_{n},f)\to0$ as $n>N$

$\forall\delta>0$ , $\mu(|f_{n}-f|\ge\delta)\to0$ , $\Rightarrow\exists N$ such that $\mu(|f_{n}-f|\ge\delta)\le\delta$ as $n>N$

thus $\delta\in\{\varepsilon>0|\mu(\{x:|f-g|\ge\varepsilon\})\le\varepsilon\}$

$$
\begin{aligned}&d_{KF}(f_{n},f)\\&\quad =\inf\{\varepsilon>0|\mu(\{x:|f-g|\ge\varepsilon\})\le\varepsilon\}\le\delta\end{aligned}
$$

thus $\forall\delta>0$ , $d_{KF}(f_{n},f)\le\delta\to0$

> [!note]- Remark
> 这里的量词顺序应写作 $\forall\delta>0\ \exists N=N(\delta)$，合格条件中的 $(f,g)$ 即取为 $(f_n,f)$；上一步已经确定了所需的 $N$。

## 证明的直观思路

Ky Fan 距离把函数值误差门槛和例外集测度上界合二为一。要从距离趋零拆回两个独立参数，只需选取一个比两者都小的合格阈值；反过来，从依测度收敛推距离趋零时，把给定的同一个正数同时放在误差门槛和测度上界的位置即可。

## 复盘

设 $d$ 如[[24 Ky Fan 距离与依测度收敛|Ky Fan 距离与依测度收敛]]所定义，则 $d(f_n,f)\to0$ 当且仅当 $f_n\to f$ 依测度收敛。把极限函数 $f$ 换为另一项 $f_m$，同样的论证立即说明度量柯西列与依测度柯西列等价。

注意不要把「存在一个合格的 $r<\delta$」误写成「下确界本身合格」：以概率空间上的常数 $f=1/2,g=0$ 为例，所有 $r>1/2$ 均合格，但取到下确界 $r=1/2$ 时超标概率为 $1$。

---
[[24 Ky Fan 距离与依测度收敛|上一页]]　·　[[实分析导读|实分析目录]]　·　[[26 Ky Fan 度量与完备性|下一页]]
