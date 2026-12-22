---
tags:
- math
- 实分析
- 类型/命题
顺序: 203
出处: 实分析.docx
原稿段: 1021–1022
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Proposition:** $\Gamma(1/2)=\sqrt{\pi}$.

## proof

**Step 1**

$$
\begin{aligned}&\Gamma(\frac{1}{2})=\int_{0}^{\infty} s^{-\frac{1}{2}}e^{-s}ds\\&\quad =2\int_{0}^{\infty} e^{-r^{2}}dr=\int_{-\infty}^{\infty} e^{-r^{2}}dr=\sqrt{\pi}\end{aligned}
$$

## 证明的直观思路

把 $s^{-1/2}$ 与 $ds$ 合并看待，自然想到作换元 $r=\sqrt s$，因为 $s^{-1/2}ds=2\,dr$。

## 复盘

倒数第二步利用了被积函数的偶对称性，最后一步则是[[36 多维高斯积分|多维高斯积分]]的一维情形。再结合递推关系可得 $\Gamma(3/2)=\sqrt\pi/2$、$\Gamma(5/2)=3\sqrt\pi/4$，因此奇数维球面面积公式也能化为有理数与 $\pi$ 的整数次幂之积。

具体地，由[[Gamma 积分与阶乘|Gamma 积分与阶乘]]的递推可得

$$
\Gamma(k+\tfrac12)=\frac{(2k)!}{4^kk!}\sqrt\pi.
$$

这与[[40 高斯积分的偶次矩|高斯积分的偶次矩]]中的系数完全相同，因为令 $s=x^2$ 就有 $\int_{\mathbb R}x^{2k}e^{-x^2}\,dx=\Gamma(k+1/2)$。

---
[[37 单位球体积与球面面积|上一页]]　·　[[实分析导读|实分析目录]]　·　[[39 指数积分含参求导与阶乘公式|下一页]]
