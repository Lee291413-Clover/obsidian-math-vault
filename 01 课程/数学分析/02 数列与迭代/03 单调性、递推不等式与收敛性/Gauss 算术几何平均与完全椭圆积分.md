---
tags:
  - math
  - 数学分析
  - 类型/定理
  - 细讲
知识大类: "数列与迭代"
大类序号: 2
专题: "单调性、递推不等式与收敛性"
专题序号: 3
专题内顺序: 5
专题内总数: 7
顺序: 41
---

## theorem

给定 $a_0=a\ge b=b_0>0$，令
$$
a_{n+1}=\frac{a_n+b_n}2,\qquad b_{n+1}=\sqrt{a_n b_n}.
$$
两列收敛到同一极限 $M(a,b)$，且
$$
M(a,b)=\frac{\pi}{2I(a,b)},\qquad
I(a,b)=\int_0^{\pi/2}\frac{d\theta}{\sqrt{a^2\cos^2\theta+b^2\sin^2\theta}} .
$$

## 证明

**Step 1**　由 $b_n\le b_{n+1}\le a_{n+1}\le a_n$ 及
$$
a_{n+1}-b_{n+1}
=\frac12(\sqrt{a_n}-\sqrt{b_n})^2\le\frac{a_n-b_n}{2}
$$
知共同极限 $M\ge b>0$ 存在。

**Step 2**　令 $t=b\tan\theta$，得
$$
I(a,b)=\int_0^\infty\frac{dt}{\sqrt{(t^2+a^2)(t^2+b^2)}}.
$$
再令 $u=t-ab/t$。$t$ 从 $0$ 增到 $\infty$ 时，$u$ 从 $-\infty$ 严格增到 $\infty$，且
$$
\begin{aligned}
(t^2+a^2)(t^2+b^2)&=t^2\bigl(u^2+(a+b)^2\bigr),\\
\sqrt{u^2+4ab}&=t+ab/t,\qquad
\frac{du}{\sqrt{u^2+4ab}}=\frac{dt}{t}.
\end{aligned}
$$
由偶性再令 $u=2v$，
$$
I(a,b)=2\int_0^\infty
\frac{du}{\sqrt{(u^2+4ab)(u^2+(a+b)^2)}}
=I\!\left(\frac{a+b}{2},\sqrt{ab}\right).
$$

> [!note]- Remark
> 若改用 $t+ab/t$ 作新变量，它在 $t=\sqrt{ab}$ 两侧的单调性相反，积分须拆成两段。取差时
> $$
> \frac{d}{dt}(t-ab/t)=1+ab/t^2>0,
> $$
> 而和仍可从 $\sqrt{u^2+4ab}$ 取回。

**Step 3**　逐次代换，
$$
\frac{\pi}{2a_n}\le I(a_n,b_n)=I(a,b)\le\frac{\pi}{2b_n}
\quad\Longrightarrow\quad I(a,b)=\frac{\pi}{2M}.
$$

## 证明的直观思路

[[三正数的算术几何调和迭代：共同极限存在|多种平均值的夹逼]]能证明两个极限相同，却不能确定极限的值。观察积分中的四次式，除以 $t^2$ 后，首尾两项是 $t^2$ 和 $a^2b^2/t^2$。把它们配成 $(t-ab/t)^2$，剩下的恰好是 $(a+b)^2$。另一个平均值藏在换元的微分里。

## 复盘

这个不变量有两个用途。一次换元同时改变两个参数，却保持积分不变。反过来，用迭代近似积分时，$\pi/(2a_n)$ 和 $\pi/(2b_n)$ 还是可直接计算的上下界。由于
$$
a_{n+1}-b_{n+1}=\frac{(a_n-b_n)^2}{2(\sqrt{a_n}+\sqrt{b_n})^2},
$$
两端的误差会很快缩小。

## 其它视角

### 单摆的周期如何随振幅变化

摆长为 $\ell$ 的理想单摆满足 $\theta''=-(g/\ell)\sin\theta$，其中 $g>0$ 为重力加速度。令它从振幅 $\theta_0\in(0,\pi)$ 处静止释放，由能量守恒和[[一维保守系统的转向点与周期积分|转向点之间的时间积分]]，四分之一周期为
$$
\frac{T}{4}=\sqrt{\frac{\ell}{2g}}\int_0^{\theta_0}
\frac{d\theta}{\sqrt{\cos\theta-\cos\theta_0}} .
$$
取 $k=\sin(\theta_0/2)$，令 $\sin(\theta/2)=k\sin u$。分母变成 $\sqrt2\,k\cos u$，与微分中的因子相消，得
$$
\frac T4=\sqrt{\frac\ell g}\int_0^{\pi/2}\frac{du}{\sqrt{1-k^2\sin^2u}}
=\sqrt{\frac\ell g}\,I(1,\cos(\theta_0/2)).
$$
所以 $T=2\pi\sqrt{\ell/g}/M(1,\cos(\theta_0/2))$。只需反复取算术平均和几何平均，就能从两侧估计大振幅下的实际周期。

当 $\theta_0\downarrow0$，在积分中一致展开 $(1-k^2\sin^2 u)^{-1/2}$，利用 $\int_0^{\pi/2}\sin^2u\,du=\pi/4$，得到
$$
T=2\pi\sqrt{\ell/g}\left(1+\frac{\theta_0^2}{16}+O(\theta_0^4)\right).
$$
小角近似漏掉的第一项为正。反之，当 $\theta_0\uparrow\pi$ 时，被积函数递增到 $1/\cos u$，周期趋于无穷。最高点恰好成了导数为零的转向点。

## 可提炼出的技术和思想

当迭代只告诉我们两端的差距趋零，可以转而找一个沿迭代不变、在对角线上又能算出的量。[[15 Landen 变换与 Gauss 算术几何平均|Landen 变换]]中是椭圆积分保持不变，这里的倒数配对则可从[[对称换元消元法|对称换元]]看出怎样选代换。

> [[00 数列与迭代总览|02 · 数列与迭代]]　›　[[00 数列与迭代总览#03 · 单调性、递推不等式与收敛性|单调性、递推不等式与收敛性]]　·　专题内顺序 **05 / 07**

---
[[三正数的算术几何调和迭代：共同极限存在|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[三元平方迭代：极差的平方压缩|下一页]]
