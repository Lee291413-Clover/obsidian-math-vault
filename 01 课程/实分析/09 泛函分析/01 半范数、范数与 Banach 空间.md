---
tags:
- math
- 实分析
- 类型/定义
顺序: 285
出处: 实分析.docx
原稿段: 1619–1624
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

Functional Analysis

**Definition:**  a seminorm on $X$ is a function: $x\mapsto||x||$ from $X$ to $[0,\infty)$ such that

$||x+y||\le||x||+||y||$ , $||\lambda x||=|\lambda|\cdot||x||$

norm:= seminorm+ $||x||=0\iff x=0$

Banach space:=complete normed vector space

## 半范数可能把哪些点看成同一点

例如 $p(s,t)=|s|$ 只看第一坐标，整条纵轴上的点半范数都为零；将相差一个纵轴向量的点视为同一点后，便得到实直线上的通常范数。

一般地，$N=\{x:p(x)=0\}$ 是线性子空间。由三角不等式

$$
|p(x)-p(y)|\le p(x-y),
$$

可知当 $x-y\in N$ 时 $p(x)=p(y)$。于是在商空间 $X/N$ 上令 $\|[x]\|=p(x)$，就得到良定义的范数，见[[05 商空间的范数|商空间的范数]]。

同样，$\int|f|\,d\mu$ 在可积函数本身上只是半范数（例如在 Lebesgue 测度下，修改单点函数值并不改变积分）；改在几乎处处相等的等价类上定义后，才成为真正的范数，其完备性见[[07 L1 空间的完备性|L1 空间的完备性]]。

## 有范数还缺什么

Banach 空间要求每条关于诱导度量 $d(x,y)=\|x-y\|$ 的柯西列都在空间内部有极限。若只取有限支撑序列并赋以 $\ell^1$ 范数，就会遗漏某些极限，具体反例见[[02 Banach 空间的级数判别|Banach 空间的级数判别]]。

---
[[58 非紧空间上的 Stone–Weierstrass 定理|上一页]]　·　[[实分析导读|实分析目录]]　·　[[02 Banach 空间的级数判别|下一页]]
