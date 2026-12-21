---
tags:
  - math
  - 矢量分析
  - 类型/定义
  - 细讲
顺序: 4
出处: 矢量分析.docx
原稿段: 19–21
原稿链接: "[矢量分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E7%9F%A2%E9%87%8F%E5%88%86%E6%9E%90.docx)"
---

## 命题

**坐标变换** $\{u\}\to\{x\}$：

$$
\begin{cases}
x_{1}=x_{1}(u_{1},\dots,u_{n}),\\
\vdots\\
x_{n}=x_{n}(u_{1},\dots,u_{n}),
\end{cases}
$$

**Jacobi 矩阵及其逆矩阵**：

$$
J=\frac{\partial(x^{1},\dots,x^{n})}{\partial(u^{1},\dots,u_{n})}=\begin{pmatrix}
\frac{\partial x^{1}}{\partial u^{1}}&\cdots&\frac{\partial x^{1}}{\partial u^{n}}\\
\vdots&&\vdots\\
\frac{\partial x^{n}}{\partial u^{1}}&\cdots&\frac{\partial x^{n}}{\partial u^{n}}
\end{pmatrix},
\qquad
J^{-1}=\frac{\partial(u^{1},\dots,u^{n})}{\partial(x^{1},\dots,x^{n})}.
$$

**线元（度规）**：

$$
(ds)^{2}=dx^{T}\cdot dx=du^{T}(J^{T}J)du.
$$

> [!note]- Remark　（可逆条件与度规张量记号）
> - $J^{-1}$ 存在的前提是变换在所考察区域内为局部 $C^1$ 微分同胚，即 $\det J\neq 0$（由反函数定理保证）。
> - 对称正定矩阵 $G=J^T J$ 即为曲线坐标系 $\{u\}$ 下的**度规张量矩阵**，其 $(i,j)$ 元为
>   $$
>   g_{ij} = (J^T J)_{ij} = \sum_{k=1}^{n}\frac{\partial x^k}{\partial u^i}\frac{\partial x^k}{\partial u^j} = \vec{e_i}\cdot\vec{e_j},
>   $$
>   其中 $\vec{e_i}=\frac{\partial\vec{r}}{\partial u^i}$ 是 $J$ 的第 $i$ 列（自然切基矢）。当 $G$ 为对角矩阵时，该坐标系称为**正交曲线坐标系**，对角元记为 $h_i^2=g_{ii}$（$h_i>0$ 称为 Lamé 系数）。

## 直观理解

曲线坐标系把欧氏空间中平直的方格网「弯曲并拉伸」为曲线网格。局部放大到无穷小邻域时，光滑变换近似为一个线性映射：位移微分列向量满足 $dx = J\,du$。
- $J$ 的第 $j$ 列 $\vec{e_j}=\partial\vec{r}/\partial u^j$ 描述「只让 $u^j$ 增大一个单位、其余坐标固定」时空间点的切向移动速度与方向。
- 矩阵 $J^T J$ 记录了这些局部切基矢两两之间的内积：对角元 $g_{jj}=\|\vec{e_j}\|^2$ 反映第 $j$ 族坐标线的局部伸缩倍数，非对角元 $g_{ij}=\vec{e_i}\cdot\vec{e_j}$ 反映两族坐标线之间的夹角余弦。

在直角坐标中，欧氏内积的度规矩阵就是单位阵 $I_n$，因此 $(ds)^2=dx^T I_n dx$。切换到一般曲线坐标 $\{u\}$ 后，同一段几何弧长 $(ds)^2$ 必须保持不变，其代价就是把度规矩阵替换为 Gram 矩阵 $G=J^T J$：

$$
(ds)^2 = g_{ij}\,du^i du^j.
$$

这一结构一端连接实分析里的体积缩放因子 $|\det J|=\sqrt{\det(J^T J)}$（参见[[19 微分同胚的换元公式]]），另一端连接线性代数里的相合变换与内积矩阵（参见[[02 酉空间、内积矩阵与正交补分解]]）。

## proof

### 逆矩阵关系与线元变换

**Step 1**　（逆变换的 Jacobi 矩阵等于 $J^{-1}$）　设 $\{x\}\leftrightarrow\{u\}$ 在某开域上互为 $C^1$ 逆映射，即 $x^i(u(x))\equiv x^i$。两边对 $x^j$ 求偏导并应用链式法则：

$$
\delta^i_j = \frac{\partial x^i}{\partial x^j} = \sum_{k=1}^{n}\frac{\partial x^i}{\partial u^k}\frac{\partial u^k}{\partial x^j} = \left(\frac{\partial(x^1,\dots,x^n)}{\partial(u^1,\dots,u^n)}\cdot\frac{\partial(u^1,\dots,u^n)}{\partial(x^1,\dots,x^n)}\right)_{ij}.
$$

因此两矩阵乘积为单位阵 $I_n$，从而

$$
\frac{\partial(u^1,\dots,u^n)}{\partial(x^1,\dots,x^n)} = J^{-1}.
$$

**Step 2**　（全微分矩阵形式与线元二次型）　对 $x^i=x^i(u^1,\dots,u^n)$ 取全微分，写为列向量形式：

$$
dx = \begin{pmatrix} dx^1 \\ \vdots \\ dx^n \end{pmatrix}
= \begin{pmatrix} \sum_j \frac{\partial x^1}{\partial u^j}du^j \\ \vdots \\ \sum_j \frac{\partial x^n}{\partial u^j}du^j \end{pmatrix}
= J\,du.
$$

代入欧氏线元平方 $(ds)^2=dx^T dx$，利用转置反序律 $(J\,du)^T=du^T J^T$ 得：

$$
(ds)^2 = (J\,du)^T(J\,du) = du^T(J^T J)du.
$$

由于 $\det J\neq 0$，对任意非零 $du$ 均有 $J\,du\neq 0$，故 $du^T(J^T J)du=\|J\,du\|^2>0$，表明度规矩阵 $J^T J$ 严格对称正定。

## 证明的直观思路

借助多元复合函数求导的链式法则，一方面验证逆变换的 Jacobi 矩阵确为矩阵逆 $J^{-1}$，另一方面由全微分 $dx=J\,du$ 直接代入欧氏线元 $(ds)^2=dx^T dx$ 即可导出度规表达式。

## 复盘

仅用 $dx=J\,du$ 这一线性近似，就把非线性的坐标变换问题完全纳入矩阵乘法与二次型的框架中。后续计算柱坐标、球坐标的单位基矢与动能时，核心工作就是算出 $J$ 与 $J^T J$，见[[02 柱坐标系与球坐标系的切基矢和单位正交基]]与[[04 曲线坐标系下的动能与加速度变换]]。

## 应用和例子

**练习**

对平面斜角坐标系 $x=u+v\cos\alpha$、$y=v\sin\alpha$（$0<\alpha<\pi$），求出 Jacobi 矩阵 $J$ 与线元 $(ds)^2$，并说明它何时成为正交坐标系。

> [!question]- 提示
> 按定义写出 $2\times 2$ 矩阵 $J=\frac{\partial(x,y)}{\partial(u,v)}$，再算 $J^T J$ 并检查非对角元。

> [!tip]- 答案
> $$
> J = \begin{pmatrix} 1 & \cos\alpha \\ 0 & \sin\alpha \end{pmatrix}, \qquad
> J^T J = \begin{pmatrix} 1 & \cos\alpha \\ \cos\alpha & 1 \end{pmatrix},
> $$
> 故 $(ds)^2 = du^2 + 2\cos\alpha\,du\,dv + dv^2$。当且仅当非对角元 $\cos\alpha=0$（即 $\alpha=\pi/2$）时为正交坐标系。

---
[[03 指标法下的矢量积、三重积与正交分解|上一页]]　·　[[矢量分析导读|矢量分析目录]]　·　[[02 柱坐标系与球坐标系的切基矢和单位正交基|下一页]]
