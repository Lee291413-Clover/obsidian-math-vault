---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 248
---

## theorem

设 $f\not\equiv0$ 在闭圆盘 $|z|\le R$ 的邻域全纯，$f(z)=z^m g(z)$，$g(0)\ne0$。记 $a_j$ 为非零零点，按重数重复，$n(t)=\#\{j:0<|a_j|\le t\}$。则

$$
\begin{aligned}
\frac1{2\pi}\int_{-\pi}^\pi\log|f(Re^{i\theta})|\,d\theta
&=\log|g(0)|+m\log R+\sum_{0<|a_j|<R}\log\frac R{|a_j|}\\
&=\log|g(0)|+m\log R+\int_0^R\frac{n(t)}t\,dt.
\end{aligned}
$$

圆周上有零点时按反常积分理解。

## 直观理解

对全纯函数本身取平均，结果只剩圆心的值。改取对数模，远处的零点在圆周上影响很小，靠近圆心的零点影响很大。一个零点移到边界时，权重 $\log(R/|a|)$ 恰好降到零。

## 证明

**Step 1**　由[[02 零点孤立与阶数|零点孤立性]]及紧性，闭盘中的零点有限。令

$$
H(z)=\frac{g(z)}{\prod_{0<|a_j|\le R}(z-a_j)}.
$$

补去可去奇点后，$H$ 在稍大圆盘无零点。由[[27 无零点全纯函数的全纯对数分支|全纯对数]]与[[12 调和函数的平均值性质与强极值原理|平均值性质]]，

$$
\frac1{2\pi}\int_{-\pi}^{\pi}\log|H(Re^{i\theta})|\,d\theta
=\log|g(0)|-\sum_{0<|a_j|\le R}\log|a_j|.
$$

**Step 2**　对 $|a|\le R$ 由[[17 对数正弦积分与圆周上的对数平均|圆周对数平均]]，

$$
\frac1{2\pi}\int_{-\pi}^{\pi}\log|Re^{i\theta}-a|\,d\theta=\log R.
$$

代回 $f=z^m H\prod(z-a_j)$，再用

$$
\sum_{0<|a_j|\le R}\int_{|a_j|}^R\frac{dt}{t}
=\int_0^R \sum_{0<|a_j|\le R}\mathbf1_{\{|a_j|\le t\}}\,\frac{dt}t .
$$

> [!note]- Remark
> 若 $a=Re^{i\alpha}$，奇性为 $\log(2R|\sin((\theta-\alpha)/2)|)$。其与 $\log|\theta-\alpha|$ 之差在 $\alpha$ 附近有界，故对数可积。

## 证明的直观思路

直接说 $\log|f|$ 调和会漏掉全部信息。以 $f(z)=z-a$ 为例，若 $|a|<R$，圆周平均是 $\log R$，圆心却是 $\log|a|$。两者的差已经是一个零点的完整贡献。于是只需剥离有限个线性因子，剩余部分才能使用平均值性质。

## 复盘

若圆周上没有零点，沿半径对右边求导，再乘 $R$ 就是 $m+n(R)$。与[[24 辐角原理|辐角原理]]相比，这里所需的数据只有边界上的模，得到的量也相应地多作了一次积分。

边界恰有零点时，对数奇性仍可积，所以平均公式本身成立。沿半径求导却要区分左右两侧。若只想避开这个转折，略去根的模即可。若还要统一控制倒数的大小，就需要[[避零圆周的选取与例外集估计|避开零点的一整圈邻域]]。

## 其它视角

在单位盘且圆周无零点时，取 $B_a(z)=(a-z)/(1-\bar a z)$，$|B_a(e^{it})|=1$。函数 $g/\prod B_{a_j}$ 无零点，圆周上的模与 $g$ 相同，圆心的模为 $|g(0)|/\prod |a_j|$。直接取对数模的平均即得公式。这种保持边界模的消零方法还可构造[[06 Blaschke 乘积与有界全纯函数的零点|有界全纯函数的指定零点列]]。

## 高阶/现代视角

### 对数模的拉普拉斯算子如何记录零点

在零点之外，$\log|f|$ 调和。零点处虽没有普通二阶导数，仍可将微分转移到光滑函数上。对紧支于域内的光滑试验函数 $\varphi$，约定

$$
\langle\Delta u,\varphi\rangle=\int u\,\Delta\varphi\,dA,\qquad
\langle\delta_a,\varphi\rangle=\varphi(a).
$$

局部可积就足以定义左边。对 $u=\log|z-a|$，这来自 $\int_0^\varepsilon r|\log r|\,dr<\infty$。在大圆盘内挖去 $B(a,\varepsilon)$，使 $\varphi$ 在外圈附近恒为零。孔边的外法向指向 $a$，故 $\partial_n u=-1/\varepsilon$。由[[21 Green 表示公式、互易性与调和测度|Green 恒等式]]，

$$
\begin{aligned}
\int_{|z-a|>\varepsilon}u\,\Delta\varphi\,dA
&=\int_{|z-a|=\varepsilon}
\left(\log\varepsilon\,\partial_n\varphi+\frac{\varphi}{\varepsilon}\right)ds\\
&=O(\varepsilon|\log\varepsilon|)+
\int_0^{2\pi}\varphi(a+\varepsilon e^{it})\,dt
\longrightarrow 2\pi\varphi(a).
\end{aligned}
$$

在 $m_a$ 重零点附近，$\log|f|=m_a\log|z-a|+\log|g|$，其中 $g$ 全纯无零点。第二项调和，因此在分布意义下

$$
\frac1{2\pi}\Delta\log|f|=\sum_{f(a)=0}m_a\,\delta_a .
$$

每个紧集上只须相加有限项。对亚纯函数，极点以负重数出现。

回到本页的全纯情形。设 $M(r)$ 是 $\log|f|$ 的圆周平均，$N(r)$ 是盘内计重的零点总数，包含原点。沿无零点的圆周计算[[17 等模曲线内的零点与临界点计数|对数模的向外通量]]，挖去各零点附近的小圆便有

$$
rM'(r)=\frac1{2\pi}\oint_{|z|=r}\partial_n\log|f|\,ds=N(r).
$$

于是 $M(e^s)$ 关于 $s$ 分段线性。每跨过一个零点所在的半径，斜率便增加该圆周上的零点总重数。Jensen 公式中每个 $\log(R/|a_j|)$ 正是相应斜率增量的积分。

## 应用和例子

取 $f(z)=z^2-4$，两根同时越过边界，平均为 $2\log\max(R,2)$。一般地，

$$
n(r)\log2\le\int_r^{2r}\frac{n(t)}t\,dt
\le\log\max_{|z|=2r}|g(z)|-\log|g(0)|.
$$

扩大一倍半径使每个内圈零点都至少有权重 $\log2$，这是[[04 整函数的增长阶、Taylor 系数与零点密度|用增长阶估计零点密度]]的关键。

---
[[02 平移与逐次求导下的通用整函数|上一页]]　·　[[复分析导读|复分析目录]]　·　[[04 整函数的增长阶、Taylor 系数与零点密度|下一页]]
