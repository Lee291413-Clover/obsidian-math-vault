---
tags:
- math
- 实分析
- 类型/定理
- 细讲
顺序: 269
出处: 实分析.docx
原稿段: 1245–1252
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

## theorem

**Theorem:** complex Borel measure $\mu$ on $\mathbb{R}$ , $F(x)=\mu((-\infty,x])\Rightarrow F\in \mathrm{NBV}$

Conversely, $F\in \mathrm{NBV}\Rightarrow\exists$ unique complex Borel measure $\mu_{F}((-\infty,x])=F(x)$

## 直观理解

$$
F(x)=\mu((-\infty,x]),\qquad\mu_F((a,b])=F(b)-F(a).
$$

半开区间 $(a,b]$ 上的测度恰好等于函数在两端点的增量，相邻区间拼合时中间端点自动抵消；反过来，只要知道每个半开区间的增量，再配合 $-\infty$ 处的归一化条件 $F(-\infty)=0$，就能唯一确定整个累积函数 $F$。

## proof

**Step 1**

$\mu=\mu_{1}^{+}-\mu_{1}^{-}+i(\mu_{2}^{+}-\mu_{2}^{-})$ where the $\mu_{j}^{\pm}$ is finite.if $\mu_{j}^{\pm}((-\infty,x])=F_{j}^{\pm}(x)$

then $F_{j}^{\pm}$ is increasing and right continuous, $F_{j}^{\pm}(-\infty)=0$ , $F_{j}^{\pm}(\infty)=\mu_{j}^{\pm}(\mathbb{R})<\infty$

thus 

$$
F=F_{1}^{+}-F_{1}^{-}+i(F_{2}^{+}-F_{2}^{-})\in \mathrm{NBV}
$$

> [!note]- Remark
> 由[[07 Jordan 分解定理|Jordan 分解定理]]，复测度的实部与虚部各自都是两个有限正测度之差。因为 $\mu_j^\pm$ 有限，当 $x_k\downarrow x$ 时，$(-\infty,x_k]\downarrow(-\infty,x]$，由测度的上连续性即得 $F_j^\pm$ 右连续；同理，当 $x\to-\infty$ 时集合递减交为空集，故 $F_j^\pm(-\infty)=0$，而 $F_j^\pm(\infty)=\mu_j^\pm(\mathbb{R})<\infty$ 保证了其有界变差性。

**Step 2**

Conversely, $F\in \mathrm{NBV}\Rightarrow T_{F}\pm F\in \mathrm{NBV}$ ,and $T_{F}\pm F$ is increasing $\Rightarrow T_{F}\pm F\cong\mu_{F}^{\pm}((-\infty,x])$

$F=\frac{1}{2}(T_{F}+F)-\frac{1}{2}(T_{F}-F)\cong\mu_{F}^{+}-\mu_{F}^{-}$ .finally $F=\Re F+\Im F$ ,use the result on each part

> [!note]- Remark
> 反向证明先假设 $F$ 为实值函数。由[[29 总变差函数的单调分解引理（TF ± F）|总变差函数的单调分解引理（TF ± F）]]与[[33 总变差函数的左端极限与右连续性|总变差函数的左端极限与右连续性]]，$(T_F\pm F)/2$ 均为不减的 NBV 函数，故由[[03 Lebesgue–Stieltjes 测度|Lebesgue–Stieltjes 测度]]各自生成一个有限正 Borel 测度；取两者之差便得到 $\mu_F$。当 $F$ 取复值时，「不减」不再有意义，因此需对实部 $\Re F$ 与虚部 $\Im F$ 分别构造，再合并为 $\mu_F=\mu_{\Re F}+i\mu_{\Im F}$。
>
> 注意两点细节：若用 $\mu_F^\pm$ 记 $(T_F\pm F)/2$ 所生成的测度，须将因子 $1/2$ 计入其定义；另外原稿末行合并实部与虚部时漏写了虚数单位 $i$。

### 唯一性

**Step 3**　**作差消去半开区间上的取值。** 设复 Borel 测度 $\mu,\tilde\mu$ 在一切 $(-\infty,x]$ 上均等于 $F(x)$，记差测度 $\lambda:=\mu-\tilde\mu=\lambda_r+i\lambda_i$（$\lambda_r,\lambda_i$ 为有限符号 Borel 测度），则其在所有半开区间上为零：

$$
\begin{aligned}
\lambda\bigl((-\infty,x]\bigr) &= \mu\bigl((-\infty,x]\bigr)-\tilde\mu\bigl((-\infty,x]\bigr) = F(x)-F(x) = 0, \\
\lambda\bigl((a,b]\bigr) &= \lambda\bigl((-\infty,b]\bigr)-\lambda\bigl((-\infty,a]\bigr) = 0 \qquad (\forall\,a<b).
\end{aligned}
$$

**Step 4**　**对实、虚分量作 Jordan 分解并用 $\pi$-系唯一性收尾。** 对任一实分量 $\nu\in\{\lambda_r,\lambda_i\}$ 作 Jordan 分解 $\nu=\nu^+-\nu^-$（有限正 Borel 测度），则 $\nu^+,\nu^-$ 在全体半开区间及全空间上相等：

$$
\begin{aligned}
\nu^+\bigl((a,b]\bigr)-\nu^-\bigl((a,b]\bigr)=\nu\bigl((a,b]\bigr)=0 &\implies \nu^+\bigl((a,b]\bigr)=\nu^-\bigl((a,b]\bigr)\qquad (\forall\,a<b), \\
a\to-\infty,\ b\to+\infty &\implies \nu^+(\mathbb R)=\nu^-(\mathbb R)<\infty.
\end{aligned}
$$

因半开区间族是生成 $\mathcal B_{\mathbb R}$ 的 $\pi$-系，由有限正测度的唯一性即得 $\nu^+=\nu^-$，从而 $\lambda_r=\lambda_i=0$，即 $\mu=\tilde\mu$。

## 证明的直观思路

正向先对复测度的实部与虚部分别作 Jordan 分解，将其表示为四个有限正测度的线性组合，每个有限正测度的分布函数都自动属于 $\mathrm{NBV}$；反向则对实值函数利用其总变差作函数的 Jordan 分解，拆成两个有界、右连续、左端极限为零的不减函数之差，分别生成有限正 Stieltjes 测度后再作差（复值情形分实虚部处理）。

## 复盘

半开区间上的值由端点增量决定，因此加常数不会改变测度。右连续性保证这些增量与集合极限相容，左端归零则为同一测度选出唯一的函数。两者共同解释了为什么要使用 NBV。

## 高阶/现代视角

### 有界变差函数的分布导数

若 $F$ 有跳跃，通常的导数无法记录跳跃点的增量。可以换一种方式定义导数。先取任意光滑紧支集函数 $\varphi$，把分部积分等式右边的量
$$
\langle DF,\varphi\rangle:=-\int_{\mathbb R}F(x)\varphi'(x)\,dx
$$
称为 $F$ 的分布导数对 $\varphi$ 的作用。若 $F$ 光滑，这就等于 $\int F'\varphi$。若 $F\in\mathrm{NBV}$，用本页表示 $F(x)=\mu_F((-\infty,x])$，得到
$$
\begin{aligned}
-\int F(x)\varphi'(x)\,dx
&=-\int_{\mathbb R}\left(\int_t^\infty\varphi'(x)\,dx\right)d\mu_F(t)\\
&=\int_{\mathbb R}\varphi(t)\,d\mu_F(t).
\end{aligned}
$$
换序时，绝对积分不超过 $|\mu_F|(\mathbb R)\|\varphi'\|_1$。因此在分布意义下，$DF$ 恰是 Stieltjes 测度 $\mu_F$。

例如 $F=\chi_{[a,\infty)}$ 的通常导数几乎处处为零，上式却等于 $\varphi(a)$，所以 $DF=\delta_a$。把[[18 Cantor–Lebesgue 函数|Cantor 函数]]向两端作常值延拓，分布导数则是无原子的奇异连续测度。两者的通常导数一样，丢失的增量却有不同的形态。

## 应用和例子

例如 $F(x)=\mathbf1_{[0,\infty)}(x)-\mathbf1_{[1,\infty)}(x)$ 对应的 Stieltjes 测度为 $\delta_0-\delta_1$。当 $x\ge 1$ 时，$F(x)$ 的净值虽然回到 $0$，但截至 $x$ 的累计总变差已达到 $2$，这与全变差测度 $|\delta_0-\delta_1|=\delta_0+\delta_1$ 在 $(-\infty,x]$ 上的取值恰好吻合。关于一般情形下两种变差的一致性，见[[42 Stieltjes 测度全变差与总变差函数的对应|Stieltjes 测度全变差与总变差函数的对应]]。

---
[[33 总变差函数的左端极限与右连续性|上一页]]　·　[[实分析导读|实分析目录]]　·　[[35 复测度|下一页]]
