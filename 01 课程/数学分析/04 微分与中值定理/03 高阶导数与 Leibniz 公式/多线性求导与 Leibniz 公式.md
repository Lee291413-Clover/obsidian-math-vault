---
tags:
- math
- 数学分析
- 类型/公式
- 细讲
出处: 数分.docx
原稿段: 53–55
理论块: 微分理论
理论代码: D
aliases:
- "01 多线性求导与 Leibniz 公式"
- "08 多线性求导与 Leibniz 公式"
块内顺序: 8
块内总数: 20
知识大类: "微分与中值定理"
大类序号: 4
专题: "高阶导数与 Leibniz 公式"
专题序号: 3
专题内顺序: 3
专题内总数: 6
顺序: 127
原稿链接: "[数分.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%95%B0%E5%88%86.docx)"
---

## theorem

求导公式

$$
\frac{d}{dx}\left|\begin{matrix}f_{11}&\cdots&f_{1n}\\\vdots&&\vdots\\f_{n1}&\cdots&f_{nn}\end{matrix}\right|=\sum\limits_{k=1}^{n}\left|\begin{matrix}*&*&*\\{f'}_{k1}&\cdots&{f'}_{kn}\\*&*&*\end{matrix}\right|
$$

$$
\left(\prod\limits_{1}^{n} f_{i}\right)^{\prime}=\sum\limits_{j=1}^{n}\left({f'}_{j}\prod\limits_{i=1,i\ne j}^{n} f_{i}\right)
$$

> [!note]- Remark
> 第一式的星号表示其余行照抄原矩阵。第 $k$ 个行列式只对第 $k$ 行求导。

## 直观理解

两个量同时变化时，乘积的一阶变化为何只有两项？将 $(a+\Delta a)(b+\Delta b)$ 展开，对可微函数而言交叉项 $\Delta a\Delta b$ 是 $O(h^2)$，除以 $h$ 取极限后自动消失。这一机制对行列式完全适用。

## proof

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

## 证明的直观思路

把每一行拆写成原值与增量之和，利用行列式对各行的多重线性性质展开；求一阶导数时，只需保留恰有一行取增量的项。多元乘积求导法则中，各个因子扮演的正是同样的角色。

## 复盘

每个增量都是一阶小量，展开中恰选一个增量的项构成导数。这个方法对奇异矩阵仍然适用，因为推导没有用到逆矩阵，也没有除以行列式。

## 应用和例子

例如 $\det\begin{pmatrix}x&1\\1&x^2\end{pmatrix}=x^3-1$，对第一行求导得 $x^2$，对第二行求导得 $2x^2$，相加恰为 $3x^2$。若对两因子反复求导，还需统计同类项出现的次数，参见[[高阶乘积求导公式|高阶乘积求导公式]]。

> [[00 微分与中值定理总览|04 · 微分与中值定理]]　›　[[00 微分与中值定理总览#03 · 高阶导数与 Leibniz 公式|高阶导数与 Leibniz 公式]]　·　专题内顺序 **03 / 06**

---
[[Faà di Bruno 公式与复合函数的高阶导数|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[幂乘对数的商的高阶导数：莱布尼茨递推与调和数|下一页]]
