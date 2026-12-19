---
tags:
- math
- 数学分析
- 类型/公式
- 细讲
顺序: 10
出处: 数分.docx
原稿段: 53–55
---

求导公式

$$
\frac{d}{dx}\left|\begin{matrix}f_{11}&\cdots&f_{1n}\\\vdots&&\vdots\\f_{n1}&\cdots&f_{nn}\end{matrix}\right|=\sum\limits_{k=1}^{n}\left|\begin{matrix}*&*&*\\{f'}_{k1}&\cdots&{f'}_{kn}\\*&*&*\end{matrix}\right|
$$

$$
\left(\prod\limits_{1}^{n} f_{i}\right)^{\prime}=\sum\limits_{j=1}^{n}\left({f'}_{j}\prod\limits_{i=1,i\ne j}^{n} f_{i}\right)
$$

> [!note] Remark
> 第一式的星号表示其余行照抄原矩阵。第 $k$ 个行列式只对第 $k$ 行求导。

## 直观理解

两个量同时变化时，乘积的一阶变化为何只有两项？将 $(a+\Delta a)(b+\Delta b)$ 展开，对可微函数而言交叉项 $\Delta a\Delta b$ 是 $O(h^2)$，除以 $h$ 取极限后自动消失。这一机制对行列式完全适用。

## 证明思路

把每一行拆写成原值与增量之和，利用行列式对各行的多重线性性质展开；求一阶导数时，只需保留恰有一行取增量的项。多元乘积求导法则中，各个因子扮演的正是同样的角色。

## 补证

**Step 1**　记各行增量为

$$
\Delta R_j=R_j(x+h)-R_j(x)=hR_j'(x)+o(h)\text{。}
$$

按多重线性展开 $\det A(x+h)$，与 $\det A(x)$ 相减后消去不含增量的项；而至少含两行增量的交叉项均为 $O(h^2)$，因此

$$
\begin{aligned}&\det A(x+h)-\det A(x)\\&\quad =\sum_{j=1}^m\det(R_1,\ldots,\Delta R_j,\ldots,R_m)+O(h^2).\end{aligned}
$$

**Step 2**　两端同除以 $h$ 再令 $h\to0$，即得

$$
(\det A)'=\sum_{j=1}^m\det(R_1,\ldots,R_{j-1},R'_j,R_{j+1},\ldots,R_m).
$$

**Step 3**　将「对各行分别线性」换成「对各因子分别线性」，同理即得 $n$ 个函数乘积的求导公式。整个推导无需除以 $f_j$，故在个别因子为零处同样成立。

## 例子

例如 $\det\begin{pmatrix}x&1\\1&x^2\end{pmatrix}=x^3-1$，对第一行求导得 $x^2$，对第二行求导得 $2x^2$，相加恰为 $3x^2$。若对两因子反复求导，还需统计同类项出现的次数，参见[[02 高阶乘积求导公式|高阶乘积求导公式]]。

---
[[09 牛顿法与冻结导数|上一页]]　·　[[数学分析导读|数学分析目录]]　·　[[02 高阶乘积求导公式|下一页]]　·　[数分.docx](file:///C:/Users/djh/Desktop/%E6%95%B0%E5%88%86.docx)
