---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/定义
顺序: 155
---

## definition

对光滑向量场 $a,b\in\mathfrak X(U)$，定义它们的 **Lie 括号**为唯一满足 $L_{[a,b]}f=L_a(L_b f)-L_b(L_a f)$ 对所有光滑 $f$ 成立的向量场。坐标表达为

$$
[a,b]^j=\sum_i(a^i\partial_i b^j-b^i\partial_i a^j),\qquad [a,b]=Db\,a-Da\,b.
$$

实向量空间 $\mathfrak g$ 配备实双线性运算 $[\cdot,\cdot]:\mathfrak g\times\mathfrak g\to\mathfrak g$，若对所有 $a,b,c\in\mathfrak g$ 满足

$$
[a,b]=-[b,a],\qquad [\,[a,b],c]+[\,[b,c],a]+[\,[c,a],b]=0,
$$

就称为 **Lie 代数**。向量场的上述括号满足这两条恒等式。对第二条，把算子交换子展开后，每个三重复合项恰好正负各出现一次。

## 补充

**允许乘上函数时，括号会多出什么**

取光滑函数 $f$ 和向量场 $a,b$，对任意测试函数 $u$ 展开 $L_a(fL_bu)-fL_bL_au$，得到

$$
\begin{gathered}
[a,fb]=f[a,b]+(L_a f)b, \\[3pt]
[fa,b]=f[a,b]-(L_b f)a.
\end{gathered}
$$

所以括号对实常数双线性，对光滑函数一般不双线性。例如 $a=\partial_x,\ b=x\partial_y$，在原点 $b=0$，仍有 $[a,b]=\partial_y$。只知道一点的两个向量值不足以算出它们的括号。

## 应用和例子

三维向量的叉积、方阵的交换子 $AB-BA$ 都给出 Lie 代数。两个反对称矩阵的交换子仍反对称。两个对称矩阵的交换子一般是非零反对称矩阵，因而对称矩阵全体不封闭。

对线性场 $a(x)=Ax,b(x)=Bx$，按这里的约定 $[a,b](x)=(BA-AB)x$。这是**场**的括号与**矩阵**交换子之间需要注意的次序。

---
[[57 两个方向导数的交换子仍是一阶算子|← 两个方向导数的交换子仍是一阶算子]]　·　[[ode导读|课程导读]]　·　[[59 两个局部相流何时交换|两个局部相流何时交换 →]]
