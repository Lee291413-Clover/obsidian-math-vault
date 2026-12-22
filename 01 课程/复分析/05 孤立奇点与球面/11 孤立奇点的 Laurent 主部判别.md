---
tags:
- math
- 复分析
- 类型/命题
- 细讲
顺序: 126
出处: 复分析.docx
原稿段: 437–442
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## proposition

**Remark:** if $a$ is an isolated singularity of analytic $f$ ,then $f(z)=\sum_{-\infty}^{\infty} a_{n}(z-a)^{n}$

the singularity $a$ is

1)removable,iff $a_{n}=0$ for $n<0$

2)a pole of order $k$ ,iff $a_{-k}\ne0$ , $a_{n}=0$ for $n<-k$

3)essential,iff $a_{n}\ne0$ for infinitely many $n<0$

负次幂部分 $\sum_{n<0}a_n(z-a)^n$ 称为主部。

## proof

**Step 1**　（可去奇点判别）若主部为零，则 Laurent 级数退化为收敛的幂级数：

$$
a_n=0\ (\forall n<0) \implies f(z)=\sum_{n=0}^{\infty} a_n(z-a)^n,
$$

它在 $a$ 的整个邻域内全纯，故 $a$ 为可去奇点。反之，若 $f$ 可全纯延拓至 $a$，则延拓后的 Taylor 级数本身就是一个不含负次幂的 Laurent 展开；由 Laurent 展开的唯一性，必有 $a_n=0$（$\forall n<0$）。

**Step 2**　（$k$ 阶极点判别）若最低非零项为 $a_{-k}(z-a)^{-k}$（$k\ge 1$），两边同乘 $(z-a)^k$ 得：

$$
(z-a)^k f(z) = a_{-k} + \sum_{m=1}^{\infty} a_{m-k}(z-a)^m,\qquad a_{-k}\ne 0.
$$

右端在 $a$ 处全纯且非零，故 $a$ 是 $f$ 的 $k$ 阶极点。反之，若 $a$ 是 $k$ 阶极点，则 $h(z):=(z-a)^k f(z)$ 在 $a$ 处全纯且 $h(a)\ne 0$；写出 $h$ 的 Taylor 展开并除以 $(z-a)^k$：

$$
h(z)=\sum_{m=0}^{\infty} c_m(z-a)^m\ (c_0\ne 0) \implies f(z)=\sum_{m=0}^{\infty} c_m(z-a)^{m-k}.
$$

再由 Laurent 展开的唯一性，即得 $a_{-k}=c_0\ne 0$ 且 $a_n=0$（$\forall n<-k$）。

**Step 3**　（本性奇点判别）若负次项中有无穷多项非零，则对任意整数 $m\ge 0$，$(z-a)^m f(z)$ 的 Laurent 展开中仍含无穷多个负次项，不可能在 $a$ 处全纯延拓，故按[[03 极点、本性奇点与非本性奇点|极点、本性奇点与非本性奇点]]的定义，$a$ 为本性奇点：

$$
\#\{n<0 : a_n\ne 0\}=\infty \iff a\text{ 既非可去奇点亦非极点} \iff a\text{ 为本性奇点}.
$$

反之，由前两步直接排除可去奇点与极点即可。

## 证明的直观思路

只检查某一个负幂系数不能判断剩下的项是否消失。应问是否存在一个有限的指数平移，能让全部负幂同时消失。

将 Laurent 级数乘以 $(z-a)^k$，相当于把每一项的指数整体平移 $k$。能否仅乘有限次幂就消去全部负次幂，恰好对应于奇点是否为非本性奇点。

## 复盘

### 为什么只看留数不够

例如在 $z=0$ 处，$\sin z/z$ 的主部为空，$(1+z)/z^2$ 的主部为 $z^{-2}+z^{-1}$，$e^{1/z}$ 的主部为 $\sum_{k\ge1}z^{-k}/k!$。仅看 $z^{-1}$ 项的系数（留数）无法区分奇点类型——例如 $1/z^2$ 的留数为零，却有二阶极点。

## 应用和例子

在同一收敛圆上只有一个极点且无其他奇点时，[[12 最近极点与 Taylor 系数的渐近行为|主部的逐项展开]]能从圆心处相邻 Taylor 系数的比值确定这个极点的位置。

---
[[10 任意中心的 Laurent 系数公式|上一页]]　·　[[复分析导读|复分析目录]]　·　[[12 最近极点与 Taylor 系数的渐近行为|下一页]]
