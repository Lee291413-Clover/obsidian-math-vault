---
tags:
  - math
  - 常微分方程
  - ode
  - 类型/定理
  - 细讲
顺序: 334
---

## theorem

设 $A:I\to M_n(\mathbb R)$ 连续，$X:I\to M_n(\mathbb R)$ 满足 $X'=A(t)X$，不要求 $X$ 可逆。则 $W=\det X$ 满足

$$
\begin{gathered}
W'(t)=\operatorname{tr}(A(t))W(t), \\[3pt]
W(t)=W(s)\exp\left(\int_s^t\operatorname{tr}A(\tau)\,d\tau\right).
\end{gathered}
$$

公式对同一区间内的一切 $s,t$ 成立，包含 $W\equiv0$ 的情形。

## 证明

**Step 1**　先把 $A$ 冻结在时刻 $\tau$。极短时间内，它与原系数给出的变化只有高阶差别，所以同一时刻的体积变化率相同。

![[Arnold-197.svg|547]]

**图 197**　看平行多面体的各条棱。短时间的演化同时作用在所有棱上，有向体积便乘上该变换的行列式。

> [!note]- 原图对照　图 197
> ![[原图-Arnold-197.png|820]]

由微分方程，$U(\tau+h,\tau)=I+hA(\tau)+o(h)$。用行列式按列的多线性，一阶项只能来自一列改变量，因此

$$
\det U(\tau+h,\tau)=1+h\operatorname{tr}A(\tau)+o(h).
$$

> [!note]- Remark　只有连续系数时，短时余项能写到哪一阶
> 由积分方程，
>
> $$
> \begin{gathered}
> U(\tau+h,\tau)-I-hA(\tau) \\[3pt]
> =\int_\tau^{\tau+h}\!\big(A(r)U(r,\tau)-A(\tau)\big)\,dr .
> \end{gathered}
> $$
>
> 被积矩阵在 $r=\tau$ 连续且取零，故其在积分段上范数的最大值趋于零，整个余项是 $o(|h|)$。这已足够求导。若无进一步正则性，不应直接断言余项是 $O(h^2)$。

^r334-1

**Step 2**　代入 $W(\tau+h)=\det U(\tau+h,\tau)W(\tau)$，减去 $W(\tau)$ 再除以 $h$ 取极限即得。整个过程无需除以 $W$，相关解组也包含在内。

> [!note]- Remark　为什么不直接对行列式取对数
> 基本矩阵可逆，可以用 $(\log|\det X|)'=\operatorname{tr}(X^{-1}X')$。但这里的列允许线性相关，$\det X$ 可能恒零。将任意解矩阵写作 $X(\tau+h)=U(\tau+h,\tau)X(\tau)$，只对始终可逆的 $U$ 作局部展开，就同时覆盖两种情形。

^r334-2

**Step 3**　解这个一维方程得 $W(t)=W(s)\exp(\int_s^t\operatorname{tr}A(\tau)\,d\tau)$。

## 证明的直观思路

若直接算长时间的演化，一般需要处理不同矩阵不交换的问题。固定一个时刻，只算短时行列式的一阶项，得到的是一个标量方程。

## 复盘

单个首一高阶方程的一阶系统中，唯一可能非零的对角元是 $-a_1(t)$，故 $W(t)=W(s)e^{-\int_s^t a_1(\tau)\,d\tau}$。负号来自把次高阶项移到右侧。

[[133 Liouville 定理与体积演化|Liouville 定理与体积演化]]　回到陈述 · 短时间演化的行列式只需要算到一阶。

[[35 行列式在单位算子处的微分|行列式在单位算子处的微分]]　在每一时刻使用行列式在单位矩阵处的一阶展开，就得到变系数体积公式。

---
[[133 Liouville 定理与体积演化|← Liouville 定理与体积演化]]　·　[[ode导读|课程导读]]　·　[[135 无摩擦秋千的零解不可能渐近稳定|无摩擦秋千的零解不可能渐近稳定 →]]
