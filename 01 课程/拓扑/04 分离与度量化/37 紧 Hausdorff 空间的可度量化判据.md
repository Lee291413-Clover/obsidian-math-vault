---
tags:
- math
- 拓扑
- 类型/定理
顺序: 213
出处: 拓扑.docx
原稿段: 346–347
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## theorem

定理 X是紧H空间则 X可度量化 $\iff$ X第二可数

## proof

**Step 1**　（$\Longleftarrow$：第二可数 $\implies$ 可度量化）　紧 Hausdorff 空间自动正规（从而满足 $T_3$，见[[13 由紧 Hausdorff 推正规性的证明|由紧 Hausdorff 推正规性的证明]]），再结合第二可数性直接套用[[31 Urysohn 度量化与嵌入|Urysohn 度量化与嵌入]]：

$$
X\text{ 紧 Hausdorff} \implies X\text{ 是 }T_4\text{（从而 }T_3\text{）}, \qquad T_3 + \text{第二可数} \implies X\text{ 可度量化}.
$$

**Step 2**　（$\implies$：可度量化 $\implies$ 第二可数）　紧致空间的任意开覆盖有有限子覆盖，自然包含可数子覆盖，故 $X$ 为 Lindelöf 空间；在度量空间中三者等价：

$$
X\text{ 紧} \implies X\text{ 为 Lindelöf 空间}, \qquad \text{可度量化} + \text{Lindelöf} \implies X\text{ 第二可数}.
$$

最后一步由[[31 度量空间中可分、Lindelöf 与第二可数的等价性|度量空间中可分、Lindelöf 与第二可数的等价性]]保证。

## 证明的直观思路

从第二可数出发，要套用 Urysohn 度量化定理还差正则性；从可度量化出发，要推出第二可数性只差 Lindelöf 性。紧性恰好在两个方向上分别补足了这两个条件。

## 复盘

### 为什么需要紧性

紧性在两个方向上各起一次作用：正向用它补强分离公理，反向用它推出可数性条件。例如，当指标集 $I$ 不可数时，$[0,1]^I$ 仍是紧 Hausdorff 空间，但零点没有可数邻域基，因而不第二可数，也不可能可度量化。

若去掉紧性假设，只需在不可数集上赋予离散度量 $d(x,y)=\mathbf1_{\{x\ne y\}}$：由于每个单点集都是开集，任何拓扑基都必须包含全体单点集，因此空间可度量化却不第二可数。

## 推广

### 有限个紧度量子空间的并

**Step 1**

若紧 Hausdorff 空间 $X=\bigcup_{i=1}^k F_i$ 被有限多个可度量闭子空间覆盖，则各 $F_i$ 紧且第二可数。取不交并 $Z=\bigsqcup_i F_i$，有
$$
p:Z\to X,\quad (i,x)\mapsto x,\qquad p(C)=\bigcup_i\{x:(i,x)\in C\}.
$$
$Z$ 第二可数。若 $C$ 闭，右端是有限个闭集之并，故 $p$ 闭。又 $p$ 连续、满且纤维有限，由[[14 闭满射与完美映射保持的分离性质|完美映射保持第二可数性]]得 $X$ 第二可数，因而可度量。

**Step 2**

更一般地，设紧 Hausdorff 空间 $X=\bigcup_{n\ge1}X_n$，各 $X_n$ 第二可数，无须闭。合并各片的可数基得到可数族 $\mathcal N$。对 $x\in X_n\cap U$，$U$ 开，在 $X_n$ 中取相对基邻域即可知
$$
x\in U\ \Longrightarrow\ \exists N\in\mathcal N,\quad x\in N\subseteq U .
$$
满足此式而不要求成员开的集合族称为网络。

**Step 3**

令 $J=\{(N,M)\in\mathcal N^2:\overline N\cap\overline M=\varnothing\}$。对每个 $(N,M)\in J$，由[[03 Urysohn 引理|Urysohn 引理]]取连续函数 $f_{N,M}:X\to[0,1]$，使
$$
f_{N,M}|_{\overline N}=0,\qquad f_{N,M}|_{\overline M}=1 .
$$
任意两异点有闭包不交的开邻域，在其中各选一个含相应点的网络成员，故
$$
x\longmapsto (f_{N,M}(x))_{(N,M)\in J}\in[0,1]^J
$$
是连续单射。$J$ 至多可数，积可度量。由紧性，映射是到像上的同胚，故 $X$ 可度量。

> [!note]- Remark
> 若无紧性，[[18 第一与第二可数性在连续像下失效的反例|可数网格添一点的空间]]是可数个单点集的并。它是 Hausdorff 的，因为每个网格点都孤立且可从附加点的邻域中删去，但附加点没有可数邻域基。

## 应用和例子

对非紧空间，可数基刻画何时能够嵌入紧度量空间成为稠密子空间，见[[38 可度量紧化与单点紧化的可度量性|可度量紧化与单点紧化的可度量性]]。

---
[[36 离散空间的 Stone–Čech 紧化与序列的局限|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[38 可度量紧化与单点紧化的可度量性|下一页]]
