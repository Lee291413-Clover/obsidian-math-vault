---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 272
出处: 实分析.docx
原稿段: 1260–1263
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

The Lebesgue-Radon-Nikodym Theorem:complex $\nu$ and $\sigma$ -finite positive $\mu$ $\Rightarrow\exists$ complex $\lambda$ and

$f\in L^{1}(\mu)$ such that $\lambda\perp\mu$ , $d\nu=d\lambda+fd\mu$ ( $\lambda$ 和 $f$ 在 $\mu$ -a.e.意义下唯一)

> [!note]- Remark
> $\lambda$ 作为复测度是唯一的，密度 $f$ 的取值在忽略 $\mu$ 零集后唯一。

## 直观理解

例如在 $[0,1]$ 上取 $d\nu=e^{ix}\mathbf{1}_{[0,1]}\,dx+i\delta_0$。相对于 Lebesgue 测度，连续变化的复相位属于密度部分，而单点 $\{0\}$ 上的质量 $i$ 则由奇异部分 $\lambda$ 承载。若要进一步定义复测度自身的大小，就需要先选一个能够控制它的正测度作为基准，详见[[38 复测度的全变差与基准测度|复测度的全变差与基准测度]]。

## proof

**Step 1**

$d\nu_{r}=d\lambda_{r}+f_{r}d\mu$ , $d\nu_{i}=d\lambda_{i}+f_{i}d\mu$

> [!note]- Remark
> 对实部 $\nu_r$ 与虚部 $\nu_i$ 分别应用[[16 Lebesgue–Radon–Nikodym 定理|Lebesgue–Radon–Nikodym 定理]]。由于两者都是有限符号测度，所得的两个密度 $f_r,f_i$ 均属于 $L^1(\mu)$。

**Step 2**

thus $\lambda=\lambda_{r}+i\lambda_{i}$ , $f=f_{r}+if_{i}$

> [!note]- Remark
> 若 $\lambda_r,\lambda_i$ 分别集中在 $\mu$-零集 $N_r,N_i$ 上，则 $\lambda$ 集中在它们的并集 $N_r\cup N_i$（仍为 $\mu$-零集）上，故 $\lambda\perp\mu$。又由 $|f|\le|f_r|+|f_i|$ 可知 $f\in L^1(\mu)$。

> [!note]- Remark
> $$
> \nu=(\lambda_r+i\lambda_i)+(f_r+if_i)\mu,\qquad |\!f_r+if_i\!|\le|f_r|+|f_i|,\qquad\mu(N_r\cup N_i)=0.
> $$

## 证明的直观思路

复数域没有全序，无法像实测度那样直接通过取最大密度来构造。因此先把复测度拆成实部与虚部，分别对两个有限符号测度套用实值分解，最后验证两份奇异部分能够同时集中在一个共同的 $\mu$-零集上。

## 复盘

### 为什么唯一

对另一个分解取实部，就得到同一份 $\nu_r$ 的实分解，故两个奇异部分的实部相同，两个密度的实部几乎处处相同。再对虚部做一次，将两份零集取并即可。

---
[[36 复测度的积分、绝对连续与奇异性|上一页]]　·　[[实分析导读|实分析目录]]　·　[[38 复测度的全变差与基准测度|下一页]]
