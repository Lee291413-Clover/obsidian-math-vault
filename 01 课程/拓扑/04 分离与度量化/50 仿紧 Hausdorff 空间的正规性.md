---
tags:
- math
- 拓扑
- 类型/定理
- 细讲
顺序: 226
出处: 拓扑.docx
原稿段: 381–384
原稿链接: "[拓扑.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%8B%93%E6%89%91.docx)"
---

## theorem

定理 仿紧的Hausdorff空间是正规的

## proof

**Step 1**

先证明正则性,设a是空间X的一个点,B是不包含点a的一个闭子集,根据Hausdorff条件,对于B中的任意点b,可以选取包含b的一个开集 $U_{b}$ ,使它的闭包仍然不包含点a.这些开集 $U_{b}$ 和开集X-B一起构成了X的一个覆盖,取X的一个局部有限开加细 $\mathcal{C}$ 覆盖X.

> [!note]- Remark
> 由 Hausdorff 性取不交开集 $W_b\ni a$ 与 $U_b\ni b$。由于 $X\setminus W_b$ 是包含 $U_b$ 的闭集，必有 $\overline U_b\subseteq X\setminus W_b$，从而 $a\notin\overline U_b$。这一步尚未用到正则性。

**Step 2**

将 $\mathcal{C}$ 中所有与B相交的成员组成的子族记为 $\mathcal{D}$ ,则 $\mathcal{D}$ 覆盖B.如果 $D\in\mathcal{D}$ ,则 $\bar{D}$ 不包含点 a,因为D与B相交,所以它必定在某一个集合 $U_{b}$ 中,而 $U_{b}$ 的闭包不包含a点.

令 $V=\bigcup\limits_{D\in\mathcal{D}} D$ .则V是X中包含B的开集.又因 $\mathcal{D}$ 是局部有限的, $\bar{V}=\bigcup\limits_{D\in\mathcal{D}}\bar{D}$ ,从而 $\bar{V}$ 也不包含点a,正则性得证.

> [!note]- Remark
> 由[[41 局部有限族的闭包与并|局部有限族的闭包与并]]可知，局部有限族的闭包运算与取并可交换；于是 $V$ 与 $X\setminus\overline V$ 即为分离 $B$ 与 $a$ 的不交开邻域。

**Step 3**

为了证明正规性,我们只需重复上面的论证,用闭集A代替点a,用正则性代替Hausdorff条件就行了

> [!note]- Remark
> **再证正规。** 设 $A,B$ 为不交闭集。利用刚证得的正则性，对每个 $b\in B$ 均可取开邻域 $U_b$ 使 $\overline U_b\cap A=\varnothing$；重复前两步，即得包含 $B$ 的开集 $V$ 满足 $\overline V\cap A=\varnothing$，从而 $V$ 与 $X\setminus\overline V$ 分离 $B$ 与 $A$。

> [!note]- Remark
> 中间的等号用到局部有限性。若只知道每个 $\overline D$ 都不含 $a$，一般不能排除 $a$ 是并集的聚点。
>
> $$
> V=\bigcup_{D\in\mathcal D}D\quad\Longrightarrow\quad \overline V=\bigcup_{D\in\mathcal D}\overline D\subseteq X\setminus\{a\},\qquad a\in X\setminus\overline V.
> $$

## 证明的直观思路

在[[13 由紧 Hausdorff 推正规性的证明|紧空间的证明]]中，两次都是把有限个开邻域取交来获得分离。这里只有局部有限加细，无穷个开集的交未必再开，因此换一个方向处理：先让覆盖 $B$ 的每个小片的闭包都避开点 $a$，再利用局部有限性确保并集的闭包同样避开 $a$。证得正则性后，再把点 $a$ 换成闭集 $A$ 重复一遍即可。

## 复盘

这一证明无须把覆盖 $B$ 的开集缩减为有限个：只要每一点附近仅与族中有限多个成员相交，就足以排除「各成员闭包都远离 $a$，但它们的并集闭包却逼近 $a$」的现象。

反例直观可见：在实线上令 $a=0$、$U_n=(1/(n+1),1/n)$，每个 $U_n$ 的闭包都不含 $0$，但 $\bigcup_n U_n$ 的闭包却包含 $0$。局部有限性补上的正是从逐片控制到整体闭包控制的这一环。

---
[[49 欧氏空间的环形覆盖与仿紧性|上一页]]　·　[[拓扑导读|拓扑目录]]　·　[[51 仿紧性对闭子空间的遗传性|下一页]]
