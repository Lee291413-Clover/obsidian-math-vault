---
tags:
  - math
  - 实分析
  - 类型/命题
  - 细讲
aliases:
  - 下确界卷积逼近
顺序: 119
---

## proposition

设 $(X,d)$ 为度量空间，$f:X\to[0,+\infty]$ 下半连续，且至少在一点有限。对每个正整数 $n$ 定义
$$
g_n(x)=\inf_{y\in X}\{f(y)+n\,d(x,y)\}.
$$
则 $g_n$ 是不超过 $f$ 的最大实值 $n$-Lipschitz 函数，且 $0\le g_n\uparrow f$。因而在上述取值范围内，下半连续等价于可以用连续函数列逐点递增逼近。

## 直观理解

若要求函数每走一步最多上升 $n$ 倍距离，那么只要知道它在 $y$ 处不超过 $f(y)$，它在 $x$ 处就不能高过 $f(y)+nd(x,y)$。所有点都对 $x$ 提出这样的限制，最严格的一个就决定了能达到的高度。

## 证明

**Step 1**　取 $f(y_0)<\infty$。由定义和三角不等式，

$$
\begin{aligned}
0\le g_n(x)&\le\min\{f(x),f(y_0)+nd(x,y_0)\}<\infty,\\
g_n(x)&\le\inf_y\{f(y)+nd(z,y)\}+nd(x,z)\\
&=g_n(z)+nd(x,z).
\end{aligned}
$$

交换 $x,z$ 即得 $|g_n(x)-g_n(z)|\le nd(x,z)$。任一 $n$-Lipschitz 下界 $u\le f$ 满足

$$
u(x)\le u(y)+nd(x,y)\le f(y)+nd(x,y)
\ \Longrightarrow\ u(x)\le g_n(x).
$$

**Step 2**　显然 $g_n\le g_{n+1}$。固定 $x$ 和实数 $a<f(x)$，由下半连续性取 $r>0$ 使 $B(x,r)\subseteq\{f>a\}$。则

$$
f(y)+nd(x,y)\ge
\begin{cases}
a,&d(x,y)<r,\\
nr,&d(x,y)\ge r.
\end{cases}
$$

故 $g_n(x)\ge\min\{a,nr\}$，从而

$$
f(x)\ge\lim_n g_n(x)\ge\sup_{\substack{a\in\mathbb R\\ a<f(x)}}a=f(x).
$$

反向由[[54 半连续函数与水平集|上确界的下半连续性]]成立。$\square$

> [!note]- Remark
> 即使球内每一项都严格大于 $a$，取下确界后仍可能等于 $a$。保留弱不等式就够了，因为最后还要对所有 $a<f(x)$ 取上确界。这样也包括 $f(x)=+\infty$ 的情形。

## 证明的直观思路

若用邻域内的下确界逼近，邻域边缘突然出现一个很低的点时，近似函数仍可能跳跃。把“只准在邻域内选点”改成“离得越远，所加的代价越大”，邻近两个中心对同一点的代价之差就有了统一上界。

## 复盘

下半连续性只负责附近的点，远处的点靠 $nd(x,y)$ 排除。用任意阈值 $a<f(x)$ 检验极限，既不必假设下确界能取到，也无需对无穷值作减法。

## 高阶/现代视角

### 从函数的下逼近到测度的弱收敛

设度量空间上的概率测度 $\mu_j$ 弱收敛于 $\mu$，即每个有界连续函数的积分都收敛。若 $f\ge0$ 只下半连续，甚至可能无界，可以从这个假设推出什么？

先固定 $n$，取本页构造的 $g_n$，再令 $h_n=\min\{g_n,n\}$。这样 $h_n$ 有界连续，且 $h_n\uparrow f$。若 $f\equiv+\infty$，直接取 $h_n=n$。对每个固定的 $n$ 都有
$$
\int h_n\,d\mu=\lim_{j\to\infty}\int h_n\,d\mu_j
\le\liminf_{j\to\infty}\int f\,d\mu_j.
$$
右端已经与 $n$ 无关。现在令 $n\to\infty$，由单调收敛定理得到
$$
\int f\,d\mu\le\liminf_j\int f\,d\mu_j.
$$
取 $f=\chi_U$，其中 $U$ 开，就有 $\mu(U)\le\liminf_j\mu_j(U)$。例如 $\delta_{1/j}$ 弱收敛于 $\delta_0$，而 $U=(0,1)$ 的质量从 $1$ 变成了 $0$。这与[[33 Fatou 引理|Fatou 引理]]的不等号方向一致，这次变化的是测度。

## 可提炼出的技术和思想

先假设想要的下界 $h\le f$ 已经存在。若它还是 $n$-Lipschitz 的，那么每个 $y$ 都对 $h(x)$ 施加限制，
$$
h(x)\le h(y)+nd(x,y)\le f(y)+nd(x,y).
$$
在所有 $y$ 上取下确界，便能反推出候选函数。[[上下包络与单侧逼近]]中最容易遗漏的是最后还要检验这条共同上界自身也满足 Lipschitz 条件。

## 应用和例子

若 $U$ 是非空真开子集，$f=\chi_U$，则
$$
g_n(x)=\min\{1,n\,d(x,U^c)\}.
$$
这说明开集指示函数常用的连续逼近，正是斜率受到限制时所能取到的最大下界。

当数据只在子集上给定时，同样的距离代价还能构造[[13 McShane–Whitney 延拓与紧函数族的 Lipschitz 逼近|McShane–Whitney 延拓与紧函数族的 Lipschitz 逼近]]。

---
[[54 半连续函数与水平集|上一页]]　·　[[实分析导读|实分析目录]]　·　[[56 局部上下包络与 Darboux 和|下一页]]
