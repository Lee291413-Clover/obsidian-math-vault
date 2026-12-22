---
tags:
  - math
  - 数学分析
  - 类型/命题
  - 细讲
知识大类: "极值与变分问题"
大类序号: 12
专题: "局部极值与全局最小值"
专题序号: 1
专题内顺序: 5
专题内总数: 8
顺序: 549
---

## proposition

设 $f,g\in L^2(\mathbb R)$，$D_hf(x)=(f(x+h)-f(x))/h$，$h\ne0$。下列四件事等价。

1. $D_hf\to g$ 于 $L^2$。
2. 对每个 $\varphi\in C_c^\infty(\mathbb R)$，$\int f\varphi'=-\int g\varphi$。
3. 存在常数 $c$，使 $f(x)=c+\int_0^xg(t)\,dt$ 几乎处处成立。
4. 依[[平方可积函数的 Fourier 变换与正算子的可逆性|Plancherel 定理]]采用核 $(2\pi)^{-1/2}e^{-ix\xi}$，则 $Ug(\xi)=i\xi Uf(\xi)$ 几乎处处成立。

## 证明

**Step 1**　先由第一条推第二条。换元得
$$
\int (D_hf)\varphi=-\int fD_{-h}\varphi .
$$
对 $|h|\le1$，右端的差商支撑在固定紧区间，且由 $\varphi'$ 的一致连续性一致趋于 $\varphi'$。两端分别用 Cauchy–Schwarz 不等式即可过极限。

**Step 2**　设第二条成立，令 $F(x)=\int_0^x g(t)\,dt$。它在有界闭区间上绝对连续，分部积分得 $\int(f-F)\varphi'=0$。仿照[[变分基本引理与一维弱导数|从消失矩恢复函数]]，固定 $\eta\in C_c^\infty$ 使 $\int\eta=1$，记 $c=\int(f-F)\eta$。任给 $\psi\in C_c^\infty$，取
$$
\varphi(x)=\int_{-\infty}^x\left(\psi(t)-\eta(t)\int_{\mathbb R}\psi\right)dt .
$$
被积函数紧支且积分为零，故 $\varphi$ 在两端都恒为零，仍是光滑紧支函数。于是
$$
0=\int (f-F)\varphi'=\int(f-F)\psi-c\int\psi=\int(f-F-c)\psi .
$$
在每个 $(-j,j)$ 上，$f-F-c$ 平方可积，光滑紧支函数在 $L^2$ 中稠密，故它几乎处处为零。取可数并即得第三条。

**Step 3**　记第三条的例外集为 $N$。固定 $h\ne0$，除去零测集 $N\cup(N-h)$，有
$$
D_hf(x)=\frac1h\int_x^{x+h}g(u)\,du=\int_0^1g(x+th)\,dt .
$$
先用积分的平方不超过平方的积分，再交换非负积分的次序，
$$
\|D_hf-g\|_2^2\le\int_0^1\|g(\cdot+th)-g\|_2^2\,dt
\le\sup_{|s|\le|h|}\|g(\cdot+s)-g\|_2^2\longrightarrow0 .
$$
最后一步沿用[[21 L1 空间中平移的连续性|平移连续性的逼近方法]]。取连续紧支的 $v$，则 $\|g(\cdot+s)-g\|_2\le2\|g-v\|_2+\|v(\cdot+s)-v\|_2$。先让第一项任意小，再由一致连续及支集有界控制第二项。

**Step 4**　对光滑紧支函数换元，再由等距性和稠密性延拓到 $L^2$，有
$$
U(D_h f)(\xi)=\frac{e^{ih\xi}-1}h Uf(\xi).
$$
若第一条成立，记 $m_h(\xi)=(e^{ih\xi}-1)/h$，则
$$
\big\||m_h Uf-Ug|^2\big\|_1=\|D_h f-g\|_2^2\longrightarrow0 .
$$
沿 $h=1/n$ 可[[08 从积分收敛抽取逐点子列|抽取几乎处处收敛的子列]]。此子列上 $m_h Uf\to Ug$ 几乎处处。由 $m_h(\xi)\to i\xi$ 得第四条。

反过来，由第四条及 $|e^{it}-1|\le |t|$，
$$
|m_h Uf-Ug|^2\longrightarrow 0,\qquad
|m_h Uf-Ug|^2\le4|\xi Uf|^2=4|Ug|^2\in L^1 .
$$
由控制收敛和等距性即得第一条。

## 证明的直观思路

空间中做一次平移，在频率 $\xi$ 上只乘一个相位。商的分子恰好是相位的增量。小频率上它近似 $ih\xi$，高频处要靠 $\xi Uf$ 的平方可积性才能把逐点极限换成平方平均极限。另一方面，将差商转给检验函数，无需先挑选 $f$ 的点值就能认出导数。

## 复盘

只知道 $\sup_{0<|h|<1}\|D_hf\|_2<\infty$ 也足够。对第四步公式的模平方用 Fatou 引理得 $\xi Uf\in L^2$，取 $g=U^{-1}(i\xi Uf)$，便有整个差商族收敛。第三条给出的连续代表在零点的值才是 $c$，随意给 $L^2$ 等价类中的函数补一个点值并不能确定它。

## 补充

弱导数把导数转给试验函数。对[[缓增分布的 Fourier 变换与退化微分方程|最高阶系数在零点消失的方程]]，还可以把 Fourier 变换也转给试验函数，最后从解的衰减恢复普通积分。

## 推广

设 $f,g\in L^2(\mathbb R^d)$，$\alpha$ 为多重指标。若 $D^\alpha f=g$ 按弱导数理解，即
$$
\int g\psi=(-1)^{|\alpha|}\int fD^\alpha\psi\qquad
(\psi\in C_c^\infty),
$$
则 $Ug=(i\xi)^\alpha Uf$。为说明检验函数如何选取，任取 $\varphi\in C_c^\infty$，令 $\psi=U\varphi$。它及各阶导数都比任意负幂衰减得快，这由对 $\varphi$ 及其多项式倍反复分部积分得到。取紧支光滑截断 $\chi$ 在单位球上为一，先代入 $\chi(x/R)\psi(x)$。由乘积公式，截断上每个正阶导数都带 $R^{-1}$ 或更高次衰减，零阶项由控制收敛处理，故函数和所需导数都在 $L^2$ 中趋向未截断的项。

利用 $\int a\,Ub=\int Ua\,b$（先对光滑紧支函数交换积分，再按 $L^2$ 延拓）和 $D^\alpha U\varphi=U((-i\xi)^\alpha\varphi)$，得
$$
\int Ug\,\varphi=\int g\,U\varphi
=\int Uf\,(i\xi)^\alpha\varphi .
$$
两端在每个有界开集上由平方可积函数给出，故对应函数几乎处处相等。若改用核 $e^{-2\pi i x\cdot\xi}$，乘子相应改为 $(2\pi i\xi)^\alpha$。

## 高阶/现代视角

### 分数阶光滑性如何从全部平移读出

若想量出介于零阶和一阶之间的光滑性，可以让全部平移都参与。对 $0<s<1$，由平移的 Fourier 乘子，
$$
\begin{aligned}
\int_{\mathbb R}\frac{\|f(\cdot+h)-f\|_2^2}{|h|^{1+2s}}\,dh
&=\int_{\mathbb R}|Uf(\xi)|^2
\left(\int_{\mathbb R}\frac{|e^{ih\xi}-1|^2}{|h|^{1+2s}}\,dh\right)d\xi\\
&=C_s\int_{\mathbb R}|\xi|^{2s}|Uf(\xi)|^2\,d\xi,\\
C_s&=\int_{\mathbb R}\frac{2-2\cos t}{|t|^{1+2s}}\,dt .
\end{aligned}
$$
被积函数非负，换序允许两边同时无穷。$\xi\ne0$ 时内层换元 $t=h\xi$，$\xi=0$ 时内层为零。常数积分在零点附近与 $|t|^{1-2s}$ 同阶，在无穷远由 $4|t|^{-1-2s}$ 控制，所以 $0<C_s<\infty$。

令 $y=x+h$，左边就是把 $|f(y)-f(x)|^2$ 除以 $|y-x|^{1+2s}$ 后对两点积分，即分数阶 Sobolev 半范数的平方。若直接取 $s=1$，对任何非零光滑紧支函数，$\|D_h f\|_2^2$ 趋于正数，积分中还要乘 $dh/|h|$，因而发散。

## 可提炼出的技术和思想

记 $L_hf(x)=[f(x+h)-2f(x)+f(x-h)]/h^2$。由[[差分转移与分部积分|差分转移]]，正移和负移互换，故 $\int (L_hf)\varphi=\int f L_h\varphi$。这里两个一阶差商分别转移产生的负号正好抵消。若 $L_hf\to g$ 于 $L^2$，对每个光滑紧支 $\varphi$ 就有 $\int g\varphi=\int f\varphi''$。这一步先确定了可能的极限。反过来，若 $\xi^2Uf\in L^2$，由
$$
U(L_hf)(\xi)=-\frac{4\sin^2(h\xi/2)}{h^2}Uf(\xi),\qquad
\frac{4\sin^2(h\xi/2)}{h^2}\le\xi^2 ,
$$
再用控制收敛和 Plancherel 等式，就知 $L_hf$ 在 $L^2$ 中确实收敛到 $U^{-1}(-\xi^2Uf)$。

> [[00 极值与变分问题总览|12 · 极值与变分问题]]　›　[[00 极值与变分问题总览#01 · 局部极值与全局最小值|局部极值与全局最小值]]　·　专题内顺序 **05 / 08**

---
[[变分基本引理与一维弱导数|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[缓增分布的 Fourier 变换与退化微分方程|下一页]]
