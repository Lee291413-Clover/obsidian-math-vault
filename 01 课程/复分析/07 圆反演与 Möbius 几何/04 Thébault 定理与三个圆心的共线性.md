---
tags:
  - math
  - 复分析
  - 类型/定理
  - 细讲
顺序: 181
---

## theorem

在 $\triangle ABC$ 中取 $D$ 为 $BC$ 的内点。两个圆都在外接圆内且与之内切，在 $A$ 所在的半平面与 $BC$ 相切，并分别内切于角 $BDA,ADC$ 的两条边。记其圆心为 $O_1,O_2$，三角形内心为 $I$。令 $\theta=\angle ADC,\ t=\tan(\theta/2)$，则

$$
I=\frac{t^2O_1+O_2}{1+t^2},\qquad
\frac{|IO_1|}{|IO_2|}=\frac1{t^2}.
$$

## 直观理解

![[07 数学插图/复分析专题/三角形内心与两相切圆的圆心.svg|580]]

另绘示意。灰色虚线是两条角平分线，橙色虚线是两圆心所在的抛物线。红线段上标出了三角形的内心 $I$。

把 $BC$ 放在实轴上，任何候选圆的半径都是圆心的纵坐标。对外接圆内切就变成到圆心的距离等于到某条水平线的距离，因此所有候选圆心在一条抛物线上。再用两条互相垂直的角平分线去截它，就能同时求出两个圆心。

## 证明

**Step 1**　取 $D=0$，$A=X+iY,\ Y>0$，$B<C$ 为实数。设外心为 $m+ih$，外接圆半径为 $R$，记 $H=2(R-h)>0$。用[[02 复数乘法、内积与有向面积|距离的复数表示]]，圆心 $u+iv$、半径 $v>0$ 的圆满足

$$
(u-m)^2+(v-h)^2=(R-v)^2
\quad\Longleftrightarrow\quad Hv=(u-B)(C-u).
$$

反过来，$B<u<C$ 时，$0<v\le(R^2-h^2)/H=(R+h)/2<R$，故确为内切。每条内角平分射线 $u=kv$ 上的方程为

$$
k^2v^2+(H-k(B+C))v+BC=0,\qquad k=-t,\ 1/t.
$$

因 $BC<0$，各有唯一正根。

**Step 2**　写 $I=x+ir,\ p=x-B,\ q=C-x$。记三内角为 $\alpha,\beta,\gamma$，则

$$
\begin{aligned}
\tan(\beta/2)&=r/p,\qquad \tan(\gamma/2)=r/q,\\
2R&=(p+q)/\sin\alpha,\qquad 2h=(p+q)\cot\alpha,\\
H&=(p+q)\tan(\alpha/2)=(pq-r^2)/r.
\end{aligned}
$$

第二行分别用正弦定理以及 $(X-B)(X-C)+Y^2=2hY$。又 $X=B+Y\cot\beta=C-Y\cot\gamma$。代入 $\cot\beta=(p^2-r^2)/(2pr)$ 及 $\cot\gamma=(q^2-r^2)/(2qr)$，

$$
Y=\frac{2pq}{H},\qquad X=x+\frac{(p-q)r}{H},\qquad
Hx+(p-q)r=pq(1/t-t).
$$

**Step 3**　$\beta<\theta<\pi-\gamma$，故 $r/p<t<q/r$。取

$$
u_1=x-r/t,\quad u_2=x+rt,\qquad
v_1=\frac{r-tx}{t^2},\quad v_2=t^2r+tx .
$$

两横坐标均在 $(B,C)$ 内，且 $u_1=-tv_1,\ u_2=v_2/t$。由第二步末式和 $Hr=pq-r^2$，

$$
\begin{aligned}
(u_1-B)(C-u_1)&=(p-r/t)(q+r/t)=H(r/t^2-x/t),\\
(u_2-B)(C-u_2)&=(p+rt)(q-rt)=H(t^2r+tx).
\end{aligned}
$$

由第一步的唯一性 $O_j=u_j+iv_j$。最后

$$
t^2u_1+u_2=(1+t^2)x,\qquad
t^2v_1+v_2=(1+t^2)r .
$$

## 证明的直观思路

若分别解两个圆的半径，会出现两个长根式，还要说明它们如何抵消。由两条角平分线的斜率先把纵坐标写成横坐标的倍数。改用内切圆在底边分出的两段长 $p,q$，外接圆的参数也能写成这两段与内切圆半径的函数，因式就能直接看出来。

## 复盘

两圆心的横坐标距 $x$ 分别为 $r/t,rt$，乘积为 $r^2$。当 $AD\perp BC$ 时 $t=1$，内心恰是两圆心的中点。[[03 Pappus 圆链与相切圆的反演|Pappus 圆链]]用反演把固定的两条圆界化为平行线，这里则保留一条直线，以圆心高度消去未知半径。

---
[[03 Pappus 圆链与相切圆的反演|上一页]]　·　[[复分析导读|复分析目录]]　·　[[05 托勒密不等式与共圆判据|下一页]]
