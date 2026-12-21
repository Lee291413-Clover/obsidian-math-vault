---
tags:
- math
- 复分析
- 类型/定义
- 细讲
顺序: 136
出处: 复分析.docx
原稿段: 461–464
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

**Definition:**  $D\subset\overline{\mathbb{C}}$ , $f:D\to\overline{\mathbb{C}}$ is meromorphic,iff the following holds

(a) $f$ is meromorphic in $D\cap\mathbb{C}$

(b) $\hat{f}(z):=f(z^{-1})$ is meromorphic in the open set $\hat{D}:=\{z\in\mathbb{C}:z^{-1}\in D\}$

## 两张坐标图各管哪些点

对开集 $D\subset\widehat{\mathbb C}$，定义 $f:D\to\widehat{\mathbb C}$ 亚纯，即要求它在两张局部坐标图上均亚纯：

- 对有限点，考察 $f|_{D\cap\mathbb C}$。
- 对无穷远点所在的另一张坐标图，令 $\widehat D=\{w\in\mathbb C:1/w\in D\}$，考察 $\widehat f(w)=f(1/w)$；若 $\infty\in D$，则 $w=0$ 对应原来的 $\infty$。

两张坐标图重叠区域上的转移映射为 $z\mapsto1/z$，在 $\mathbb{C}^*$ 上全纯可逆，因此两种描述彼此相容。注意这里是对**自变量**取倒数（换局部坐标）；只有需要把函数值的极点转化为零点时，才会另对输出取倒数。

例如恒等映射 $f(z)=z$ 在有限复平面上全纯，而在无穷远坐标下 $\widehat f(w)=1/w$ 在 $w=0$ 处有一阶极点；因此它是 Riemann 球面上的亚纯函数，但并非全纯复值函数。

## 应用和例子

**练习**

函数 $R(z)=(2z^2+1)/(z-3)$ 在无穷远有几阶极点？为何不能仅凭有限极点的个数判断？

> [!question]- 提示
> 在[[18 Riemann 球面与无穷远点|无穷远点的坐标]]中令 $z=1/w$，约去分子分母中共同的负次幂。

> [!tip]- 答案
> 代入得 $R(1/w)=(2+w^2)/(w(1-3w))$，它在 $w=0$ 处有一阶极点。有理函数在无穷远处的阶数取决于分子与分母的次数差：例如 $1/(z-3)$ 与 $R(z)$ 具有完全相同的有限极点及阶数，但在无穷远处却是一阶零点。参见[[20 无穷远奇点与亚纯函数|无穷远奇点与亚纯函数]]。

---
[[20 无穷远奇点与亚纯函数|上一页]]　·　[[复分析导读|复分析目录]]　·　[[22 全纯函数环与亚纯函数域的记号|下一页]]
