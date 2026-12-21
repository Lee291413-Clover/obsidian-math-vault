---
tags:
- math
- 复分析
- 类型/命题
顺序: 21
出处: 复分析.docx
原稿段: 78–79
同一原稿另引: '75'
原稿链接: "[复分析.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E5%A4%8D%E5%88%86%E6%9E%90.docx)"
---

## 命题

**Proposition:**  $f:D\to\mathbb{C}$ ,smooth curve $\alpha:[a,b]\to\mathbb{C}$ , $\alpha([a,b])\subset D\subset\mathbb{C}$

3\. $\int_{\alpha} f=F(\alpha(b))-F(\alpha(a))$ if ${F'}=f$

## proof

**Step 1**　当 $\alpha$ 光滑时，$(F\circ\alpha)'(t)=f(\alpha(t))\alpha'(t)$；由微积分基本定理即得

$$
\begin{aligned}&\int_\alpha f(z)\,dz=\int_a^b (F\circ\alpha)'(t)\,dt\\&\quad =F(\alpha(b))-F(\alpha(a)).\end{aligned}
$$

**Step 2**　当 $\alpha$ 分段光滑时，将各光滑段的结果相加，所有中间端点都以相反符号各出现一次，按[[望远镜求和]]依次相消，只剩首尾两端。

## 证明的直观思路

一般路径上的切向会随参数改变，直接积分很难看出只剩端点值。若能认出速度因子来自复合函数求导，就可以把整个问题化成一元微积分。

沿曲线考察复合函数 $F(\alpha(t))$，链式法则产生的速度因子正好与复线积分定义中的 $\alpha'(t)$ 吻合。

## 复盘

### 为什么原函数能使积分与路径无关

例如从 $0$ 到 $1+i$ 沿任意这样的曲线积分 $z\,dz$，都得到 $(1+i)^2/2=i$。特别地，有原函数时每条闭曲线的积分都为零。逆命题要由积分构造原函数，见[[11 原函数与闭路积分|原函数与闭路积分]]。

---
[[05 复线积分与 ML 估计|上一页]]　·　[[复分析导读|复分析目录]]　·　[[07 圆周上整数次幂的积分|下一页]]
