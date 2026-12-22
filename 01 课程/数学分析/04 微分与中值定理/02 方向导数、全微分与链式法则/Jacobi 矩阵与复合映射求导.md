---
tags:
- math
- 数学分析
- 类型/定义
- 细讲
出处: 数分.docx
原稿段: 398–402
理论块: 微分理论
理论代码: D
aliases:
- "01 Jacobi 矩阵与复合映射求导"
- "05 Jacobi 矩阵与复合映射求导"
块内顺序: 5
块内总数: 20
知识大类: "微分与中值定理"
大类序号: 4
专题: "方向导数、全微分与链式法则"
专题序号: 2
专题内顺序: 3
专题内总数: 6
顺序: 121
原稿链接: "[数分.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%95%B0%E5%88%86.docx)"
---

## definition

高阶微分: $d^{k}y=(dx^{i}\frac{\partial}{\partial x^{i}})^{k}y$ , $y=f(x^{1}...x^{n})$

Jacobi矩阵的运算: $y=\vec{f}(\vec{x})$ $y=\vec{A}\circ\vec{B}(\vec{x})$

1\. 

$$
\begin{aligned}&J_{f}:=(f^{j})(\partial_{i})^{T}=\left(\begin{matrix}f^{1}\\\vdots\\f^{m}\end{matrix}\right)\left(\begin{matrix}\frac{\partial}{\partial x^{1}}&\cdots&\frac{\partial}{\partial x^{n}}\end{matrix}\right)\\&\quad =\left(\begin{matrix}\partial_{1}f^{1}&\cdots&\partial_{n}f^{1}\\\vdots&&\vdots\\\partial_{1}f^{m}&\cdots&\partial_{n}f^{1}\end{matrix}\right):=\frac{\partial(f^{1}\cdots f^{m})}{\partial(x^{1}\cdots x^{n})}\end{aligned}
$$

2\. $J_{A\circ B}=J_{A}\cdot J_{B}=$ 

$$
\begin{aligned}&(A^{i})(\partial_{B^{j}})^{T}\cdot(B^{j})(\partial_{k})^{T}:\\&\quad =\frac{\partial(A^{1}\cdots A^{p})}{\partial(B^{1}\cdots B^{m})}\cdot\frac{\partial(B^{1}\cdots B^{m})}{\partial(x^{1}\cdots x^{n})}\end{aligned}
$$

3\. 

$$
\nabla_{x}A\circ\vec{B}(\vec{x})=\vec{e_{i}}\partial_{i}A=\frac{\partial A}{\partial x^{i}}\vec{e_{i}}=\frac{\partial A}{\partial B^{j}}\frac{\partial B^{j}}{\partial x^{i}}\vec{e_{i}}
$$

> [!note]- Remark
> 原稿第一个矩阵右下角笔误，应为 $\partial_n f^m$。第 $j$ 行始终对应第 $j$ 个输出分量的全部偏导；Jacobi 矩阵一般为 $m\times n$ 长方阵，仅当 $m=n$ 时才讨论其行列式。

## 直观理解

设映射 $B:\mathbb R^n\to\mathbb R^m$ 在点 $x$ 可微。当输入产生微小位移 $h$ 时，输出的一阶主部便是线性作用 $J_B(x)h$：矩阵第 $i$ 列刻画「仅变动第 $i$ 个输入坐标时，所有输出分量的变化率」，第 $j$ 行则汇集了第 $j$ 个输出分量的全部偏导数：

$$
\begin{aligned}&J_B=(\partial_i B^j)_{\substack{1\le j\le m\\1\le i\le n}},\qquad B(x+h)\\&\quad =B(x)+J_B(x)h+o(\|h\|).\end{aligned}
$$

## proof

**Step 1**　再设映射 $A:\mathbb R^m\to\mathbb R^p$ 在 $B(x)$ 处可微。记 $\Delta B=B(x+h)-B(x)$，由 $B$ 的可微性有 $\|\Delta B\|=O(\|h\|)$，从而 $o(\|\Delta B\|)=o(\|h\|)$。将 $\Delta B$ 代入 $A$ 的一阶展开得

$$
\begin{aligned}A(B(x+h))-A(B(x))&=J_A(B(x))\,\Delta B+o(\|\Delta B\|)\\&=J_A(B(x))J_B(x)h+o(\|h\|).\end{aligned}
$$

**Step 2**　由导映射的唯一性比较线性主部，立得

$$
\begin{aligned}&J_{A\circ B}(x)=J_A(B(x))J_B(x),\qquad \partial_i(A^k\circ B)\\&\quad =\sum_{j=1}^m(\partial_j A^k)(B(x))\,\partial_iB^j(x).\end{aligned}
$$

特别地，若 $A$ 为标量函数且约定梯度写作列向量，则对行向量 $J_{A\circ B}=J_A\cdot J_B$ 取转置，即得 $\nabla(A\circ B)(x)=J_B(x)^T\nabla A(B(x))$。

## 证明的直观思路

对复合映射 $A\circ B$，先用 $B$ 在 $x$ 处的一阶近似把输入位移 $h$ 映到中间空间得到增量 $\Delta B$，再将 $\Delta B$ 代入 $A$ 在 $B(x)$ 处的线性近似；两个线性映射先后复合，在矩阵表示下便是 Jacobi 矩阵依次相乘。

## 复盘

按增量传递的先后次序，先作用内层的导数，再作用外层的导数。因此外层矩阵写在左边，并在内层的像点计算。核对矩阵的行列数可以发现次序错误。

## 应用和例子

### 例子和延伸

例如取 $B(x,y)=(x+y,xy)$、$A(u,v)=u^2+v$。因为两个中间变量 $u,v$ 都依赖 $x$，按链式法则有 $\partial_x(A\circ B)=2(x+y)\cdot 1+1\cdot y$，漏算任何一条依赖路径都会遗漏对应项。

至于原稿开头的高阶微分 $d^k f$，将同一固定增量 $h$ 反复代入时即得 $(\sum_i h_i\partial_i)^k f$（求导时 $h$ 视作常向量），详见[[多元 Taylor 公式的一元归约证法|多元 Taylor 公式的一元归约证法]]。

> [[00 微分与中值定理总览|04 · 微分与中值定理]]　›　[[00 微分与中值定理总览#02 · 方向导数、全微分与链式法则|方向导数、全微分与链式法则]]　·　专题内顺序 **03 / 06**

---
[[二元函数可微的单个偏导连续判据|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[连通开集上零梯度函数的常值性|下一页]]
