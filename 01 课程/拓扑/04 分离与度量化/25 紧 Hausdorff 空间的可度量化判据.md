---
tags:
- math
- 拓扑
- 类型/定理
顺序: 144
出处: 拓扑.docx
原稿段: 346–347
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## 命题

定理 X是紧H空间则 X可度量化 $\iff$ X第二可数

## proof

**Step 1**　（$\Longleftarrow$：第二可数 $\implies$ 可度量化）　紧 Hausdorff 空间自动正规（从而满足 $T_3$，见[[14 由紧 Hausdorff 推正规性的证明|由紧 Hausdorff 推正规性的证明]]），再结合第二可数性直接套用[[23 Urysohn 度量化与嵌入|Urysohn 度量化与嵌入]]：

$$
X\text{ 紧 Hausdorff} \implies X\text{ 是 }T_4\text{（从而 }T_3\text{）}, \qquad T_3 + \text{第二可数} \implies X\text{ 可度量化}.
$$

**Step 2**　（$\implies$：可度量化 $\implies$ 第二可数）　紧致空间的任意开覆盖有有限子覆盖，自然包含可数子覆盖，故 $X$ 为 Lindelöf 空间；在度量空间中三者等价：

$$
X\text{ 紧} \implies X\text{ 为 Lindelöf 空间}, \qquad \text{可度量化} + \text{Lindelöf} \implies X\text{ 第二可数}.
$$

最后一步由[[24 度量空间中可分、Lindelöf 与第二可数的等价性|度量空间中可分、Lindelöf 与第二可数的等价性]]保证。

## 证明的直观思路

从第二可数出发，要套用 Urysohn 度量化定理还差正则性；从可度量化出发，要推出第二可数性只差 Lindelöf 性。紧性恰好在两个方向上分别补足了这两个条件。

## 复盘

### 为什么需要紧性

紧性在两个方向上各起一次作用：正向用它补强分离公理，反向用它推出可数性条件。例如，当指标集 $I$ 不可数时，$[0,1]^I$ 仍是紧 Hausdorff 空间，但零点没有可数邻域基，因而不第二可数，也不可能可度量化。

若去掉紧性假设，只需在不可数集上赋予离散度量 $d(x,y)=\mathbf1_{\{x\ne y\}}$：由于每个单点集都是开集，任何拓扑基都必须包含全体单点集，因此空间可度量化却不第二可数。

---
[[24 完全正则空间的立方体嵌入|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[26 局部可度量正则 Lindelöf 空间的可度量化性|下一页]]
