---
tags:
- math
- 实分析
- 类型/定义
顺序: 229
出处: 实分析.docx
原稿段: 1099–1101
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## definition

**Definition:**  if $\nu\ll\mu$ ,then $d\nu=0+fd\mu\Rightarrow f\mathop{=}\limits^{\mathrm{note}}\frac{d\nu}{d\mu}$ which is called Radon-Nikodym derivative

obviously $\frac{d(\nu_{1}+\nu_{2})}{d\mu}=\frac{d\nu_{1}}{d\mu}+\frac{d\nu_{2}}{d\mu}$

在[[16 Lebesgue–Radon–Nikodym 定理|Lebesgue–Radon–Nikodym 定理]]的 $\sigma$-有限前提下，若 $\nu\ll\mu$，便把对一切可测集 $E$ 满足 $\nu(E)=\int_E f\,d\mu$ 的密度函数 $f$ 记作 $d\nu/d\mu$。它刻画了新测度 $\nu$ 相对于基准测度 $\mu$ 在各处的局部权重；由于是由积分等式定义的，这个记号只在 $\mu$-几乎处处的意义下唯一。

例如当 $\mu$ 为计数测度、$\nu(\{k\})=p_k$ 时，有 $(d\nu/d\mu)(k)=p_k$；当 $\mu$ 为 $[0,1]$ 上的 Lebesgue 测度、$d\nu=3x^2\,dx$ 时，则有 $d\nu/d\mu=3x^2$。

## proof

**Step 1**

在 $\nu_1+\nu_2$ 有定义且满足相应 $\sigma$-有限条件时，对任意可测集 $E$ 有

$$
\int_E\left(\frac{d\nu_1}{d\mu}+\frac{d\nu_2}{d\mu}\right)d\mu=\nu_1(E)+\nu_2(E).
$$

因此右端的被积函数就是 $\nu_1+\nu_2$ 关于 $\mu$ 的 Radon–Nikodym 导数，等式在 $\mu$-几乎处处意义下成立。

## 证明的直观思路

要验证一个候选函数是否为 Radon–Nikodym 导数，只需检验它在任意可测集上的积分是否与目标测度一致，再由密度的几乎处处唯一性即可得出结论。

## 复盘

两个候选密度不能靠比较全空间上的积分来区分。若它们在每个可测集上的积分都相等，才可以用其中一个严格大于另一个的集合来检验差异。所得唯一性只能精确到基准测度的零集。

---
[[17 广义 Radon–Nikodym 导数与无穷密度|上一页]]　·　[[实分析导读|实分析目录]]　·　[[19 Radon–Nikodym 导数与链式法则|下一页]]
