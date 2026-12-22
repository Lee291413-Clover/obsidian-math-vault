---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 35
出处: 实分析.docx
原稿段: 118–142
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
原稿定位: ["第 128 段"]
---

## theorem

Caratheodory’s Theorem:if $\mu^{*}$ is an outer measure,then $\mathcal{M}$ ={all $\mu^{*}$ -measurable sets} is a $\sigma$ -AL

and $\mu^{*}|_{\mathcal{M}}$ is a complete measure

## 直观理解

[[32 Carathéodory 可测性|可测性定义]]只检验单独用某个集合切分时外测度会不会增大；这个定理进一步表明，只要每一刀单独都合格，把这些集合经交、补与可数并组合起来后仍然合格，而且限制在这族集合上，外测度原本单向的次可加性就会收紧为不交并上的精确可数可加性。

### 两个结论怎么连在一起

要证明可数不交并 $B$ 可测，必须对任意测试集 $E$ 计算 $\mu^*(E\cap B)$。一旦证明了对任意 $E$ 都有 $\mu^*(E\cap B)=\sum_i\mu^*(E\cap A_i)$，只需把 $E$ 特别取为 $B$，便立刻得到不交并本身的可数可加性。因此在证明 $\sigma$ 代数封闭性的过程中多保留一个任意测试集 $E$，等于顺手把测度公理一并证了出来。

## proof

**Step 1**

先证 $\mathcal{M}$ is a $\sigma$ -AL

1)补运算封闭: $A\in\mathcal{M}\Rightarrow A^{C}\in\mathcal{M}$ is trivial

$A,B\in\mathcal{M}$ ,对 $A$ 以 $E$ 作为测试集 $\Rightarrow$ $\mu^{*}(E)=\mu^{*}(E\cap A)+\mu^{*}(E\cap A^{C})$

对 $B$ 以 $E\cap A$ 作为测试集 $\Rightarrow$ 

$$
\mu^{*}(E\cap A)=\mu^{*}(E\cap A\cap B)+\mu^{*}(E\cap A\cap B^{C})
$$

对 $B$ 以 $E\cap A^{C}$ 作为测试集 $\Rightarrow$ 

$$
\begin{aligned}&\mu^{*}(E\cap A^{C})\\&\quad =\mu^{*}(E\cap A^{C}\cap B)+\mu^{*}(E\cap A^{C}\cap B^{C})\end{aligned}
$$

> [!note]- Remark
> 这三次展开均直接套用[[32 Carathéodory 可测性|分割等式]]，后两次分别以 $E\cap A$ 和 $E\cap A^c$ 作为测试集。

**Step 2**

2)交运算封闭: 

$$
\begin{aligned}&\mu^{*}(E\cap A\cap B)+\mu^{*}[E\cap(A\cap B)^{C}]\\&\quad =\mu^{*}(E\cap A\cap B)+\mu^{*}[E\cap(A^{C}\cup B^{C})]\end{aligned}
$$

现只需证明 

$$
\begin{aligned}&\mu^{*}[E\cap(A^{C}\cup B^{C})]=\mu^{*}(E\cap A\cap B^{C})\\&\quad +\mu^{*}(E\cap A^{C}\cap B)+\mu^{*}(E\cap A^{C}\cap B^{C})\end{aligned}
$$

等价于证 

$$
\begin{aligned}&\mu^{*}[E\cap(A\cup B)]=\mu^{*}[E\cap(B\setminus A)]\\&\quad +\mu^{*}[E\cap(A\setminus B)]+\mu^{*}(E\cap A\cap B)\end{aligned}
$$

因为 

$$
\begin{aligned}&A\cup B=(A\Delta B)\cup(A\cap B)\\&\quad =(B\setminus A)\cup(A\setminus B)\cup(A\cap B)\end{aligned}
$$

所以 

$$
\begin{aligned}&\mu^{*}[E\cap(B\setminus A)]+\mu^{*}[E\cap(A\setminus B)]+\mu^{*}(E\cap A\cap B)\\&\quad \ge\mu^{*}[E\cap(A\cup B)]\end{aligned}
$$

$$
\begin{aligned}&\mu^{*}(E)-\mu^{*}(E\cap A\cap B)\\&\quad =\mu^{*}[E\cap(B^{C}\setminus A)]+\mu^{*}[E\cap(A^{C}\setminus B)]\\&\quad +\mu^{*}(E\cap A\cap B)\ge\mu^{*}[E\cap(A^{C}\cup B^{C})]\end{aligned}
$$

$$
\begin{aligned}&\mu^{*}(E)\ge\mu^{*}(E\cap A\cap B)+\mu^{*}[E\cap(A\cap B)^{C}]\\&\quad \ge\mu^{*}(E)\end{aligned}
$$

thus $\mathcal{M}$ is an algebra

> [!note]- Remark
> 三块的记号需要区分。将 $A^c,B^c$ 代入前面的恒等式，即得
>
> $$
> (A\cap B)^c=(A\cap B^c)\sqcup(A^c\cap B)\sqcup(A^c\cap B^c).
> $$
>
> 四项之和等于 $\mu^*(E)$。把后三块合并为一个集合时，由次可加性外测度不会增大，故有
>
> $$
> \mu^*(E)\ge\mu^*(E\cap A\cap B)+\mu^*(E\setminus(A\cap B))\ge\mu^*(E).
> $$
>
> 这样既完成了证明，也避免了 $\infty-\infty$ 的情形。

**Step 3**

4)证明可数无交并封闭

$\{A_{i}\}_{1}^{\infty}$ disjoint, $B_{n}:=\sqcup_{1}^{n}A_{i}$ , $B:=\sqcup_{1}^{\infty}A_{i}$

$$
\begin{aligned}&\mu^{*}(E\cap B_{n})=\mu^{*}(E\cap B_{n}\cap A_{n})+\mu^{*}(E\cap B_{n}\cap A_{n}{}^{C})\\&\quad =\mu^{*}(E\cap A_{n})+\mu^{*}(E\cap B_{n-1})\end{aligned}
$$

so 

$$
\mu^{*}(E\cap B_{n})=\sum\limits_{1}^{n}\mu^{*}(E\cap A_{i})
$$

> [!note]- Remark
> 这里用的是[[34 不交可测集对测试集的可加切分|不交可测集对测试集的可加切分]]中的有限步归纳。

**Step 4**

then 

$$
\begin{aligned}&\mu^{*}(E)=\mu^{*}(E\cap B_{n})+\mu^{*}(E\cap B_{n}^{C})\\&\quad \ge\sum\limits_{1}^{n}\mu^{*}(E\cap A_{i})+\mu^{*}(E\cap B^{C})\end{aligned}
$$

let $n\to\infty$ , 

$$
\begin{aligned}&\mu^{*}(E)\ge\sum\limits_{1}^{\infty}\mu^{*}(E\cap A_{i})+\mu^{*}(E\cap B^{C})\\&\quad \ge\mu^{*}(E\cap B)+\mu^{*}(E\cap B^{C})\ge\mu^{*}(E)\end{aligned}
$$

hence $B\in\mathcal{M}$

> [!note]- Remark
> 因为 $B_n^c\supseteq B^c$，可统一用 $\mu^*(E\cap B^c)$ 作下界。最后取 $E=B$ 即得不交族的可数可加性。至于一般的可数并，只需先令 $D_i=A_i\setminus\bigcup_{j<i}A_j$ 将其不交化为 $\bigcup_iA_i=\bigsqcup_iD_i$ 即可。

**Step 5**

5)证明测度的完备性

take $\mu^{*}(A)=0$ ,then 

$$
\begin{aligned}&\mu^{*}(E)\le\mu^{*}(E\cap A)+\mu^{*}(E\cap A^{C})\\&\quad =\mu^{*}(E\cap A^{C})\le\mu^{*}(E)\end{aligned}
$$

thus $A\in\mathcal{M}$

> [!note]- Remark
> 若 $A\subseteq N$ 且 $\mu^*(N)=0$，则由单调性有 $\mu^*(A)=0$，上式直接表明 $A$ 可测。

## 证明的直观思路

要从一个集合的切分等式走到整个 $\sigma$ 代数，难处在于任意可数并可能处处重叠。先处理两个集合能否继续切分，随后才有条件把一般的并改写成不交并。

先用 $A$ 和 $B$ 依次切分测试集 $E$，将其分成四块；保留 $E\cap A\cap B$ 一块，把其余三块合并后用次可加性放缩，就能验证 $A\cap B$ 可测。处理可数不交并时，先只用前 $n$ 块的并 $B_n$ 切分，并利用 $B^c\subseteq B_n^c$ 把余项统一换成与 $n$ 无关的下界 $\mu^*(E\cap B^c)$；这样取极限时只需处理单调递增的部分和，最后再用次可加性把不等式两端合拢。

## 复盘

处理可数不交并时（Step 4），最容易误用的步骤是直接断言 $\mu^*(E\cap B_n^c)\to\mu^*(E\cap B^c)$——此时 $E$ 未必可测，外测度并没有向下连续性。这里只用单调性 $B^c\subseteq B_n^c$，把随 $n$ 变化的余项统一换成固定下界 $\mu^*(E\cap B^c)$；而这个下界恰好就是最终需要的项，所以丝毫没有损失结论。

## 补充

### 下一步还缺什么

这个定理并没有自动保证最初用来定义外测度的覆盖块本身都可测。若想把原有集合函数的值原封不动地扩张到更大的 $\sigma$ 代数上，还需要[[38 预测度的扩张与唯一性|预测度的扩张与唯一性]]中的额外条件。

---
[[34 不交可测集对测试集的可加切分|上一页]]　·　[[实分析导读|实分析目录]]　·　[[36 预测度|下一页]]
