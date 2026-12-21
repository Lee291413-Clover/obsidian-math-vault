---
tags:
- math
- 实分析
- 类型/定义
顺序: 301
出处: 实分析.docx
原稿段: '1351'
原稿链接: "[实分析.docx](file:///C:/Users/djh/Desktop/%E5%AE%9E%E5%88%86%E6%9E%90.docx)"
---

**Definition:** locally compact space $\forall x$ $\exists K\supset U(x)$

若每个 $x\in X$ 都有一个紧邻域（即存在开集 $V$ 与紧集 $K$ 满足 $x\in V\subset K$），则称 $X$ 局部紧；再附加 Hausdorff 条件，常简记为 LCH。

例如实直线本身不紧，但 $[x-1,x+1]$ 是 $x$ 的紧邻域；离散空间中每个单点集既开又紧，因而也局部紧。注意定义只保证每点存在某个紧邻域，若希望在事先给定的开集内找到紧邻域，则需借助[[09 局部紧 Hausdorff 空间的紧邻域收缩|局部紧 Hausdorff 空间的紧邻域收缩]]。

## 反例

给 $\mathbb Q$ 赋以通常的子空间拓扑。若 $K$ 是 $q\in\mathbb Q$ 的紧邻域，则它必包含某个 $(q-r,q+r)\cap\mathbb Q$。由于包含映射 $\mathbb Q\hookrightarrow\mathbb R$ 连续，$K$ 在 $\mathbb R$ 中也紧，从而必为闭集，因此必须包含该区间内有理数在 $\mathbb R$ 中的全部极限点（包括无理数），矛盾。由此可见，$\mathbb Q$ 虽每点都有有界邻域，却并非局部紧空间。

---
[[07 紧空间上的连续双射|上一页]]　·　[[实分析导读|实分析目录]]　·　[[09 局部紧 Hausdorff 空间的紧邻域收缩|下一页]]
