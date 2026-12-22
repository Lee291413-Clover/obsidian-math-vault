---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 334
出处: 实分析.docx
原稿段: 1465–1468
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

**Theorem:**  $X$ 紧致生成, $(Y,d)$ $\Rightarrow C(X,Y)$ is closed in $(Y^{X},\tau)$ , $\tau$ 紧致收敛拓扑

## 直观理解

$f$ 属于闭包，意味着任给一个紧集和一份容许误差，都能找到在该紧集上足够接近 $f$ 的连续函数；而要证明 $f$ 连续，每次只盯住一个紧集就足够了。

## proof

**Step 1**

let $f\in Y^{X}$ be a limit point of $C(X,Y)$ , $\forall n$ consider $B_{C}(f,1/n)$

$B_{C}(f,1/n)\cap C(X,Y)\ne\varnothing\Rightarrow$ choose $f_{n}\in B_{C}(f,1/n)\cap C(X,Y)$

> [!note]- Remark
> 注意这里是先固定紧集 $C$ 再选取 $f_n$。原稿中的 limit point 可理解为闭包点 $f\in\overline{C(X,Y)}$，论证中只用到「每个邻域都与 $C(X,Y)$ 相交」。

**Step 2**

thus $f_{n}|_{C}\rightrightarrows f|_{C}$ , $\Rightarrow f|_{C}$ 连续 $\Rightarrow f$ 连续

> [!note]- Remark
> 由[[连续函数列一致极限的连续性|连续函数列一致极限的连续性]]可知 $f|_C$ 连续；对每个紧集 $C$ 重复上述论证，再由[[40 紧致生成空间上连续性的紧集检验|紧致生成空间上连续性的紧集检验]]即得 $f$ 在全空间上连续。

> [!note]- Remark
> 近似函数列允许依赖 $K$。不能仅凭闭包条件就预先断言存在一条对全部紧集同时有效的序列。
>
> $$
> \forall K\subseteq X\ \text{紧},\quad \exists f_{K,n}\in C(X,Y):\quad\sup_{x\in K}d(f_{K,n}(x),f(x))<1/n\quad\Longrightarrow\quad f|_K\in C(K,Y).
> $$

## 证明的直观思路

把闭包条件限制到某个固定紧集 $C$ 上，依次取误差 $1/n$ 即可得到在 $C$ 上一致逼近 $f$ 的连续函数列；证明 $f|_C$ 连续后，再让 $C$ 遍历全部紧集，由紧致生成性收尾。

## 复盘

原稿「先固定紧集再取序列」的次序至关重要：这里选出的 $f_n$ 允许依赖于 $C$，无须寻找一列同时在所有紧集上一致收敛的函数，从而绕开了在未必第一可数的函数空间中用序列刻画闭包的障碍。

也可以直接用限制映射来呈现闭性。记 $R_C(f)=f|_C$，并给 $Y^C$ 赋一致拓扑；按紧致收敛拓扑的定义，$R_C$ 连续，且

$$
C(X,Y)=\bigcap_{C\subseteq X\text{ 紧}}R_C^{-1}\bigl(C(C,Y)\bigr).
$$

右端每一项都是闭集，任意交仍闭；而等号从右到左的包含关系，恰好就是紧致生成条件发挥作用之处。

---
[[40 紧致生成空间上连续性的紧集检验|上一页]]　·　[[实分析导读|实分析目录]]　·　[[42 连续函数的逐紧一致极限|下一页]]
