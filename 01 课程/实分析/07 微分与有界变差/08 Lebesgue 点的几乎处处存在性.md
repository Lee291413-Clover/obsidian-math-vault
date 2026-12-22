---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 243
出处: 实分析.docx
原稿段: 1153–1157
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

**Theorem:** if $f\in L_{\mathrm{loc}}^{1}$ ,then $m(L_{f}{}^{C})=0$

## 直观理解

### 难点在哪里

对 $f\in L^1_{\mathrm{loc}}(\mathbb R^n;\mathbb C)$，要证 $m(\mathbb R^n\setminus L_f)=0$。既然已有[[06 球平均的几乎处处收敛（Lebesgue 微分推论）|球平均的几乎处处收敛（Lebesgue 微分推论）]]，表面上看似乎可以直接把它用到 $y\mapsto |f(y)-f(x)|$ 上；但这里被积函数本身依赖于 $x$，不同的 $x$ 对应的例外零测集也各不相同，甚至可能恰好包含所考察的 $x$ 本身。

比如对每个 $a\in[0,1]$，例外集只是单点 $\{a\}$，各自都为零测集，可一旦取 $a=x$，每个点就都落在了自己的例外集里。要避开这种困难，就必须先构造一个与 $x$ 无关的统一例外集。

## proof

**Step 1**

$\forall c\in\mathbb{C}$ ,def $g_{c}(x)=|f(x)-c|$ a.e.(除开null set $E_{c}$ )

> [!note]- Remark
> 这里 $E_c$ 表示使 $A_rg_c(x)\to g_c(x)$ 失效的零测集。由三角不等式 $g_c\le |f|+|c|$，可见 $g_c$ 也是局部可积的，从而满足球平均定理的条件。

**Step 2**

let $D$ is countable, $\overline{D}=\mathbb{C}$ ,let $E=\bigcup\limits_{c\in D} E_{c}\Rightarrow m(E)=0$

> [!note]- Remark
> 例如可取 $D=\mathbb Q+i\mathbb Q$，并顺带把 $|f|=\infty$ 的零测集也并入例外集 $E$。$D$ 的可数性保证了并集 $E$ 仍为零测集，而 $D$ 的稠密性则保证了下一步总能找到充分逼近 $f(x)$ 的 $c$。

**Step 3**

fixed $x\in E^{C}$ , $\forall\varepsilon>0$ choose $c\in D$ with $|f(x)-c|<\varepsilon$ so that $|f(y)-f(x)|<|f(y)-c|+\varepsilon$

$$
\begin{aligned}&\mathop{\lim}\limits_{r\to0}\sup\frac{1}{m(B(r,x))}\int_{B(r,x)}|f(y)-f(x)|dy\\&\quad \le|f(x)-c|+\varepsilon<2\varepsilon\end{aligned}
$$

> [!note]- Remark
> 固定 $x\in E^c$ 与 $\varepsilon>0$ 后，所选的 $c\in D$ 不再随积分变量 $y$ 或半径 $r$ 变化，因此可以直接对 $g_c=|f-c|$ 应用 $A_r g_c(x)\to g_c(x)$。先令 $r\downarrow 0$ 得到上极限小于 $2\varepsilon$，再由 $\varepsilon>0$ 的任意性及被积函数的非负性，即得极限为 $0$。

## 证明的直观思路

先把随 $x$ 变动的 $f(x)$ 替换为固定常数 $c$，便可对每个 $|f-c|$ 应用球平均定理。若只让 $c$ 遍历 $\mathbb{C}$ 的一个可数稠密子集 $D$，就能把所有对应的例外集并成一个统一的零测集 $E$ 一次性排除；此后对 $E$ 外的任意点 $x$，再从 $D$ 中挑一个充分靠近 $f(x)$ 的 $c$，用三角不等式把误差控制在任意小的 $2\varepsilon$ 内。

## 复盘

逐点选择 $c=f(x)$ 时，微分定理的例外集也可能随 $x$ 变化。先在可数稠密集上同时排除所有例外点，随后再逼近 $f(x)$，便能把逐个常数的结论用于随点变化的函数值。

## 推广

### 从复数推广到度量空间

这一论证同样适用于取值于一般可分度量空间 $(X,d)$ 的函数：只要对稠密子集中的每个点 $c$，函数 $y\mapsto d(f(y),c)$ 局部可积，就可以借助距离的三角不等式原样重复证明。详见[[可数稠密集统一零测集]]。

## 可提炼出的技术和思想

使用[[可数稠密集统一零测集]]时，先验证替换参数所付的误差与半径无关。对任何常数 $c$，
$$
A_r(|f-f(x)|)(x)\le A_r(|f-c|)(x)+|c-f(x)|.
$$
在共同的好点处先令 $r\downarrow0$，右边趋于 $2|c-f(x)|$，这时才按已固定的 $x$ 选取趋近 $f(x)$ 的稠密集元素。先选 $c=f(x)$ 会使例外集也依赖于 $x$。

---
[[07 Lebesgue 点|上一页]]　·　[[实分析导读|实分析目录]]　·　[[09 Lebesgue 密度定理及其几何推论|下一页]]
